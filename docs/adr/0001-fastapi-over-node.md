# ADR-0001: FastAPI sobre Node.js como backend único

**Estado:** Aceptado
**Fecha:** 18 de diciembre de 2026

## Contexto

La tesis original especifica una arquitectura de dos lenguajes: Node.js como API Gateway y Python para los microservicios de IA. Esto implica dos lenguajes, dos ecosistemas de dependencias y dos curvas de mantenimiento para un proyecto de tesis con un equipo pequeño.

## Decisión

Usar **Python FastAPI como backend único**. Los módulos de IA (Whisper, MedSpacy, Qwen2.5) viven en el mismo proceso como paquetes Python (`BackEnd/ai/`), sin salto de red — ver ADR-0006 D2.

## Consecuencias

- ✅ Un solo lenguaje para todo el backend
- ✅ FastAPI tiene async nativo (importante para operaciones de IA de larga duración)
- ✅ Mejor ecosistema de IA en Python (spaCy, faster-whisper, chromadb)
- ✅ Auto-documentación OpenAPI incluida
- ❌ Menos ecosistema de librerías web que Node.js
