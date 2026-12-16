# Interact2Hack 2027 · Decisiones de diseño

> **Versión actual: 3.0 «Mission Control».** Las secciones 1–6 de abajo explican la v2, que sigue siendo la base.

## v3.0 · Mission Control

**Concepto:** entrar a Interact2Hack es ingresar al centro de operaciones del hackathon. Quien visita no es solo un visitante: es un futuro participante que explora sus misiones.

### Auditoría de la v2 (qué se sentía genérico)
- Casi todo eran **rectángulos con borde iguales**: el panel de misión, el test, los pasos de las 32 horas, las cifras y los aliados.
- El test parecía un **formulario de casillas**.
- **Nooby era una imagen fija.**
- La cuenta regresiva eran **cajas genéricas** debajo del texto.
- Las 32 horas eran **una lista de tarjetas** sin atmósfera.
- Los videos usaban la **miniatura de YouTube**.

### Qué cambió y por qué
| Parte | Decisión | Por qué |
|---|---|---|
| **Hero** | Composición asimétrica: titular a la izquierda y, a la derecha, Nooby sobre un **pedestal de selección de personaje**, encima de un **suelo 2.5D en perspectiva**. «2027» gigante en capa trasera. Las capas se mueven a distintas velocidades con el cursor. Reloj «T-menos» conectado con una línea técnica y datos en un HUD numerado | Que en 5 segundos se entienda qué es, cuándo es y cómo participar, con una imagen memorable. Sin 3D pesado: todo es CSS |
| **Entrada** | Arranque breve (solo la primera visita) y secuencia coordinada de ≈1,4 s: suelo, titular, pedestal, caída de Nooby y reloj | Una entrada con intención, sin pantallas de carga largas |
| **Nooby** | Pasa de imagen a **personaje**: animación en reposo, reacciona al clic, guía discreta en la esquina con **mensajes según la sección**, **3 estados** (llamas, programando y arcade, todos oficiales), salta al elegir una misión, celebra el test y guarda un secreto si lo tocas 5 veces. Se puede silenciar | Personalidad sin ser un chatbot ni tapar contenido |
| **Misiones** | Selección de personaje: 4 «unidades» con **patrón propio** (píxeles, retícula de puntos, líneas de código, ondas). Cada misión tiene su **color de acento**, transición propia (pixelado, barrido, tecleo, pulso), ilustración, perfiles, habilidades y el botón **«Seleccionar esta misión»**, que se guarda en el navegador | Explorar se siente como un juego. Los colores nuevos salen de la marca y de Nooby (cian y el naranja de sus llamas) y solo se usan en esta experiencia |
| **Test** | 4 preguntas en **tarjetas con iconos**, barra de progreso, opción de volver atrás, resultado con **perfil** (Game Maker, Experience Designer, Product Builder o Creative Strategist), **explicación** («3 de tus 4 respuestas…»), repetir, explorar la misión y **descargar la tarjeta en PNG** | Una experiencia, no un formulario. La tarjeta aclara que no es una acreditación oficial |
| **32 horas** | Narrativa en primera persona con 6 etapas. Un **cielo que cambia** (día → tarde → atardecer → noche de código → amanecer), un reloj de horas y una línea de progreso. La noche de código es oscura y cinematográfica | Transmitir emoción. Las horas están marcadas como **representación narrativa**, no como horario oficial |
| **Cronograma** | Consulta rápida por día: «Qué pasa», «Momento clave», «Lleva» | No repite la narrativa: sirve para consultar |
| **Impacto** | **Bento asimétrico**: 247 con gráfica comparativa, cifras con iconos, fotos con revelado por máscara y proporción 2 de 3 en forma de bloques. Tira de fotos deslizable, visor a **pantalla completa** con teclado y videos con **portadas propias** | Un reporte de impacto editorial, solo con datos verificados |
| **Pase** | Acreditación coleccionable: **reflejo holográfico** que sigue al cursor, **textura de seguridad**, sello gráfico generado, ID propio, **color y nombre de tu misión**, aviso «vista previa · no es una inscripción confirmada» y **descarga en PNG** | Recompensa la exploración sin simular una inscripción. El prerregistro sigue siendo el oficial |
| **Exploración** | Puntos lima en el menú para secciones sin visitar, progreso **que se conserva al recargar**, logros (secciones y secretos) en el menú móvil y el footer, y un botón para reiniciar el progreso | Gamificación opcional: nada bloquea la inscripción |
| **Celular** | «Inscríbete» siempre visible en la cabecera, junto al menú | El brief lo exige |

### Técnica
- Sin librerías nuevas: no hacía falta GSAP, porque las animaciones son CSS y un poco de JavaScript.
- Las preferencias se guardan solo en el navegador (`localStorage`): nada se envía a ningún servidor.
- Las imágenes descargables se generan con `<canvas>`.
- Con «reducir movimiento» se apagan la entrada, el parallax, el magnetismo, el confeti y las animaciones de Nooby.
- Al integrar la v3 eliminé 199 reglas de CSS que ya no se usaban.

---

## Base: v2 «consola / acreditación»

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
