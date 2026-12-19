# ScribeMed — Matriz de Trazabilidad: Tesis ↔ Implementación

- **Fecha**: 19/12/2026
- **Fuente**: `TI_Jave_Alejandro_Espinoza_Kevin.docx` (objetivos, 30 HU, épicas, cronograma, métricas, exclusiones)
- **Leyenda**: ✅ cumplido · ⚠️ parcial · ❌ no cumplido

---

## 1. Objetivos de la investigación

| Objetivo | Estado | Evidencia |
|----------|--------|-----------|
| **OG**: App web NLP para registro de información médica en consultas ambulatorias (Lima) | ✅ | Sistema completo: grabar → transcribir → estructurar → exportar |
| **OE1**: Analizar técnicas, modelos y herramientas de NLP | ✅ | Benchmark de 9 modelos LLM (`scripts/bench_llm.py`, `bench_ctx.py`), ADR-005 |
| **OE2**: Diseñar app que identifique/extraiga síntomas, diagnósticos, tratamientos | ✅ | NER medspacy (~140 términos) + LLM con prompt anti-alucinación + resaltado en UI |
| **OE3**: Desarrollar con pruebas de concepto | ✅ | 19 tests unitarios + 2 E2E Playwright + E2E manual del pipeline completo |
| **OE4**: Validar que extraiga y estructure correctamente (con métricas) | ⚠️ | Funcional, pero **no se calculó WER, F1-score ni SUS** (ver §5) |
| **OE5**: Elaborar plan de continuidad (soporte/mantenimiento) | ✅ | `Documentation/PLAN-CONTINUIDAD.md` (monitoreo, respaldos, incidentes, roles) |

---

## 2. Arquitectura y stack (Tesis vs Implementado)

| Elemento de la tesis | Implementado | Estado |
|----------------------|--------------|--------|
| Frontend **Angular** | Angular 22.3 standalone + signals | ✅ |
| API Gateway en **Node.js** | **FastAPI (Python) único** | ⚠️ desviación |
| **Microservicios Python** separados (ASR/NER/LLM) | Paquete `ai/` modular en un servicio (monolito modular) | ⚠️ desviación |
| **Whisper** ASR | faster-whisper 1.2.1 (GPU CUDA + fallback CPU) | ✅ |
| **MedSpacy** NER | spaCy `es_core_news_sm` + medspacy TargetMatcher/Sectionizer | ✅ |
| **Llama 3** LLM | **Qwen2.5 14B Q4_K_M** (benchmark superó a Llama 3.1-8B en español) | ⚠️ desviación (ADR-005) |
| **PostgreSQL** | PostgreSQL 16 (Docker `scribemed-db`) + JSONB | ✅ |
| **Docker** orquestando todo el sistema | Solo PostgreSQL containerizado; `docker/` existe sin servicios completos | ⚠️ parcial |
| Despliegue **On-Premise / privacidad** | Todo local (Ollama + ChromaDB + DB); sin envío a la nube | ✅ |
| Comunicación **HTTP REST** | REST/JSON con JWT | ✅ |
| JSON emulando **HL7/FHIR** | **Bundle FHIR R4 real** con 5 recursos validados | ✅ (supera lo pedido) |
| Integración **OAuth 2.0 Service Account → Google Drive** | Service Account (`drive.file`), endpoint `POST /consultas/{id}/backup` | ✅ (503 si sin credenciales) |
| **PDF** de historia clínica | ReportLab A4 (paciente + secciones + resumen FHIR) | ✅ |
| **Edición manual** por el médico | Pestaña JSON FHIR editable con validación en vivo (Guardar/Restaurar) | ✅ |
| Metodología **SCRUM/Kanban** | 6 sprints (tesis: Sprint 0–3) — misma metodología, granularidad distinta | ✅ |
| App **responsivo** | Layouts con grid/auto-fit; validado en desktop, no en móvil | ⚠️ parcial |

---

## 3. Matriz de 30 Historias de Usuario

### ✅ Cumplidas (16/30)

