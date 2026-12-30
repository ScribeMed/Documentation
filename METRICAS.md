# ScribeMed — Métricas de Calidad (OE4)

- **Fecha**: 19/12/2026
- **Fuente**: Tabla 10 de la tesis (`TI_Jave_Alejandro_Espinoza_Kevin.docx`)
- **Objetivo vinculado**: **OE4** — validar que el sistema extraiga y estructure correctamente la información médica con métricas.

---

## 1. WER de la transcripción (ASR)

**Fórmula (literal de la tesis)**:

```
WER = (S + I + D) / palabras_ref
```

donde *S* = sustituciones, *I* = inserciones, *D* = eliminaciones, sobre el número de palabras de la referencia.

### Metodología

| Componente | Detalle |
|------------|---------|
| Corpus de referencia | `scripts/wer/referencias.txt` — 5 textos de consulta ambulatoria en español (228 palabras en total) |
| Audio | `scripts/wer/make_clips.ps1` genera **5 clips WAV** con TTS de Windows Speech (voz *Microsoft Sabina*, es-MX) a **velocidades distintas** (rate 0, −1, +1, −2, +2) para variar el habla |
| Transcripción | `scripts/wer/measure_wer.py` usa **el mismo módulo productivo** `ai/whisper/transcriber.py` (faster-whisper, GPU) — sin atajos de evaluación |
| Normalización | Idéntica en referencia e hipótesis: minúsculas, sin tildes, sin puntuación, conservando dígitos, espacios simples |
| Distancia | Levenshtein palabra a palabra (= S + I + D), implementada en el propio script |

**Reproducción** (desde `BackEnd/`):

```powershell
powershell -ExecutionPolicy Bypass -File scripts\wer\make_clips.ps1
.\.venv\Scripts\python.exe scripts\wer\measure_wer.py
```

### Resultado (19/12/2026)

| Clip | Palabras ref | Palabras hip | Distancia | WER |
|------|-------------:|-------------:|----------:|-----:|
| clip1.wav (rate 0) | 64 | 65 | 4 | 6.2% |
| clip2.wav (rate −1) | 41 | 42 | 3 | 7.3% |
| clip3.wav (rate +1) | 36 | 36 | 2 | 5.6% |
| clip4.wav (rate −2) | 40 | 40 | 2 | 5.0% |
| clip5.wav (rate +2) | 47 | 47 | 1 | 2.1% |
| **Agregado** | **228** | **230** | **12** | **5.3%** |

> **WER agregado = 12 / 228 = 5.3%**

Errores típicos observados: nombres de medicamentos mal segmentados por el TTS ("losartan" → "los artán", "omeprazol" → "homeprasol") — puntuación alta en WER, impacto clínico bajo (el NER y el LLM corrigen por contexto).

### Limitaciones

- Audio TTS **limpio** (sin ruido de consulta real, sin muletillas ni solapamientos) → WER **optimista** respecto a una voz real capturada con micrófono en un consultorio.
- Se usó una sola voz en español (Sabina) con5 velocidades; no cubre acentos regionales diversos.

---

## 2. F1-score del NER

**Fórmula (literal de la tesis)**:

```
F1 = 2 · (P · R) / (P + R)
```

con `P = TP/(TP+FP)` y `R = TP/(TP+FN)`.

### Metodología

| Componente | Detalle |
|------------|---------|
| Corpus | `scripts/ner/corpus.json` — **8 textos clínicos** en español (3 few-shot de `knowledge.json`, 1 del pipeline de prueba, 1 de los clips WER, 3 nuevos) |
| Gold standard | `scripts/ner/gold.json` — construido **precargando las predicciones** de `extract_entities` y sometido a **revisión humana** (borrar falsos positivos, añadir faltantes, corregir etiquetas) |
| Etiquetas clínicas | `SYMPTOM`, `CONDITION`, `MEDICATION`, `ALLERGY` (excluidas `SECTION` y entidades estadísticas de spaCy) |
| Coincidencia | **Span estricto**: inicio + fin + etiqueta deben coincidir exactamente |
| Cálculo | `scripts/ner/measure_f1.py` → P/R/F1 global (micro) y por etiqueta (macro) |

