# ADR-0004: Despliegue híbrido (IA local + backup cifrado en cloud)

**Estado:** Aceptado
**Fecha:** 18 de diciembre de 2026

## Contexto

La tesis especifica un despliegue 100% On-Premise por privacidad (Ley N° 29733 de Protección de Datos Personales). Sin embargo, sin backup externo existe riesgo de pérdida total de datos (falla de disco, desastre físico).

## Decisión

- **IA y datos sensibles en local** (On-Premise): Whisper, Qwen2.5, base de datos PostgreSQL
- **Backup en cloud**: exportación de PDFs a Google Drive vía Service Account (TLS en tránsito; el cifrado previo de los PDFs **no está implementado** y queda como mejora futura — ver Consecuencias)

## Consecuencias

- ✅ Privacidad: los datos médicos crudos no salen de la clínica
- ✅ Respaldo automático contra pérdida de datos
- ✅ Funciona sin internet para la operación diaria
- ❌ Complejidad adicional de configurar el backup
- ❌ Google Drive recibe los PDFs exportados **sin cifrado previo** (solo TLS en tránsito; se recomienda cifrado previo como mejora)
