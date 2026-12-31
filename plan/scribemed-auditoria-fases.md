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

## Fase D - Informe + plan de correcciones (INFORME ENTREGADO / CORRECCIONES COMPLETADAS)

### Fix aprobado - HU08: Timeout en dos niveles (Opcion A) - HECHO 22/12/2026 (BackEnd 3a4fc93, FrontEnd fef515d)
1. BackEnd/ai/llm/client.py: stream=True - >20s sin primer token -> LLMTimeoutError; >180s totales (env LLM_TIMEOUT_SECONDS, default 180) -> LLMTimeoutError; eliminar timeout=600.0.
2. BackEnd/core/config.py: llm_timeout_seconds=180 + constante LLM_FIRST_TOKEN_TIMEOUT=20 documentada.
3. BackEnd/api/routers/consultas.py: LLMTimeoutError -> HTTP 504 con literal "El servicio de inteligencia artificial tardo demasiado, presione el boton para reintentar".
4. FrontEnd (grabacion + consulta-detalle): literal en el catch; boton de reintento habilitado tras el error; estado "Error en el procesamiento" (refuerza HU18).
5. Tests: unitarios de los dos timeouts + 504 con literal; E2E 5/5 intacto.
6. METRICAS.md: nota de calibracion (promedio real 92.74s, p95 < 180s; "ej. 20s" aplicado al primer token; respaldo Tabla 9 procedimiento 2).

### Prioridad 1 - Literales de tesis en la UI (FrontEnd) - HECHA 22/12/2026 (literales verificados contra tesis_texto.txt)
HU01 "Credenciales invalidas, intente nuevamente" - HU12 exito "Historia clinica guardada con exito" - HU15 "Exportar a PDF" + literal de error - HU28 boton "Exportar JSON/FHIR" - HU06 "0 entidades detectadas" - HU07 "Resaltado no disponible temporalmente" - HU23 UX mostrar "No cuenta con permisos para realizar esta accion". E2E actualizado (5/5), triada verde.

### Prioridad 2 - Falsos positivos peligrosos - HECHA 22/12/2026
- HU08 (arriba, hecho: BackEnd 3a4fc93, FrontEnd fef515d).
- HU27 HECHO (FrontEnd 840c25c): dashboard lee scribemed_pendiente_* al entrar -> aviso "Registro pendiente de sincronizacion" + boton "Sincronizar" (reenvia confirmarHistoria y limpia la clave). E2E: test 1 sincroniza desde el panel, test 4 verifica escenario 2 sin pendientes.

### Prioridad 3 - HUs medianos - HECHA 22/12/2026 (BackEnd ef72bfb, FrontEnd e2d44be)
HU04 boton "Reintentar carga de transcripcion" - HU19 boton "Reintentar" + literal de 2o fallo - HU16 "Complete los datos obligatorios del paciente" - HU24 rango de fechas + "Buscar" + literal de vacio - HU29 periodo + "Consultar" + literal sin datos - HU18 estado de error (operativo con HU08). Suite 71/71, E2E 5/5 ampliado.

### Prioridad 4 - HUs grandes - HECHA 22/12/2026 (BackEnd 666a6e8, FrontEnd 1eaf9d3)
HU25 politica de purga configurable (system_config + core/purge.py + PUT /admin/config + hilo daemon) - HU30 respaldo programado (core/backup.py, JSON logico a ./backups, system_log exito/errores + alerta en panel) - HU26 boton "Guardar como borrador" (localStorage + literales) - HU23 gestion de usuarios (GET /admin/usuarios + modulo de creacion con rol). Suite 81/81, E2E 5/5 ampliado.
HU25 politica de purga configurable - HU26 borradores - HU30 backup programado + log - HU23 UI de gestion de usuarios.

### Prioridad 5 - Standards - COMPLETADA 23/12/2026
- READMEs A2/A3 reescritos con estructura real (FrontEnd: 8 pages/guards/8 rutas; BackEnd: ~23 endpoints + mantenimiento automatico HU25/HU30).
- Smells: modulos compartidos `shared/resaltado.ts` (contarEntidades/resaltadoOk/highlightedHtml, marcarBaja HU22) y `shared/errores.ts` (mensajeDeError) + 17 reemplazos de `err?.error?.detail ??` en 7 componentes + endpoint muerto `PATCH /{id}/transcripcion` eliminado (fixture del test HU08 pasa a escribir en BD directo).
- Bug latente: `purga_core` -> `purge_core` en `api/main.py` (_mantenimiento).
- Contradicciones ADR A4-A8: A4 ADR-0004 "cifrado" (Drive sube PDFs sin cifrado previo) - A5 ADR-0002 "RTX 4060" (GPU real RTX 3070) - A6 ADR-005 "tesis define despliegue hibrido" (la tesis es 100% On-Premise) - A7 ADR-005 "19 tests" FHIR (real: 7 en test_fhir.py) - A8 ADR-0001 "HTTP internamente" (son modulos en proceso, ADR-006 D2).
- Triada verde: pytest **81/81**, ng build limpio, E2E **5/5**. Commits: BackEnd `6e91edb`, FrontEnd (refactor), Documentation (ADR + plan) → **Prioridad 5 COMPLETADA 23/12/2026 — plan de correcciones íntegro (1–5).**

