# ScribeMed - Plan Completo del Proyecto

## Trabajo de Investigacion
**Titulo:** Aplicacion web basada en procesamiento de lenguaje natural para la captura y estructuracion de informacion medica durante consultas ambulatorias en Lima

**Autores:** Jave Chang, Alejandro Manuel / Espinoza Aldaba, Kevin Arnold
**Asesor:** Castaneda Vargas, Pedro Segundo
**Universidad:** UPC - Ing. de Software y Sistemas de Informacion
**Fecha:** Julio 2026

---

## 1. Decisiones de Arquitectura

### 1.1 Stack Tecnologico

| Componente | Tecnologia | Justificacion |
|------------|------------|---------------|
| **Frontend** | Angular | TypeScript tipado, ReactiveForms para FHIR, ecosistema enterprise |
| **Backend** | Python FastAPI | Async nativo, un solo lenguaje, mejor ecosistema IA |
| **Base de datos** | PostgreSQL + JSONB | JSON nativo para FHIR, integridad transaccional |
| **Modelo LLM** | Qwen2.5 14B + RAG | Mejor espanol, cabe en RTX 4060 (8GB), RAG reduce alucinaciones |
| **ASR (voz)** | Whisper.cpp | Optimizado para CPU/GPU, local (privacidad), mas rapido |
| **NER (entidades)** | MedSpacy | Especializado en texto clinico |
| **Vector store** | ChromaDB | Para RAG con base de conocimiento medico |
| **Despliegue** | Hibrido | IA local + backup cloud cifrado |
| **Contenedores** | Docker | Aislamiento, reproducibilidad, coherencia con tesis |
| **Autenticacion** | JWT + roles | Simple, estandar, sin dependencias externas |
| **Exportacion PDF** | ReportLab | Generacion en backend, plantillas medicas |
| **Backup** | Google Drive API | Service Account, solo PDFs finales |

### 1.2 Pipeline de IA

```
1. Audio (.wav/.mp3)
2. Whisper.cpp (ASR)        -> Transcripcion en espanol
3. MedSpacy (NER)           -> Extrae: sintomas, farmacos, diagnostico, alergias
4. Qwen2.5 14B + RAG        -> Recupera contexto de ChromaDB (guias MINSA, SNOMED)
                             -> Genera JSON FHIR
5. Validacion de reglas     -> JSON valido, campos obligatorios, codigos SNOMED CT
6. PostgreSQL               -> Almacenamiento
7. ReportLab                -> PDF
8. Google Drive             -> Backup
```

### 1.3 Recursos FHIR Implementados

| Recurso | Descripcion | Campos principales |
|---------|-------------|-------------------|
| `Patient` | Datos del paciente | ID, nombre, fecha nacimiento, sexo, DNI |
| `Condition` | Diagnosticos | Codigo CIE-11, descripcion, fecha inicio |
| `MedicationRequest` | Prescripciones | Medicamento, dosis, frecuencia, duracion |
| `Observation` | Signos vitales/estudios | Tipo, valor, unidad, fecha |
| `AllergyIntolerance` | Alergias | Alergeno, reaccion, severidad |

---

## 2. Estructura de Repositorios

### 2.1 Organizacion GitHub

```
github.com/ScribeMed/
+-- FrontEnd/          -> Angular
+-- BackEnd/           -> FastAPI + microservicios IA
+-- Documentation/     -> GLOSSARY, ADRs, guias
```

### 2.2 Estrategia Git

- **Flujo:** GitHub Flow + develop
- **Ramas:** `main` (produccion), `develop` (integracion), `feature/nombre`
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- **Merge:** Pull Request obligatorio

---

## 3. Estructura de Carpetas

### 3.1 FrontEnd (Angular)

```
FrontEnd/
+-- src/
|   +-- app/
|   |   +-- components/    (login, dashboard, consulta, grabacion, transcripcion, edicion-historia, historial)
|   |   +-- services/      (auth, audio, consulta, fhir)
|   |   +-- models/        (patient, condition, fhir-resources)
|   |   +-- guards/        (auth.guard.ts)
|   +-- assets/
|   +-- environments/
+-- angular.json
+-- package.json
+-- tsconfig.json
```

### 3.2 BackEnd (FastAPI + IA)

```
BackEnd/
+-- api/                    # Endpoints principales
|   +-- main.py
|   +-- routers/            (auth, pacientes, consultas, historias)
|   +-- dependencies.py
+-- ai/                     # Microservicios IA
|   +-- whisper/            (main.py, transcriber.py)
|   +-- ner/                (main.py, extractor.py)
|   +-- llm/                (main.py, generator.py, rag/)
+-- models/                 # SQLAlchemy (patient, consulta, historia)
+-- core/                   # config.py, security.py, database.py
+-- tests/                  # unit/, integration/, e2e/
+-- scripts/                # setup.sh, seed_data.py, download_models.sh
+-- docker/                 # Dockerfile, docker-compose.yml, .dockerignore
+-- requirements.txt
+-- .env.example
+-- README.md
```

### 3.3 Documentation

