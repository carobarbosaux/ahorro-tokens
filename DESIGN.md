---
name: Playbook Claude Code PROEDUCA
description: Playbook editorial interno para usar Claude Code con criterio en Dev, IT, IA, QA y Plataforma
colors:
  ink: "#1A1A1A"
  ink-soft: "#4A4A4A"
  text-secondary: "#666666"
  text-muted: "#9A9A9A"
  surface-white: "#FFFFFF"
  surface-faint: "#F8F8F8"
  surface-tint: "#F4F4F4"
  divider-light: "#ECECEC"
  divider: "#E0E0E0"
  executive-crimson: "#AE2430"
  crimson-deep: "#821B24"
  crimson-blush: "#E9A9AF"
  crimson-whisper: "#FAE8EA"
  link-blue: "#3478F6"
  success-green: "#47B172"
typography:
  display:
    fontFamily: "Proeduca Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif"
    fontSize: "40px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "normal"
  headline:
    fontFamily: "Proeduca Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif"
    fontSize: "26px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "normal"
  title:
    fontFamily: "Proeduca Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif"
    fontSize: "18px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "normal"
  body:
    fontFamily: "Proeduca Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.65
    letterSpacing: "normal"
  label:
    fontFamily: "Proeduca Sans, -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: "0.06em"
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  pill: "999px"
  circle: "50%"
spacing:
  xs: "8px"
  sm: "14px"
  md: "18px"
  lg: "28px"
  xl: "56px"
components:
  card:
    backgroundColor: "{colors.surface-faint}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "16px 18px"
  tag-avoid:
    backgroundColor: "{colors.crimson-whisper}"
    textColor: "{colors.executive-crimson}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  tag-good:
    backgroundColor: "{colors.surface-tint}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.pill}"
    padding: "3px 10px"
  callout:
    backgroundColor: "{colors.crimson-whisper}"
    textColor: "{colors.crimson-deep}"
    rounded: "{rounded.lg}"
    padding: "16px 20px"
  nav-link-active:
    backgroundColor: "{colors.crimson-whisper}"
    textColor: "{colors.executive-crimson}"
    rounded: "{rounded.sm}"
    padding: "7px 10px"
---

# Design System: Playbook Claude Code PROEDUCA

## 1. Overview

**Creative North Star: "El Memo Ejecutivo"**

Este sistema se comporta como un memo interno serio, bien estructurado y pensado para leerse rápido en medio de una jornada de trabajo: jerarquía clara, bloques cortos y bien delimitados, y un único color de marca que aparece solo donde de verdad importa. No es un sitio de marketing ni una landing; es contenido editorial denso al que un equipo vuelve constantemente para decidir, no para "navegar".

El sistema rechaza explícitamente lo que PRODUCT.md marca como anti-referencia: plantillas genéricas de consultoría, clichés visuales de IA (gradientes, glassmorphism, neones), exceso de rojo o decoración sin función, layouts saturados con muchos colores o iconos, y cualquier acento de borde lateral en tarjetas (side-tab), que es el tell más reconocible de una interfaz generada por IA y está explícitamente prohibido en este proyecto.

**Key Characteristics:**
- Fondo blanco dominante; el carmesí ejecutivo aparece en menos del 10% de cualquier vista.
- Cards y callouts serenos: sin bordes de acento, el color y el peso tipográfico hacen la jerarquía.
- Tipografía única (Proeduca Sans) con contraste de peso, no de familia.
- Superficie plana por defecto; una sola sombra ambiental reservada para bloques de código.
- Tablas, checklists y timelines como vocabulario visual recurrente para esquematizar contenido largo.

## 2. Colors

La paleta es deliberadamente angosta: una escala de grises/tinta para casi todo el contenido, y un único acento real (el carmesí ejecutivo) reservado para lo que el lector debe notar primero.

### Primary
- **Carmesí ejecutivo** (`#AE2430` / `executive-crimson`): el único acento de marca real. Usado en: títulos de card (`.card-title`), números de paso en el timeline, badge de antipatrón, link activo del TOC, eyebrow del hero, y el texto/comillas del callout de "idea central". Nunca como fondo de superficie grande.
- **Carmesí profundo** (`#821B24` / `crimson-deep`): texto dentro de los callouts (blockquote) y del código inline. Da más peso al rojo cuando va sobre fondo `crimson-whisper` en bloques largos de texto, evitando que el rojo puro sature un párrafo entero.

