# Contenido provisional y dónde reemplazarlo

Todo lo provisional está marcado en `index.html` con un comentario `<!-- PROVISIONAL: ... -->` y el atributo `data-provisional`. Para encontrarlo, busca `PROVISIONAL` en el archivo.

| Contenido | Dónde está en `index.html` | Qué hacer cuando la organización lo confirme |
|---|---|---|
| Aliados 2027 (logos y niveles) | Sección Inicio → `ul.allies-list` | Cambiar cada `<li>` por el logo (`<img>` con `alt` = nombre de la empresa) en su nivel |
| Retos 2027 (nombre, empresa, categoría, descripción) | Sección Retos → `div.challenge-grid` | Reemplazar «RETO 0X» y «Empresa, categoría y descripción por confirmar» en cada tarjeta |
| Premios 2027 | Sección Retos → `section.prizes` | Añadir montos y condiciones; borrar «por confirmar» |
| Precios 2027 | Sección Evento → `section#inscripcion` | Escribir la tarifa por tipo de participante (2026: USD 10 USFQ y colegios, USD 15 público general) |
| Enlace de inscripción | `a#enlace-inscripcion` | Quitar `aria-disabled="true"`, añadir `href="ENLACE"` y cambiar el texto a «INSCRÍBETE». También apuntar los botones «INSCRÍBETE» del menú y del inicio a ese enlace si se prefiere ir directo |
| Respuestas de preguntas frecuentes | Sección Evento → `section.faq` | Reemplazar cada respuesta y borrar el aviso `p.faq-note` |
| Horarios de cada día | Sección Evento → `section.days` | Añadir la agenda detallada en cada tarjeta de día |

Confirmado por el brief (no es provisional): fechas del evento, fechas de inscripción, 5 retos, cifras 2025 y 2026, marca «Señal Neón», videos recap.
