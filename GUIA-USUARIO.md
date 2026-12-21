# ScribeMed — Guía de Usuario

**Asistente clínico inteligente para consultas ambulatorias**
Basado en NLP: transcripción de audio, reconocimiento de entidades médicas y generación automática de historia clínica estructurada (FHIR R4).

---

## 1. Requisitos

| Componente | Requisito |
|------------|-----------|
| Navegador | Chrome, Edge o Firefox actualizado |
| Micrófono | Cualquier micrófono (del equipo o externo) |
| Servidor | Docker (PostgreSQL), Ollama con `qwen2.5:14b-instruct-q4_K_M`, API FastAPI, Angular |
| Red | La IA corre **localmente**; no se envía audio a la nube |

---

## 2. Iniciar sesión

1. Abre `http://localhost:4200`
2. Ingresa tu **usuario** y **contraseña**
3. Pulsa **Ingresar**

> ¿No tienes cuenta? Pulsa **Registrate aqui** y completa nombre, usuario, contraseña y rol (Médico, Enfermería o Admin).

---

## 3. Panel principal

La interfaz tiene un **menú lateral fijo** (en móvil se abre con el botón de menú del encabezado) con tres accesos:

- **Panel** — bienvenida y tabla de consultas
- **Nueva consulta** — graba, transcribe y genera la historia clínica
- **Pacientes** — busca pacientes y consulta su historial

*(Los usuarios con rol **Admin** ven además la entrada **Administración** con las métricas de IA y la auditoría de accesos.)*

En el panel verás la tabla **Últimas consultas (agrupadas por paciente)**: cada paciente aparece como cabecera con el número de consultas y un enlace a su ficha, y debajo sus consultas con el estado de cada una:

| Estado | Significado |
|--------|-------------|
| `transcrita` | Audio transcrito y entidades detectadas |
| `estructurando` | La IA está generando la historia |
| `estructurada` | Historia clínica lista para revisar |
| `revision` | El médico editó el JSON FHIR manualmente |

---

## 4. Flujo de una consulta (paso a paso)

### 4.1 Crear paciente (o reutilizar uno existente)
1. Pulsa **Nueva consulta** (menú lateral o tarjeta del panel)
2. Si el paciente **ya tuvo una consulta anterior**, tienes dos opciones:
   - **Buscar paciente por DNI**: escribe el DNI y pulsa el botón — si existe, verás la tarjeta *"Paciente existente"* con sus datos y solo deberás marcar el consentimiento para iniciar (no se vuelve a digitar la ficha)
   - O escribe el mismo DNI en el formulario: el sistema detecta que ya existe y **reutiliza al paciente** en lugar de fallar
   - También puedes entrar desde su ficha (**Pacientes → paciente → Nueva consulta**), que ya carga al paciente directamente
3. Si es un paciente nuevo, completa nombre, apellidos, DNI, fecha de nacimiento y sexo
4. **Marca la casilla de consentimiento** — da fe de que el paciente aceptó verbalmente ser grabado *(sin marcarla, el botón queda deshabilitado y no se permite captura audio)*
5. Pulsa **Iniciar grabación**

> Cada cita es una **consulta nueva** del mismo paciente: quedará agrupada en su ficha y en el panel.

Un asistente de **4 pasos** (Paciente → Grabación → Transcripción → Historia) te muestra en qué etapa estás.

### 4.2 Grabar audio
1. Pulsa **Iniciar** y describe el motivo de consulta, síntomas, antecedentes, medicamentos y alergias
2. Pulsa **Detener** — el audio se sube y Whisper lo transcribe (segundos)
3. Verás la **transcripción** con los términos médicos **resaltados por color**:
   - Naranja: Síntomas · Rojo: Condiciones · Violeta: Medicamentos · Rosa: Alergias

### 4.3 Generar la historia clínica
1. Pulsa **Generar historia clínica**
2. Espera (normalmente **20–60 segundos**): el sistema recupera guías MINSA (RAG) y Qwen2.5 redacta la historia
3. Verás la historia completa con:
   - Motivo, síntomas, antecedentes, examen físico, **diagnóstico**, tratamiento, seguimiento y **alergias**
   - Chips con el **conteo de recursos FHIR** generados
   - Sección desplegable con las **fuentes RAG** utilizadas

### 4.4 Revisar el JSON FHIR
1. Entra a **Pacientes → paciente → consulta**
2. Pestaña **JSON FHIR**: verás el Bundle completo y **editable**
3. Si lo editas, pulsa **Guardar** (validación de JSON en vivo) o **Restaurar** para volver al original
4. Con **Descargar .json** guardas el Bundle FHIR como archivo (ej. para cargarlo en otro sistema clínico)

### 4.5 Descargar PDF o hacer backup
En la pestaña **Historia clínica**:
- **Descargar PDF** — guarda la historia clínica en PDF firmada con datos del paciente y resumen FHIR
- **Backup Drive** — sube el PDF a Google Drive *(requiere configuración; si no está, avisa que falta configurar)*

---

## 5. Buscar pacientes

En **Pacientes** (menú lateral):
- Escribe en el buscador para filtrar por **nombre, apellido o DNI** (filtra mientras escribes)
- Pulsa **Ver historial** para ver la ficha y todas sus consultas

---

## 6. Preguntas frecuentes

**¿La historia clínica es confiable?**
Es un **borrador de apoyo**. Siempre debe ser revisada y validada por el profesional de salud antes de su uso clínico. El PDF incluye este aviso.

**¿Se envía información a internet?**
No. La transcripción, el NER, el RAG y el LLM corren **en tu equipo**. El backup a Google Drive es opcional y solo sube PDFs.

**¿Por qué tarda al generar la historia?**
El modelo de IA (14B parámetros) se carga la primera vez (~2–3 min). Después se mantiene en memoria (30 min) y las consultas siguientes tardan ~20–60 s.

**¿Puedo editar el resultado?**
Sí: edita el JSON FHIR directamente en la pestaña correspondiente. El estado pasa a `revision`.

---

## 7. Solución de problemas

| Problema | Solución |
|----------|----------|
| "Error al generar la historia" | Verifica que Ollama esté corriendo: `ollama ps` |
| Audio no transcribe | Revisa el micrófono del navegador (permiso) y que el archivo sea WAV/MP3/M4A |
| La página no carga | Confirma que `ng serve` (puerto 4200) y la API (puerto 8000) estén activos |
| Backup de Drive falla | Define `GOOGLE_CREDENTIALS_FILE` y `GOOGLE_DRIVE_FOLDER_ID` en `.env` |
| PDF no aparece | La consulta debe tener historia clínica generada primero |

---

*ScribeMed — Tesis UPC · Sprint 6 (último)*
