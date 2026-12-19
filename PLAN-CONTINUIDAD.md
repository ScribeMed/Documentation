# ScribeMed — Plan de Continuidad (OE5)

- **Objetivo OE5**: garantizar el soporte y mantenimiento de la implementación de la aplicación web basada en NLP
- **Fecha**: 19/12/2026 · **Revisión**: semestral o ante cambios mayores

---

## 1. Inventario del sistema

| Componente | Tecnología | Ubicación | Responsable |
|------------|-----------|-----------|-------------|
| Backend API | FastAPI + Python 3.10 | `ScribeMed/BackEnd` (uvicorn) | Líder técnico |
| Frontend | Angular 22 | `ScribeMed/FrontEnd` (ng serve/build) | Líder técnico |
| Base de datos | PostgreSQL 16 (Docker `scribemed-db`) | Volumen del contenedor | Líder técnico |
| ASR | faster-whisper (CUDA RTX 3070) | `ai_models/whisper-small` | Líder técnico |
| LLM | Qwen2.5 14B Q4_K_M (Ollama) | `S:\OllamaModels` | Líder técnico |
| RAG | ChromaDB + `knowledge.json` | `data/chromadb/` | Líder técnico |
| Backup | Google Drive API (Service Account) | `credentials/service-account.json` | Administrador |

## 2. Rutinas de mantenimiento

### Diario
- Verificar contenedor: `docker ps` → `scribemed-db (healthy)`
- Verificar API: `GET /api/v1/health` → `{"status": "ok"}`
- Los archivos de audio temporal se **borran solos** tras cada transcripción (no requiere intervención)

### Semanal
- Revisar que el backup manual a Google Drive se haya ejecutado para las consultas de la semana
- Revisar espacio en disco de `S:\OllamaModels` y del contenedor PostgreSQL

### Mensual
- **Respaldo de BD**: `docker exec scribemed-db pg_dump -U postgres scribemed > respaldo_scribemed_YYYY-MM-DD.sql`
- Revisar logs de la API (errores 5xx, fallos de transcripción)

### Trimestral
- Actualizar dependencias de seguridad: `pip install -r requirements.txt --upgrade` / `npm audit fix`
- Revisar guías MINSA nuevas → añadir documentos a `ai/rag/knowledge.json` y re-ingestar en ChromaDB
- Revisar métricas de calidad (WER, F1 del NER) si hay nuevo corpus de prueba

## 3. Respaldo de información clínica (HU30)

| Nivel | Qué | Cómo | Frecuencia |
|-------|-----|------|-----------|
| 1 | PDFs de historias clínicas | `POST /consultas/{id}/backup` → Google Drive (cifrado en tránsito TLS) | Por consulta |
| 2 | Base de datos completa | `pg_dump` a almacenamiento externo | Mensual |
| 3 | Conocimiento RAG | `knowledge.json` versionado en git | Con cada cambio |

**Política de retención**: el audio temporal nunca persiste (borrado inmediato); las historias clínicas se conservan según normativa interna de la clínica.

## 4. Monitoreo y alertas

- **Salud**: endpoint `/api/v1/health` (probe cada 5 min si hay infraestructura)
- **Modelo LLM**: si `POST /consultas/{id}/historia` devuelve 5xx, verificar `ollama ps` (modelo cargado) y VRAM disponible
- **Capacidad**: si la generación supera 120 s de forma sostenida, revisar `llm_num_ctx` y procesos concurrentes
- **Errores de transcripción**: verificar GPU/CPU fallback en logs (`ai/whisper/transcriber.py` loguea el dispositivo usado)

## 5. Respuesta a incidentes

| Incidente | Acción inmediata | Recuperación |
|-----------|------------------|--------------|
| API caída | Reiniciar uvicorn | Verificar `/health` y login |
| PostgreSQL caída | `docker start scribemed-db` | Verificar `healthy`; restaurar `pg_dump` si hay corrupción |
| Ollama caído | Iniciar Ollama | Historia falla pero el resto (grabación, NER, PDF) sigue funcionando |
| GPU no disponible | faster-whisper usa fallback CPU (más lento) | Revisar driver NVIDIA |
| Fallo de Drive | Endpoint responde 503 con instrucciones | Revisar `credentials/service-account.json` y `GOOGLE_DRIVE_FOLDER_ID` |
| Pérdida de datos | — | Restaurar desde nivel 2 (pg_dump) + Drive (nivel 1) |

## 6. Roles de soporte

| Rol | Responsabilidad |
|-----|-----------------|
| Administrador | Usuarios/roles (`admin` sembrado en BD), políticas de retención, credenciales Drive |
| Médico | Validación clínica de historias generadas por IA (obligatorio antes de confirmar) |
| Líder técnico | Despliegue, actualizaciones, respaldos, incidentes |

## 7. Cambios al modelo de IA

1. Cambiar `QWEN_MODEL_PATH` en `.env` y reiniciar Ollama + API
2. Medir con `scripts/bench_llm.py` y `scripts/bench_ctx.py` antes de producción
3. Actualizar few-shot/examples en `ai/rag/knowledge.json` si cambia la práctica clínica
4. Los prompts viven en `ai/pipeline/generate.py` — cualquier cambio requiere re-ejecutar `pytest tests/unit`

## 8. Criterios de continuidad

- [ ] API responde `/health` en < 1 s
- [ ] Último respaldo de BD con < 30 días
- [ ] Drive sin errores en la última semana
- [ ] `pytest tests/unit` en verde tras cada actualización
- [ ] Credenciales rotadas si hubo salida de personal
