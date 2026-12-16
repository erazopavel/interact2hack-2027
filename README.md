# Interact2Hack 2027 · Sitio oficial (propuesta)

Sitio web de la tercera edición de **Interact2Hack**, el hackathon de la Universidad San Francisco de Quito (19, 20 y 21 de febrero de 2027, Campus Cumbayá). Proyecto final de **Desarrollo Web 1** (USFQ), sobre el brief del cliente: carrera de Diseño de Medios Interactivos de la USFQ y NESTLab.

**Sitio publicado:** https://erazopavel.github.io/interact2hack-2027/

Autor: Pavel Erazo.

## Objetivo

Conseguir inscripciones: que quien llega entienda en segundos qué es el evento, cuándo es y cómo inscribirse, sobre todo desde el celular.

## Tecnologías

- **HTML + CSS + JavaScript sin frameworks**, en un solo `index.html`. No hay que instalar nada ni compilar.
- Tipografías **Big Shoulders Display** y **Sora** (licencia SIL OFL), incrustadas en el CSS.
- Sistema visual del brandboard **«Señal Neón»** (negro, morado neón, lima, esquinas rectas).
- Publicado con **GitHub Pages**.

## Estructura

```
index.html                  Sitio completo (HTML, CSS y JS, sin librerías)
img/                        Fotos y logos oficiales, en JPG comprimido y PNG
CONTENIDO-PROVISIONAL.md    Qué contenido es provisional y dónde reemplazarlo
DECISIONES-DE-DISENO.md     Auditoría, dirección de arte y decisiones del rediseño (v2)
README.md                   Este archivo
```

Es una sola página con ocho secciones: Hero, §01 Evento, §02 Retos (selección de misiones + test «¿Qué tipo de hacker eres?»), §03 Experiencia de 32 horas, §04 Cronograma, §05 Impacto (cifras, galería y videos), §06 Inscripción (ticket), §07 Aliados y §08 FAQ.

**Versiones:** `v1-entrega` (tres pantallas) y `v2-rediseno` son etiquetas de respaldo en Git; `main` es la **v3.0 «Mission Control»**: selección de misiones con memoria, test con tarjeta descargable, Nooby interactivo, narrativa de 32 horas, reporte de impacto y pase coleccionable descargable.

## Cómo ejecutarlo en tu computadora

Opción rápida: abre `index.html` con doble clic en el navegador.

Opción recomendada (igual que en internet), con Python ya instalado en macOS:

```bash
python3 -m http.server 8000
```

Luego abre http://localhost:8000

## Cómo publicarlo

1. Sube los cambios a la rama `main` de este repositorio.
2. En GitHub: **Settings → Pages → Source: Deploy from a branch → `main` / `(root)`**.
3. En uno o dos minutos el sitio se actualiza en la URL de arriba.

## Requisitos del brief que cumple

- **Mobile-first** desde 360 px, con versiones para celular, tablet (desde 760 px) y escritorio (desde 1080 px), sin scroll horizontal.
- **Botón «Inscríbete» siempre accesible** en la barra superior (que reaparece al subir) y en el menú móvil.
- **Accesibilidad WCAG AA:** contraste, HTML semántico (`header`, `nav`, `main`, `footer`, encabezados en orden), texto alternativo en las fotos, navegación con teclado y foco visible, áreas táctiles de 44 px o más, enlace «Ir al contenido».
- **«Reducir movimiento»:** todas las animaciones se apagan si la persona lo pidió en su sistema.
- **Videos de YouTube** que solo cargan al hacer clic.
- **Imágenes optimizadas** con carga diferida (`loading="lazy"`).
- **Título, descripción, favicon y Open Graph** para compartir el enlace.
- **Contenido provisional marcado** en el código (`data-provisional`) y listado en `CONTENIDO-PROVISIONAL.md`.
- **Inscripción real:** el botón lleva al prerregistro oficial; no hay formularios simulados ni precios inventados. El pase y la tarjeta de perfil descargables indican que son conceptuales.
- **Privacidad:** la misión elegida, el progreso y los secretos se guardan solo en el navegador (`localStorage`); el footer tiene un botón para reiniciarlos.

## Proceso de diseño

Arquitectura de información → tres wireframes de escritorio → mockups (V1, V2 «Neón/Glitch») → V3 final → versiones de celular y tablet → implementación v1 → auditoría frente al sitio oficial → rediseño v2. Ver `DECISIONES-DE-DISENO.md`.

## Créditos

Fotos, logos y brandboard: Interact2Hack, USFQ Medios Interactivos y NESTLab (ediciones 2025 y 2026), entregados con el brief del proyecto. Nooby y los textos oficiales de retos y FAQ: sitio oficial interact2hack.com. Algunas fotos incluyen a participantes menores de edad: no reutilizar fuera de este sitio.
