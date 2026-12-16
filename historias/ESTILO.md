# Guía de estilo · Historias de Miguitas

Referencia de tono, diseño visual, fotografía y flujo de armado para las historias de Instagram de **Miguitas** (`1080 × 1920 px`, 9:16).

---

## 1. Tono de voz y textos

- **Cercano, real y rioplatense:** escribir como le hablaría una persona real a sus conocidos en historias, no como un flyer publicitario ni copy corporativo.
- **Divertido sin cringe:** humor seco, cómplice y breve. Minúsculas con punto final en titulares descontracturados cuando suma naturalidad.
  - Ejemplos que funcionan:
    - `riquísimooos.` / `perdón pero mirá ese glaseado`
    - `ahora con chips.` / `el de chocolate, todavía más rico`
    - `no dura nada.` / `ralladura fresca y glaseado de naranja`
    - `lleno de chips.` / `vainilla casera, ideal para el mate`
    - `Budines caseros` / `de 500 g`
    - `Pedilo por MD o por WhatsApp`
- **Qué evitar:**
  - Múltiples signos de exclamación (`¡¡¡!!!`), emojis en cadena (`🤤🔥😍`), o frases cliché (*"¡un mimo al alma!"*, *"¡no te lo pierdas!"*).
  - Repetir toda la info en todas las historias si se suben en secuencia (la de precios puede ir mucho más limpia que la de presentación).
- **Datos fijos de marca:**
  - Marca: `miguitas` (siempre en minúscula)
  - Peso: `500 g` · modalidad: `Por encargo`
  - Sabores: `Naranja`, `Limón`, `Chips`, `Chocolate` (el de chocolate lleva masa de cacao mate y chips solo por arriba, según [recetario-budines-2-2.pdf](../recetario-budines-2-2.pdf))
  - WhatsApp: `2634 36-9364`
  - Precios de referencia (abril/dic 2026): `1 budín $6.000` · `2 budines $10.000`

---

## 2. Sistema visual y tipografía

- **Tipografías (Google Fonts):**
  - **Titulares y marca:** `Bricolage Grotesque` en pesos **600 o 700** (evitar el peso 800 gigante y pesado).
  - **Textos, bajadas, precios y contacto:** `DM Sans` en pesos **400, 500 y 600** con `font-variant-numeric: tabular-nums` en precios y teléfono.
- **Paleta (tonos cálidos y terrosos, sin neones):**
  - Tinta principal: `#241711` (cacao profundo)
  - Tinta secundaria / suave: `#4c3a2f` / `#5f4b3e`
  - Acento marca: `#c95127` (mandarina terroso)
  - Tinta clara (sobre fondos oscuros/difuminados): `#faf4eb`
  - Puntos de sabor: Naranja `#d9632b` · Limón `#dfb02a` · Chips `#c49461` · Chocolate `#4d2d1f`
- **Composición y zonas seguras de Instagram (`1080 × 1920`):**
  - Encabezado superior desde `top: 208–214px` (libre de la barra de perfil de IG).
  - Pie inferior desde `bottom: 168–180px` (libre de la caja de respuesta de IG).
  - Dejar el budín libre en el centro sin taparlo con texto ni sombras oscuras pesadas.
- **Reglas de simplicidad (anti-estética AI/SaaS):**
  - **No** usar tarjetas redondeadas tipo app/glassmorphism ni badges promocionales llamativos.
  - **No** aplicar filtros CSS de brillo/saturación ni velos blancos que laven la fotografía.
  - En historias de **precios**: texto centrado, grande y de trazo limpio (`DM Sans` 400–500, tracking abierto `-0.01em`), directo sobre la foto con desenfoque muy suave (`blur(4px)`) y exposición bajada (`brightness(0.64)`).
  - En historias **individuales / divertidas** (tipo `riquisimoosss.html`, `chocolate-chips.html`, `naranja.html` y `chips.html`): texto centrado, titular en minúscula con punto, bajada corta y una flechita fina curva (`stroke-width: 1.9`, opacidad `0.65`) apuntando al detalle real (glaseado, ralladura o chips).