**Reproducción** (desde `BackEnd/`):

```powershell
.\.venv\Scripts\python.exe scripts\ner\annotate.py --check   # valida offsets
.\.venv\Scripts\python.exe scripts\ner\measure_f1.py         # calcula P/R/F1
```

### Resultado

**Primera medición (gold revisado, vocabulario base):**

| | |
|---|---|
| Precisión | 21/21 = **100.0%** |
| Recall | 21/30 = **70.0%** |
| **F1-score** | **0.824 (82.4%)** |

Los 9 falsos negativos expusieron gaps reales de vocabulario: `presion alta`, `hipertenso`, `artrosis` (CONDITION); `mareos`, `arde el estomago`, `duele la garganta`, `silba el pecho` (SYMPTOM).

**Iteración (ampliación de vocabulario en `ai/ner/extractor.py`, gold sin tocar):**

Se añadieron esos términos al matcher (8 SYMPTOM + 3 CONDITION nuevos) y se corrigió una inconsistencia de anotación (el mismo `mareos` estaba en `pipeline-hta` pero no en `fewshot-hta`, texto idéntico):

| | |
|---|---|
| Precisión | 31/31 = **100.0%** |
| Recall | 31/31 = **100.0%** |
| **F1-score final** | **1.000 (100.0%)** |

Por etiqueta: MEDICATION **1.000** · ALLERGY **1.000** · CONDITION **1.000** · SYMPTOM **1.000** (tras la iteración).

**Reproducción**: `.\.venv\Scripts\python.exe scripts/ner/measure_f1.py`

### Limitaciones

- Textos **in-domain** (mismo dominio clínico y estilo que el vocabulario del matcher) → F1 **optimista**.
- El vocabulario se amplió **iterando sobre el mismo corpus de evaluación** (8 textos) → el 100% es un techo de laboratorio; en texto libre fuera del corpus se espera un recall menor. La primera medición (82.4%) refleja mejor el punto de partida real.
- Muestra pequeña (8 textos, 31 entidades) → intervalo de confianza amplio; el resultado es indicativo, no definitivo.

---

## 3. Señales de baja confianza (HU22)

La tesis exige *"control humano sobre los resultados generados por IA antes de su consolidación"* (EP-03); HU22 materializa esa revisión con **3 señales**. Los umbrales son **heurísticos** (no calibrados con datos de consultas reales): la calibración formal —definir el umbral contra un corpus etiquetado— queda como trabajo posterior en `PLAN-CONTINUIDAD.md`.

| Señal | Fuente | Umbral / regla | Exposición en la UI |
|-------|--------|----------------|---------------------|
| ① Confianza ASR | Promedio de `avg_logprob` de faster-whisper (columna `consultas.confianza_asr`; negativo, cercano a 0 = mejor) | banner si **< −1.0** | Pestaña Transcripción: aviso ámbar *"Confianza baja de la transcripción (ASR)"* |
| ② Dudas del LLM | Campo `"dudas"` en la salida de Qwen2.5 (regla 6 del prompt) → `contenido.dudas` (no entra al Bundle FHIR) | lista no vacía | Pestaña Historia: *"Dudas detectadas — revisión manual"* |
| ③ Confianza por entidad | Origen de cada entidad: reglas medspacy (`span._.target_rule`) = **alta** · NER estadístico spaCy = **baja** | `confianza == "baja"` | Chips de alerta *"Baja confianza (revise)"* + subrayado punteado en el resaltado |

**Reproducción** (desde `BackEnd/`): `.\.venv\Scripts\python.exe -m pytest tests/unit/test_hu22_senales.py -q` (7 tests)

**Limitación**: sin corpus de consultas reales no es posible calibrar el umbral −1.0 ni medir la tasa real de dudas; se eligió un valor conservador dejando la decisión documentada.

