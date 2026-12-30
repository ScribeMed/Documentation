# Accesibilidad W3C — ScribeMed (WCAG 2.2 nivel AA)

> Auditoría: 29/12/2026 · Alcance: WCAG 2.2 AA (W3C Recommendation) + técnicas de espaciado y reflow.
> Verificación automatizada: **axe-core** en la suite E2E de Playwright (`e2e/accesibilidad.spec.ts`).

## Cómo reproducir

```powershell
# BackEnd levantado (Docker scribemed-db healthy + uvicorn en :8000)
npx playwright test e2e/accesibilidad.spec.ts   # 3 tests: login · pantallas · reflow 320px
npx playwright test                              # suite completa (8 tests)
```

El test axe corre con tags `wcag2a, wcag2aa, wcag21a, wcag21aa, wcag22aa` sobre `/login`,
`/dashboard`, `/grabacion`, `/pacientes` y `/admin` (usuario `admin`/`admin12345`).

## Checklist de criterios (2.2 AA) — estado y evidencia

| Criterio | Nivel | Estado | Evidencia / nota |
|----------|-------|--------|------------------|
| 1.1.1 Contenido no textual | A | Si | Iconos Material Symbols con `aria-hidden="true"` + `aria-label` en botones solo-icono (`app-icon`) |
| 1.3.1 Información y relaciones | A | Si | HTML semántico: `<aside>`, `<nav>`, `<main>`, `<header>`, etiquetas `<label>` en todos los formularios |
| 1.3.2 Secuencia con sentido | A | Si | Orden DOM = orden visual (sin `order` de CSS en flujos de lectura) |
| 1.4.1 Uso de color | A | Si | Estados de error/aviso combinan color + icono + texto (`.error`, `.aviso`) |
| 1.4.3 Contraste mínimo (4.5:1) | AA | Si | **Fix 29/12**: `--ink-500` #64748b → `#5d6a7f` (4.34:1 → ≈5.0:1 sobre `--bg`); axe `color-contrast` en verde |
| 1.4.4 Redimensionar texto (200%) | AA | Si | Unidades `rem`/`em` en tipografía; sin anchos fijos de texto |
| 1.4.5 Imágenes de texto | AA | Si | Sin imágenes decorativas con texto (logo es texto + icono) |
| 1.4.10 Reflow (320 px sin scroll horizontal) | AA | Si | **Test nuevo**: `reflow 320px` en `accesibilidad.spec.ts` sobre 4 rutas |
| 1.4.11 Contraste de objetos no textuales | AA | Si | Bordes de inputs/botones ≥3:1 (`.line` vs superficie); axe `non-text-contrast` en verde |
| 1.4.12 Espaciado de texto | AA | Si | Sin `line-height`/`letter-spacing` fijos en px que impidan el reescalado |
| 2.1.1 Teclado | A | Si | Todo operable con teclado (inputs, botones, `<summary>`, toggle de contraseña) |
| 2.4.1 Saltar bloques | A | Si | **Fix 29/12**: skip-link "Saltar al contenido principal" (visible solo con foco) → `#contenido-principal` |
| 2.4.3 Orden de foco | A | Si | Orden de foco = orden visual en las 5 pantallas auditadas |
| 2.4.7 Foco visible | AA | Si | `:focus-visible` global con outline 3px `--primary-500` (`styles.css`) |
| 2.4.11 Foco no oscurecido (nuevo en 2.2) | AA | Si | Contenido sticky mínimo (topbar 56 px) no cubre el elemento con foco |
| 2.5.3 Etiqueta visible con nombre (nuevo en 2.2) | AA | Si | Botones con texto visible o `aria-label` coherente ("Mostrar/Ocultar contraseña") |
| 2.5.8 Tamaño mínimo de objetivo (24 px, nuevo en 2.2) | AA | Si | Toggle contraseña 28×28 px · hamburguesa 40×40 px · cierre de cajón 36×36 px; axe `target-size` en verde |
| 3.1.1 Idioma de la página | A | Si | `<html lang="es">` en `index.html` |
| 3.2.2 Al recibir entrada | A | Si | Ningún cambio de contexto automático en submit (redirección explícita) |
| 4.1.2 Nombre, rol, valor | A | Si | `aria-pressed` en toggles, `aria-expanded` en hamburguesa, `role="alert"` en errores condicionales |
| 4.1.3 Mensajes de estado (nuevo en 2.2) | AA | Si | Errores condicionales con `role="alert"` (login, grabación, panel, admin, pacientes) |

*Resto de criterios A/AA (1.4.2 audio, 2.2.1 tiempo, 3.1.2 idioma de partes, 3.3.x etiquetado de errores):
sin aparición en el alcance de la app (sin audio de fondo, sin límites de tiempo en formularios,
errores con literal en español).*

## Correcciones aplicadas en esta fase (29/12/2026)

1. **Contraste**: token `--ink-500` oscurecido a `#5d6a7f` (única violación `color-contrast` detectada por axe).
2. **Skip-link** (2.4.1): enlace "Saltar al contenido principal" oculto hasta foco de teclado + `<main id="contenido-principal" tabindex="-1">`.
3. **Mensajes de error**: `role="alert"` en los `<p class="error">` condicionales de login, grabación, panel, admin, pacientes y paciente-detalle.
4. **Toggles de contraseña** (Fase 1): 28×28 px con `aria-pressed` y `aria-label` dinámico en `/login` y "Crear usuario".
5. **Cajón móvil** (G4): botón de cierre dentro del cajón (el topbar queda debajo del drawer por z-index) + icono hamburguesa↔close con `aria-label` dinámico.
6. **Espaciado**: sin cambios necesarios — la app ya usa exclusivamente tokens `--sp-1…--sp-6` (0 valores px hardcodeados en componentes).

## Resultado (29/12/2026)

- `npx playwright test e2e/accesibilidad.spec.ts` → **3 passed**
- `npx playwright test` → **8 passed** (5 funcionales + 3 accesibilidad)
- `npx ng build` limpio · `pytest tests/unit -q` → 94 passed
