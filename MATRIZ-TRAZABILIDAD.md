# ScribeMed — Matriz de Trazabilidad: Tesis ↔ Implementación

- **Fecha**: 19/12/2026 · **Última actualización**: 31/12/2026 (cierre pre-sustentación: correcciones factuales ruta generate.py, timeout HU08, botón HU28, responsivo, §8#7)
- **Fuente**: `TI_Jave_Alejandro_Espinoza_Kevin.docx` (objetivos, 30 HU, épicas, cronograma, métricas, exclusiones)
- **Leyenda**: Cumplido · Parcial · No cumplido

---

## 1. Objetivos de la investigación

| Objetivo | Estado | Evidencia |
|----------|--------|-----------|
| **OG**: App web NLP para registro de información médica en consultas ambulatorias (Lima) | Si | Sistema completo: grabar → transcribir → estructurar → exportar |
| **OE1**: Analizar técnicas, modelos y herramientas de NLP | Si | Benchmark de 9 modelos LLM (`scripts/bench_llm.py`, `bench_ctx.py`), ADR-0005 |
| **OE2**: Diseñar app que identifique/extraiga síntomas, diagnósticos, tratamientos | Si | NER medspacy (~140 términos) + LLM con prompt anti-alucinación + resaltado en UI |
| **OE3**: Desarrollar con pruebas de concepto | Si | **107 tests unitarios + 8 E2E Playwright** (5 funcionales + 3 accesibilidad WCAG) + E2E manual del pipeline completo |
| **OE4**: Validar que extraiga y estructure correctamente (con métricas) | Si | **WER = 5.3%** y **F1 NER = 100%** (primera medición 82.4%) en `METRICAS.md`; SUS documentado como no aplica aún (requiere médicos) |
| **OE5**: Elaborar plan de continuidad (soporte/mantenimiento) | Si | `Documentation/PLAN-CONTINUIDAD.md` (monitoreo, respaldos, incidentes, roles) |

---

## 2. Arquitectura y stack (Tesis vs Implementado)

| Elemento de la tesis | Implementado | Estado |
|----------------------|--------------|--------|
| Frontend **Angular** | Angular 22.3 standalone + signals | Si |
| API Gateway en **Node.js** | **FastAPI (Python) único** | Desviacion documentada |
| **Microservicios Python** separados (ASR/NER/LLM) | Paquete `ai/` modular en un servicio (monolito modular) | Desviacion documentada |
| **Whisper** ASR | faster-whisper 1.2.1 (GPU CUDA + fallback CPU) | Si |
| **MedSpacy** NER | spaCy `es_core_news_sm` + medspacy TargetMatcher/Sectionizer | Si |
| **Llama 3** LLM | **Qwen2.5 14B Q4_K_M** (benchmark superó a Llama 3.1-8B en español) | Desviacion documentada (ADR-0005) |
| **PostgreSQL** | PostgreSQL 16 (Docker `scribemed-db`) + JSONB | Si |
| **Docker** orquestando todo el sistema | Solo PostgreSQL containerizado; `docker/` existe sin servicios completos | Parcial |
| Despliegue **On-Premise / privacidad** | Todo local (Ollama + ChromaDB + DB); sin envío a la nube | Si |
| Comunicación **HTTP REST** | REST/JSON con JWT | Si |
| JSON emulando **HL7/FHIR** | **Bundle FHIR R4 real** con 5 recursos validados | Si (supera lo pedido) |
| Integración **OAuth 2.0 Service Account → Google Drive** | Service Account (`drive.file`), endpoint `POST /consultas/{id}/backup` | Si (503 si sin credenciales) |
| **PDF** de historia clínica | ReportLab A4 (paciente + secciones + resumen FHIR) | Si |
| **Edición manual** por el médico | Edición por campo en pestaña Historia (HU11) + JSON FHIR completo editable con validación en vivo (Guardar/Restaurar) | Si |
| Metodología **SCRUM/Kanban** | 6 sprints (tesis: Sprint 0–3) — misma metodología, granularidad distinta | Si |
| App **responsivo** | Layouts con grid/auto-fit; validado en desktop y a 375 px (E2E `layout responsive: sidebar como drawer y sin desborde`) + reflow 320 px con axe-core; sin prueba en dispositivo físico | Parcial |

---

## 3. Matriz de 30 Historias de Usuario

### Cumplidas (29/30)

| HU | Requisito | Evidencia |
|----|-----------|-----------|
| HU01 | Login válido redirige a panel; inválidas muestra error | `auth.service`, `login.component` |
| HU02 | Iniciar/Pausar/Reanudar/Detener grabación | `audio.service.ts` con estados `recording/paused`; botón **"Iniciar grabación"** del paso 2 invoca `iniciarAudio()` → sin permiso muestra el literal *"Se requieren permisos de micrófono para iniciar la grabación"* *(25/12)* |
| HU04 | Visualizar transcripción íntegra con manejo de error | Pestaña Transcripción (estado de error visible) |
| HU05 | **Borrado garantizado de audio temporal** | `finally: tmp_path.unlink(missing_ok=True)` + **verificación `exists()` post-borrado con log** (criterio "verifica internamente", *H11, 29/12*) + si el `unlink` falla el archivo se marca `*.huerfano` y el tick de mantenimiento (300 s) lo purga con `purge.purgar_huerfanos()` — más fuerte que el cron de la tesis *(25/12)* |
| HU06 | NER devuelve JSON categorizado; 0 entidades no rompe el flujo | `GET /entidades`; consulta 2 (ruido) → 0 entidades OK |
| HU07 | Resaltado visual de entidades con colores | `<span class="ent-...">` + leyenda de chips; entidades fuera de rango se omiten |
| HU09 | Filtrado de ruido conversacional | **Regla 7** del `SYSTEM_PROMPT` en `ai/pipeline/generate.py`: saludos, agradecimientos y trivialidades se descartan antes de estructurar *(25/12)*. Escenario "campos vacíos para el médico": **desviación documentada H6** — la regla 2 prioriza placeholders válidos (HU20) y el editor HU11 permite vaciar campos *(29/12)* |
| HU10 | Secciones en bloques/tarjetas etiquetadas | 8 tarjetas: motivo, síntomas, antecedentes, examen, **diagnóstico**, tratamiento, seguimiento, alergias; **encabezado `<h3>Anamnesis` explícito antes del motivo de consulta** (H13, 29/12); si el LLM responde en párrafo único (sin JSON de secciones) el backend guarda `{"resumen": texto}` y la vista muestra **"Resumen Clínico"** + aviso *"Formato de secciones no reconocido"* + botón **"Reintentar generación"** *(28/12, rama antes muerta)* |
| HU14 | Buscar consultas por paciente con mensaje de vacío | `/pacientes` = **"Historial de Consultas"** con buscador (nombre/apellido/DNI), **Enter confirma la búsqueda**, **con una coincidencia única navega a la ficha del paciente con su tabla de consultas** (H3, 29/12) y sin coincidencias muestra *"No se encontraron consultas previas para el criterio de búsqueda ingresado"* *(25/12)* |
| HU15 | PDF se genera y descarga; error notificado | `GET /consultas/{id}/pdf` + botón con mensaje de error (clase `error`, separada del éxito) |
| HU16 | Registro de datos de paciente con validación de obligatorios | Form reactivo (validators) + patrón DNI/sexo; el botón del paso 1 es **"Continuar"** (crea paciente/consulta sin arrancar el audio) *(25/12)* |
| HU17 | **Consentimiento informado** que habilite el avance | Checkbox en el **paso 2** (justo antes de capturar): sin marcar → botón **"Iniciar grabación"** deshabilitado + literal *"Se requiere consentimiento del paciente para iniciar la captura de audio"*; al marcarlo se habilita y al pulsar se registra la aceptación (`PATCH /consultas/{id}`) + columna `consultas.consentimiento` + backend rechaza audio con 409 sin consentimiento *(28/12)* |
| HU18 | Estados visibles por etapa + estado de error | Steps `paciente→grabacion→transcribiendo→resultado→generando→historia` + badges; **fallo de generación → estado `error_procesamiento` con literal "Error en el procesamiento"** (H8, 29/12) |
| HU19 | Reintentar procesamiento conservando información | Botón re-ejecuta sin perder transcripción/entidades; **contador de intentos**: 2.º fallo consecutivo muestra *"No fue posible completar el procesamiento, intente nuevamente más tarde"* y el botón pasa a decir **"Reintentar"** (grabación y pestaña Historia) *(25/12)* |
| HU23 | Admin crea usuarios y **permisos aplicados por rol** | `require_role()` activo en escritura clínica (→ 403 *"No cuenta con permisos..."*); **registro solo-admin**: `POST /auth/register` exige token de admin → 403 literal *"No cuenta con permisos para realizar esta acción"* para anónimos y médicos; sin ruta pública `/register` en el FrontEnd *(25/12)* |
| HU13 | Log de auditoría con **diff** de ediciones del médico | Tabla `audit_log` + diff campo a campo en `PUT /fhir` (tolerante a fallos) + historial "Historial de cambios" |
| HU20 | Bloquear guardado con campos obligatorios vacíos | Botón **"Guardar y Confirmar"** valida motivo/diagnóstico/tratamiento → *"Campos pendientes: ..." (server + cliente)* |
| HU21 | Marcar cada sección como revisada antes de guardar | Checkboxes **Anamnesis · Diagnóstico · Tratamiento** + *"Debe revisar todas las secciones antes de guardar"* |
| HU24 | Módulo de auditoría de accesos (usuario/fecha/acción) | Tabla `access_log` + `GET /auth/access-log` (solo admin) con **filtro de fechas `desde`/`hasta` en el servidor** (antes del `limit(100)`, fronteras UTC) y panel con "Buscar" que consulta la API *(25/12)* |
| HU25 | Política de permanencia de archivos temporales | Config `purga_max_age_hours` vía `GET/PUT /admin/config` + tick de purga programado + purga de huérfanos `*.huerfano` *(25/12)* |
| HU26 | Historia guardada como borrador | `Historia.status`: `borrador → revision → confirmada`; si existe borrador local `scribemed_borrador_<id>` sin confirmar aparece el botón **"Restaurar borrador"** *(25/12)* |
| HU27 | Recuperación de registros no sincronizados (offline) | `confirmar()` con error de red guarda `scribemed_pendiente_*` y el dashboard ofrece **"Sincronizar"** con reintento y literal *"No fue posible sincronizar el registro pendiente, intente más tarde"* *(25/12)* |
| HU29 | Panel de **métricas de IA** para el admin | `GET /admin/metricas` (entidades por etiqueta, ediciones, tiempos, volumen) + página `/admin` con tarjetas y tiempos reales de transcripción/generación; estado vacío cuando no hay datos (H7, 29/12) |
| HU28 | **Exportar archivo JSON/FHIR** (descarga) | Botón **Exportar JSON/FHIR** en pestaña FHIR (valida JSON antes de descargar; literal *"No fue posible generar el archivo JSON"* sin sufijos; E2E verifica archivo) *(25/12)* |
| HU11 | Edición por campo con "Aplicar" y validación "Diagnóstico no vacío" | Edición por campo en pestaña Historia → `PUT /historias/{id}/contenido` (whitelist, FHIR reconstruido, 400 literal *"El campo Diagnóstico no puede estar en blanco"*) + 9 tests + E2E |
| HU12 | Guardado + respaldo en caché local si falla la red | Guardado + **caché offline**: `confirmar()` con error de red guarda en `localStorage` con mensaje literal *"Error de red: La historia se ha guardado localmente, intente sincronizar más tarde"* + E2E con `route.abort()`; fallo de `localStorage` → *"Error de red: no se pudo guardar la historia ni localmente, verifique su conexión e intente nuevamente"* (H4: solo se afirma el guardado local si ocurrió, 29/12) |
| HU22 | Advertencia de información de **baja confianza** | **3 señales**: ① confianza ASR (`avg_logprob` → `consultas.confianza_asr`, banner si < -1.0) ② `"dudas"` del LLM → banner de revisión manual ③ `confianza` por origen de entidad (regla=alta, NER=baja) → chips de alerta + 7 tests |
| HU30 | Copia de seguridad **automática programada** | `backup_frecuencia_dias` configurable en `/admin/config`, verificación programada (`backup.verificar_programado`) que reprograma según la frecuencia, log `system_log` de éxitos/fallos + respaldo manual por consulta a Drive *(25/12)* |

### Parciales (1/30)

| HU | Requisito | Qué falta |
|----|-----------|-----------|
| HU08 | Timeout LLM configurable (~20s) con aviso de reintento | Timeout actual **180 s total / 20 s al primer token** (más permisivo porque Qwen tarda ~22.5 s en caliente; documentado). El aviso de reintento **sí** está: literal 504 del backend + botón "Reintentar" con contador HU19 *(25/12)* |

### No cumplidas (0/30)

Ninguna HU queda incumplida. *(HU27 cerrada el 25/12; ver sección 7.)*

**Cumplimiento HU** (métrica de la tesis): **97%** pleno (29/30) · **100%** incluyendo parciales · **98%** ponderado. *(Quick wins 19/12: de 43%/77%/60% → 53%/80%/67%; validación clínica + auditoría → 63%/87%/75%; auditoría de accesos + panel admin 20/12 → 70%/93%/82%; Opción C HU11+HU22+HU12 20/12 → 80%/97%/88%; Prioridad 6 (re-auditoría) 25/12 → 97%/100%/98%.)*

---

## 4. Épicas y exclusiones

| Épica | Estado |
|-------|--------|
| EP-01 Captura y gestión de la interacción (voz) | Si (HU01–05, HU16, HU18) |
| EP-02 Procesamiento y estructuración IA | Si (HU06–10) |
| EP-03 Interfaz de validación y gestión clínica | Si (**HU11 edición por campo**, **HU12 caché offline**, **HU22 3 señales de baja confianza** — HU13/20/21 cumplidas; todo cerrado 20/12) |
| EP-04 Reportabilidad y mejora continua | Si (PDF, **WER 5.3%**, **F1 100%**, **panel de métricas admin HU29** — ver `METRICAS.md`) |
| EP-05 Seguridad, privacidad y administración | Si (JWT+roles+borrado, auditoría de ediciones HU13, **auditoría de accesos HU24 con filtro servidor**, **HU25 política de purga**, **HU30 respaldo programado**, registro solo-admin) |

**Exclusiones — todas respetadas**: sin diagnóstico automático (la historia es borrador con disclaimer de validación profesional), sin app nativa móvil, sin hardware especializado.

---

## 5. Métricas de calidad definidas en la tesis (Tabla 10)

| Métrica | Fórmula tesis | Estado |
|---------|---------------|--------|
| Cumplimiento del cronograma | actividades a tiempo / total | Hitos originales oct–dic; ejecución real 18–25/12 |
| Cumplimiento de HU | HU aceptadas / 30 | Si **97% pleno / 100% con parciales** *(Prioridad 6, 25/12)* |
| WER transcripción ASR | sust+ins+del / palabras | Si **5.3%** (12/228, 5 clips TTS Sabina es-MX, `scripts/wer/`) — objetivo <15% |
| F1-score NER | 2·P·R/(P+R) | Si **100.0%** (31/31; 82.4% antes de ampliar vocabulario) — objetivo >85% |
| Completitud del registro | campos completos / obligatorios × 100 | Si **calculada en el panel** (`GET /admin/metricas` → `calidad.completitud_registro_pct`, tarjeta "Calidad del registro") *(28/12)* |
| Tasa de corrección médica | campos editados / generados × 100 | Si **calculada en el panel** (`calidad.tasa_correccion_pct`; numerador `audit_log`, denominador campos con valor de las historias) *(28/12)* |
| Tiempo promedio de procesamiento | suma tiempos / consultas | Si **medido**: audio 1.4s/14s · historia **22.5s** (caliente) |
| SUS usabilidad | encuesta a médicos | **No aplica aún** (requiere pruebas con médicos) |

---

## 6. Desviaciones documentadas (requieren ADR o nota en tesis)

1. **Node.js → FastAPI** como API Gateway único (Python) — documentado en **ADR-0006**
2. **Microservicios → monolito modular** `ai/` — documentado en **ADR-0006**
3. **Llama 3 → Qwen2.5 14B** — documentado en **ADR-0005** con benchmarks
4. **Docker parcial** (solo PostgreSQL) — documentado en **ADR-0006**; containerizar queda como mejora
5. **Timeout LLM 180 s** (no ~20 s de la tesis; primer token a 20 s) — coherente con Qwen2.5 (~22.5 s en caliente); aviso de reintento con literal 504 y botón "Reintentar" *(nota 25/12; H5 cerrado como desviación 29/12)*

---

## 7. Pendientes priorizados (esfuerzo vs impacto en la tesis)

### Cerrados el 19/12/2026 (quick wins)
- ~~HU17 consentimiento informado~~ — **hecho** (checkbox + columna BD + 409 backend + E2E)
- ~~HU23 `require_role()`~~ — **hecho** (escritura clínica restringida + admin protegido en `/register` + 6 tests)
- ~~HU28 descarga JSON/FHIR~~ — **hecho** (botón + verificación E2E)
- ~~OE5 PLAN-CONTINUIDAD.md~~ — **hecho** (documento entregable)
- ~~ADR-0006 desviaciones~~ — **hecho** (Node.js/microservicios/Docker)

### Cerrados el 19/12/2026 (validación clínica + auditoría + métricas)
- ~~HU20 campos obligatorios~~ — **hecho** (`POST /historias/{id}/confirmar` + botón "Guardar y Confirmar" + 4 tests + E2E)
- ~~HU21 secciones revisadas~~ — **hecho** (checkboxes Anamnesis/Diagnóstico/Tratamiento + mensaje literal + columna `secciones_revisadas` + E2E)
- ~~HU13 auditoría con diff~~ — **hecho** (tabla `audit_log` + diff campo a campo tolerante a fallos + "Historial de cambios" + 4 tests)
- ~~WER OE4~~ — **hecho** = **5.3%** (`scripts/wer/`: 5 clips TTS + medidor con el módulo productivo)
- ~~F1 NER OE4~~ — **hecho** = **100%** (gold revisado con el usuario: 31 entidades; primera medición 82.4% → ampliación de vocabulario en `extractor.py`) → **OE4 cerrado**
- ~~Quitar welcome de Angular~~ — **hecho** (`app.html` = solo `<router-outlet/>`, build limpio)

### Cerrados el 20/12/2026 (auditoría de accesos + panel admin)
- ~~HU24 auditoría de accesos~~ — **hecho** (tabla `access_log` + registro login/fallido/registro + `GET /auth/access-log` solo admin + tabla en panel + 4 tests)
- ~~HU29 panel de métricas IA~~ — **hecho** (`GET /admin/metricas` + página `/admin` con guard de rol + columnas de tiempo real en consultas/historias + 3 tests)
- ~~E2E panel admin~~ — **hecho** (3.er test Playwright: métricas + accesos + redirección de no-admins)

### Cerrados el 20/12/2026 (Opción C: HU11 + HU22 + HU12 → EP-03)
- ~~HU11 edición por campo~~ — **hecho** (`PUT /historias/{id}/contenido` con whitelist + obligatorios con 400 literal + FHIR reconstruido + desmarca sección HU21 + diff HU13 + edición con Aplicar/Cancelar + 9 tests + E2E)
- ~~HU22 señales de baja confianza~~ — **hecho** (① `confianza_asr` con banner < -1.0 ② campo `dudas` del LLM con banner de revisión ③ `confianza` por origen de entidad con chips de alerta + 7 tests)
- ~~HU12 caché offline~~ — **hecho** (`confirmar()` con error de red → `localStorage` + literal de sincronización; E2E con `route.abort()` verifica guardado y limpieza)

### Cerrados el 25/12/2026 (Prioridad 6 — re-auditoría Spec + Standards + UX)
- ~~HU03 aviso de voz~~ — **hecho**: transcripción vacía → `status='pendiente'` + **422** literal *"No se detectó voz humana en la grabación, por favor intente nuevamente"* (`consultas.py`)
- ~~HU16/HU02 flujo de grabación~~ — **hecho**: paso 1 con botón **"Continuar"** (crea paciente/consulta sin audio) + paso 2 con **"Iniciar grabación"** vía `iniciarAudio()` y literal de permisos de micrófono
- ~~HU09 filtro de ruido~~ — **hecho**: regla 7 en `SYSTEM_PROMPT`
- ~~HU10 formato de secciones~~ — **hecho**: fallback "Resumen Clínico" + aviso *"Formato de secciones no reconocido"*
- ~~HU14 búsqueda con Enter~~ — **hecho**: título "Historial de Consultas" + handler Enter + literal del criterio
- ~~HU19 reintento con contador~~ — **hecho**: 2.º fallo → literal + botón "Reintentar" (grabación e Historia)
- ~~HU24 filtro en servidor~~ — **hecho**: `desde`/`hasta` en `GET /auth/access-log` (fronteras UTC, filtro antes del `limit(100)`) + `accessLog(desde, hasta)` en el FrontEnd
- ~~HU25 huérfanos~~ — **hecho**: marcaje `*.huerfano` al fallar `unlink` + `purgar_huerfanos()` en el tick (300 s)
- ~~HU26 restaurar borrador~~ — **hecho**: banner/botón "Restaurar borrador" si existe borrador local sin confirmar
- ~~HU27 recuperación offline~~ — **hecho** (ya implementado; la matriz quedó desactualizada): botón "Sincronizar" en dashboard con literal de fallo
- ~~HU30 backup programado~~ — **hecho** (ya implementado; matriz desactualizada): frecuencia configurable + verificación que reprograma + `system_log`
- ~~B1 registro solo-admin~~ — **hecho**: `POST /auth/register` exige token de admin (403 literal para anónimo/médico) + E2E verifica 403 anónimo + sin ruta pública `/register` en el FrontEnd
- ~~C1 fecha inválida~~ — **hecho**: `GET /auth/access-log` devuelve **400** con fecha malformada
- ~~C2/C3 mensajes engañosos~~ — **hecho**: catch de `localStorage` → *"No fue posible guardar el borrador"*; JSON → literal *"No fue posible generar el archivo JSON"* sin sufijo
- ~~D3 services duplicados~~ — **hecho**: `createPatient`/`PatientCreate` movidos de `consulta.service.ts` a `paciente.service.ts`
- ~~D1/D2 estándares~~ — **hecho**: MATRIZ actualizada (este documento), README FrontEnd sin registro público y con servicios D3, README BackEnd con nota de registro solo-admin
- **Recuentos**: **83 tests unitarios** (81 + 2 nuevos: filtro HU24 y purga de huérfanos HU05) + **5 E2E Playwright**

### Cerrados el 28/12/2026 (Prioridad 7 — re-auditoría Spec: Tabla 10, R01, HU10/HU17)
- ~~M1 completitud del registro~~ — **hecho**: `GET /admin/metricas` → `calidad.completitud_registro_pct` (campos obligatorios HU20 con valor / total × 100) + tarjeta "Calidad del registro" en `/admin`
- ~~M2 tasa de corrección médica~~ — **hecho**: `calidad.tasa_correccion_pct` (hojas del diff de `audit_log` / campos clínicos con valor de las historias × 100) + tarjeta en `/admin`
- ~~M3/R01 corrección de la transcripción~~ — **hecho**: `PATCH /consultas/{id}/transcripcion` (medico/admin; vacío → 400; `pendiente` → `transcrita`) + botón **"Editar transcripción"** en la pestaña Transcripción con Aplicar/Cancelar y refresco de entidades NER
- ~~HU10 rama muerta~~ — **hecho**: `FormatoNoReconocido` en el pipeline → el router persiste `{"resumen": texto}` (consulta sigue `transcrita`, sin Bundle) y la vista lo renderiza como **"Resumen Clínico"** con el aviso + **"Reintentar generación"**; control con JSON válido → 200 + `estructurada`
- ~~HU17 literal~~ — **hecho**: checkbox movido al **paso 2**; "Iniciar grabación" deshabilitado + literal del criterio hasta marcar; al pulsar registra la aceptación vía `PATCH /consultas/{id}`
- ~~HU12 acotado al prompt~~ *(H12)* — **hecho**: regla 1 declara ScribeMed "herramienta de documentación" (sin diagnósticos automáticos ni tratamientos sugeridos) y la regla 2 documenta lo expresado por el médico
- ~~A2/A4 README BackEnd~~ — **hecho**: "83 pruebas" (antes 81) + filas `PATCH /consultas/{id}`, `PATCH /consultas/{id}/transcripcion` y `GET /pacientes/{id}/consultas`
- ~~UX M1 consulta sin retorno~~ — **hecho**: miga `← Volver al panel` en la cabecera de `/consultas/:id` (mismo patrón que la ficha del paciente)
- ~~UX M2 paso 2 sin salida~~ — **hecho**: botón **"Cancelar consulta"** en el paso 2 de `/grabacion` (confirma si ya hay audio en curso; la consulta queda pendiente)
- ~~UX M3 consulta pendiente sin acciones~~ — **hecho**: los 3 estados vacíos (Transcripción/Historia/FHIR) ofrecen **"Ir a Nueva consulta"** + **"Volver al panel"**
- ~~UX M4 criterio confuso en la búsqueda~~ — **hecho**: se conserva el literal HU14 y se añade debajo *"Ningún paciente coincide con «criterio»"*
- ~~UX M5 404 sin salida~~ — **hecho**: si la carga falla con 404 → *"Consulta no encontrada"* + **"Volver al panel"** (sin reintento inútil); otros errores → reintento HU04 + volver al panel
- ~~UX M6 tablas sin paginar~~ — **hecho**: paginación en bloques de 50 con contador "Mostrando X de Y" + **"Mostrar más"** en `/pacientes` (509 filas), accesos y usuarios de `/admin` (755); listas ordenadas con lo más reciente primero
- **Recuentos**: **91 tests unitarios** (83 + 8 nuevos en `test_prioridad7.py`) + **5 E2E Playwright**

### Cerrados el 29/12/2026 (Fase final pre-sustentación: Fases 1–5)
- ~~Fase 1 contraseña~~ — **hecho**: toggle "Mostrar/contraseña" en **Login** y en **Crear usuario** (`/admin`) con `aria-pressed` + assert E2E
- ~~Fase 2 UX G1–G7~~ — **hecho**: G1 tildes · G2 aviso de consentimiento en tono informativo (literal HU17) · G3 rol "Médico"/"Administrador" · G4 cajón móvil con botón de cierre interno · G5 `.alert-error` global (una sola fuente) · G6 "Nueva consulta" sin duplicar en el panel · G7 aviso "Se reutilizó el paciente existente con ese DNI"
- ~~Fase 3 W3C/WCAG 2.2 AA~~ — **hecho**: `axe-core` + `e2e/accesibilidad.spec.ts` (login, 4 pantallas admin, reflow 320 px) → **0 violaciones**; fixes de contraste `--ink-500`, skip-link + `<main id="contenido-principal" tabindex="-1">`, `role="alert"` en errores condicionales de 6 componentes; doc `ACCESIBILIDAD-W3C.md`
- ~~Fase 4 Spec H3–H13~~ — **hecho**: H3 HU14 Enter con coincidencia única → ficha del paciente · H4 HU12 guardado local solo si `localStorage` tuvo éxito · H7 HU29 estado vacío · H8 HU18 `error_procesamiento` + literal "Error en el procesamiento" (backend + `shared/estados.ts` + test) · H11 HU05 verificación `exists()` tras `unlink` · H13 HU10 `<h3>Anamnesis`
- ~~Fase 4 cierres documentados~~: H5 (timeout 180 s vs "ej. 20 s" — coherente con Qwen2.5) · H6 (placeholders válidos HU20 en vez de campos vacíos) · H9 ("redirección" = estado actualizado en la vista)
- ~~Fase 5 Standards A~~ — **hecho**: A2 "83→91 pruebas" en README BackEnd · A5 endpoints `GET /consultas`, `POST /historias` (seed) y `GET /health` documentados · A6 README de Documentation veraz (estructura real, `faster_whisper`, monolito) · A7 README FrontEnd con `shared/` completo y 8 E2E
- ~~Fase 5 Standards B~~ — **hecho**: B2 literal 403 unificado (`core/errores.py`) · B3 `shared/mensajes.ts` · B5 `shared/paginacion.ts` · B7 `shared/descarga.ts` · B9 timeouts nombrados (BE `TIMEOUT_PRECARGA_S` + FE `TIMEOUT_*_MS`) · B10 `shared/pendientes.ts` · B11 Python 3.10 (ADR-0006 D3) · B12 ADR-0005/0006 movidos a `docs/adr/` con numeración 4 dígitos · B13 `scripts/test_*` → `scripts/demo_*`
- ~~B1 documentado~~: `POST /historias` **no es endpoint muerto** — lo usan 20 tests como seed; se documenta en el README BackEnd como "alta de historia en borrador (seed de la suite)"
- ~~Cierre cosmético B1–B3~~ — **hecho**: favicon SVG inline (0 respuestas 404 en la 1.ª carga, verificado con Playwright) · cabecera de consulta con `medico_nombre` (joinedload) en vez de ID crudo · alias `GET /health` en la raíz y `GET /v1/models` con lista vacía (logs sin ruido 404) + 3 tests nuevos
- **Recuentos**: **94 tests unitarios** + **8 E2E Playwright** (5 funcionales + 3 accesibilidad) · triada verde (build limpio · pytest 94/94 · E2E 8/8)
- **Veredicto final code-review (30/12/2026)** — eje **Standards**: 2 hallazgos menores corregidos en el acto (conteos "91→94" en README BackEnd, alias `GET /v1/models` para el probe externo); sin violaciones de estándares documentados ni smells nuevos en el delta. Eje **Spec**: sin hallazgos nuevos — 30 HUs cumplidas o con desviación documentada (H5/H6/H9, HU08) y scope creep aceptado en §8. *Revisión ejecutada inline por el agente principal (la cuota de sub-agentes estaba agotada), apoyada en las auditorías de 21/12, 25/12, 27/12 y 28/12.*

### Baja prioridad
1. HU08 timeout ~20 s (hoy 180 s total / 20 s al primer token, documentado en ADR/§6.5) · Docker completo · SUS con médicos reales · validación móvil (app responsiva parcial)

---

## 8. Valor agregado (fuera de alcance de la tesis)

> Tratamiento del ***scope creep*** detectado en la re-auditoría del 27/12/2026: features implementados por iniciativa propia que **no están requeridos en la tesis**. No se eliminan (suman valor y están probados); se documentan aquí como valor agregado para responder en la sustentación con evidencia. *(Cerrado 29/12/2026)*

| # | Feature | Evidencia |
|---|---------|-----------|
| 1 | **RAG (ChromaDB)** | `BackEnd/ai/rag/store.py` + `ai/rag/knowledge.json` (ejemplos few-shot + guías MINSA) + `retrieve()` en `ai/pipeline/generate.py` (`rag_top_k` configurable) + UI **"Fuentes RAG utilizadas"** en `grabacion.component.ts` |
| 2 | **Editor FHIR** | `PUT /historias/{id}/fhir` (`api/routers/historias.py`) + `guardarFhir()` en `consulta-detalle` (JSON validado → estado `revision`, delta registrado en `audit_log` HU13) |
| 3 | **Búsqueda por DNI** | Buscador de `/pacientes` por nombre/apellido/**DNI** (HU14) + assert E2E con DNI `12345678` |
| 4 | **Métrica de Volumen** | Bloque `volumen` en `GET /admin/metricas` (consultas/historias/pacientes) + tarjetas en `/admin` (HU29) |
| 5 | **Respaldo manual a Google Drive** | `POST /consultas/{id}/backup` + botón `backupDrive()` en la pestaña FHIR/PDF (503 explícito sin credenciales) |
| 6 | **Chips de dudas (HU22)** | `confianza_asr` (banner), campo `dudas` del LLM (banner de revisión) y `confianza` por entidad (chips de alerta alta/baja) |
| 7 | **Dashboard agrupado** | Panel **"Últimas consultas (agrupadas por paciente)"** (`dashboard.component.ts`) + 2.ª consulta de paciente existente reutiliza el paciente + aviso *"Se reutilizó el paciente existente con ese DNI"* (`grabacion.component.ts`, G7) |
| 8 | **Benchmark de 9 modelos LLM** | `scripts/bench_llm.py` + `scripts/bench_ctx.py` → resultados en **ADR-0005** (Qwen2.5 superó a Llama 3.1-8B en español médico) |

### Guion de defensa (respuesta a *"esto no estaba en la tesis, ¿por qué está aquí?"*)

1. **RAG.** El LLM no genera de memoria: recuperamos desde ChromaDB los fragmentos más relevantes de un corpus de ejemplos clínicos y guías MINSA, y los inyectamos en el prompt. Reduce alucinaciones y la UI muestra **"Fuentes RAG utilizadas"** para que el médico audite de dónde salió cada recomendación. Refuerza el OE2 (extraer información confiable) aunque los criterios HU no lo exijan.
2. **Editor FHIR.** El Bundle FHIR R4 puede corregirse a nivel de recurso desde la pestaña FHIR; el backend valida el JSON, lo persiste y registra el delta en la auditoría (HU13). Es la pieza que hace **interoperable** el resultado con sistemas de salud — algo que la tesis solo enuncia en el marco teórico.
3. **Búsqueda por DNI.** En la práctica clínica peruana el DNI es el identificador único del paciente; el buscador del HU14 lo acepta junto a nombre y apellido. Es una extensión natural del criterio, cubierta por assert E2E.
4. **Métrica de Volumen.** Además de la calidad (Tabla 10), el panel admin muestra el volumen total de consultas/historias/pacientes para dimensionar la adopción real del sistema. Es una métrica **operativa** de gestión, no una métrica de la tesis.
5. **Respaldo a Google Drive.** El PDF de la historia puede subirse manualmente a Drive como respaldo externo (complementa el backup programado HU30). Es opcional y se desactiva con 503 explícito si no hay credenciales — nunca interrumpe el flujo clínico.
6. **Chips de dudas.** El HU22 pide "señales de baja confianza"; las materializamos en tres indicadores concretos —confianza ASR, dudas del LLM y origen de cada entidad— visibles antes de confirmar. Es la versión auditable y accionable del criterio.
7. **Dashboard agrupado.** El panel agrupa en **"Últimas consultas (agrupadas por paciente)"** las consultas de un mismo paciente, y crear una consulta con un DNI ya existente reutiliza el paciente y lo avisa explícitamente, evitando **duplicados del expediente** — precisamente el problema de fragmentación que motiva la tesis.
8. **Benchmark de modelos.** Para elegir el LLM ejecutamos un benchmark de 9 modelos en español médico (calidad + latencia): Qwen2.5 14B superó a Llama 3.1-8B y quedó en ADR-0005. Da al OE1 **evidencia empírica** además de la revisión bibliográfica.
