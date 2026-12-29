# ADR-0005: Pipeline de IA para generación de historia clínica (RAG + Qwen2.5 + FHIR)

- **Estado**: Aceptado
- **Fecha**: 19/12/2026 (Sprint 4)
- **Decisores**: Alejandro Espinoza, Kevin Jave (Tesis UPC)

## Contexto

La tesis requiere transformar la transcripción de una consulta ambulatoria en una historia clínica estructurada, cumpliendo:
1. Salida **en español** con terminología médica peruana (MINSA)
2. Interoperabilidad con **FHIR R4** (5 recursos: Patient, Condition, MedicationRequest, Observation, AllergyIntolerance)
3. **Privacidad**: el audio y los datos clínicos no pueden salir del equipo (la tesis define despliegue **100% On-Premise**; el backup híbrido en la nube es una adición de este proyecto, ver ADR-0004)
4. Hardware disponible: **RTX 3070 de 8 GB**, 32 GB RAM

Se evaluaron 9 modelos (ver benchmark `scripts/bench_llm.py`): Qwen2.5-14B Q4_K_M, Llama 3.1-8B, Mistral, Phi-3, entre otros.

## Decisión

Pipeline de 4 etapas en `BackEnd/ai/`:

```
Transcripción (Whisper) ──► NER (medspacy) ──► RAG (ChromaDB) ──► Qwen2.5 14B ──► FHIR R4 Mapper
```

1. **NER** (`ai/ner/extractor.py`): spaCy `es_core_news_sm` + medspacy TargetMatcher/Sectionizer con ~140 términos médicos en español (síntomas, condiciones, medicamentos, alergias). Enriquece el contexto enviado al LLM.
2. **RAG** (`ai/rag/store.py` + `knowledge.json`): ChromaDB persistente con 3 ejemplos few-shot + 5 guías MINSA. Top-3 por similitud de coseno.
3. **LLM** (`ai/llm/client.py`): Ollama `/api/chat` con `qwen2.5:14b-instruct-q4_K_M`, `format=json` para salida estricta, prompt anti-alucinación (solo usa datos de la transcripción + fuentes RAG).
4. **Mapper** (`ai/fhir/mapper.py`): modelo pydantic `HistoriaClinica` → Bundle FHIR R4 con las 5 validaciones de integridad referencial.

## Parámetros medidos (benchmark `scripts/bench_ctx.py`)

| `num_ctx` | Velocidad | Observación |
|-----------|-----------|-------------|
| 32768 | 5.9 tok/s | demasiado lento |
| **8192** ← elegido | **9.0 tok/s** | balance velocidad/contexto |
| 4096 | 10.2 sin ventaja | truncaría guías RAG |

- `keep_alive: "30m"` → evita recargar 8.4 GB entre consultas (la primera carga tarda ~154 s)
- Precarga en background (Thread en el lifespan de FastAPI)
- Transcripciones se truncan a 28 000 chars
- Reparto medido: ~41% CPU / 59% GPU (VRAM llena: 7933/8192 MB)

## Consecuencias

### Positivas
- Totalmente **offline**: ningún dato clínico sale del equipo (cumple ética y LGPD/Ley 29733)
- Salida JSON validada por pydantic → sin parseos frágiles
- Historia en 22.5 s en pruebas reales (con modelo precargado)
- Bundle FHIR verificable con tests unitarios (7 tests en `tests/unit/test_fhir.py` + tests de señales HU22)

### Negativas / riesgos
- Calidad limitada por cuantización Q4 del modelo de 14B (aceptable para borrador con revisión humana obligatoria)
- VRAM justa: 14B Q4 (~8 GB) ocupa casi toda la RTX 3070 8 GB
- La generación exige revisión profesional: el PDF lo indica explícitamente

## Alternativas consideradas

- **Llama 3.1 8B** (tesis original): menor calidad en español médico descartado en benchmark
- **API en la nube (GPT/Claude)**: incumple el requisito de privacidad de la tesis
- **Sin RAG**: alucinaba dosis y guías; con RAG el recall de fuentes subió a 0.69–0.73 en similitud
