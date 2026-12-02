# Vocabulario de layouts para pedirle a la IA

> **Idea central:** no le pidas a la IA "hacelo más lindo". Pedile el **nombre** del layout. Un nombre de industria activa un patrón concreto; un adjetivo estético activa el promedio genérico. Fuente: video de la cuenta "capa zero" (TikTok), diciembre de 2026, cargado por Tomás. Los prompts en inglés se copian tal cual; los ejemplos de sitios son los que muestra el video.

## Los 5 nombres

| # | Layout | Qué es | Ejemplo en el video | Prompt para la IA | Ancla en este repo |
|---|---|---|---|---|---|
| 1 | **Bento grid** | Cajas de distintos tamaños, esquinas redondeadas, información densa por módulos | Apple.com (grilla de lanzamientos) | `bento grid layout, rounded cards of different sizes` | [`../estilos/bento-grids.md`](../estilos/bento-grids.md) |
| 2 | **Split screen** | Pantalla partida en dos: imagen o ilustración de un lado, texto y CTA del otro | Duolingo.com | `split screen layout: image left, copy right` | [patrón 1](./patrones-layout.md#1-hero-split-asimétrico-75) y [patrón 6](./patrones-layout.md#6-filas-de-feature-split-alternado-con-variación) |
| 3 | **Masonry** | Columnas que se apilan como ladrillos; los ítems no alinean en filas, se pegan en vertical | Unsplash.com | `masonry grid, staggered columns like Pinterest` | [`grillas.md` §2.6](./grillas.md#26-masonry-con-grid-lanes-mejora-progresiva) |
| 4 | **Hero full bleed** | Imagen o video de borde a borde, sin márgenes, con el titular encima | Patagonia.com | `full-bleed hero image with the headline on top` | [`grillas.md` §2.1](./grillas.md#21-la-grilla-de-página-con-líneas-con-nombre-full-bleed) |
| 5 | **Editorial asimétrico** | Rompe la grilla a propósito: bloques desfasados, superpuestos, estilo revista | Plantilla "Borough Barber" de Squarespace | `asymmetric editorial layout, broken grid, magazine style` | [`../estilos/editorial-revista.md`](../estilos/editorial-revista.md) y [`../estilos/grilla-rota.md`](../estilos/grilla-rota.md) |

## CSS de cada uno (para revisar lo que devuelve la IA)

- **Bento:** `display: grid` + `grid-column: span N` / `grid-row: span M` en las celdas, `gap` y `border-radius` uniformes. Definí pocos tamaños (por ejemplo 1×1, 2×1, 2×2) para que no quede caótico.
- **Split screen:** `grid-template-columns: 1fr 1fr` (o Flexbox con `flex: 1`). En mobile apilá en una columna; la imagen no tiene que tapar el CTA.
- **Masonry:** nativo con `display: grid-lanes` (Safari 26.4+, el resto detrás de flag a nov. 2026, ver [`grillas.md`](./grillas.md#26-masonry-con-grid-lanes-mejora-progresiva)). Con soporte amplio hoy: `column-count` / `column-gap` y `break-inside: avoid` en cada ítem. No uses `grid-template-rows: masonry`: esa sintaxis ya no es la spec.
- **Hero full bleed:** `min-height: 100svh`, `background-size: cover`, `background-position: center`, y una capa de contraste (overlay o degradé) para que el titular pase WCAG sobre la imagen.
- **Editorial asimétrico:** elementos en `grid-area` que se solapan, o `transform: translate()` y márgenes negativos con criterio. Mantené un eje de lectura claro; romper la grilla no es desordenar.

## Cómo usarlo en un prompt

1. Elegí el layout **antes** de pedir el diseño, según el tipo de página (ver `receta_por_proyecto` en [`layout.json`](./layout.json)).
2. Nombralo en el prompt y sumá el estilo y la paleta del repo (por ejemplo: "bento grid layout, rounded cards of different sizes, estilo SaaS oscuro, paleta X").
3. Si el resultado sale genérico, no pidas "más único": cambiá el nombre del layout o combiná dos (hero full bleed + bento debajo).
4. Pasá igual el [checklist de layout](./anti-patrones-layout.md#checklist-de-layout): un nombre correcto no evita el muro de tres cards ni el todo-centrado.

## Qué no cubre el video

Cuándo conviene cada uno según el rubro, accesibilidad ni performance. Para eso: [`../estilos/direccion-por-rubro.md`](../estilos/direccion-por-rubro.md), [`../ux/`](../ux/README.md) y [`../animaciones/accesibilidad-performance.md`](../animaciones/accesibilidad-performance.md). Los ejemplos de sitios reflejan lo que mostraba el video y pueden haber cambiado.