### Prioridad 6 - Re-auditoria Spec + Standards + UX - COMPLETADA 25-27/12/2026
Re-auditoria (21/12): Spec 21 cumplidas/9 parciales/0 incumplidas con 17 hallazgos; Standards 3 duros (D1 MATRIZ, D2/D3 READMEs/services) + 20 smells; UX 21 capturas (veredicto fluido aprobado, 3 cosmeticos). Correccion integral (B4 semilla admin excluido por decision del usuario):
- **BackEnd**: B1 registro solo-admin (403 literal "No cuenta con permisos para realizar esta accion" para anonimo/medico) · C1/HU24 filtro `desde`/`hasta` en `GET /auth/access-log` (400 fecha invalida, UTC, antes del limit 100) · HU03 422 "No se detecto voz humana..." + status pendiente · HU05 marcaje `*.huerfano` + `purgar_huerfanos()` en el tick · HU09 regla 7 del SYSTEM_PROMPT · helpers `_datos_paciente`/`_nombre_pdf` unificados.
- **FrontEnd**: sin ruta `/register` ni `register()` (login nota "Los usuarios los crea el administrador") · HU16 "Continuar" + HU02 "Iniciar grabacion" via `iniciarAudio()` (literal permisos de microfono) · HU10 fallback "Resumen Clinico" + aviso "Formato de secciones no reconocido" · HU19 contador + "Reintentar" · HU26 "Restaurar borrador" · HU14 "Historial de Consultas" + Enter + literal · HU24 `accessLog(desde,hasta)` + `buscarAccesos()` async (filtro servidor) · C2/C3 literales · `pdfMsg`/`pdfError` clase dinamica · D3 `createPatient` a `paciente.service.ts` · rama muerta `JSON.stringify` eliminada.
- **Tests**: `tests/unit/helpers.py` + `test_registro_restringido_a_admin` + `test_hu24_filtro_de_fechas_en_servidor` + `test_hu05_huerfano_se_purga_en_el_cron` → **83/83**. E2E: registro via API con token admin (assert 403 anonimo) + login UI + botones "Continuar" + literal HU14.
- **Docs**: MATRIZ reescrita **29/30 cumplidas · 1/30 parcial (HU08) · 0 incumplidas → 97%/100%/98%**; README FrontEnd (sin registro, D3) y README BackEnd (registro solo-admin).
- Triada: pytest **83/83** · ng build limpio · E2E **5/5**.

