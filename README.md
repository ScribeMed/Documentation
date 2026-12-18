# ScribeMed - Documentation

Repositorio de documentación del proyecto **ScribeMed**: aplicación web basada en procesamiento de lenguaje natural (NLP) para la captura y estructuración de información médica durante consultas ambulatorias en Lima.

Proyecto de tesis de bachillerato — Universidad Peruana de Ciencias Aplicadas (UPC).

## Estructura

```
Documentation/
├── README.md               # Este archivo
├── GLOSSARY.md             # Glosario: términos médicos, técnicos y del proyecto
├── docs/
│   └── adr/                # Architecture Decision Records (decisiones de arquitectura)
├── guides/                 # Guías de usuario, desarrollo y despliegue
├── api/
│   └── openapi.yaml        # Documentación de la API (generada por FastAPI)
└── plan/
    ├── scribemed-project-plan.md   # Plan completo del proyecto (6 sprints)
    └── scribemed-context.md        # Documento de continuidad de contexto
```

## Enlaces rápidos

| Documento | Descripción |
|-----------|-------------|
| [GLOSSARY.md](GLOSSARY.md) | Términos médicos, técnicos y del proyecto |
| [Plan del proyecto](plan/scribemed-project-plan.md) | Stack, cronograma, métricas y riesgos |
| [Contexto de continuidad](plan/scribemed-context.md) | Estado del proyecto y decisiones tomadas |
| [ADRs](docs/adr/) | Decisiones de arquitectura registradas |

## Stack tecnológico

- **Frontend:** Angular
- **Backend:** Python FastAPI (único backend)
- **Base de datos:** PostgreSQL + JSONB
- **IA:** Whisper.cpp (ASR) → MedSpacy (NER) → Qwen2.5 14B + RAG (ChromaDB)
- **Despliegue:** Híbrido (IA local + backup cifrado en cloud), Docker
- **Auth:** JWT con roles

## Repositorios

- [ScribeMed/FrontEnd](https://github.com/ScribeMed/FrontEnd) — Angular
- [ScribeMed/BackEnd](https://github.com/ScribeMed/BackEnd) — FastAPI + microservicios de IA
- [ScribeMed/Documentation](https://github.com/ScribeMed/Documentation) — Este repositorio

## Estrategia Git

- **Flujo:** GitHub Flow + `develop`
- **Ramas:** `main` (producción), `develop` (integración), `feature/nombre`
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- **Merge:** Pull Request obligatorio