### Neutral
- **Tinta** (`#1A1A1A` / `ink`): color de texto principal en todo el cuerpo del documento.
- **Tinta suave** (`#4A4A4A` / `ink-soft`): texto del tag "Mejor"; un gris oscuro que no compite con el carmesí del tag "Evita".
- **Secundario** (`#666666` / `text-secondary`): subtítulos del hero, texto de tabla, enlaces del TOC en reposo.
- **Tenue** (`#9A9A9A` / `text-muted`): labels en mayúsculas (toc-label, card-meta, master-rule label), nunca texto de lectura.
- **Blanco** (`#FFFFFF` / `surface-white`): fondo base de toda la página.
- **Niebla** (`#F8F8F8` / `surface-faint`): fondo de cards y bloques de código.
- **Tinte de papel** (`#F4F4F4` / `surface-tint`): fondo del tag "Mejor", de encabezados de tabla, de hover en enlaces del TOC.
- **Divisor claro** (`#ECECEC` / `divider-light`): líneas bajo encabezados h2, separadores de tabla y checklist.
- **Divisor** (`#E0E0E0` / `divider`): bordes de cards, tablas, bloques de código y del callout maestro.

### Acentos secundarios (uso puntual, no estructural)
- **Azul de enlace** (`#3478F6` / `link-blue`): exclusivo de hipervínculos dentro del contenido (`#content a`). No se usa en ningún otro componente.
- **Verde de confirmación** (`#47B172` / `success-green`): exclusivo del check (`✓`) de las listas de checklist.

### Named Rules
**La Regla del Acento Único.** El carmesí ejecutivo es el único color que compite por atención. Si una sección necesita un segundo color para distinguir algo, la respuesta correcta casi siempre es usar peso tipográfico o un tag con fondo neutro (`crimson-whisper` vs `surface-tint`), no un color nuevo.

**La Regla Anti Side-Tab.** Ningún componente usa `border-left` o `border-right` como acento de color. El contraste entre "Evita" y "Mejor" se resuelve con una píldora de fondo (`tag-avoid` / `tag-good`), nunca con un borde lateral. Esta regla nació de una corrección explícita durante el desarrollo del playbook: la primera versión usaba `border-left` en las cards y se reemplazó deliberadamente.

## 3. Typography

**Display/Body/Label Font:** Proeduca Sans (fallback: -apple-system, BlinkMacSystemFont, Segoe UI, Arial, sans-serif)

**Character:** Una sola familia tipográfica en todo el sistema. La jerarquía se construye por escala y peso (40px/700 → 26px/700 → 18px/700 → 16px/400 → 12px/700 mayúsculas), no por mezcla de fuentes. Es deliberadamente austero: no hay una fuente "de marca" decorativa separada de la fuente de lectura.

### Hierarchy
- **Display** (700, 40px, line-height 1.15): título `<h1>` del hero. Aparece una sola vez por página.
- **Headline** (700, 26px, line-height 1.3): encabezados de sección (`##`, los 12 títulos numerados del playbook). Lleva un borde inferior sutil (`divider-light`) para separar secciones largas.
- **Title** (700, 18px, line-height 1.3): subtítulos dentro de una sección (`###`, p. ej. "Haiku", "Sonnet", "Opus" dentro de la sección 3).
- **Body** (400, 16px, line-height 1.65): texto de párrafo. Línea generosa (1.65) porque el contenido es denso y se lee en bloques largos.
- **Label** (700, 12px, letter-spacing 0.06em, uppercase): eyebrow del hero, label del TOC, `card-meta`, label del callout "idea central". Reservado a piezas cortas (≤4 palabras), nunca para frases completas.

### Named Rules
**La Regla de Una Familia.** Una sola tipografía para todo el sistema. Si algo necesita distinguirse, se distingue por peso y tamaño, no añadiendo una segunda fuente.

## 4. Elevation

El sistema es plano por defecto. Cards, tags, callouts, tablas y el bloque de cita maestro no llevan sombra: su separación del fondo viene del color de superficie (`surface-faint` / `surface-tint`) y de un borde de 1px en `divider`, nunca de elevación simulada. La única excepción es el bloque de código (`<pre>`), que lleva una sombra ambiental muy suave para señalar que es contenido "literal" (un comando, un prompt) y no prosa.

### Shadow Vocabulary
- **Sombra ambiental de código** (`box-shadow: 0 8px 24px rgba(0,0,0,0.06)`): exclusiva de `<pre>`. Separa visualmente el contenido copiable/ejecutable del resto del texto sin levantar la jerarquía visual del bloque.

