# ADR-0006: Desviaciones respecto a la arquitectura de la tesis

- **Estado**: Aceptado
- **Fecha**: 19/12/2026 (cierre de proyecto)
- **Decisores**: Alejandro Espinoza, Kevin Jave (Tesis UPC)

## Contexto

La tesis (Figura 6, "Arquitectura Lógica") especifica: API Gateway en **Node.js**, módulos de IA como **microservicios Python** independientes (ASR, NER, LLM), y todo el sistema orquestado con **Docker** en un entorno On-Premise. Durante la implementación se tomaron decisiones que se apartan de ese diseño. Este ADR documenta las desviaciones para trazabilidad en la sustentación.

## Decisiones y justificación

### D1. API Gateway Node.js → FastAPI (Python) único

**Decisión**: un solo backend en FastAPI que hace de API Gateway y orquesta los módulos de IA.

**Justificación**:
- El pipeline IA (Whisper, medspacy, ChromaDB, cliente Ollama) es 100% Python; con Node.js habría que duplicar contratos de datos entre dos lenguajes o agregar una capa de traducción
- Pydantic ofrece validación de entrada/salida y generación automática de OpenAPI (Swagger) sin código extra
- Menos superficie de despliegue: un proceso, un `requirements.txt`, un conjunto de tests

**Consecuencias**: se pierde el aislamiento de lenguaje del "API Gateway" de la figura; la comunicación interna frontend↔backend sigue siendo **HTTP/REST** (igual que la tesis). Los módulos de IA conservan sus interfaces independientes (`ai/whisper`, `ai/ner`, `ai/llm`, `ai/rag`, `ai/fhir`), de modo que extraerlos a microservicios después es viable.

### D2. Microservicios Python → monolito modular (`ai/`)

**Decisión**: los tres módulos de IA viven como paquetes dentro del mismo proceso (`BackEnd/ai/`), no como servicios desplegados por separado.

**Justificación**:
- En el hardware objetivo (una PC de consultorio con RTX 3070), tres procesos Python duplicarían ~2–3 GB de RAM por el runtime de spaCy/torch sin beneficio de escalado
- Los módulos ya están desacoplados por interfaz pura (funciones sin estado compartido), que es el contrato que tendrían si fueran microservicios
- La tesis pide "arquitectura basada en microservicios" a nivel de **diseño lógico**; el diseño por capas y la separación de responsabilidades se mantienen

**Consecuencias**: no hay escalado independiente ni tolerancia a fallos por servicio (si el proceso cae, cae todo). Aceptable para un usuario concurrente; documentado como mejora futura.

### D3. Docker parcial

**Decisión**: solo PostgreSQL corre en contenedor (`docker-compose.yml` con `scribemed-db`); API, Angular y Ollama corren como procesos del host.

**Justificación**:
- Whisper con CUDA en Windows dentro de contenedor requiere WSL2 + nvidia-container-toolkit, fricción alta y sin valor para la demostración
- Ollama ya gestiona sus propios modelos en `S:\OllamaModels`
- El requisito de privacidad de la tesis (On-Premise) se cumple igual: todo corre en la máquina local

**Consecuencias**: la instalación en otra máquina requiere seguir la guía manual (Docker Desktop + Python 3.10 + Node + Ollama). El directorio `docker/` queda preparado para containerizar la API en el futuro.

### D4. Llama 3 → Qwen2.5 14B (ya documentado)

Ver **ADR-0005**: cambio justificado con benchmark de 9 modelos; en español médico Qwen2.5 superó a Llama 3.1-8B en calidad y velocidad.

## Conformidad conservada

- ✅ Comunicación **HTTP/REST** frontend ↔ backend
- ✅ JSON estructurado bajo **HL7/FHIR R4** (Bundle real con 5 recursos)
- ✅ **On-Premise**: ningún dato clínico sale del equipo
- ✅ Integración **OAuth 2.0 Service Account** con Google Drive
- ✅ Metodología **SCRUM** con sprints e incrementos funcionales