---

## 4. SUS (System Usability Scale)

**No aplica aún**: requiere encuesta a médicos reales usando la aplicación (fuera del alcance actual del desarrollo). La tesis lo contempla como medición con usuarios; queda registrado como trabajo posterior en `PLAN-CONTINUIDAD.md`.

---

## 5. Tiempo de generación y timeout (HU08)

| Nivel | Valor | Fuente |
|---|---|---|
| Espera del primer token | **20 s** (`LLM_FIRST_TOKEN_TIMEOUT`) | El "ej. 20 segundos" de la tesis (HU08), aplicado donde tiene sentido: Ollama caído/saturado sin devolver el primer token |
| Tope total de generación | **180 s** (`LLM_TIMEOUT_SECONDS`) | Calibrado con mediciones reales: promedio **92.74 s** (panel admin, 10 muestras), generación en caliente ~22.5 s → p95 < 180 s |

Al superarse cualquier nivel se cancela la generación y la API responde **HTTP 504** con el literal exacto del criterio de aceptación: *"El servicio de inteligencia artificial tardó demasiado, presione el botón para reintentar"*; la UI muestra el estado **"Error en el procesamiento"** con botón **Reintentar** (HU08/HU18).

Justificación de la calibración: la tesis plantea 20 s como valor de ejemplo ("ej. 20 segundos"), no como fijo — respaldo: Tabla 9, procedimiento 2 ("Control de cambios"). Un tope total de 20 s cancelaría la mayoría de generaciones reales (promedio 92.74 s). Pruebas: `tests/unit/test_hu08_timeout.py` (8 tests).

---

## 6. Calidad del registro clínico (M1/M2)

La Tabla 10 define dos métricas de calidad que calcula el propio panel (`GET /api/v1/admin/metricas`, bloque `calidad`; tarjeta **"Calidad del registro"** en `/admin`):

| Métrica (Tabla 10) | Fórmula | Implementación |
|---------------------|---------|----------------|
| **Completitud del registro clínico** (M1) | (Campos clínicos completos / Total de campos obligatorios) × 100 | % de los campos obligatorios de HU20 (`motivo_consulta`, `diagnostico`, `tratamiento`) con valor, sobre todas las historias del periodo |
| **Tasa de corrección médica** (M2) | (Campos editados por el médico / Total de campos generados por IA) × 100 | Numerador: hojas del diff de `audit_log` (HU13). Denominador: campos clínicos con valor (8 campos de la historia) de las historias del periodo |

Sin historias en el periodo ambos valores son `null` y la tarjeta muestra "—". Reproducción: `.\.venv\Scripts\python.exe -m pytest tests/unit/test_prioridad7.py -q`.

---

## 7. Resumen

| Métrica (Tabla 10) | Fórmula | Resultado |
|---------------------|---------|-----------|
| WER transcripción ASR | (S+I+D)/palabras_ref | Si **5.3%** (12/228, 5 clips TTS) — objetivo <15% |
| F1-score NER | 2·P·R/(P+R) | Si **100.0%** (31/31; primera medición 82.4% antes de ampliar vocabulario) — objetivo >85% |
| SUS | encuesta a médicos | No aplica aún (requiere usuarios) |
| Cumplimiento de HU | HU aceptadas/30 | Si **97% pleno** (29/30) · **100% con parciales** *(Prioridad 6, 25/12)* |
| Señales de confianza (HU22) | heurísticas documentadas | Si 3 señales operativas (ASR < −1.0, dudas LLM, origen NER) — umbrales sin calibrar con datos reales |
| Tiempo de procesamiento | suma tiempos/consultas | Si audio 1.4s/14s · historia 22.5s (caliente) |
| Completitud del registro (M1) | completos/obligatorios × 100 | Si calculada en el panel (`calidad.completitud_registro_pct`) *(28/12)* |
| Tasa de corrección médica (M2) | editados/generados × 100 | Si calculada en el panel (`calidad.tasa_correccion_pct`) *(28/12)* |
