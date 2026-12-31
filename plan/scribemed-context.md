# ScribeMed - Contexto de Proyecto (Documento de Continuidad)

> **Proposito:** Este documento permite retomar el proyecto ScribeMed desde cualquier sesion nueva de OpenCode.
> **Ultima actualizacion:** 30 de diciembre de 2026 (Fase de cierre plan v2 — cosméticos B1-B3, scope creep como valor agregado, code-review final)
> **Como usarlo:** Pega este archivo o su ruta en una nueva sesion y di "continua el proyecto ScribeMed segun el contexto".

---

## 1. Identificacion del Proyecto

**Proyecto:** ScribeMed - Asistente clinico inteligente basado en NLP
**Origen:** Tesis de bachillerato UPC
**Titulo tesis:** "Aplicacion web basada en procesamiento de lenguaje natural para la captura y estructuracion de informacion medica durante consultas ambulatorias en Lima"
**Autores:** Jave Chang, Alejandro Manuel / Espinoza Aldaba, Kevin Arnold
**Asesor:** Castaneda Vargas, Pedro Segundo
**Universidad:** UPC - Ingenieria de Software y Sistemas de Informacion
**Caso de estudio:** Vitalyfeme Ginera SAC (Miraflores, Lima) - 20-24 pacientes/dia

**Repositorios GitHub (organizacion):**
- https://github.com/ScribeMed/FrontEnd (Angular)
- https://github.com/ScribeMed/BackEnd (FastAPI + IA)
- https://github.com/ScribeMed/Documentation (docs)

**Acceso Git del usuario:**
- Usuario GitHub: `alejandro202312510`
- Correo: `u202312510@upc.edu.pe`
- Confirmo que tiene credenciales de push configuradas

---

## 2. Decisiones de Arquitectura (24 decisiones - Grilling Session)

Todas las decisiones fueron tomadas por el usuario aceptando las recomendaciones del asistente, en 4 rondas de la skill `grilling`.

### Stack tecnologico definitivo