| HU | Requisito | Evidencia |
|----|-----------|-----------|
| HU01 | Login válido redirige a panel; inválidas muestra error | `auth.service`, `login.component` |
| HU02 | Iniciar/Pausar/Reanudar/Detener grabación | `audio.service.ts` con estados `recording/paused` |
| HU04 | Visualizar transcripción íntegra con manejo de error | Pestaña Transcripción (estado de error visible) |
| HU05 | **Borrado garantizado de audio temporal** | `finally: tmp_path.unlink(missing_ok=True)` — más fuerte que el cron de la tesis |
| HU06 | NER devuelve JSON categorizado; 0 entidades no rompe el flujo | `GET /entidades`; consulta 2 (ruido) → 0 entidades OK |
| HU07 | Resaltado visual de entidades con colores | `<span class="ent-...">` + leyenda de chips; entidades fuera de rango se omiten |
| HU10 | Secciones en bloques/tarjetas etiquetadas | 8 tarjetas: motivo, síntomas, antecedentes, examen, **diagnóstico**, tratamiento, seguimiento, alergias |
| HU14 | Buscar consultas por paciente con mensaje de vacío | `/pacientes` con buscador (nombre/apellido/DNI) + historial |
| HU15 | PDF se genera y descarga; error notificado | `GET /consultas/{id}/pdf` + botón con mensaje de error |
| HU16 | Registro de datos de paciente con validación de obligatorios | Form reactivo (validators) + patrón DNI/sexo |
| HU17 | **Consentimiento informado** que habilite "Iniciar grabación" | Checkbox `consent` (`requiredTrue`) + columna `consultas.consentimiento` + backend rechaza audio con 409 sin consentimiento *(quick win 19/12)* |
| HU18 | Estados visibles por etapa + estado de error | Steps `paciente→grabacion→transcribiendo→resultado→generando→historia` + badges |
| HU19 | Reintentar procesamiento conservando información | Botón "Generar historia" re-ejecuta sin perder transcripción/entidades |
| HU23 | Admin crea usuarios y **permisos aplicados por rol** | `require_role()` activo en escritura clínica (audio/historia/PUT FHIR → 403 *"No cuenta con permisos..."*); `/register` con `role=admin` solo desde admin sembrado en BD *(quick win 19/12)* |
| HU26 | Historia guardada como borrador | `Historia.status`: `borrador → revision → confirmada` |
| HU28 | **Exportar archivo JSON/FHIR** (descarga) | Botón **⬇ Descargar .json** en pestaña FHIR (valida JSON antes de descargar; E2E verifica archivo) *(quick win 19/12)* |

### ⚠️ Parciales (8/30)

| HU | Requisito | Qué falta |
|----|-----------|-----------|
| HU03 | Aviso "No se detectó voz humana" | Transcripción vacía continúa sin mensaje específico |
| HU08 | Timeout LLM configurable (~20s) con aviso de reintento | Timeout actual 600s (más permisivo); el aviso es genérico |
| HU09 | Filtrado de ruido conversacional | Implementado en el prompt, **sin prueba formal** con saludos/trivialidades |
| HU11 | Edición por campo con "Aplicar" y validación "Diagnóstico no vacío" | Edición vía JSON completo; solo valida sintaxis JSON |
| HU12 | Guardado + respaldo en caché local si falla la red | Guardado ✅; caché offline no (decisión MediaRecorder+upload final) |
| HU20 | Bloquear guardado con campos obligatorios vacíos | Solo valida JSON válido, no contenido mínimo |
| HU25 | Política de permanencia de archivos temporales | Borrado inmediato (más estricto), sin configuración de política |
| HU30 | Copia de seguridad **automática programada** | Backup **manual** por consulta a Drive ✅; no hay programación ni log de ejecución |

### ❌ No cumplidas (6/30)

| HU | Requisito | Impacto |
|----|-----------|---------|
| HU13 | Log de auditoría con **diff** de ediciones del médico | Alto — trazabilidad de cambios |
| HU21 | Marcar cada sección como revisada antes de guardar | Medio — control humano |
| HU22 | Advertencia de información de **baja confianza** | Medio — requiere calibración |
| HU24 | Módulo de auditoría de accesos (usuario/fecha/acción) | Medio |
| HU27 | Recuperación de registros no sincronizados (offline) | Bajo — decisión de arquitectura registrada |
| HU29 | Panel de **métricas de IA** para el admin (entidades, ediciones, tiempos) | Medio |