### Prioridad 7 - Bloque de sustentacion (re-auditoria Spec) - COMPLETADA 28/12/2026 (BackEnd 0ff41dd, FrontEnd 231ee57, Documentation 6c3e44c)
Re-auditoria (27/12, 3 sub-agentes sobre PDF de 378 pag.): Spec 19 cumplidas/11 parciales/0 incumplidas + 3 metricas incumplidas + 7 scope creeps; Standards 4 brechas duras + 23 smells; UX 0 bloqueantes (6 medios + 7 bajos). Aprobado solo el bloque "antes de la sustentacion":
- **M1+M2 (Tabla 10)**: bloque `calidad` en `GET /admin/metricas` → `completitud_registro_pct` (campos obligatorios HU20 con valor / total × 100) y `tasa_correccion_pct` (hojas del diff `audit_log` / campos clinicos con valor × 100) + tarjeta "Calidad del registro" en `/admin`.
- **M3/R01**: `PATCH /consultas/{id}/transcripcion` restaurado con semantica de correccion medica (rol medico/admin, 400 vacio "La transcripcion no puede quedar vacia", pendiente→transcrita) + editor "Editar transcripcion" en la pestaña Transcripcion con recarga de entidades NER.
- **H1/HU10 rama muerta**: excepcion `FormatoNoReconocido` en `generate_historia` → endpoint persiste `{"resumen": texto}` (consulta `transcrita`, historia `borrador`, sin Bundle) → vista renderiza "Resumen Clínico" + aviso + boton "Reintentar generacion"; test con JSON valido → 200 + estructurada.
- **H2/HU17**: consentimiento movido al paso 2 (senal `consent`); "Iniciar grabacion" deshabilitado + literal "Se requiere consentimiento del paciente para iniciar la captura de audio"; al pulsar registra `PATCH /consultas/{id} {consentimiento:true}` y luego `audio.start()` (HU02). "Continuar" (paso 1) se gates solo por datos (HU16 literal).
- **H12**: regla 2 del SYSTEM_PROMPT reescrita a "documentar lo transcrito" (sin diagnosticos automaticos ni tratamientos sugeridos; fallbacks "Impresion diagnostica/Plan sintomatico a evaluar por el medico").
- **A2/A4 README BackEnd**: "81→83 pruebas" + filas de los 2 PATCH + `pacientes/{id}/consultas`.
- **Tests**: `tests/unit/test_prioridad7.py` (8 tests) → **91/91**. E2E: secciones 1c-1f (HU16 sin datos → literal · datos validos → paso 2 · HU17 gating + check `.consentimiento` · HU02 literal microfono).
- **Docs**: METRICAS §6 (M1/M2) · MATRIZ (HU10, HU17, metricas Tabla 10, "Cerrados 28/12") · contextos ×2.
- **UX M1–M6 (aprobados 28/12)**: M1 miga "Volver al panel" en `/consultas/:id` · M2 boton "Cancelar consulta" en el paso 2 (confirma si hay audio) · M3 acciones "Ir a Nueva consulta"/"Volver al panel" en los 3 estados vacios de consulta pendiente · M4 literal HU14 + aclaracion del criterio en la busqueda vacia · M5 404 -> "Consulta no encontrada" + "Volver al panel" (sin reintento inutil) · M6 paginacion de 50 con contador en `/pacientes` (509 filas), accesos y usuarios de `/admin` (755), listas con lo mas reciente primero.
- Triada: pytest **91/91** · ng build limpio · E2E **5/5**. **Backlog sin aprobar**: UX G1-G7 · Standards A1/A3/B1-B23 · Spec H3-H9/H11 · scope creep (RAG, FHIR-edit, directorio).

### Fase final pre-sustentacion (Fases 1-5) - COMPLETADA 29/12/2026 (FrontEnd 07ad5c4 + d9d4e2f, BackEnd b332278 + 9004a77, Documentation 1712722)
Plan consolidado aprobado por el usuario (Fases 0-5 + transversal). Recuperacion de detalle Standards/Spec con 2 sub-agentes read-only (H3-H9/H11/H13 · A2/A5/A6/A7 + B1-B13):
- **Fase 1 (contraseña)**: toggle "Mostrar/ocultar" en Login y en Crear usuario (`/admin`) con `aria-pressed` + assert E2E.
- **Fase 2 (UX G1-G7)**: G1 tildes · G2 aviso de consentimiento informativo (literal HU17 en tono informativo) · G3 rol "Medico"/"Administrador" · G4 cajon movil con boton de cierre **dentro** del cajon (`.shell.open .drawer-close`) · G5 `.alert-error` global en `styles.css` (eliminados `.alert` local login y `.alert-error` local grabacion) · G6 "Nueva consulta" sin duplicar en el panel · G7 aviso "Se reutilizo el paciente existente con ese DNI".
- **Fase 3 (W3C/WCAG 2.2 AA)**: `axe-core` instalado + `e2e/accesibilidad.spec.ts` (login, 4 pantallas admin, reflow 320px) -> **0 violaciones**; fixes: `--ink-500` #64748b->#5d6a7f (contraste), skip-link + `<main id="contenido-principal" tabindex="-1">`, `role="alert"` en errores condicionales de 6 componentes; doc `ACCESIBILIDAD-W3C.md`. **E2E 5/5 -> 8/8**.
- **Fase 4 (Spec)**: H3/HU14 Enter con coincidencia unica -> ficha del paciente (assert E2E) · H4/HU12 guardado local solo si `localStorage.setItem` tuvo exito · H7/HU29 estado vacio · H8/HU18 backend `status="error_procesamiento"` + literal "Error en el procesamiento" via `shared/estados.ts` + badge danger en 3 vistas + `test_hu08_timeout.py` actualizado · H11/HU05 verificacion `exists()` tras `unlink` con log · H13/HU10 `<h3 class="grupo-titulo">Anamnesis</h3>`. **Cierres documentados sin codigo**: H5 (timeout 180s vs "ej. 20s", primer token a 20s) · H6 (placeholders HU20 vs campos vacios) · H9 ("redireccion" = estado actualizado).
- **Fase 5 (Standards)**: A2 "83->91 pruebas" (4 archivos) · A5 endpoints `GET /consultas`, `POST /historias` (seed, **B1 revertido: 20 tests lo usan**) y `GET /health` en README BackEnd · A6 README Documentation veraz (estructura real, `faster_whisper`, monolito, sin `guides/` ni `openapi.yaml`) · A7 README FrontEnd `shared/` completo + 8 E2E · B2 literal 403 unificado en `core/errores.py` · B3 `shared/mensajes.ts` · B5 `shared/paginacion.ts` · B7 `shared/descarga.ts` · B9 timeouts nombrados (`TIMEOUT_PRECARGA_S` BE, `TIMEOUT_*_MS` FE) · B10 `shared/pendientes.ts` (clave `scribemed_pendiente_*` en una sola fuente) · B11 Python 3.10 (ADR-0006 D3) · B12 ADR-0005/0006 -> `docs/adr/` con numeracion 4 digitos · B13 `scripts/test_*` -> `scripts/demo_*` (referencias `fuente` actualizadas). Cierres documentados: B4, B6, B8.
- **Triada**: pytest **91/91** · ng build limpio · E2E **8/8** (5 funcionales + 3 accesibilidad). **Backlog restante**: scope creep (RAG, FHIR-edit, directorio) · HU08 parcial · SUS pendiente · cosméticos (404 consola 1a carga, "MEDICO ID 1", `/health` ruido externo).