```
Documentation/
+-- README.md
+-- GLOSSARY.md
+-- docs/adr/               (0001-fastapi-over-node, 0002-qwen25-over-llama3, 0003-postgres-jsonb-for-fhir, 0004-hybrid-deployment)
+-- guides/                 (usuario.md, desarrollo.md, despliegue.md)
+-- api/openapi.yaml
```

---

## 4. Cronograma - 6 Sprints (12 semanas)

### Sprint 1: Setup + Auth + Estructura DB (Semanas 1-2)
- Inicializar repos, estructura, README
- Python 3.11+, Node 18+, PostgreSQL 15+, Docker basico
- FastAPI base + health endpoint
- Modelos SQLAlchemy (Patient, Consulta, Historia)
- Auth JWT con roles (admin, medico, enfermeria)
- Angular setup con guard de auth
- GLOSSARY.md inicial

**Entregable:** Login funcional + estructura de DB creada

### Sprint 2: Grabacion Audio + Whisper.cpp (Semanas 3-4)
- MediaRecorder en Angular (pausa/reanudacion)
- Endpoint POST /api/audio
- faster-whisper, modelo small
- Endpoint POST /api/transcribir
- UI de grabacion con indicador de estado
- Eliminacion de audio temporal tras transcribir

**Entregable:** Medico graba consulta -> obtiene transcripcion

### Sprint 3: MedSpacy (NER) + Pipeline (Semanas 5-6)
- spaCy + scispaCy + modelo en espanol
- Endpoint POST /api/extraer-entidades
- Pipeline secuencial Whisper -> MedSpacy
- Resaltado de entidades en UI
- Manejo de errores (0 entidades)

**Entregable:** Transcripcion -> entidades clinicas resaltadas

### Sprint 4: Qwen2.5 + RAG + FHIR (Semanas 7-8)
- Ollama + Qwen2.5 (ya descargado)
- ChromaDB: indexar guias MINSA, SNOMED CT, CIE-11
- Pipeline RAG: recuperar contexto -> prompt -> Qwen2.5
- Generacion JSON FHIR (5 recursos)
- Validacion de formato
- UI de edicion de secciones

**Entregable:** Transcripcion -> historia clinica FHIR editable

### Sprint 5: Frontend Angular Completo (Semanas 9-10)
- Dashboard con consultas pendientes
- Flujo completo: registrar -> grabar -> revisar -> guardar
- Historial de pacientes
- Formularios reactivos con validacion FHIR
- Modo confianza (verde/amarillo/rojo) + boton "Aceptar todo"
- Responsive para tablet/laptop

**Entregable:** Aplicacion Angular completa

### Sprint 6: PDF + Google Drive + Testing E2E (Semanas 11-12)
- ReportLab con plantilla medica
- Google Drive OAuth + backup automatico
- Exportacion JSON/FHIR
- Tests E2E con Playwright (flujo grabar -> guardar)
- Cobertura > 70% en logica de negocio
- Documentacion completa (README, guias, ADRs)
- docker-compose up funcionando
- Demo para sustentacion

**Entregable:** Prototipo funcional completo

---

## 5. Variables de Entorno (.env.example)

```bash
# === BASE DE DATOS ===
DATABASE_URL=postgresql://user:password@localhost:5432/scribemed

# === AUTENTICACION ===
JWT_SECRET=tu-secreto-super-seguro-aqui
JWT_ALGORITHM=HS256
JWT_EXPIRATION_MINUTES=480

# === MODELOS DE IA ===
WHISPER_MODEL_PATH=./models/whisper-small
QWEN_MODEL_PATH=qwen2.5:14b-instruct-q4_K_M
OLLAMA_HOST=http://localhost:11434

# === RAG / CHROMADB ===
CHROMADB_PATH=./data/chromadb
RAG_TOP_K=3

# === GOOGLE DRIVE (BACKUP) ===
GOOGLE_CREDENTIALS_FILE=./credentials/service-account.json
GOOGLE_DRIVE_FOLDER_ID=tu-folder-id

# === CONFIGURACION GENERAL ===
ENVIRONMENT=development
DEBUG=true
API_PREFIX=/api/v1
CORS_ORIGINS=http://localhost:4200
```

---

## 6. GLOSSARY.md (Inicial)

### Terminos Medicos
| Termino | Definicion |
|---------|------------|
| **Anamnesis** | Historia clinica del paciente, recogida mediante interrogatorio |
| **Diagnostico** | Identificacion de la enfermedad o condicion del paciente |
| **Tratamiento** | Conjunto de intervenciones medicas prescritas |
| **Alergia** | Reaccion de hipersensibilidad del organismo a una sustancia |
| **Consulta ambulatoria** | Atencion medica sin internacion del paciente |
| **Triaje** | Clasificacion de pacientes por prioridad de atencion |
| **Signos vitales** | Temperatura, pulso, presion, respiracion |
| **Prescripcion** | Orden medica de administracion de medicamentos |

