# Interact2Hack 2027 · Decisiones de diseño (v2)

Rediseño de la propuesta para Desarrollo Web 1. Este documento explica **qué cambió y por qué**, para defenderlo en la presentación.

## 1. Diagnóstico (auditoría inicial)

| | Sitio oficial (interact2hack.com) | Mi versión 1 | Oportunidad |
|---|---|---|---|
| Estructura | Página larga tipo plantilla (Framer) | 3 pantallas con la misma composición | Una sola página con ritmo: cada sección con una composición distinta |
| Tipografía | Títulos grandes, pero todos iguales | Jerarquía correcta, sin tensión | Escala editorial extrema: titulares de 150–270 px junto a etiquetas mono de 12 px |
| Retos | Lista de 4 tarjetas | 5 tarjetas vacías (dato viejo del brief) | Convertirlos en una **selección de misiones** + un mini test |
| Inscripción | Formulario de prerregistro | Caja morada con fechas | Un **ticket de acceso**: el momento más memorable de la página |
| Cifras | Números sueltos | Dos números | Una **visualización del crecimiento** (139 → 247, +78 %) |
| Identidad | Nooby aparece pequeño | Sin mascota | Nooby como **protagonista del hero** |

Además, el sitio oficial cambió después del brief: ahora son **4 retos** (no 5), hay presentadores confirmados y el prerregistro está abierto. Actualicé todo con esa información oficial.

## 2. Dirección de arte: «consola / acreditación»

La idea central: **entrar a Interact2Hack se siente como encender una consola y recibir tu pase.**

- **Brutalismo editorial:** filetes gruesos de 2 px, índices de sección (§01–§08), titulares enormes y mucho espacio negativo. Da carácter sin recurrir a efectos.
- **Interfaz de juego:** arranque tipo consola, misiones seleccionables, contador de horas, código Konami. Conecta con la cultura hacker y con el reto de videojuegos.
- **Festival tecnológico:** cinta de datos en movimiento, cuenta regresiva y ticket de acceso.
- **Tipografía monoespaciada del sistema** para etiquetas y datos, la «voz de máquina» que contrasta con Big Shoulders. No añade peso porque usa la fuente que ya trae el dispositivo.

**Lo que evité a propósito:** glassmorphism, tarjetas redondeadas, degradados por todas partes y neón cyberpunk. Respeto las reglas del brandboard «Señal Neón»:
- Fondo negro.
- Lima solo para datos y estados activos.
- Un solo bloque morado sólido protagonista: el ticket.
- Texto en tinta sobre morado.
- Esquinas rectas: uso chaflanes (esquinas cortadas en diagonal), que siguen siendo líneas rectas.

## 3. Sección por sección

| Sección | Decisión | Por qué |
|---|---|---|
| **Hero** | Titular de gran formato partido («INTERACT / 2HACK» con el 2 en lima y HACK en contorno), Nooby flotando, cuadrícula y foto en capas que reaccionan al cursor, ruido digital, coordenadas del cursor, cuenta regresiva real y datos clave en formato HUD | Los primeros 5 segundos: identidad, fecha, lugar, duración y acción, sin hacer scroll |
| **Navegación** | Barra de comandos con indicador que sigue a la sección activa, barra de progreso lima, cabecera que se esconde al bajar y vuelve al subir, menú móvil a pantalla completa con números | Orientación constante sin estorbar la lectura |
| **§01 Evento** | Manifiesto que se ilumina palabra por palabra al hacer scroll + ficha técnica | Contar el evento como historia, no como lista |
| **§02 Retos** | Selección de misiones (pestañas accesibles), cada una con ilustración animada propia: invasor pixelado, wireframe con cursor, terminal y megáfono con barras. Mini test «Encuentra tu reto» | Inspirado en los menús de los videojuegos. No inventé los retos: la empresa y el brief se revelan el viernes 19 |
| **§03 32 horas** | Recorrido de 5 pasos con contador de horas y barra que avanzan con el scroll | Que el visitante se imagine participando |
| **§04 Cronograma** | Tres días con pestañas y **tres composiciones distintas**: foto + texto, foto panorámica con texto superpuesto, texto + foto girada | El brief pide no repetir tres tarjetas iguales |
| **§05 Impacto** | 247 gigante, barras de crecimiento, cifras verificadas, galería editorial de tamaños distintos con visor (teclado incluido), videos recap grandes | Generar confianza con datos y fotos reales |
| **§06 Inscripción** | Ticket con muescas, talón perforado, código de barras e inclinación 3D con el cursor; enlaza al **prerregistro oficial** | No simulo inscripciones ni invento precios |
| **§07 Aliados** | Niveles: presentan (NTT DATA, Supabase), organizan (USFQ MI, NESTLab) y auspiciantes 2026 en cinta | Sin espacios vacíos: solo nombres confirmados |
| **§08 FAQ** | Índice editorial + Nooby programando | Respuestas oficiales del evento |
| **Footer** | «Nos vemos el 19.02.2027», INTERACT2HACK gigante con letras que reaccionan, pista del easter egg y aviso de que es una propuesta académica | Cierre memorable y transparente |

## 4. Detalles para descubrir

- **Arranque de consola** (una vez por visita).
- **Easter egg:** el código Konami (↑ ↑ ↓ ↓ ← → ← → B A) o escribir «nooby» activa el «Modo hack».
- **Indicador de exploración:** muestra cuántas secciones has visitado (por ejemplo, «5/9»).
- **Botones magnéticos** que se acercan al cursor.

## 5. Accesibilidad y rendimiento

- **Sin librerías:** HTML, CSS y JavaScript propios. Nada que instalar ni pagar, y compatible con GitHub Pages.
- **«Reducir movimiento»:** sin arranque, parallax, magnetismo, cintas ni apariciones. Todo el contenido se ve igual.
- **Teclado:** pestañas con flechas, Inicio y Fin; visor con flechas y Esc; menú con Esc; foco visible en todo.
- **HTML semántico** con landmarks y encabezados en orden, texto alternativo en las fotos y áreas táctiles de al menos 44 px.
- **Videos de YouTube** que cargan solo al hacer clic; imágenes con carga diferida.
- **Probado** en 360, 768 y 1440 px: sin scroll horizontal ni errores de consola.

## 6. Qué es oficial y qué es mío

**Oficial (cliente):** logos, fotos, Nooby, textos de los retos, FAQ y cifras.
**Mío:** la dirección de arte, la arquitectura, los textos editoriales (manifiesto, recorrido de 32 horas, titulares), las ilustraciones SVG, las interacciones y el código.