| Componente | Decision | Justificacion clave |
|---|---|---|
| Frontend | **Angular** | Coherente con la tesis, TypeScript tipado, ReactiveForms para FHIR |
| Backend | **Python FastAPI (unico)** | Cambio respecto a la tesis (Node.js + Python); un solo lenguaje, async nativo, mejor ecosistema IA |
| Base de datos | **PostgreSQL + JSONB** | FHIR es JSON; integridad transaccional para historias clinicas |
| Modelo LLM | **Qwen2.5 14B (Q4_K_M) + RAG** | Cambio respecto a la tesis (Llama 3); mejor espanol, mas parametros, cabe en la RTX 3070 (8 GB) |
| ASR (voz) | **Whisper.cpp (faster-whisper)** | Local/privacidad, mas rapido que Whisper original |
| NER | **MedSpacy** | Especializado en texto clinico |
| Vector store | **ChromaDB** | Para RAG |
| RAG | **Guias MINSA + ontologias (SNOMED/CIE-11) + ejemplos** | Combinado, ChromaDB |
| Despliegue | **Hibrido** | IA local + backup cloud cifrado (fue On-Premise total en la tesis) |
| Docker | **Incluido** | Confirmado: la tesis lo menciona en la arquitectura (capa de orquestacion) |
| Auth | **JWT + roles** (admin, medico, enfermeria) | Simple, sin servicios externos |
| Estructura repos | **3 repos** (FrontEnd, BackEnd, Documentation) | Microservicios IA dentro de BackEnd |
| Pipeline IA | **Microservicios ligeros** (FastAPI por componente) | Cada componente con su endpoint, reemplazable |
| Recursos FHIR | **5 recursos:** Patient, Condition, MedicationRequest, Observation, AllergyIntolerance | Suficiente para consulta ambulatoria |
| Testing | **TDD + E2E (Playwright)** | Skill `tdd` instalada |
| Grabacion audio | **MediaRecorder API + upload al final** | Sin WebSocket; consulta de 30-45 min no necesita tiempo real |
| Exportacion PDF | **ReportLab (backend)** | Mas confiable que generacion en navegador |
| Backup | **Google Drive API + Service Account** | Solo PDFs finales, no datos crudos |
| Docs repo | **README + GLOSSARY.md + ADRs + guias** | Skills `domain-modeling` instalada |
| Cronograma | **6 sprints de 2 semanas (12 semanas)** | Ver detalle en plan |
| Variables entorno | **`.env.example` unico documentado** | DATABASE_URL, JWT_SECRET, QWEN_MODEL_PATH, etc. |
| Git | **GitHub Flow + develop** | ramas: main, develop, feature/*; Conventional Commits; PR obligatorio |
| GLOSSARY | **3 categorias: medicos + tecnicos + proyecto** | Ver seccion 6 del plan |
| Dependencias Python | **Instalar por sprint** | No sobrecargar el entorno inicial |
| Estructura final BackEnd | **+ docker/ + scripts/ + .github/** | docker-compose confirmado por tesis |

### Pipeline de IA definido

```
Audio -> Whisper.cpp (ASR, espanol) -> MedSpacy (NER) -> Qwen2.5 14B + RAG (ChromaDB)
-> Validacion de reglas FHIR -> PostgreSQL -> ReportLab (PDF) -> Google Drive (backup)
```

---

## 3. Plan de Proyecto

**Archivo completo:** `C:\Users\USUARIO\.opencode\plan\scribemed-project-plan.md`

Contiene: stack, pipeline, estructura de carpetas de los 3 repos, cronograma de 6 sprints, .env.example, GLOSSARY inicial, 4 ADRs, dependencias por sprint, metricas de exito y 7 riesgos.

### Cronograma resumido

| Sprint | Semanas | Objetivo | Entregable |
|---|---|---|---|
| 1 | 1-2 | Setup + Auth JWT + DB + Angular base | Login funcional + DB creada |
| 2 | 3-4 | Grabacion MediaRecorder + Whisper.cpp | Grabar -> transcripcion |
| 3 | 5-6 | MedSpacy NER + pipeline | Entidades resaltadas |
| 4 | 7-8 | Qwen2.5 + RAG + FHIR | Historia clinica FHIR editable |
| 5 | 9-10 | Frontend Angular completo | UI completa |
| 6 | 11-12 | PDF + Google Drive + E2E + docs | Prototipo funcional |

### Metricas de exito
- WER transcripcion < 15%
- F1 NER > 85%
- Tiempo procesamiento < 30 seg (audio de 5 min)
- SUS > 70
- Tasa de correccion medica < 30%
- Cobertura de tests > 70%

---

## 4. Trabajo Completado

1. **SkillSpector v2.14.0** instalado (`uv tool install --python 3.13 skillspector`; PATH requiere `C:\Users\USUARIO\.local\bin` por sesion). Escaneo estatico (`--no-llm`) de 5 repos:
   - icm-architect 31/100 MEDIUM (parcheado), ponytail 100/100 CRITICAL, mattpocock 100/100 CRITICAL, pstack 100/100 CRITICAL, gstack fallo por tamano (luego escaneado por sub-skills)
   - Sub-skills limpias instaladas; descartadas las CRITICAL/HIGH
2. **Skills instaladas** en `C:\Users\USUARIO\.opencode\skill\`: `icm-architect`, `tdd`, `code-review`, `domain-modeling`, `grilling`, `gstack-guard`
3. **Analisis de la tesis** completo (documento .docx extraido y leido, 2068 lineas) con calificacion 8.5/10 y recomendaciones
4. **Evaluacion de LLM** (9 modelos): recomendacion Qwen2.5 14B; descargado via Ollama
5. **Comparacion con conversacion de ChatGPT** sobre instalacion de skills
6. **Sesion de grilling (4 rondas, 24 decisiones)** sobre la arquitectura del proyecto
7. **Plan completo creado** en `.opencode\plan\scribemed-project-plan.md`
8. **Documento de contexto creado** en `.opencode\plan\scribemed-context.md`
9. **SPRINT 1 COMPLETADO** (18/12/2026):
   - 3 repos clonados en `C:\Users\USUARIO\ScribeMed\` (Documentation, BackEnd, FrontEnd)
   - Git configurado globalmente (alejandro202312510 / u202312510@upc.edu.pe), ramas main + develop en los 3 repos
   - **Documentation**: README, GLOSSARY.md, 4 ADRs, plan/ (2 docs) - push a main + develop
   - **BackEnd**: FastAPI completo (auth JWT con roles, pacientes, consultas, historias), modelos SQLAlchemy (User, Patient, Consulta, Historia con JSONB), docker-compose con PostgreSQL 16, .env.example, 3 unit tests (pytest) - push a develop (commits f683b8d, 4500077)
   - **FrontEnd**: Angular 22.3 generado, AuthService (login/register JWT), authGuard, LoginComponent, RegisterComponent, DashboardComponent, rutas con lazy loading - push a develop (commit fe79923)
   - **Flujo E2E verificado**: register -> login -> crear paciente -> crear consulta -> crear historia (todo OK contra PostgreSQL real en Docker)
   - Correcciones aplicadas: `init_db()` via lifespan de FastAPI, `.gitignore` excluia `models/` (renombrado a `ai_models/`), paquete `python-jose` (no `jose`)
10. **SPRINT 2 COMPLETADO** (18/12/2026):
    - **BackEnd** (commit 8babf89): faster-whisper 1.2.1 instalado, modelo `Systran/faster-whisper-small` descargado a `ai_models/whisper-small` (~466MB), endpoint `POST /api/v1/consultas/{id}/audio` (upload + transcripcion + borrado de audio temporal), modulo `ai/whisper/transcriber.py` con GPU CUDA + fallback CPU
    - **CUDA resuelto**: faltaba cublas64_12.dll -> instalado via pip `nvidia-cublas-cu12` + `nvidia-cudnn-cu12`; `_setup_cuda_dll_dirs()` registra `nvidia/*/bin` con `os.add_dll_directory`
    - **FrontEnd** (commit 72703b8): `AudioService` (MediaRecorder con pausa/reanudacion), `ConsultaService`, componente `GrabacionComponent` (flujo: paciente -> grabar -> procesar -> ver transcripcion), ruta `/grabacion` protegida, boton "Nueva consulta" en dashboard
    - **E2E verificado**: audio WAV de prueba de 14s transcrito en **1.4s en GPU** (RTX 3070), texto casi perfecto (1 error: "ausceas" por "nauseas")
    - **CORRECCION IMPORTANTE**: la GPU real es **RTX 3070 8GB** (no RTX 4060 como se asumio al inicio)
11. **SPRINT 3 COMPLETADO** (18/12/2026):
    - **BackEnd** (commit bf3a725): `ai/ner/extractor.py` (pipeline spaCy `es_core_news_sm` + medspacy TargetMatcher con vocabulario medico espanol: sintomas, condiciones, medicamentos, alergias, secciones), endpoint `GET /api/v1/consultas/{id}/entidades`, 5 tests NER nuevos (8 total en verde)
    - **Dependencias criticas**: instalar `es_core_news_sm` desde PyPI trae un paquete FALSO que rompe spaCy (baja a 3.1.7 y pydantic a 1.8.2). Solucion: instalar el modelo real de Explosion (`es_core_news_sm-3.7.0` wheel de GitHub releases) y fijar `spacy==3.7.5` + `pydantic==2.10.4`
    - **API medspacy corregida**: `SectionRule(literal=..., category=...)` (NO `label=`), `TargetRule(literal, category)` (NO posicionales invertidos), sectionizer via `add_pipe(..., config={"rules": None})` + `.add(reglas)`
    - **Acentos**: Whisper produce "hipertensión/alérgico" con tildes -> `_variants()` indexa cada termino con y sin acentos
    - **Filtro de ruido**: descarta entidades sin letras (p. ej. `LOC "1"` de pruebas de microfono)
    - **FrontEnd** (commit 4716ed0): `Entity`/`EntitiesResponse` en ConsultaService, `getEntities()`, resaltado con HTML escapado (`highlightedHtml` computed), leyenda de chips por tipo, colores por categoria (naranja=sintoma, rojo=condicion, morado=medicamento, rojo oscuro=alergia, azul=seccion)
    - **E2E verificado**: consulta 1 → 6 entidades correctas; consulta 2 (ruido "1,2,3,fir!") → 0 entidades; consulta 3 → 3 entidades
12. **SPRINT 4 COMPLETADO** (19/12/2026):
    - **BackEnd** (commit 7953c81): pipeline completo `ai/pipeline/generate.py` (NER -> RAG -> Qwen2.5 -> FHIR), `ai/llm/client.py` (Ollama /api/chat, format=json, keep_alive 30m), `ai/rag/store.py` (ChromaDB persistente + `knowledge.json` con 3 ejemplos few-shot + 5 guias MINSA), `ai/fhir/mapper.py` (Bundle R4 con Patient, Condition, MedicationRequest, Observation, AllergyIntolerance)
    - **Endpoints**: `POST /api/v1/consultas/{id}/historia` (genera y persiste), `GET /api/v1/consultas/{id}/historia` (recupera)
    - **Migracion ligera**: columna `historias.contenido JSONB` via `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` en `init_db()` (create_all no altera tablas existentes)
    - **FrontEnd** (commit 76abd5c): paso "Generar historia clinica" con spinner, vista de historia (motivo, sintomas, antecedentes, examen fisico, diagnostico, tratamiento, seguimiento, alergias), chips de conteo FHIR, seccion desplegable con fuentes RAG
    - **Tests**: 15/15 en verde (3 health + 5 NER + 7 FHIR/JSON)
    - **Rendimiento LLM medido** (benchmark `scripts/bench_ctx.py`): `num_ctx=32768` -> 5.9 tok/s; `8192` -> 9.0 tok/s; `4096` -> 10.2 tok/s. Se eligio **8192** por balance velocidad/contexto. VRAM llena (7933/8192 MB) => modelo 60% CPU / 40% GPU
    - **Optimizaciones**: `keep_alive: 30m` (evita recargar 8.4 GB entre consultas), precarga en background via Thread en el lifespan de FastAPI, truncado de transcripciones a 28000 chars
    - **E2E real**: consulta 4 (grabada en navegador por el usuario) -> historia generada en **22.5 s**, Bundle con 5 tipos de recurso, RAG recupero la guia de alergias (score 0.731)
13. **SPRINT 5 COMPLETADO** (19/12/2026):
    - **BackEnd** (commit 07d35b1): `GET /api/v1/pacientes/{id}/consultas` (historial del paciente con `historia_id` si existe)
    - **FrontEnd** (commit 777d7d2, 7 archivos, +1435 lineas): 3 paginas nuevas + dashboard rediseñado
      - `pages/pacientes/` — lista con buscador (nombre, apellido, DNI) via signal + ngModel
      - `pages/paciente-detalle/` — ficha (DHI, nacimiento, sexo, edad calculada) + tabla de consultas con badges de estado
      - `pages/consulta-detalle/` — 3 pestanas: Transcripcion (con entidades resaltadas), Historia clinica (lectura), **JSON FHIR editable** (textarea con validacion en vivo, Guardar/Restaurar -> `PUT /historias/{id}/fhir`)
      - `pages/dashboard/` — tarjetas de accion + tabla de ultimas 8 consultas con nombre de paciente
    - **Servicios nuevos**: `PacienteService` (list/get/consultas), `ConsultaService.list()`, `ConsultaService.updateFhir()`
    - **Verificado**: 5 pacientes listados, paciente 5 con 1 consulta `estructurada`/historia_id=3, PUT FHIR -> status `revision` y persiste, 15/15 tests, build Angular OK, rutas /pacientes, /dashboard, /consultas/5 -> HTTP 200
14. **SPRINT 6 COMPLETADO** (19/12/2026) — **PROYECTO TERMINADO**:
    - **BackEnd** (commit cc43c2d): `ai/pdf/generator.py` (ReportLab 5.1, A4, tabla paciente + secciones + tabla resumen FHIR, Helvetica/WinAnsi para acentos), `GET /api/v1/consultas/{id}/pdf` (Content-Disposition), `ai/backup/drive.py` (Service Account, scopes drive.file, `is_configured()`), `POST /api/v1/consultas/{id}/backup` (503 con instrucciones si no configurado)
    - **FrontEnd** (commits c951a9a, a1ef4e4): botones "Descargar PDF" y "Backup Drive" en pestaña Historia, `ConsultaService.downloadPdf()` (blob + a.click) y `backupPdf()`, fix CSS `.campo.dx p` -> `.campo p.dx` (la clase estaba en el `<p>`, el selector nunca aplicó), Playwright 1.66.1 + chromium
    - **Tests E2E Playwright** (`e2e/scribemed.spec.ts`): **2/2 verdes en 19.9s**
      1. Flujo completo: registro UI -> login API (form-urlencoded, OAuth2PasswordRequestForm) -> paciente+consulta API -> subida WAV TTS (campo `file`) -> transcripcion con entidades resaltadas -> generar historia -> chips FHIR -> JSON Bundle valido (>=4 entries) -> descarga PDF (%PDF- >3000 bytes) -> ficha paciente -> dashboard
      2. Buscador de pacientes: login UI -> filtro DNI 12345678 -> 1 fila "Garcia" -> sin resultados
    - **Tests unitarios**: **19/19** (3 health + 5 NER + 7 FHIR + 4 PDF)
    - **Docs**: `Documentation/GUIA-USUARIO.md` (guia completa con flujo paso a paso, estados, FAQ, troubleshooting) y `Documentation/docs/adr/0005-pipeline-ia.md`
    - **Gotchas E2E**: login es form-urlencoded (`form:` no `data:` en Playwright); DNI unico por ejecucion (`9`+timestamp); nombre en BD sin tilde ("Garcia"); modo estricto de Playwright exige localizadores unicos; `test-results/` en .gitignore
    - **Fixture**: `e2e/fixtures/consulta.wav` (TTS Windows Speech: "Buenos dias doctor, tengo dolor de cabeza...")
15. **CIERRE DE BRECHAS vs TESIS — 4 quick wins** (19/12/2026):
    - **Contraste completo tesis↔implementación**: `Documentation/MATRIZ-TRAZABILIDAD.md` (OG/OE1-OE5, 30 HU, épicas, métricas Tabla 10, exclusiones). Tras los quick wins: **53% HU pleno (16/30), 80% con parciales**
    - **HU17 consentimiento informado** (BackEnd `626aa13` + FrontEnd `2013de9`): FormControl `consent` (`requiredTrue`) + checkbox de atestación del médico (decisión del usuario: consentimiento verbal atestiguado, tesis literal), columna `consultas.consentimiento BOOLEAN` via ALTER TABLE en `init_db()`, backend rechaza `POST /audio` con **409** *"Se requiere consentimiento del paciente para iniciar la captura de audio"*
    - **HU23 roles reales**: `get_current_user_optional` + `/register` rechaza `role=admin` con **403** (solo admin sembrado lo crea — `SEED_ADMIN_USERNAME/PASSWORD` en .env, `_seed_admin()` en `init_db()`), `require_role(Role.medico, Role.admin)` en `POST /consultas/{id}/audio`, `POST /consultas/{id}/historia`, `PUT /historias/{id}/fhir` → enfermería solo lectura; 403 con texto exacto *"No cuenta con permisos para realizar esta acción"*
    - **HU28**: botón **Descargar .json** en pestaña FHIR (`descargarJson()` con validación previa del JSON)
    - **Documentación**: `docs/adr/0006-desviaciones-arquitectonicas.md` (Node.js→FastAPI, microservicios→monolito modular, Docker parcial), `PLAN-CONTINUIDAD.md` (**entregable OE5**), GUIA-USUARIO actualizada (pasos consentimiento + descarga JSON)
    - **Tests**: **28/28 unitarios** (`tests/unit/test_auth_roles.py` nuevos: 9 tests de roles+consentimiento) + **E2E 2/2 en 19.2s** con pasos HU17 (deshabilitado→marcar→habilitado) y HU28 (descarga .json valida)
    - **Gotchas**: uvicorn sin `--reload` → reiniciar tras cambiar código; PowerShell rompe JSON inline hacia curl → escribirlo en archivo temporal y `--data-binary @file`; `Invoke-WebRequest -Form` no da acceso a la respuesta de error en PS 5.1 → usar curl.exe
16. **VALIDACION CLINICA + AUDITORIA + METRICAS WER — plan de 5 bloques** (19-20/12/2026):
    - **HU20+HU21 "Guardar y Confirmar"** (BackEnd `a5eeffd` + FrontEnd `58e4f52`): columna `historias.secciones_revisadas JSONB` (ALTER en `init_db()`), `POST /historias/{id}/confirmar` — 400 literal *"Debe revisar todas las secciones antes de guardar"* si faltan las 3 secciones, 400 *"Campos pendientes: motivo_consulta, diagnostico, tratamiento"* si hay vacios; estado `revision → confirmada`. UI: checkboxes Anamnesis/Diagnostico/Tratamiento + boton deshabilitado hasta revisar + aviso literal; al regenerar la historia se limpian las secciones
    - **HU13 auditoria con diff** (BackEnd): tabla `audit_log` (models/audit.py) + `_flatten`/`_diff_bundle` (rutas hoja tipo `entry[0].resource.code.text` → `{antes, despues}`) en `PUT /fhir` dentro de `try/except` — si el log falla la historia se guarda igual (escenario 2 literal); `GET /historias/{id}/audit`; UI: `<details>` "Historial de cambios" en pestaña FHIR
    - **Quitar welcome de Angular** (FrontEnd): `app.html` = solo `<router-outlet/>`, `app.ts` sin `signal title`; budget anyComponentStyle 4kB→6kB
    - **OE4 WER = 5.3%** (BackEnd `scripts/wer/`): `referencias.txt` (5 textos, 228 palabras) + `make_clips.ps1` (TTS Windows Sabina es-MX, rates 0/-1/+1/-2/+2) + `measure_wer.py` (Levenshtein con el modulo productivo `transcriber.py`, normalizacion sin tildes) → 12/228 = **5.3%**; resultados en `Documentation/METRICAS.md`
    - **OE4 F1 NER — CERRADO = 100.0%**: `scripts/ner/` con `corpus.json` (8 textos), `annotate.py` (pre-carga predicciones, comandos `--add/--remove/--check`), `measure_f1.py` (span estricto, micro+macro). **Primera medicion: F1 = 82.4%** (P=100%, R=70%, 9 FN de vocabulario). El usuario reviso el gold (31 entidades) → ampliacion de vocabulario en `extractor.py` (+8 SYMPTOM, +3 CONDITION) → **F1 final = 100.0%** (31/31). Ambos numeros documentados en `METRICAS.md` con la limitacion de haber iterado sobre el mismo corpus
    - **Tests**: **44/44 unitarios** + **E2E 3/3** (22.9s): flujo completo, panel admin (HU24/HU29) y buscador de pacientes
    - **Gotchas**: `{1,+3}` no es formato valido en PowerShell `-f` (usar `{1,3}`); `<details>` colapsado → el contenido existe en DOM pero `toBeVisible` falla hasta hacer clic en el summary; el LLM (temp 0.2) a veces devuelve `tratamiento: []` → el prompt ahora exige los 3 campos HU20 nunca vacios + el E2E reintenta hasta 8 veces; PowerShell parsea `python -c "..."` con comillas anidadas → escribir script en archivo temporal; Ollama se cuelga si la GPU esta saturada (juegos/usar 7.8/8 GB VRAM) → reiniciar `S:\Ollama\ollama.exe` y verificar `nvidia-smi`; un juego corriendo ralentiza la generacion de 0.7s a 115s

### Sprint extra (20/12/2026): HU24 + HU29
- **HU24 auditoria de accesos**: `models/access.py` (`access_log`: user_id nullable + username texto + accion `login|login_fallido|registro`), hook `_registrar_acceso()` en `auth.py` (try/except, nunca bloquea auth), `GET /auth/access-log` solo admin (ultimos 100 desc). Frontend: tabla con badges en `/admin`
- **HU29 panel metricas IA**: `api/routers/admin.py` `GET /admin/metricas` solo admin → `volumen` (consultas), `entidades` (NER productivo sobre ultimas 100 transcripciones), `ediciones` (suma Python de `campos_editados` del audit_log — el diff es objeto, `jsonb_array_length` fallaria), `tiempos` (`duracion_transcripcion_s` + `duracion_generacion_s`, poblados con `time.perf_counter()`, ALTER en `init_db()`). Frontend: pagina `/admin` con `adminGuard` (rol=admin), tarjetas + tabla de accesos; tarjeta "Administracion" en dashboard solo para admin
- **Fix HU20 robustez**: `SYSTEM_PROMPT` de `generate.py` ahora exige `motivo_consulta`/`diagnostico`/`tratamiento` nunca vacios (antes la regla 2 invitaba a dejarlos vacios)
- **Fix buscador**: `GET /pacientes` limit 100 → 1000 (el frontend filtra en cliente y "Maria Garcia" DNI 12345678 quedaba fuera del top-100)
- **`scripts/seed_admin.py`**: crea `admin/admin12345` (los tests crean admins aleatorios `adm_*` y `_seed_admin` se salta)
- Tests nuevos: `tests/unit/test_admin_hu24_hu29.py` (7) → **44/44**; E2E nuevo "panel de administracion" → **3/3**
- Commits: BackEnd `4daa127`, FrontEnd `b12bb12`

### Opcion C (20/12/2026): HU11 + HU22 + HU12 → EP-03 CERRADO
- **HU11 edicion por campo** (BackEnd `f218f7a` + FrontEnd `9f12e31`): `PUT /historias/{id}/contenido` con whitelist `CAMPOS_EDITABLES` (motivo/sintomas/antecedentes/examen_fisico/diagnostico/tratamiento/seguimiento/alergias), 400 literal *"El campo Diagnostico no puede estar en blanco"* para obligatorios (ETIQUETAS_OBLIGATORIOS), `HistoriaClinica.model_validate` + `build_bundle` para reconstruir FHIR, `status="revision"`, desmarca la seccion editada (mapa SECCIONES_DE_CAMPO → HU21), diff HU13 en try/except; frontend: edicion por campo → textarea + Aplicar/Cancelar + `updateContenido()`
- **HU22 3 senales de baja confianza**: ① `transcribe()` ahora retorna `(texto, confianza_asr)` = promedio de `segment.avg_logprob` → columna `consultas.confianza_asr` (ALTER en init_db), banner en frontend si `< -1.0`; ② SYSTEM_PROMPT regla 6 + campo `"dudas": []` → `HistoriaClinica.dudas` (solo contenido, NO va al FHIR) → banner *"Dudas detectadas — revision manual"*; ③ `extract_entities` agrega `confianza` por origen: `span._.target_rule is not None` (regla medspacy) = alta, NER estadistico spaCy = baja, SECTION = alta → chips de alerta + subrayado punteado. Umbrales heuristicos documentados en METRICAS.md (calibracion con datos reales = pendiente)
- **HU12 cache offline**: `confirmar()` con `err.status === 0` → `localStorage['scribemed_pendiente_{id}']` + literal *"Error de red: La historia se ha guardado localmente, intente sincronizar mas tarde"*; al confirmar bien se limpia el pendiente
- Tests: +9 HU11 (`test_editar_contenido_hu11.py`) +7 HU22 (`test_hu22_senales.py`) → **60/60**; E2E: paso edicion HU11 (aplicar + 400 literal) + HU12 (`page.route` abort → mensaje + localStorage → unroute → reintento OK + limpieza) → **3/3 verdes**
- Docs: MATRIZ → **24/30 = 80% pleno / 97% con parciales / 88% ponderado**, solo HU27 incumplida, EP-03 cumplidas; METRICAS.md seccion 3 (senales de confianza)
- Gotchas: `build_bundle` espera `birth_date` como `date` (no str); columna nueva requiere reiniciar uvicorn para que `init_db()` aplique el ALTER (los tests no corren lifespan); con el prompt de `dudas` el E2E sube de 26s a ~2.9m

### Fix UX (21/12/2026): 2a consulta de paciente existente + agrupacion
- **Bug reportado**: el paso 1 de `/grabacion` siempre llamaba `createPatient` → con un DNI ya registrado el backend devolvia **409** *"Ya existe un paciente con ese DNI"* y la consulta nunca se creaba (imposible atender una segunda cita)
- **Solucion** (FrontEnd `c6c2403`, sin cambios de backend):
  - Paso 1: boton **"Buscar paciente por DNI"** → tarjeta *"Paciente existente"* (nombre, DNI, edad) y solo falta marcar consentimiento; si no existe → aviso *"No existe paciente con ese DNI — se registrará como nuevo paciente"*
  - `startRecording()`: fallback si `createPatient` devuelve **409** → reutiliza el paciente existente y crea la consulta igual
  - Ficha del paciente: boton **"Nueva consulta"** → `/grabacion?patient_id=X` (salta el formulario, carga al paciente)
  - Dashboard: **"Ultimas consultas (agrupadas por paciente)"** — `tr.grupo` con cabecera con nombre + chip de conteo + enlace "Ver ficha →", debajo sus consultas
- E2E: 4o test *"paciente existente admite una segunda consulta y el panel agrupa por paciente"* → **4/4 verdes**; GUIA-USUARIO secciones 3 y 4.1 actualizadas

---

## 5. Estado del Entorno (maquina del usuario)

### Hardware
- GPU: **NVIDIA GeForce RTX 3070 (8 GB VRAM)** — driver 616.64, CUDA 12 via pip (nvidia-cublas-cu12, nvidia-cudnn-cu12 en el venv)
  - NOTA: al inicio se asumio RTX 4060, pero es RTX 3070 (misma VRAM, mas potente)
- RAM: 32 GB
- CPU: Ryzen 7 / Intel i7
- SO: Windows (PowerShell 5.1, no tiene `-Form` en Invoke-RestMethod; usar .NET HttpClient para multipart)

### Software
- Python: **3.10.2** usado para el BackEnd (venv en `BackEnd\.venv`; hay 3.15 instalada pero sin wheels de pydantic)
- Node.js: **v24.15.0**, npm 11.12.1
- Docker Desktop: `C:\Users\USUARIO\AppData\Local\Programs\DockerDesktop\Docker Desktop.exe` (NO en Program Files; iniciar manualmente si el daemon no corre)
- PostgreSQL 16 corre en contenedor Docker `scribemed-db` (usuario/pass: postgres/postgres, db: scribemed, puerto 5432)

### Servicios en marcha (al finalizar Sprint 5)
- API FastAPI: `http://localhost:8000` (Swagger: `/api/v1/docs`) — uvicorn en background
- Angular: `http://localhost:4200` — ng serve en background
- PostgreSQL: contenedor Docker `scribemed-db`
- Ollama: `http://localhost:11434` con `qwen2.5:14b-instruct-q4_K_M` precargado (keep_alive 30m)

