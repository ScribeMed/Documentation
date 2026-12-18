# ScribeMed - Contexto de Proyecto (Documento de Continuidad)

> **Proposito:** Este documento permite retomar el proyecto ScribeMed desde cualquier sesion nueva de OpenCode.
> **Ultima actualizacion:** 18 de diciembre de 2026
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
| Modelo LLM | **Qwen2.5 14B (Q4_K_M) + RAG** | Cambio respecto a la tesis (Llama 3); mejor espanol, mas parametros, cabe en RTX 4060 |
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
8. **Este documento de contexto** creado

---

## 5. Estado del Entorno (maquina del usuario)

### Hardware
- GPU: NVIDIA RTX 4060 (8 GB VRAM)
- RAM: 32 GB
- CPU: Ryzen 7 / Intel i7
- SO: Windows (PowerShell), usuario `C:\Users\USUARIO`

### Ollama / Modelos
- Variable de entorno `OLLAMA_MODELS=S:\OllamaModels` (modelos en disco S:)
- Modelos instalados:
  - **`qwen2.5:14b-instruct-q4_K_M`** (9 GB) - EL ELEGIDO para el proyecto (general, espanol)
  - `qwen2.5-coder:14b` (9 GB) - solo codigo, NO usar para el proyecto
  - `qwen2.5-coder:7b` y `qwen2.5-coder:7b-128k` (4.7 GB c/u) - solo codigo
- Ollama corre en `http://localhost:11434`

### Documentos y rutas clave
- Tesis: `C:\Users\USUARIO\OneDrive\Escritorio\TDP\TI_Jave_Alejandro_Espinoza_Kevin.docx`
- Texto extraido de la tesis: `C:\Users\USUARIO\.local\share\opencode\shell\c68a783a73d6e40531e9a94240b95498d6fba007\sh_28a909fa4001Ys6G2yKbSTgia1.out`
- Plan del proyecto: `C:\Users\USUARIO\.opencode\plan\scribemed-project-plan.md`
- Este documento: `C:\Users\USUARIO\.opencode\plan\scribemed-context.md`
- Skills instaladas: `C:\Users\USUARIO\.opencode\skill\`

### Repositorios GitHub
- Los 3 repos de github.com/ScribeMed estan **vacia** (sin commits) - verificado el 18/12/2026
- Todavia NO se han clonado localmente

---

## 6. Trabajo Pendiente (proximos pasos)

1. Clonar los 3 repos de ScribeMed localmente
2. Crear estructura de carpetas del BackEnd (api/, ai/, models/, core/, tests/, scripts/, docker/)
3. Inicializar proyecto Angular en FrontEnd
4. Configurar docker-compose con PostgreSQL
5. Crear GLOSSARY.md y ADRs en Documentation
6. Ejecutar Sprint 1 (setup + auth JWT + modelos SQLAlchemy)
7. Nota: al salir de modo plan, considerar copiar este documento y el plan al repo Documentation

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

*Documento de continuidad generado el 18 de diciembre de 2026.*
*Para retomar el proyecto: di "continua el proyecto ScribeMed segun C:\Users\USUARIO\.opencode\plan\scribemed-context.md"*