### Named Rules
**La Regla de Planitud por Defecto.** Ningún componente usa sombra para parecer "elevado". La sombra existe únicamente como señal funcional (esto es código, cópialo), no como decoración de profundidad.

## 5. Components

Los componentes son serenos y seguros: ningún borde de acento, ninguna animación de entrada, ningún gradiente. El color y el peso tipográfico hacen todo el trabajo de jerarquía.

### Cards
- **Shape:** esquinas suavemente curvas (`border-radius: 12px`).
- **Background:** `surface-faint` (#F8F8F8) sobre fondo blanco, con borde de 1px en `divider` (#E0E0E0).
- **Padding:** 16px 18px.
- **Título:** `card-title`, carmesí ejecutivo, 13px/700.
- **Meta (opcional):** `card-meta`, texto tenue en mayúsculas, 11.5px/600, usado para mostrar "modelo · effort" en las cards de escenario.
- **Variante antipatrón:** layout en fila con un `badge-num` circular (22px, fondo `crimson-whisper`, texto `executive-crimson`) en vez de título.

### Tags (píldoras Evita/Mejor)
- **Shape:** completamente redondeada (`border-radius: 999px`).
- **Evita:** fondo `crimson-whisper` (#FAE8EA), texto `executive-crimson` (#AE2430).
- **Mejor:** fondo `surface-tint` (#F4F4F4), texto `ink-soft` (#4A4A4A).
- **Uso:** siempre dentro de un `card-title`, nunca como borde o decoración de la card completa.

### Callout (blockquote / "idea central")
- **Shape:** `border-radius: 16px`.
- **Background:** `crimson-whisper` (#FAE8EA).
- **Texto:** `crimson-deep` (#821B24), peso 600.
- **Uso:** una idea clave por callout, nunca un párrafo largo. Reservado para la frase que el lector debe recordar después de cerrar la pestaña.

### Tablas
- **Corner Style:** `border-radius: 12px`, con `overflow: hidden` para que el radio recorte las celdas internas.
- **Header:** fondo `surface-tint`, texto `text-secondary` en mayúsculas, 12.5px/700.
- **Filas:** separador de 1px en `divider-light`; hover sutil con `surface-faint`.

### Checklist
- **Estilo:** sin viñeta nativa; cada item lleva un check (`✓`) en `success-green` antes del texto.
- **Separador:** línea de 1px en `divider-light` entre items, sin línea en el último.

### Navegación (TOC lateral)
- **Estilo:** lista de enlaces de 14px, `text-secondary` en reposo.
- **Hover:** fondo `surface-faint`, texto `ink`.
- **Activo:** fondo `crimson-whisper`, texto `executive-crimson`, peso 600 — el único lugar donde el acento de marca ocupa un bloque de fondo, y solo para una fila a la vez.

## 6. Do's and Don'ts

### Do:
- **Do** usar el carmesí ejecutivo (`#AE2430`) solo en texto, labels, badges y el link activo del TOC — nunca como fondo de un bloque grande de contenido.
- **Do** resolver el contraste "Evita / Mejor" con píldoras de fondo (`tag-avoid` / `tag-good`), siguiendo la Regla Anti Side-Tab.
- **Do** mantener una sola familia tipográfica (Proeduca Sans) y construir jerarquía con peso y tamaño.
- **Do** usar `border-radius` entre 8px y 16px en todos los contenedores; nunca esquinas a 0 ni "pill" fuera de tags y eyebrows.
- **Do** mantener las cards planas (fondo + borde de 1px), sin sombra, salvo el bloque de código.

### Don't:
- **Don't** usar `border-left` o `border-right` mayor a 1px como acento de color en ninguna card, lista o callout — es el side-tab que PRODUCT.md prohíbe explícitamente y que el detector de antipatrones de este proyecto ya marcó una vez.
- **Don't** introducir gradientes, `background-clip: text`, glassmorphism decorativo, o clichés visuales de IA (robots, cerebros, circuitos, neones) — anti-referencia directa de PRODUCT.md.
- **Don't** usar el rojo de marca en más del 10% de cualquier vista; si una sección "se siente roja", reducir el número de elementos con `executive-crimson` antes de tocar cualquier otro token.
- **Don't** mezclar una segunda familia tipográfica "para variar"; toda variación se resuelve con la escala existente.
- **Don't** añadir sombras decorativas a cards, tags o callouts; la única sombra del sistema es la del bloque de código.
- **Don't** escribir listas de bullets sueltos sin una frase de contexto antes — el problema editorial que esta reescritura del playbook corrigió respecto a la versión anterior.
