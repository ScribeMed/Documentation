# ADR-0003: PostgreSQL con JSONB para datos FHIR

**Estado:** Aceptado
**Fecha:** 18 de diciembre de 2026

## Contexto

Los recursos FHIR son documentos JSON anidados. MongoDB es JSON nativo, lo que plantea la pregunta de por qué no usarlo. La tesis especifica PostgreSQL.

## Decisión

Usar **PostgreSQL con columna JSONB** para almacenar los recursos FHIR, junto con tablas relacionales para entidades principales (paciente, consulta, historia).

## Consecuencias

- ✅ JSONB almacena FHIR eficientemente con índices GIN
- ✅ Integridad transaccional (las historias clínicas no se pierden)
- ✅ Relaciones entre tablas (paciente → consultas → historias)
- ✅ Maduro, bien documentado, gran comunidad
- ❌ Menos flexible que MongoDB para esquemas cambiantes