### Terminos Tecnicos
| Termino | Definicion |
|---------|------------|
| **FHIR** | Fast Healthcare Interoperability Resources - estandar HL7 |
| **NER** | Named Entity Recognition - reconocimiento de entidades nombradas |
| **ASR** | Automatic Speech Recognition - reconocimiento automatico de voz |
| **LLM** | Large Language Model - modelo de lenguaje de gran escala |
| **RAG** | Retrieval-Augmented Generation - generacion aumentada por recuperacion |
| **NLP** | Natural Language Processing - procesamiento de lenguaje natural |
| **EHR** | Electronic Health Record - historia clinica electronica |
| **SNOMED CT** | Sistema de terminologia clinica estandarizado |
| **CIE-11** | Clasificacion Internacional de Enfermedades, 11a revision |

### Terminos del Proyecto
| Termino | Definicion |
|---------|------------|
| **ScribeMed** | Nombre del proyecto: asistente clinico inteligente |
| **Historia clinica estructurada** | Documento medico en formato FHIR generado por IA |
| **Pipeline de IA** | Secuencia: Whisper -> MedSpacy -> Qwen2.5 |
| **On-Premise** | Despliegue en infraestructura local de la clinica |

---

## 7. ADRs Iniciales

### ADR-0001: FastAPI sobre Node.js
**Estado:** Aceptado
**Contexto:** La tesis especifica Node.js + Python (2 lenguajes, 2 ecosistemas).
**Decision:** Python FastAPI como backend unico.
**Consecuencias:** Un solo lenguaje, async nativo, mejor ecosistema IA, auto-documentacion OpenAPI. Menos librerias web que Node.js.

### ADR-0002: Qwen2.5 sobre Llama 3
**Estado:** Aceptado
**Contexto:** La tesis especifica Llama 3, pero para espanol y datos medicos hay mejores opciones.
**Decision:** Qwen2.5 14B con cuantizacion Q4_K_M.
**Consecuencias:** Mejor espanol (8.5/10 vs 7/10), mas parametros (14B vs 8B), cabe en RTX 4060. Menos popular que Llama 3.

### ADR-0003: PostgreSQL + JSONB para FHIR
**Estado:** Aceptado
**Contexto:** FHIR es JSON; MongoDB es JSON nativo.
**Decision:** PostgreSQL con columna JSONB.
**Consecuencias:** JSONB eficiente con indices, integridad transaccional, relaciones tabulares. Menos flexible que MongoDB.

### ADR-0004: Despliegue Hibrido
**Estado:** Aceptado
**Contexto:** La tesis dice 100% On-Premise, pero sin backup hay riesgo de perdida.
**Decision:** IA y datos sensibles en local, backup cifrado en cloud.
**Consecuencias:** Privacidad, respaldo automatico, funciona sin internet. Complejidad de configurar backup.

---

## 8. Dependencias por Sprint

**Sprint 1:** fastapi, uvicorn, sqlalchemy, psycopg2-binary, pyjwt, passlib, python-dotenv, pydantic, python-multipart
**Sprint 2:** faster-whisper
**Sprint 3:** spacy, scispacy, medspacy
**Sprint 4:** chromadb, ollama
**Sprint 6:** reportlab, google-api-python-client, google-auth

---

## 9. Metricas de Exito

| Metrica | Objetivo | Como se mide |
|---------|----------|--------------|
| **WER (transcripcion)** | < 15% | Word Error Rate con audio de prueba |
| **F1-score (NER)** | > 85% | Comparacion con anotacion manual |
| **Tiempo procesamiento** | < 30 segundos | Audio de 5 min -> historia clinica |
| **Satisfaccion SUS** | > 70 | System Usability Scale con 5+ medicos |
| **Tasa correccion medica** | < 30% | Campos editados / total campos |
| **Cobertura tests** | > 70% | pytest --cov |

---

## 10. Riesgos Identificados

| ID | Riesgo | Probabilidad | Impacto | Mitigacion |
|----|--------|--------------|---------|------------|
| R01 | Whisper baja precision en espanol peruano | Media | Alto | Fine-tuning, revision manual |
| R02 | Qwen2.5 alucina en terminologia medica | Media | Alto | RAG + validacion de reglas |
| R03 | Rendimiento lento en PC modesta | Media | Medio | Whisper.cpp, cuantizacion Q4 |
| R04 | Medicos rechazan el sistema | Baja | Alto | Capacitacion, UI intuitiva |
| R05 | Incumplimiento Ley 29733 | Baja | Critico | On-Premise, cifrado, auditoria |
| R06 | Integracion Google Drive falla | Baja | Bajo | Reintentos, logging |
| R07 | Dependencias IA cambian de version | Media | Medio | Pin versions, Docker |

---

## 11. Proximos Pasos Inmediatos

1. Clonar repos localmente
2. Crear estructura de carpetas en BackEnd
3. Inicializar Angular en FrontEnd
4. Configurar docker-compose con PostgreSQL
5. Crear GLOSSARY.md en Documentation
6. Empezar Sprint 1

---

*Plan generado el 18 de diciembre de 2026*
*Basado en: Tesis UPC + Grilling Session (24 decisiones)*