---

## 3. Fotografía (y uso de Nano Banana sin aspecto AI)

- **Siempre partir de fotos reales de `fotos/`:** conservar los detalles imperfectos reales de cada budín (goteos orgánicos del glaseado, ralladura irregular, corteza mate agrietada, chips sin brillo plástico y el molde descartable de papel marrón con tréboles).
- **Superficie y encuadre:** piedra mate cálida tipo travertino arena, sin mantel arrugado ni props agregados (sin rodajas de fruta, platos, cubiertos, migas artificiales ni tazas).
- **Iluminación natural:**
  - Luz suave y difusa de ventana; evitar haces diagonales exagerados de estudio o reflejos brillosos/aceitosos en los chips.
  - Mantener sombras abiertas y suaves en punto medio (`p1 ≈ 18–20`): ni negros empastados ni aspecto grisáceo lavado; evitar `UnsharpMask` sobre masas oscuras o muchos chips para que no quede aspecto HDR/AI.

---

## 4. Piezas actuales y secuencia sugerida

1. **Tomamos pedidos / por encargo (tanda con los 4 sabores):** [`encargos.html`](encargos.html) → [`encargos.png`](encargos.png) (foto [`../fotos/tanda-disponibles-hero.jpg`](../fotos/tanda-disponibles-hero.jpg))
2. **Budines disponibles (tanda con los 4 sabores):** [`disponibles.html`](disponibles.html) → [`disponibles.png`](disponibles.png) (foto [`../fotos/tanda-disponibles-hero.jpg`](../fotos/tanda-disponibles-hero.jpg))
3. **Presentación 4 sabores:** [`budines-caseros.html`](budines-caseros.html) → [`budines-caseros.png`](budines-caseros.png) (foto [`../fotos/cuatro-budines-hero.jpg`](../fotos/cuatro-budines-hero.jpg))
4. **Precios (por encargo):** [`precios.html`](precios.html) → [`precios.png`](precios.png) (foto [`../fotos/dos-budines-precios.jpg`](../fotos/dos-budines-precios.jpg))
5. **Foto macro limpia (sin texto):** [`../fotos/macro-budines.png`](../fotos/macro-budines.png)
6. **Limón (`riquísimooos.`):** [`riquisimoosss.html`](riquisimoosss.html) → [`riquisimoosss.png`](riquisimoosss.png) (foto [`../fotos/macro-limon-hero.jpg`](../fotos/macro-limon-hero.jpg))
7. **Naranja (`no dura nada.`):** [`naranja.html`](naranja.html) → [`naranja.png`](naranja.png) (foto [`../fotos/macro-naranja-hero.jpg`](../fotos/macro-naranja-hero.jpg))
8. **Chips (`lleno de chips.`):** [`chips.html`](chips.html) → [`chips.png`](chips.png) (foto [`../fotos/macro-chips-hero.jpg`](../fotos/macro-chips-hero.jpg))
9. **Chocolate (`ahora con chips.`):** [`chocolate-chips.html`](chocolate-chips.html) → [`chocolate-chips.png`](chocolate-chips.png) (foto [`../fotos/macro-chocolate-hero.jpg`](../fotos/macro-chocolate-hero.jpg), basada en la foto real [`../fotos/chocolate-chips-real-01.jpg`](../fotos/chocolate-chips-real-01.jpg))
10. **Pack de 20 historias (`historias/pack/`):** individuales cortados mostrando miga (`01`–`04`), macros y lino (`05`–`07`), dúos y combos de a 2 (`08`–`12`), individuales y grupales para encargos (`13`–`19`) y edición navideña sin cerezas (`20`).

---

## 5. Exportación en alta calidad para Instagram

Renderizar cada HTML con Playwright + Chrome a `device_scale_factor=2` (`2160 × 3840`) esperando `document.fonts.ready`, y luego reescalar con Lanczos a `1080 × 1920` en PNG sin pérdida con perfil **sRGB** embebido (evita reescalado agresivo de Instagram y conserva la nitidez de la tipografía y las texturas).