### Fase de cierre - plan v2 (completada 30/12/2026)
Plan aprobado "aprueba, ejecuta" (cosmeticos + scope creep + code-review final):
- **Bloque B (cosmeticos)**: B1 favicon SVG inline en `index.html` (0 respuestas 404 en la 1a carga, verificado con spec temporal de Playwright ya eliminado) · B2 cabecera de consulta con `medico_nombre` (property en el modelo + `joinedload` en el listado, sin N+1) en vez de "Medico ID" crudo · B3 alias `GET /health` (200) y `GET /v1/models` (lista vacia estilo OpenAI) en `api/main.py` para el probe externo que ensuciaba los logs + 3 tests nuevos.
- **Bloque A (scope creep)**: seccion **"8. Valor agregado (fuera de alcance de la tesis)"** en MATRIZ-TRAZABILIDAD.md (tabla de 8 features con evidencia + guion de defensa de 1 parrafo por feature); item cerrado en esta bitacora.
- **Bloque C (code-review final)**: los 4 sub-agentes (Standards/Spec x FrontEnd/BackEnd, punto fijo = commit raiz) chocaron con la cuota gratuita; la revision se ejecuto **inline** por el agente principal: eje Standards sin violaciones nuevas (2 hallazgos menores corregidos en el acto: conteos README y `/v1/models`), eje Spec sin hallazgos nuevos (30 HUs cumplidas o con desviacion documentada). Veredicto registrado en MATRIZ-TRAZABILIDAD.md.
- **Infra**: Docker Desktop habia caido con el cambio de dia -> reiniciado, `scribemed-db` healthy, uvicorn relanzado.
- **Triada final**: pytest **94/94** · ng build limpio · E2E **8/8**. Commits: BackEnd `a8ab817` (alias `/v1/models` + tests + README 94), Documentation `8a3769d` (MATRIZ + esta bitacora + contextos) y `90c5563` ("actualizacion de documentacion").

