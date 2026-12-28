# Changelog — Somos 10⁷

Formato: `YYYY-MM-DD | categoría | descripción`

## 2026-12-28

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Agregado el episodio 7 «Una de síndrome y odiseas» con su descripción y fecha de publicación. |
| **UI** | Las tarjetas de episodios muestran la descripción al desplegarla. |

## 2026-12-28

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Agregado el segundo video al especial de donaciones para Venezuela, entre los episodios 8 y 9 en orden cronológico. La descripción aclara que los datos del acopio corresponden a junio de 2026. |

## 2026-12-28

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Agregado el especial de donaciones «Desde Bolivia para Venezuela» antes del episodio 8, con descripción desplegable. |

## 2026-12-28

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Agregado el episodio 8 «Resiliencia y redes de apoyo» a `videosData.json` con su descripción y fecha de publicación. |

## 2026-12-28

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Agregado el episodio 9 «Navidad 2026» a `videosData.json` y a `#ultimo` con su descripción completa. |
| **Fix** | El render de episodios reconoce títulos con «episodio N». |

## 2026-12-06

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Sección `#ultimo` convertida de breaking news a archivo: pill "EMERGENCIA" → "Especial · Junio 2026", texto del terremoto reescrito en pasado, removidos llamados de urgencia ("¡AYUDA YA!", "Ahora mismo") |
| **UI** | Hero: fondo cambiado de `terremoto_foto_efe.jpg` a `banner.jpg` (vista de Santa Cruz, 356 KB vs 2.5 MB del PNG); removido CSS de emergencia (barra roja animada, latido, glow rojo) |
| **SEO** | og:image y twitter:image apuntan a `banner.jpg` (1584x672, image/jpeg) |
| **Config** | Skill `humanamente` vendorizado en `.devin/skills/` (copiado desde Statetty) |

## 2026-06-25

| Categoría | Descripción |
|-----------|-------------|
| **Content** | Sección `#ultimo` reemplazada con noticia de emergencia: Terremoto en Venezuela (video u83JUu047lc). Barra roja animada, pill "EMERGENCIA", label con latido, borde rojo glow. Nav/CTA actualizados a "Noticias" |

## 2026-06-07

| Categoría | Descripción |
|-----------|-------------|
| **Refactor** | i18n desinstalado: eliminados `js/i18n.js`, `es_VE.txt`, `es_BO.txt`; removidos todos los atributos `data-i18n` y `data-i18n-attr`; textos fijados en tuteo venezolano (es_VE). Footer © 2024 → 2026 |
| **Refactor** | Temporadas eliminadas: sección `#temporadas` → `#episodios`, removidos season-tabs y showSeason(), episodios ahora secuenciales (Episodio 1–5) sin numeración por temporada |
| **Refactor** | Episodios dinámicos: reemplazadas 5 cards estáticas por render desde `videosData.json` filtrando por playlist "Episodios". Se extrae n° y título temático vía regex, se muestra fecha de publicación, el más reciente recibe pill "Último" automático |
| **Feature** | Nueva sección "Emprendedores" con label "Detrás del negocio". Renderiza desde `videosData.json` filtrando por playlist "Emprendedores", reusa card style de entrevistas |

## 2026-06-06

| Categoría | Descripción |
|-----------|-------------|
| **Refactor** | CSS separado de `index.html` a `css/styles.css` |
| **Refactor** | i18n separado a `js/i18n.js` (cargado con `defer` en `<head>`) |
| **Refactor** | Lógica del sitio (nav, tabs, scroll, anillos) separada a `js/main.js` |
| **Refactor** | Firebase counter separado a `js/firebase-counter.js` (type="module") |
| **Refactor** | Sección ENTREVISTAS: cards generados dinámicamente desde `js/videosData.json`, filtrados por playlist "20 preguntas", ordenados por fecha descendente.~170 líneas menos en `index.html` |
| **Config** | Creación de `AGENTS.md` con directrices para OpenCode |
| **Config** | Creación de `PLAN.md` con estado actual y gaps del proyecto |
| **Config** | Creación de `CHANGELOG.md` para registro de cambios |
| **Config** | Creación de `MEJORAS.md` con 8 recomendaciones de diseño frontend |
| **Docs** | `es_VE.txt` actualizado |
| **UI** | Overlay de play en entrevistas oculto por defecto, visible solo en hover (como episodios) |
| **UI** | Podcast links: emojis reemplazados por SVGs inline (Spotify, Amazon Music, iVoox, YouTube) |
| **UI** | Hero: gradiente animado con `@keyframes heroGradient` (3 capas radiales, `background-position` en bucle 20s) |
| **UI** | Season tabs rediseñados: estilo underline (magazine), `::after` con `scaleX`, sin bordes/background |
| **UI** | Anillos orbitales: oculta la elipse de recorrido, solo visible el planetoide (dot) |

## 2026-06-05

| Categoría | Descripción |
|-----------|-------------|
| **UI** | Correcciones y arreglos visuales en `index.html` |
| **Docs** | Actualización de `README.md` |
| **UI** | Ajustes de layout y contenido |

## 2026-05-27

| Categoría | Descripción |
|-----------|-------------|
| **Feature** | Implementación de contador de visitantes activos vía Firebase (IP única, 30 min de ventana) |
| **Content** | Enlace a formulario de Páginas Blancas actualizado |

## 2026-05-26

| Categoría | Descripción |
|-----------|-------------|
| **i18n** | Migración de locale files de `.json` a `.txt` (para servirlos como `text/plain`) |
| **Content** | Equipo completado con Nathalie Laborit |
| **Content** | Agregadas entrevistas: Mariana Cubillán, Enden Hidalgo, Siria Useche, Giovanni Sánchez, Giorgio Cannatta, Adriana Justi, Bárbara Callama, Norce Lugo |
| **i18n** | Sistema de internacionalización con es_VE (default) y es_BO |
| **Feature** | Sección Páginas Blancas con formulario a Google Forms |
| **UI** | Hero con anillo orbital, scroll-spy, fade-in animations |
| **Content** | Temporada 1 con 5 episodios (YouTube embeds) |
| **UI** | Nav fijo con mobile toggle, footer con secciones |
| **SEO** | Open Graph, Twitter Cards, JSON-LD Schema.org (PodcastSeries) |
| **Infra** | Google Analytics (UA-84695-6) agregado |

## 2026-05-25

| Categoría | Descripción |
|-----------|-------------|
| **Infra** | Inicialización del proyecto `somos10e7` como subdirectorio estático |
| **Assets** | Imágenes: banner, portada, domingo.png, siria.png |
