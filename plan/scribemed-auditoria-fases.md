# Plan de fases - Auditoria ScribeMed (Fases A-D)

> Origen: auditoria pedida el 21/12/2026. Metodo: skill code-review (ejes Spec + Standards) + recorrido UX con Playwright.

---

## Fase A - Fuentes (COMPLETADA)

- Extraccion literal de TDP\assesment con pypdf a stdout: TI_...pdf (157 pag): OG/OE1-5, alcance, Tabla 1 Epicas EP-01..05, Tabla 2 criterios HU01-HU30, Tabla 8/10 estandares y metricas; Anexo5_PB (backlog 30 HUs), Anexo4_CP, Anexo3_ACP, Anexo2_IB.
- Especificacion consolidada en spec-tesis.md (temp) para el sub-agente Spec.

## Fase B - Revision con skill code-review (COMPLETADA)

- Punto fijo = commit raiz de cada repo (FrontEnd fe79923d, BackEnd f683b8d5).
- Eje Spec: 30 HUs + transversales vs codigo -> 7 OK / 15 parcial / 8 no cumplido.
- Eje Standards: READMEs/ADRs + baseline de smells -> 8 hallazgos de estandar (3 duros) + 43 smells.
- Evidencia: ng build limpio, E2E 5/5, pytest 60/60.

## Fase C - Recorrido de flujo UX (COMPLETADA)

- Playwright con 16 capturas (1280px + 375px): registro->login->panel->nueva consulta->grabacion->historia->edicion->confirmar->FHIR/PDF->ficha->admin->movil.
- Sondas: guards sin sesion, redirect de rol, estados vacios, IDs inexistentes, desborde horizontal.
- Resultado: flujo coherente; hallazgos: HU01 literal incorrecto, HU23 redirect silencioso, HU16 validacion silenciosa, HU14 sin pantalla de historial, redundancia movil dashboard.

## Fase D - Informe + plan de correcciones (INFORME ENTREGADO / CORRECCIONES EN CURSO)

### ✅ Fix aprobado - HU08: Timeout en dos niveles (Opcion A) - HECHO 22/12/2026 (BackEnd 3a4fc93, FrontEnd fef515d)
1. BackEnd/ai/llm/client.py: stream=True - >20s sin primer token -> LLMTimeoutError; >180s totales (env LLM_TIMEOUT_SECONDS, default 180) -> LLMTimeoutError; eliminar timeout=600.0.
2. BackEnd/core/config.py: llm_timeout_seconds=180 + constante LLM_FIRST_TOKEN_TIMEOUT=20 documentada.
3. BackEnd/api/routers/consultas.py: LLMTimeoutError -> HTTP 504 con literal "El servicio de inteligencia artificial tardo demasiado, presione el boton para reintentar".
4. FrontEnd (grabacion + consulta-detalle): literal en el catch; boton de reintento habilitado tras el error; estado "Error en el procesamiento" (refuerza HU18).
5. Tests: unitarios de los dos timeouts + 504 con literal; E2E 5/5 intacto.
6. METRICAS.md: nota de calibracion (promedio real 92.74s, p95 < 180s; "ej. 20s" aplicado al primer token; respaldo Tabla 9 procedimiento 2).

### ✅ Prioridad 1 - Literales de tesis en la UI (FrontEnd) - HECHA 22/12/2026 (literales verificados contra tesis_texto.txt)
HU01 "Credenciales invalidas, intente nuevamente" - HU12 exito "Historia clinica guardada con exito" - HU15 "Exportar a PDF" + literal de error - HU28 boton "Exportar JSON/FHIR" - HU06 "0 entidades detectadas" - HU07 "Resaltado no disponible temporalmente" - HU23 UX mostrar "No cuenta con permisos para realizar esta accion". E2E actualizado (5/5), triada verde.

### ✅ Prioridad 2 - Falsos positivos peligrosos - HECHA 22/12/2026
- HU08 (arriba, hecho: BackEnd 3a4fc93, FrontEnd fef515d).
- HU27 HECHO (FrontEnd 840c25c): dashboard lee scribemed_pendiente_* al entrar -> aviso "Registro pendiente de sincronizacion" + boton "Sincronizar" (reenvia confirmarHistoria y limpia la clave). E2E: test 1 sincroniza desde el panel, test 4 verifica escenario 2 sin pendientes.

### ✅ Prioridad 3 - HUs medianos - HECHA 22/12/2026 (BackEnd ef72bfb, FrontEnd e2d44be)
HU04 boton "Reintentar carga de transcripcion" - HU19 boton "Reintentar" + literal de 2o fallo - HU16 "Complete los datos obligatorios del paciente" - HU24 rango de fechas + "Buscar" + literal de vacio - HU29 periodo + "Consultar" + literal sin datos - HU18 estado de error (operativo con HU08). Suite 71/71, E2E 5/5 ampliado.

### ✅ Prioridad 4 - HUs grandes - HECHA 22/12/2026 (BackEnd 666a6e8, FrontEnd 1eaf9d3)
HU25 politica de purga configurable (system_config + core/purge.py + PUT /admin/config + hilo daemon) - HU30 respaldo programado (core/backup.py, JSON logico a ./backups, system_log exito/errores + alerta en panel) - HU26 boton "Guardar como borrador" (localStorage + literales) - HU23 gestion de usuarios (GET /admin/usuarios + modulo de creacion con rol). Suite 81/81, E2E 5/5 ampliado.
HU25 politica de purga configurable - HU26 borradores - HU30 backup programado + log - HU23 UI de gestion de usuarios.

### Prioridad 5 - Standards
READMEs A2/A3 - Conventional Commits de ahora en - smells opcionales (legend/highlightedHtml divergidos, mensajeDeError x16, endpoint muerto PATCH /transcripcion) - contradicciones ADR A4-A8.

### Fuera de alcance (documentar como valor agregado en la defensa)
RAG - editor FHIR - busqueda por DNI - metrica Volumen - backup Drive manual - chips de dudas - dashboard agrupado - benchmarks.

---

Verificacion tras cada prioridad: ng build limpio - npx playwright test 5/5 - pytest tests/unit -q 60+.
Commits: FrontEnd y BackEnd feat:/fix: en develop - docs en Documentation (develop + main).

Creado 21/12/2026. Ejecucion solo tras salir de modo Plan.