**Cumplimiento HU** (métrica de la tesis): **53%** pleno (16/30) · **80%** incluyendo parciales · **67%** ponderado. *(Antes de los quick wins del 19/12: 43%/77%/60%.)*

---

## 4. Épicas y exclusiones

| Épica | Estado |
|-------|--------|
| EP-01 Captura y gestión de la interacción (voz) | ✅ (HU01–05, HU16, HU18) |
| EP-02 Procesamiento y estructuración IA | ✅ (HU06–10) |
| EP-03 Interfaz de validación y gestión clínica | ⚠️ (HU11–12 ✅, HU13/20–22 ❌) |
| EP-04 Reportabilidad y mejora continua | ⚠️ (PDF ✅, métricas ❌) |
| EP-05 Seguridad, privacidad y administración | ⚠️ (JWT+roles+borrado ✅, auditoría ❌, backup manual) |

**Exclusiones — todas respetadas**: sin diagnóstico automático (la historia es borrador con disclaimer de validación profesional), sin app nativa móvil, sin hardware especializado.

---

## 5. Métricas de calidad definidas en la tesis (Tabla 10)

| Métrica | Fórmula tesis | Estado |
|---------|---------------|--------|
| Cumplimiento del cronograma | actividades a tiempo / total | ⚠️ Hitos originales oct–dic; ejecución real 18–19/12 |
| Cumplimiento de HU | HU aceptadas / 30 | ⚠️ **53% pleno / 80% con parciales** *(+quick wins 19/12)* |
| WER transcripción ASR | sust+ins+del / palabras | ❌ **no calculado** (falta corpus de referencia) |
| F1-score NER | 2·P·R/(P+R) | ❌ **no calculado** (falta anotación manual de muestra) |
| Completitud del registro | campos completos / obligatorios | ✅ cualitativo (8/8 campos típicamente poblados) |
| Tasa de corrección médica | campos editados / generados | ⚠️ medible vía PUT `/fhir` (sin instrumentación) |
| Tiempo promedio de procesamiento | suma tiempos / consultas | ✅ **medido**: audio 1.4s/14s · historia **22.5s** (caliente) |
| SUS usabilidad | encuesta a médicos | ❌ **no aplica aún** (requiere pruebas con médicos) |

---

## 6. Desviaciones documentadas (requieren ADR o nota en tesis)

1. **Node.js → FastAPI** como API Gateway único (Python) — ✅ documentado en **ADR-006**
2. **Microservicios → monolito modular** `ai/` — ✅ documentado en **ADR-006**
3. **Llama 3 → Qwen2.5 14B** — ✅ documentado en **ADR-005** con benchmarks
4. **Docker parcial** (solo PostgreSQL) — ✅ documentado en **ADR-006**; containerizar queda como mejora

---

## 7. Pendientes priorizados (esfuerzo vs impacto en la tesis)

### ✅ Cerrados el 19/12/2026 (quick wins)
- ~~HU17 consentimiento informado~~ — **hecho** (checkbox + columna BD + 409 backend + E2E)
- ~~HU23 `require_role()`~~ — **hecho** (escritura clínica restringida + admin protegido en `/register` + 6 tests)
- ~~HU28 descarga JSON/FHIR~~ — **hecho** (botón + verificación E2E)
- ~~OE5 PLAN-CONTINUIDAD.md~~ — **hecho** (documento entregable)
- ~~ADR-006 desviaciones~~ — **hecho** (Node.js/microservicios/Docker)

### 🔴 Altos (métricas del OE4)
1. **OE4: métricas** — WER con muestra de audio, F1 NER con anotación manual

### 🟡 Medios (fortalecen EP-03/EP-04)
2. **HU20**: validar campos obligatorios (diagnóstico no vacío) al guardar — *~30 min*
3. **HU13**: tabla `audit_log` con diff al guardar FHIR — *~2 h*
4. **HU21**: checklist de secciones revisadas — *~2 h*
5. **HU29/HU24**: panel admin de métricas + log de accesos — *medio día*

### 🟢 Baja prioridad
6. HU30 backup programado (cron en API) · HU03 aviso de voz · HU09 prueba formal de filtrado · Docker completo · HU27/HU22 (complejos o fuera de alcance)