### Fase de cierre pre-sustentación (bloques 1-4) - COMPLETADA 31/12/2026
Plan aprobado por el usuario (bloques 1-4 + anotaciones; informe PDF intocado). Triada tras cada bloque (build limpio · E2E 8/8 · pytest):
- **Bloque 1 (BackEnd)**: NER secciones (`doc._.sections`, typo ANTECEDENTES, tildes) · PDF HU10 con contenido `{"resumen": ...}` · altas de pacientes/consultas/historias con rol medico/admin (HU23) · JWT sin secreto por defecto (validator) · `LIMIT 10000` en `GET /pacientes` (1006 pacientes acumulados por tests rompian la E2E). Commits BackEnd `787948a`.
- **Bloque 2 (FrontEnd)**: botones "Revisar, confirmar y exportar" / "Abrir consulta" en el asistente · salida con confirmacion si hay grabacion en curso (sidebar) · `AudioService.reset()` libera el microfono · banner de baja confianza ASR + chips HU22 + edicion completa de la transcripcion en el paso 4 · interceptor 401 -> logout · traduccion de todos los estados · borrador de localStorage limpiado al confirmar · `accesosError()` aislado en /admin + botones "Limpiar" · auditoria HU13 con `username` (join User) · menores: "Ver todas las consultas", orden de pacientes (sin `.reverse()`), paso resaltado durante "Transcribiendo…", boton "Volver al panel" en el paso 1, topbar `/pacientes` -> "Historial de Consultas" (M4). Commits FrontEnd (fluidez) y BackEnd `a248b5c`.
- **Bloque 3 (BackEnd)**: `PUT /historias/{id}/fhir` sincroniza `contenido` (`contenido_desde_bundle` en `mapper.py`) · M2 excluye diffs anidados del Bundle FHIR de la tasa de correccion · `rag_context` persistido (columna JSONB + migracion ligera) · comentario del doble timeout HU08 en `client.py`. Commit BackEnd `5384572`. pytest **107/107**.
- **Bloque 4 (docs)**: MATRIZ correcciones factuales — ruta `ai/pipeline/generate.py` (antes `core/generate.py`) · HU08 "180 s total / 20 s al primer token" (antes "300 s", en las 2 apariciones) · HU28 boton **"Exportar JSON/FHIR"** · fila responsivo con E2E 375 px + reflow 320 px · §8 fila/guion #7 "Dashboard agrupado" con evidencia del agrupado del panel · fecha 31/12.

### Pendientes del informe PDF (sin editar el PDF; anotados para la próxima edición)
1. **Backlog pág. 158**: el Anexo "Product Backlog" muestra las 30 HU con estado "No se ha iniciado" (TOTAL 61), inconsistente con el estado real (29/30 cumplidas, 1 parcial). Debe actualizarse antes de sustentar.
2. **Desviaciones ADR no reflejadas**: el informe describe Node.js + microservicios Python + Docker completo (pág. 35, Figura 6) y Llama 3 (págs. 31 y 176); la implementacion es FastAPI unico + paquete `ai/` + solo PostgreSQL containerizado + Qwen2.5 14B. Desviaciones documentadas en ADR-0006 (D1/D2/D3) y ADR-0005; el informe queda como diseno original sin nota de cambio.
3. **Cronograma**: hitos del informe 25/08–07/12 (Tabla 3, pág. 51) vs ejecucion real 18–25/12 (MATRIZ §5); no hay registro de cumplimiento por hito que respalde la formula "actividades a tiempo / total" de la Tabla 10 (pág. 56).
4. **SUS (OE4-I2, pág. 175)**: acta de conformidad de pruebas de usabilidad con escala SUS, Tabla 9 proc. 6 y entregable "Informe de resultados del piloto" (pág. 178) sin respaldo; METRICAS.md lo registra como "No aplica aún" (requiere medicos reales). Unico requisito de validacion formal sin evidencia.
5. **Relacionado (OE5-I2, pág. 175)**: falta el "informe de auditoria de la Ley N.º 29733 y mapeo HL7-FHIR"; el mapeo existe en codigo (`ai/fhir/mapper.py`) pero el informe de auditoria no esta en `Documentation/`.

### Items fuera de plan (solo anotados, sin ejecutar)
- **Consultas huerfanas HU16/HU17**: el paso 1 "Continuar" crea paciente+consulta y el paso 2 puede abandonarse; quedan filas `pendiente` sin audio ni transcripcion que nadie limpia.
- **Rol `enfermeria` sin formulario en /admin**: el rol existe en `core/security.py` y esta cubierto por tests (solo lectura), pero el formulario "Crear usuario" ofrece solo Medico/Administrador (`admin.component.ts`).
- **Validacion HU20 con `"[]"`**: `confirmar_historia` valida `str(contenido.get(c) or "").strip()`, de modo que un campo con el literal `"[]"` pasa como no vacio.

### Fuera de alcance — documentado como valor agregado 29/12/2026
RAG - editor FHIR - busqueda por DNI - metrica Volumen - backup Drive manual - chips de dudas - dashboard agrupado - benchmarks.
→ **Cerrado**: sección **"8. Valor agregado (fuera de alcance de la tesis)"** en MATRIZ-TRAZABILIDAD.md con tabla de evidencia + guion de defensa (1 parrafo por feature).

---

Verificacion tras cada prioridad: ng build limpio - npx playwright test 8/8 - pytest tests/unit -q (107 en la version actual de la suite).
Commits: FrontEnd y BackEnd feat:/fix: en develop - docs en Documentation (develop + main).

Creado 21/12/2026. Ejecucion solo tras salir de modo Plan.
