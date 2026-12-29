# ScribeMed - Documentation

Repositorio de documentación del proyecto **ScribeMed**: aplicación web basada en procesamiento de lenguaje natural (NLP) para la captura y estructuración de información médica durante consultas ambulatorias en Lima.

Proyecto de tesis de bachillerato — Universidad Peruana de Ciencias Aplicadas (UPC).

## Estructura

```
Documentation/
├── README.md               # Este archivo
├── GLOSSARY.md             # Glosario: términos médicos, técnicos y del proyecto
├── MATRIZ-TRAZABILIDAD.md  # Matriz HU ↔ código ↔ evidencia (30 HU)
├── METRICAS.md             # Métricas de la tesis (Tabla 10, objetivos)
├── GUIA-USUARIO.md         # Guía de usuario paso a paso
├── PLAN-CONTINUIDAD.md     # Entregable OE5: continuidad del proyecto
├── ACCESIBILIDAD-W3C.md    # Checklist WCAG 2.2 AA con evidencia axe-core
├── docs/
│   └── adr/                # ADR-0001 … ADR-0006 (decisiones de arquitectura)
└── plan/
    ├── scribemed-project-plan.md      # Plan completo del proyecto (6 sprints)
    ├── scribemed-context.md           # Documento de continuidad de contexto
    └── scribemed-auditoria-fases.md   # Registro de auditorías por fases
```

## Enlaces rápidos

| Documento | Descripción |
|-----------|-------------|
| [GLOSSARY.md](GLOSSARY.md) | Términos médicos, técnicos y del proyecto |
| [MATRIZ-TRAZABILIDAD.md](MATRIZ-TRAZABILIDAD.md) | Trazabilidad HU ↔ código ↔ evidencia |
| [METRICAS.md](METRICAS.md) | Métricas de la tesis y su instrumentación |
| [GUIA-USUARIO.md](GUIA-USUARIO.md) | Guía de usuario con flujo paso a paso |
| [ACCESIBILIDAD-W3C.md](ACCESIBILIDAD-W3C.md) | Auditoría WCAG 2.2 AA (axe-core) |
| [Plan del proyecto](plan/scribemed-project-plan.md) | Stack, cronograma, métricas y riesgos |
| [Contexto de continuidad](plan/scribemed-context.md) | Estado del proyecto y decisiones tomadas |
| [ADRs](docs/adr/) | Decisiones de arquitectura registradas |

## Stack tecnológico

- **Frontend:** Angular
- **Backend:** Python FastAPI (único backend, monolito modular — ADR-0006)
- **Base de datos:** PostgreSQL + JSONB
- **IA:** faster-whisper (ASR) → MedSpacy (NER) → Qwen2.5 14B + RAG (ChromaDB)
- **Despliegue:** Híbrido (IA local + backup en cloud), Docker parcial
- **Auth:** JWT con roles

## Repositorios

- [ScribeMed/FrontEnd](https://github.com/ScribeMed/FrontEnd) — Angular
- [ScribeMed/BackEnd](https://github.com/ScribeMed/BackEnd) — FastAPI + módulos de IA
- [ScribeMed/Documentation](https://github.com/ScribeMed/Documentation) — Este repositorio

## Estrategia Git

- **Flujo:** GitHub Flow + `develop`
- **Ramas:** `main` (producción), `develop` (integración), `feature/nombre`
- **Commits:** Conventional Commits (`feat:`, `fix:`, `docs:`, etc.)
- **Merge:** Pull Request obligatorio
