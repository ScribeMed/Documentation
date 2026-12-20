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

> ⏳ **Pendiente**: el gold (21 entidades precargadas) está en **revisión humana**. Al cerrarla se ejecuta `measure_f1.py` y se registra aquí.

### Limitaciones (a registrar con el resultado)

- Textos **in-domain** (mismo dominio clínico y estilo que el entrenamiento del matcher) → F1 **optimista**.
- Muestra pequeña (8 textos) → intervalo de confianza amplio; el resultado es indicativo, no definitivo.

---

## 3. SUS (System Usability Scale)

**No aplica aún**: requiere encuesta a médicos reales usando la aplicación (fuera del alcance actual del desarrollo). La tesis lo contempla como medición con usuarios; queda registrado como trabajo posterior en `PLAN-CONTINUIDAD.md`.

---

## 4. Resumen

| Métrica (Tabla 10) | Fórmula | Resultado |
|---------------------|---------|-----------|
| WER transcripción ASR | (S+I+D)/palabras_ref | ✅ **5.3%** (12/228, 5 clips TTS) |
| F1-score NER | 2·P·R/(P+R) | ⏳ pipeline listo, gold en revisión |
| SUS | encuesta a médicos | ❌ no aplica aún (requiere usuarios) |
| Cumplimiento de HU | HU aceptadas/30 | ✅ **63% pleno** (19/30) · 87% con parciales |
| Tiempo de procesamiento | suma tiempos/consultas | ✅ audio 1.4s/14s · historia 22.5s (caliente) |