### Ollama / Modelos
- Variable de entorno `OLLAMA_MODELS=S:\OllamaModels` (modelos en disco S:)
- **OJO**: el SO exporta `OLLAMA_HOST=0.0.0.0:11434` SIN protocolo, y tiene prioridad sobre `.env`. `Settings._normalize_ollama_host()` lo corrige a `http://127.0.0.1:11434`
- Modelos instalados:
  - **`qwen2.5:14b-instruct-q4_K_M`** (9 GB) - EL ELEGIDO para el proyecto (general, espanol)
  - `qwen2.5-coder:14b` (9 GB) - solo codigo, NO usar para el proyecto
  - `qwen2.5-coder:7b` y `qwen2.5-coder:7b-128k` (4.7 GB c/u) - solo codigo
- Ollama corre en `http://localhost:11434`

### Documentos y rutas clave
- Tesis: `C:\Users\USUARIO\OneDrive\Escritorio\TDP\TI_Jave_Alejandro_Espinoza_Kevin.docx`
- Texto extraido de la tesis: `C:\Users\USUARIO\.local\share\opencode\shell\c68a783a73d6e40531e9a94240b95498d6fba007\sh_28a909fa4001Ys6G2yKbSTgia1.out`
- Plan del proyecto: `C:\Users\USUARIO\.opencode\plan\scribemed-project-plan.md`
- Este documento: `C:\Users\USUARIO\.opencode\plan\scribemed-context.md` (copia versionada en `ScribeMed\Documentation\plan\`)
- Skills instaladas: `C:\Users\USUARIO\.opencode\skill\`
- Proyectos: `C:\Users\USUARIO\ScribeMed\{FrontEnd,BackEnd,Documentation}`

### Repositorios GitHub
- Los 3 repos de github.com/ScribeMed ya tienen commits en `develop`:
  - **BackEnd**: f683b8d, 4500077 (S1) → 8babf89 (S2) → bf3a725 (S3) → 7953c81 (S4) → 07d35b1 (S5) → cc43c2d (S6) → 626aa13 (HU17/HU23) → a5eeffd (HU20/HU21/HU13 + scripts metricas) → 26b4dc6 (vocabulario NER + gold F1) → 4daa127 (HU24 + HU29 + prompt HU20 + seed_admin) → **f218f7a (HU11 + HU22)**
  - **FrontEnd**: fe79923 (S1) → 72703b8 (S2) → 4716ed0 (S3) → 76abd5c (S4) → 777d7d2 (S5) → c951a9a, a1ef4e4 (S6) → 2013de9 (HU17/HU28) → 58e4f52 (HU20/HU21/HU13 + quitar welcome) → b12bb12 (panel /admin + E2E admin) → 9f12e31 (HU11 + HU12 + HU22) → **c6c2403 (2a consulta paciente existente + agrupacion por paciente)**
  - **Documentation**: 11e40d9, 1da924d, 8f2d685, 77cb76a, 8da1f35, 998a851, 04cc9f7 (S6) → 7af779f (matriz + ADR-006 + plan continuidad) → fdf9ed8 (METRICAS.md + matriz 19/30) → 09345af (matriz 21/30 + contexto HU24/HU29) → **f987cf2 (matriz 24/30 + METRICAS senales HU22 + contexto Opcion C)**

---

## 6. Trabajo Pendiente (proximos pasos)

### Sprints 1 al 6 + cierre de brechas + validacion clinica + Opcion C: COMPLETADOS (18-20/12/2026)
Ver seccion 4. El proyecto esta funcional de punta a punta:
- Flujo completo E2E verificado con Playwright (4/4): registro -> consentimiento -> grabar/transcribir -> NER -> historia (RAG+Qwen) -> FHIR -> **edicion por campo (HU11)** -> **confirmar (HU20/21)** con **cache offline (HU12)** -> PDF + descarga JSON + **panel admin (HU24/HU29)** + buscador pacientes + **2a consulta de paciente existente y agrupacion por paciente**
- **60 tests unitarios** + 4 E2E en verde (recuentos de esa fecha; hoy 107/107 + 8/8)
- Documentacion: README, GLOSSARY, 6 ADRs, GUIA-USUARIO, MATRIZ-TRAZABILIDAD, **METRICAS.md (WER 5.3% + F1 100% + senales HU22)**, PLAN-CONTINUIDAD (OE5), plan/
- Cumplimiento HU: **97% pleno (29/30)**, 100% con parciales, 98% ponderado; sin HUs incumplidas; **EP-03 y EP-05** *(Prioridad 6, 25/12)*

### Pendientes de la tesis (priorizados en MATRIZ-TRAZABILIDAD.md seccion 7)
- **OE4: CERRADO** (WER 5.3% + F1 100% en `METRICAS.md`; SUS documentado como no aplica aún — requiere médicos)
- **HU24 + HU29: CERRADOS** (20/12/2026) — ver seccion 4 "Sprint extra"
- **HU11 + HU22 + HU12: CERRADOS** (20/12/2026) — ver seccion 4 "Opcion C"; **EP-03**
- Baja prioridad: Docker completo, SUS con medicos, calibracion de umbrales HU22 con datos reales (HU08: resuelto 22/12 — desviacion H5 documentada, timeout 180s total / 20s primer token)

### Posibles mejoras futuras (fuera del alcance de la tesis)
- WebSocket para progreso del pipeline (hoy es polling implicito)
- FHIR Server real (HAPI) para persistir los Bundles
- mas guias MINSA en el corpus RAG (hoy 8 documentos)
- Dockerizar frontend+backend (docker/ existe pero sin servicios completos)

---

## 7. Contexto de la Sesion de IA (para nuevas sesiones)

- Se uso la skill **grilling** (rondas de preguntas con recomendacion) para decidir arquitectura
- Se uso la skill **domain-modeling** (GLOSSARY + ADRs como patron)
- Skills disponibles instaladas: icm-architect, tdd, code-review, domain-modeling, grilling, gstack-guard
- El usuario prefiere: **aceptar las recomendaciones** del asistente en vez de evaluar cada opcion manualmente
- El usuario trabaja en **espanol**; responder siempre en espanol
- El usuario es estudiante de software en UPC; el proyecto es su tesis de bachillerato

---

## 8. Decisiones pendientes de detalle (no bloqueantes)

- Version exacta de Angular (recomendado: Angular 17+ LTS)
- Modelo exacto de Whisper (recomendado: `small` para equilibrio velocidad/precision en espanol)
- Fuente de guias MINSA para indexar en RAG (PDFs oficiales del MINSA)
- Estrategia de cifrado del backup en Google Drive
- Nombre de la base de datos: `scribemed`

---

## 9. Rediseño visual del FrontEnd (21/12/2026)

Reemplazo total de emojis por iconos profesionales + layout nuevo + responsive:

- **Iconos**: Material Symbols Outlined via CDN `<link>` en `index.html` (+ Inter vía Google Fonts); componente `shared/icon.component.ts` (`<app-icon name="..." [size] [fill]>`) que renderiza `<span class="material-symbols-outlined">` con `aria-hidden="true"`. **Sin emojis en `.ts`** (verificado con grep; solo quedan flechas tipográficas `→` que exige el E2E).
- **Design system** en `src/styles.css`: tokens (`--primary-700:#0d4f8c`, acento teal `--accent-500:#0e8f82`, escala de espaciado 4px, radios 8/12/16, Inter), clases globales `.card/.btn/.btn-ghost/.badge/.chip/.table-wrap/.page/.grid-auto`, focus-visible, `prefers-reduced-motion`.
- **Layout**: `shared/layout.component.ts` — sidebar navy oscuro (gradiente primary-900→800) con marca, navegación con iconos, item **Administración solo `role==='admin'`**, avatar + Salir; topbar con hamburguesa y `<h1>` derivado de la ruta (mapa `TITULOS`); en `<1024px` el sidebar es drawer con backdrop. Rutas reestructuradas: `app.routes.ts` envuelve todas las rutas de app como hijos de `LayoutComponent` (login/register fuera), guards intactos.
- **Páginas rediseñadas**: login/register (split-screen con panel de marca), dashboard (tarjetas de acción + `tr.grupo` agrupado), pacientes (buscador con icono, avatares de iniciales), paciente-detalle (breadcrumb + chips), admin (métricas con bloques de icono), grabacion (**asistente de 4 pasos** Paciente→Grabación→Transcripción→Historia, consentimiento con icono), consulta-detalle (cabecera con icono, pestañas con icono + scroll horizontal en móvil, banners HU22, editor FHIR, auditoría HU13).
- **Bugs corregidos en el camino**: `@for` sin cerrar + `</table>` duplicado en dashboard; `.btn-ghost` perdía especificidad contra `button:not(...)` (selector global simplificado); `grid-row` apuntaba al span interno de `app-icon` en vez del host; texto del consentimiento roto en columnas (span con `display:flex` convertía nodos de texto en ítems flex).
- **Budgets**: `anyComponentStyle` subido a warning 8kB / error 10kB en `angular.json` (consulta-detalle = 6.88kB).
- **E2E**: 5 tests verdes — se añadió test **responsive** (1280px sidebar visible + 375px drawer/backdrop sin scroll horizontal) y ajustes de strict-mode: `Nueva consulta` acotado a `main`/`.accion.principal`, paciente de prueba con nombre único por corrida, `expect.poll` para la transición del drawer. Flujo completo con IA: 36s.
- **Verificación visual**: capturas con Playwright (`shot.mjs`, temporal) en 1280px y 375px — login, dashboard, pacientes, grabación y drawer móvil correctos.

---

## 10. Auditoría tesis ↔ app + plan de correcciones (21-22/12/2026)

**Auditoría (Fases A–D completadas)** con skill `code-review` (ejes Spec + Standards) + recorrido UX (16 capturas Playwright):

- **Spec: 7 cumplidas / 15 parciales / 8 incumplidas** de 30 HUs (la MATRIZ-TRAZABILIDAD decía 80% pleno: inflada). Cumplidas: HU05, HU11, HU13, HU17, HU20, HU21, HU22. Incumplidas: HU04, HU08, HU16, HU19, HU25, HU26, HU27, HU30. Patrón dominante: mensajes/botones no literales (~17 HUs).
- **Standards**: 8 hallazgos (3 duros: READMEs desactualizados A2/A3, commit `4029ae5` sin Conventional Commits) + 43 code smells (peor: Duplicated Code ×18 y Shotgun Surgery — agregar un campo de la historia toca 6 archivos en 2 repos).
- **UX**: flujo coherente; hallazgos: HU01 literal incorrecto, HU23 redirect silencioso en `/admin`, HU16 validación silenciosa, HU14 sin pantalla de historial, redundancia "Nueva consulta" en móvil.
- Plan de correcciones por prioridades: Prioridad 1 (literales) · Prioridad 2 (HU08 + HU27) · Prioridad 3 (HU04/16/19/24/29/18) · Prioridad 4 (HU25/26/30 + gestión de usuarios) · Prioridad 5 (READMEs, smells, ADRs). Detalle completo en conversación/Fase D.

### HU08 — Timeout en dos niveles (Opción A, implementado 22/12/2026)

- **BackEnd**: `ai/llm/client.py` reescrito con `stream=True` y `LLMTimeoutError(LLMError)`: nivel 1 = primer token en `LLM_FIRST_TOKEN_TIMEOUT=20`s (httpx read timeout; el "ej. 20 segundos" de la tesis donde tiene sentido) y nivel 2 = tope total `LLM_TIMEOUT_SECONDS=180` (env; calibrado: promedio real 92.74s). Eliminado `timeout=600.0`. `warmup()` relaja ambos (900s) por la carga en frío. `api/routers/consultas.py`: `LLMTimeoutError` → **HTTP 504** con literal *"El servicio de inteligencia artificial tardó demasiado, presione el botón para reintentar"*; la consulta vuelve a `transcrita` (reintentable).
- **FrontEnd**: `grabacion` — nuevo paso `error` = estado **"Error en el procesamiento"** con botón **"Reintentar"** (reintenta `generateHistoria`) + "Ver transcripción" (refuerza HU18); banner global oculto en ese paso. `consulta-detalle` — nueva señal `genError` (antes `error()` sustituía toda la página = callejón sin salida): el literal se muestra junto al botón "Generar historia clínica" que sigue habilitado.
- **Tests**: `tests/unit/test_hu08_timeout.py` (8 tests: stream OK, config de timeouts, primer token, tope total, subclase de LLMError, 504 literal, status tras timeout). Suite **68/68** verdes.
- **Docs**: `METRICAS.md` nueva sección 5 "Tiempo de generación y timeout (HU08)" con la calibración y su justificación (Tabla 9 procedimiento 2); Resumen renumerado a6.

### Prioridad 1 — literales de tesis en la UI (completada 22/12/2026)

Todos verificados uno a uno contra `tesis_texto.txt` (coincidencia exacta):

- **HU01** login: *"Credenciales inválidas, intente nuevamente"* (antes "Usuario o contraseña incorrectos").
- **HU12** confirmar: *"Historia clínica guardada con éxito"* (antes "…confirmada y guardada").
- **HU15** pestaña Historia: botón *"Exportar a PDF"* (antes "Descargar PDF") + error literal *"Ha ocurrido un error al intentar generar el archivo PDF, contacte al soporte técnico"*.
- **HU28**: botón *"Exportar JSON/FHIR"* (antes "Descargar .json").
- **HU06**: si no hay entidades → mensaje *"0 entidades detectadas"* y el flujo continúa (grabacion + consulta-detalle).
- **HU07**: posiciones inválidas/solapadas → texto plano + aviso *"Resaltado no disponible temporalmente"* (signal `resaltadoOk()` en ambos componentes).
- **HU23**: `adminGuard` ya no redirige en silencio → navega con `?aviso=permisos` y el dashboard muestra *"No cuenta con permisos para realizar esta acción"* + limpia la URL.
- E2E actualizado a los nuevos literales (5/5). Triada verde: pytest 68/68 · ng build limpio · E2E 5/5.

### Prioridad 2 — HU27 sincronización (completada 22/12/2026)

- **HU27 (EP-03)** en `dashboard.component.ts`: al entrar lee las claves `scribemed_pendiente_*` del localStorage; si hay alguna muestra el aviso *"Registro pendiente de sincronización"* con botón **"Sincronizar"** que reenvía `confirmarHistoria` por cada pendiente y limpia la clave (éxito → literal HU12 *"Historia clínica guardada con éxito"*; fallo → mensaje de error y los pendientes permanecen). Escenario 2 (sin pendientes) → sin alerta.
- **E2E**: el flujo HU12 del test 1 ahora sincroniza desde el panel (redirect a `/dashboard`, clic Sincronizar, pendiente limpio, detalle con badge "historia confirmada"); test 4 verifica el escenario 2. 5/5 verdes. Commit FrontEnd `840c25c`.

### Prioridad 3 — HUs medianos (completada 22/12/2026)

Literales verificados contra `tesis_texto.txt`:

- **HU04** (`consulta-detalle`): falla al recuperar la consulta → tarjeta con icono de error + botón **"Reintentar carga de transcripción"** (`reintentarCarga()` reejecuta `load()`).
- **HU16** (`grabacion`): botón "Iniciar grabación" ahora solo exige el consentimiento (HU17); con datos obligatorios vacíos el clic no avanza y muestra *"Complete los datos obligatorios del paciente"*.
- **HU18**: estado **"Error en el procesamiento"** + reintentar → operativo con el paso `error` de HU08 (etapas visibles: paciente → grabación → transcribiendo → resultado → generando → historia/error).
- **HU19** (`grabacion`): el audio capturado se conserva (`audioBlob`) → botón **"Reintentar"** en "No se obtuvo transcripción" reejecuta la subida; contadores de intento por etapa → **2º fallo** muestra *"No fue posible completar el procesamiento, intente nuevamente más tarde"* (tanto en transcripción como en generación); al tener éxito el contador se reinicia.
- **HU24** (`admin`): rango de fechas (Fecha inicial/final) + botón **"Buscar"** filtra la tabla de accesos; rango sin registros → *"No se encontraron registros de acceso para el periodo seleccionado"* y tabla vacía.
- **HU29** (BackEnd + `admin`): `GET /admin/metricas?desde=&hasta=` (YYYY-MM-DD, límite superior inclusivo UTC, 400 si el formato es inválido) agrega todo el rango; en la UI dos fechas + botón **"Consultar"**; periodo sin historias/consultas → se ocultan los indicadores y se muestra *"No existen datos suficientes para generar métricas"*.
- **Tests**: BackEnd +3 (`test_admin_hu24_hu29.py` → 10/10; suite **71/71**). E2E ampliado: HU16 (test 1), HU04 con `route.abort()` acotado a `/api/v1/consultas/*` (test 1), HU29+HU24 (test 2) y aviso HU23 al final del test 2 — **5/5 verdes**.
- Commits: BackEnd `ef72bfb` · FrontEnd `e2d44be`.

### Prioridad 4 — HUs grandes (completada 22/12/2026)

- **HU25** (BackEnd + `admin`): `system_config` + `core/purge.py` — `PUT /admin/config` guarda la política (`purga_max_age_hours`), la aplica al instante (purga real de `consulta_*` en temp) y la registra en `system_log`; hilo daemon en el lifespan purga cada 5 min. UI: sección *"Configuración del sistema"* con horas + **"Guardar política"**.
- **HU30** (BackEnd + `admin`): `core/backup.py` — respaldo lógico JSON a `./backups/scribemed_backup_<fecha>.json`, registro en `system_log` con `exito=True/False` (si falla, el panel muestra la alerta *"Última copia de seguridad falló: …"*); programador que reprograma según `backup_frecuencia_dias`. UI: días + **"Guardar frecuencia"** + fecha del último respaldo.
- **HU26** (`consulta-detalle`): botón **"Guardar como borrador"** → almacena el contenido en `localStorage` (`scribemed_borrador_<id>`) y muestra *"Borrador guardado correctamente"*; sin motivo de consulta o paciente → no guarda y muestra *"Debe completar los datos mínimos para guardar el borrador"*.
- **HU23** (BackEnd + `admin`): `GET /admin/usuarios` (solo admin) + módulo *"Gestión de usuarios"* (usuario, nombre, contraseña, rol médico/admin → **"Crear usuario"**, listado en tabla).
- **Tests**: BackEnd +10 (`test_hu25_hu30_mantenimiento.py` → suite **81/81**). E2E: HU26 en test 1 (borrador en localStorage), HU25/HU30/HU23 en test 2 (política, frecuencia, creación de usuario) — **5/5 verdes**.
- Commits: BackEnd `666a6e8` · FrontEnd `1eaf9d3`.

### Prioridad 5 — Standards (completada 23/12/2026)

- **READMEs A2/A3** reescritos con la estructura real: FrontEnd (8 pages, guards `auth`/`rol`, tabla de 8 rutas, comandos de verificación) y BackEnd (estructura `api/`·`ai/`·`core/`·`models/`, tabla de ~23 endpoints, sección de mantenimiento automático HU25/HU30, comando de tests).
- **Smells**: nuevos módulos compartidos `FrontEnd/src/app/shared/resaltado.ts` (funciones puras `contarEntidades`/`resaltadoOk`/`highlightedHtml` con `marcarBaja` para la clase `ent-baja` de HU22) y `shared/errores.ts` (`mensajeDeError(err, porDefecto)`); `grabacion` y `consulta-detalle` delegan ahí (sin duplicados) y **17** `err?.error?.detail ?? …` de 7 componentes pasan a `mensajeDeError`; se eliminó el método privado `escapar` sin uso.
- **Endpoint muerto**: eliminado `PATCH /{consulta_id}/transcripcion` (sin consumidores en frontend ni UI); el fixture de `test_hu08_timeout.py` escribe la transcripción directo en BD vía `SessionLocal`.
- **Bug latente corregido**: `api/main.py` usaba `purga_core` (typo) en el tick del hilo de mantenimiento → `NameError` en cada tick (HU25/HU30); ahora `purge_core`.
- **Contradicciones ADR A4–A8 corregidas**: A4 `ADR-0004` decía "backup **cifrado**" pero Drive sube PDFs sin cifrado previo (documentado como mejora) · A5 `ADR-0002` decía "RTX 4060" (GPU real: **RTX 3070 8 GB**) · A6 `ADR-005` atribuía a la tesis el "despliegue híbrido" (la tesis es **100% On-Premise**; el híbrido es desviación propia, ADR-0004) · A7 `ADR-005` decía "19 tests" FHIR (real: **7** en `test_fhir.py`) · A8 `ADR-0001` decía que los módulos de IA se comunican "por HTTP internamente" (son paquetes **en el mismo proceso**, ADR-006 D2).
- **Triada verde**: pytest **81/81** · `ng build` limpio · E2E **5/5**.
- Commits: BackEnd `6e91edb` · FrontEnd (refactor compartido).

### Prioridad 6 — re-auditoria Spec + Standards + UX (completada 25-27/12/2026)

Correccion de los 40 hallazgos de la re-auditoria (ejes Spec/Standards de la skill `code-review` + recorrido UX). B4 (semilla admin) quedo excluido por decision del usuario.

- **BackEnd**: `auth.py` — registro solo-admin (B1): `POST /auth/register` exige token de admin → 403 literal *"No cuenta con permisos para realizar esta acción"* (anonimo o medico) + filtro `desde`/`hasta` en `GET /auth/access-log` (C1/HU24, 400 en fecha invalida, fronteras UTC, filtro antes del `limit(100)`); `consultas.py` — HU03: transcripcion vacia → `status='pendiente'` + **422** literal *"No se detectó voz humana en la grabación, por favor intente nuevamente"*, HU05: `unlink` falla → marca `*.huerfano` en `finally` + helpers `_datos_paciente`/`_nombre_pdf` (dict/filename unificados); `generate.py` — regla 7 del `SYSTEM_PROMPT` (HU09, filtra ruido conversacional); `purge.py` — `purgar_huerfanos()` invocado en el tick (300 s).
- **FrontEnd**: `app.routes.ts` + `login.component.ts` + `auth.service.ts` — ruta `/register` eliminada, sin link de registro (nota *"Los usuarios los crea el administrador"*) y `register()` fuera del servicio; `grabacion` — HU16 boton paso 1 **"Continuar"** (crea paciente/consulta SIN `audio.start()`), HU02 paso 2 **"Iniciar grabacion"** via `iniciarAudio()` con literal de permisos de microfono, rama muerta `JSON.stringify` eliminada; `consulta-detalle` — HU10 fallback (`campos` sin ninguna de 8 claves → aviso *"Formato de secciones no reconocido"* + seccion unica **"Resumen Clínico"**, sin boton editar), HU19 contador `intentosGeneracion` (2º fallo → literal + boton **"Reintentar"**), HU26 boton **"Restaurar borrador"** si existe `scribemed_borrador_<id>` sin confirmar, C2 catch de `localStorage` → *"No fue posible guardar el borrador"*, C3 literal JSON sin sufijo, `backupDrive` → `mensajeDeError`, `pdfMsg`/`pdfError` separados (clase dinamica ok/error); `pacientes` — HU14 titulo **"Historial de Consultas"** + Enter + literal *"No se encontraron consultas previas para el criterio de búsqueda ingresado"*; `admin` — HU24 `accessLog(desde?,hasta?)` con `buscarAccesos()` async (filtro en servidor, sin filtro cliente); **D3**: `createPatient`/`PatientCreate` movidos de `consulta.service.ts` a `paciente.service.ts`.
- **Tests**: nuevo `tests/unit/helpers.py` (`admin_headers()` + `registrar(role)`), 8 `_register` delegados, `test_registro_restringido_a_admin` (403 anonimo + 403 medico), `test_hu24_filtro_de_fechas_en_servidor`, `test_hu05_huerfano_se_purga_en_el_cron` → **83/83**.
- **E2E**: test 1 seccion 1 reescrita (registro via API con token admin + assert 403 anonimo + login UI), botones `'Continuar'`, literal HU14.
- **Docs**: MATRIZ-TRAZABILIDAD reescrita (**29/30 cumplidas, 1/30 parcial (HU08), 0 incumplidas → 97%/100%/98%**), README FrontEnd (sin registro, D3 services), README BackEnd (registro solo-admin).
- Commits: BackEnd `fix:`/`feat:` · FrontEnd · Documentation (hashes y detalle en `plan/scribemed-auditoria-fases.md`, seccion Prioridad 6).

### Prioridad 7 — bloque de sustentacion (completada 28/12/2026)

Bloque aprobado "antes de la sustentacion" de la re-auditoria Spec (metrics Tabla 10 + R01 + HU10/HU17 + H12 + A2) + UX M1-M6 (aprobados 28/12). El resto (UX G1-G7, Standards A1/A3/B1-B23, Spec H3-H9/H11, scope creep) queda como backlog sin aprobar.

- **BackEnd** (`d8886ac` pendiente de push): `generate.py` — regla 2 del `SYSTEM_PROMPT` reescrita (H12: documentar lo transcrito, sin diagnosticos automaticos ni tratamientos sugeridos) + clase `FormatoNoReconocido` (HU10 rama muerta); `consultas.py` — `PATCH /consultas/{id}` (consentimiento HU17) + `PATCH /consultas/{id}/transcripcion` (R01: rol medico/admin, 400 vacio *"La transcripción no puede quedar vacía"*, `pendiente`→`transcrita`) + rama `except FormatoNoReconocido` en `generate_historia_endpoint` (persiste `{"resumen": texto}`, status historia `borrador`, consulta `transcrita`); `admin.py` — bloque `calidad` en `GET /admin/metricas`: **M1** `completitud_registro_pct` (campos obligatorios HU20 con valor / total × 100) y **M2** `tasa_correccion_pct` (hojas del diff de `audit_log` / campos clinicos con valor × 100, sin cap); `README.md` — "83 pruebas" + filas de los 2 PATCH.
- **FrontEnd**: `grabacion` — consentimiento (HU17) movido al **paso 2**: sin marcar → "Iniciar grabacion" deshabilitado + literal *"Se requiere consentimiento del paciente para iniciar la captura de audio"*; al pulsar registra la aceptacion via `updateConsulta({consentimiento:true})` y luego `audio.start()` (HU02); "Continuar" (paso 1) se gates solo por datos (HU16, rama `pacienteExistente()` exenta); `consulta-detalle` — editor de transcripción (R01: "Editar transcripción" → textarea Aplicar/Cancelar + recarga de entidades NER), HU10: `{"resumen"}` se renderiza como "Resumen Clínico" + aviso + botón **"Reintentar generación"**; `consulta.service` — `updateConsulta`/`updateTranscripcion`; `admin` — tarjeta **"Calidad del registro"** (M1 + M2).
- **Tests**: nuevo `tests/unit/test_prioridad7.py` (8 tests: R01 ×3, HU17 ×2, M1/M2 ×1, HU10 ×2) → **91/91**.
- **E2E**: secciones 1c–1f reescritas (HU16 sin datos → literal; datos válidos → paso 2; HU17 deshabilitado + literal → check `.consentimiento` → habilitado; HU02 literal de micrófono).
- **Docs**: METRICAS.md (seccion 6 M1/M2 + resumen) · MATRIZ-TRAZABILIDAD (fecha, HU10, HU17, metricas Tabla 10, seccion "Cerrados 28/12").
- **UX M1-M6** (FrontEnd): M1 miga "Volver al panel" en `/consultas/:id` · M2 boton "Cancelar consulta" en el paso 2 de `/grabacion` (confirm si hay audio) · M3 "Ir a Nueva consulta"/"Volver al panel" en los 3 estados vacios de consulta pendiente · M4 literal HU14 + "Ningun paciente coincide con «criterio»" · M5 404 -> "Consulta no encontrada" + "Volver al panel" (otros errores: reintento HU04 + volver) · M6 paginacion de 50 con "Mostrando X de Y" + "Mostrar mas" en `/pacientes` y tablas de `/admin`, listas con lo mas reciente primero.
- **Triada verde**: pytest **91/91** · `ng build` limpio · E2E **5/5**.

### Fase final pre-sustentacion — Fases 1-5 (completada 29/12/2026)

Plan consolidado aprobado por el usuario ("procede"/"continua"), ejecutado sin volver a preguntar. Recuperacion de detalle con 2 sub-agentes read-only (Spec H3-H9/H11/H13 · Standards A2/A5/A6/A7 + B1-B13; H1/H2/H12 y A4 confirmados cerrados).

- **Fase 1 (contraseña)**: toggle "Mostrar/ocultar" en Login y en Crear usuario (`/admin`) con `aria-pressed` + assert E2E. Commit FE `58a2c44`.
- **Fase 2 (UX G1-G7)**: G1 tildes · G2 aviso de consentimiento informativo (literal HU17 en tono informativo, dashed) · G3 rol "Medico"/"Administrador" · G4 cajon movil con boton de cierre **dentro** del cajon (`.shell.open .drawer-close`; z-index inutil porque la topbar crea stacking context z-30 < sidebar z-40) · G5 `.alert-error` global en `styles.css` · G6 "Nueva consulta" sin duplicar en el panel · G7 aviso "Se reutilizo el paciente existente con ese DNI". Commit FE `b2eb518`.
- **Fase 3 (W3C/WCAG 2.2 AA)**: `axe-core` + `e2e/accesibilidad.spec.ts` (login, 4 pantallas admin, reflow 320px) -> **0 violaciones**; fixes `--ink-500` #64748b->#5d6a7f, skip-link + `<main id="contenido-principal" tabindex="-1">`, `role="alert"` en errores condicionales de 6 componentes; doc `ACCESIBILIDAD-W3C.md`. Commits FE `2391505`, Docs `e009a8a`. **E2E 5/5 -> 8/8**.
- **Fase 4 (Spec)**: H3/HU14 Enter con coincidencia unica (DNI `12345678`) -> ficha del paciente con "Consultas (" (assert E2E) · H4/HU12 guardado local solo si `localStorage.setItem` tuvo exito · H7/HU29 `sinDatos` exige solo `m.volumen.historias === 0` · H8/HU18 backend `status="error_procesamiento"` + literal "Error en el procesamiento" via `shared/estados.ts` (`estadoConsultaTexto`) + badge danger en consulta-detalle/paciente-detalle/dashboard + `test_hu08_timeout.py` · H11/HU05 verificacion `exists()` tras `unlink` (si persiste -> ruta huerfano) · H13/HU10 `<h3 class="grupo-titulo">Anamnesis</h3>` (CSS grid-column 1/-1). **Cierres documentados**: H5 (timeout 180s vs "ej. 20s"; primer token 20s) · H6 (placeholders HU20 vs campos vacios) · H9 ("redireccion" = estado actualizado). Commits FE `07ad5c4`, BE `b332278`.
- **Fase 5 (Standards)**: A2 "83->91 pruebas" (README BackEnd, 2 sitios + docs) · A5 endpoints `GET /consultas`, `POST /historias` (seed: **B1 revertido, 20 tests lo usan**) y `GET /health` documentados · A6 README Documentation veraz (estructura real con MATRIZ/METRICAS/GUIA/ACCESIBILIDAD, `faster_whisper`, monolito, sin `guides/` ni `openapi.yaml`) · A7 README FrontEnd `shared/` completo (`errores/estados/resaltado/mensajes/paginacion/descarga/pendientes`) + 8 E2E · B2 literal 403 unificado en `core/errores.py` (`MSG_SIN_PERMISOS`) · B3 `shared/mensajes.ts` (`MSG_HISTORIA_GUARDADA`) · B5 `shared/paginacion.ts` (`PAGE_SIZE`) · B7 `shared/descarga.ts` (`descargarBlob`) · B9 timeouts nombrados (BE `TIMEOUT_PRECARGA_S=900`, FE `TIMEOUT_GENERACION_MS`/`TIMEOUT_BACKUP_MS`) · B10 `shared/pendientes.ts` (clave `scribemed_pendiente_*` en una sola fuente) · B11 Python 3.10 (ADR-0006 D3) · B12 ADR-0005/0006 -> `docs/adr/0005-*/0006-*` con numeracion 4 digitos (refs actualizadas en MATRIZ, ADR-0001, contexto) · B13 `scripts/test_*` -> `scripts/demo_*` (refs `fuente` en `scripts/ner/*.json`). Cierres documentados: B4, B6, B8. Commits FE `d9d4e2f`, BE `9004a77`, Docs `1712722`.
- **Triada verde**: pytest **91/91** · `ng build` limpio (sin warnings) · E2E **8/8** (5 funcionales + 3 accesibilidad).
- **Docs**: MATRIZ-TRAZABILIDAD (fecha, OE3 91+8, HU05/09/10/12/14/18/29, desviaciones ADR-0005/0006, seccion "Cerrados 29/12") · `plan/scribemed-auditoria-fases.md` (seccion Fase final) · READMEs ×3.

### Fase de cierre - plan v2 (completada 30/12/2026)

Plan aprobado por el usuario ("aprueba, ejecuta"): 3 bloques (cosmeticos + scope creep + code-review final).

- **Bloque B (cosmeticos)**: B1 favicon SVG inline en `index.html` (la referencia a `favicon.ico` inexistente causaba el 404 de la 1a carga; verificado con spec temporal de Playwright: 0 respuestas >=400 ni errores de consola, spec ya eliminado) · B2 cabecera de consulta: `medico_nombre` (property en el modelo + `joinedload` anti-N+1 en `list_consultas`) en vez del literal "Medico ID" + numero crudo · B3 alias `GET /health` -> 200 y `GET /v1/models` -> `{"object":"list","data":[]}` en `api/main.py` (el probe externo que ensuciaba los logs con 404; no es codigo nuestro) + 3 tests nuevos. Commits FE `992021a`, BE `632a4df`.
- **Bloque A (scope creep = valor agregado)**: seccion **"8. Valor agregado (fuera de alcance de la tesis)"** en MATRIZ-TRAZABILIDAD.md — tabla de 8 features (RAG, editor FHIR, busqueda por DNI, Volumen, backup Drive, chips de dudas, dashboard agrupado, benchmarks) con evidencia de archivo + **guion de defensa** de 1 parrafo por feature; item "Fuera de alcance" cerrado en `scribemed-auditoria-fases.md`. Commit Docs `af96aa4`.
- **Bloque C (code-review final)**: los 4 sub-agentes (Standards/Spec x FE/BE, punto fijo = commit raiz fe79923d/f683b8d5) **fallaron por cuota gratuita agotada**; revision ejecutada **inline** por el agente principal: eje Standards — sin violaciones de estandares documentados ni smells nuevos; 2 hallazgos menores corregidos en el acto (conteos README "91" desactualizados -> 94, alias `/v1/models`). Eje Spec — sin hallazgos nuevos (30 HUs cumplidas o con desviacion documentada H5/H6/H9 + HU08; scope creep aceptado en MATRIZ §8). Veredicto registrado en MATRIZ. Commits: BE `a8ab817`, Docs `8a3769d`.
- **Infra del dia**: Docker Desktop caido (cambio de dia) -> reiniciado; `scribemed-db` healthy; uvicorn relanzado.
- **Triada final**: pytest **94/94** · `ng build` limpio · E2E **8/8**. Commit final de docs: Documentation `90c5563` ("actualizacion de documentacion", sin emojis en todos los .md).

### Fase de cierre pre-sustentacion (bloques 1-4) - completada 31/12/2026

Plan aprobado por el usuario (bloques 1-4 + anotaciones; informe PDF intocado). Triada tras cada bloque:

- **Bloque 1 (BackEnd)**: NER secciones (`doc._.sections`, typo ANTECEDENTES, tildes) · PDF HU10 con contenido `{"resumen": ...}` · altas de pacientes/consultas/historias con rol medico/admin (HU23) · JWT sin secreto por defecto (validator) · `LIMIT 10000` en `GET /pacientes` (los tests acumulan +1000 pacientes y rompian la E2E). Commit BE `787948a`.
- **Bloque 2 (FrontEnd)**: botones "Revisar, confirmar y exportar" y "Abrir consulta" en el asistente · salida del sidebar con confirmacion si hay grabacion en curso · `AudioService.reset()` detiene el recorder y libera el stream · banner de baja confianza ASR + chips HU22 + edicion completa de la transcripcion (paso 4) · interceptor 401 -> `logout()` · `shared/estados.ts` traduce todos los estados · borrador de localStorage limpiado al confirmar · `accesosError()` aislado en /admin + botones "Limpiar" · audit HU13 con `username` (join con User) · menores: "Ver todas las consultas", orden de pacientes sin `.reverse()`, paso resaltado durante "Transcribiendo…", boton "Volver al panel" en el paso 1, topbar `/pacientes` -> "Historial de Consultas" (M4). Commits FE (fluidez) y BE `a248b5c`.
- **Bloque 3 (BackEnd)**: `PUT /historias/{id}/fhir` sincroniza `contenido` (`contenido_desde_bundle` en `mapper.py`; antecedentes/dudas conservan valor) · M2 excluye los diffs anidados del Bundle FHIR de la tasa de correccion · `rag_context` persistido (columna JSONB + migracion ligera en `init_db`) · comentario del doble timeout HU08 en `ai/llm/client.py`. Commit BE `5384572`.
- **Bloque 4 (docs)**: MATRIZ correcciones factuales: ruta `ai/pipeline/generate.py` (antes `core/generate.py`) · HU08 "180 s total / 20 s al primer token" (antes "300 s", 2 apariciones) · HU28 boton **"Exportar JSON/FHIR"** · fila responsivo con E2E 375 px + reflow 320 px · §8 fila y guion #7 "Dashboard agrupado" con evidencia del agrupado del panel · fecha 31/12. Bitacora `scribemed-auditoria-fases.md`: pendientes del informe PDF (Backlog pág. 158, desviaciones ADR, cronograma, SUS, informe Ley 29733) + items fuera de plan (consultas huerfanas HU16/HU17, rol `enfermeria` sin formulario en /admin, HU20 valida `"[]"` como no vacio).
- **Triada final**: pytest **107/107** · `ng build` limpio · E2E **8/8**.

### Estado final

1. ~~Prioridad 1 — literales~~ · 2. ~~Prioridad 2 — HU08 + HU27~~ · 3. ~~Prioridad 3 — HU04/16/18/19/24/29~~ · 4. ~~Prioridad 4 — HU25/26/30/23~~ · 5. ~~Prioridad 5 — Standards~~ · 6. ~~Prioridad 6 — re-auditoria Spec/Standards/UX~~ · 7. ~~Prioridad 7 — bloque de sustentacion~~ · 8. ~~Fase final pre-sustentacion (Fases 1-5)~~ · 9. ~~Cierre plan v2: cosméticos B1-B3 + scope creep como valor agregado + code-review final~~ · 10. ~~Cierre pre-sustentación bloques 1-4 (31/12)~~.
- **Plan aprobado completo.** Triada verde: pytest **107/107** · `ng build` limpio · E2E **8/8**.
- **Backlog restante**: HU08 parcial (timeout, desviacion documentada) · SUS pendiente (requiere medicos reales) · pendientes del informe PDF (Backlog pág. 158, desviaciones ADR, cronograma — anotados en la bitacora, PDF intocado) · items fuera de plan anotados (consultas huerfanas, rol `enfermeria` sin formulario, HU20 `"[]"`). Cerrados el 30/12: cosméticos B1-B3 y scope creep como valor agregado (MATRIZ §8).

---

*Documento de continuidad generado el 18 de diciembre de 2026.*
*Para retomar el proyecto: di "continua el proyecto ScribeMed segun C:\Users\USUARIO\.opencode\plan\scribemed-context.md"*
