# ADR-0002: Qwen2.5 14B sobre Llama 3 como LLM

**Estado:** Aceptado
**Fecha:** 18 de diciembre de 2026

## Contexto

La tesis original especifica Llama 3. Sin embargo, el requisito principal es procesar texto médico en **español peruano** y estructurarlo en formato FHIR, ejecutándose en local (privacidad) en una PC con RTX 3070 (8 GB VRAM).

Evaluación comparativa de 9 modelos:

| Modelo | VRAM | Español | Médico | ¿Cabe en RTX 3070? |
|--------|------|---------|--------|---------------------|
| Llama 3.1 8B | ~5 GB | 7/10 | 5/10 | Sí |
| **Qwen2.5 14B (Q4_K_M)** | ~6-9 GB | **8.5/10** | **7/10** | **Sí** |
| Llama 3.1 70B | ~40 GB | 9/10 | 7/10 | No |

## Decisión

Usar **Qwen2.5 14B-Instruct con cuantización Q4_K_M** vía Ollama (`qwen2.5:14b-instruct-q4_K_M`), combinado con **RAG** (ChromaDB + guías clínicas) para reducir alucinaciones.

## Consecuencias

- ✅ Mejor rendimiento en español que Llama 3.1 8B
- ✅ Más parámetros = mejor razonamiento (14B vs 8B)
- ✅ Cabe en RTX 3070 con cuantización
- ✅ RAG reduce alucinaciones en terminología médica
- ❌ Menos popular que Llama 3 (menos tutoriales/comunidad)
