---
name: web-cliente
description: >
  Genera una landing page HTML vanilla de una sola página para negocios locales chilenos
  (estéticas, clínicas dentales, spas, peluquerías, tatuajes, barberías, etc.) con el objetivo
  de impresionar al dueño del negocio y venderle el sitio. El sitio se despliega en Vercel y se
  sube a GitHub para que el cliente no pague hosting. Siempre HTML puro, un solo archivo index.html.
  Úsalo cuando el usuario diga "hazme una landing para [negocio]", "crea el sitio de [negocio]",
  "genera la web para [nombre]", "tengo info de una estética/clínica/negocio", "quiero hacer
  la landing del cliente", o cuando pegue datos de Google Maps o Instagram de un negocio.
  También actívalo si el usuario dice "tengo el instagram de [negocio]" o "encontré este
  negocio sin web".
---

# Landing Negocio Local

Genera una landing page HTML vanilla profesional y moderna para negocios locales chilenos,
lista para subir a GitHub y desplegar en Vercel.

---

## Contexto del proyecto

El objetivo es **impresionar al dueño del negocio antes de que sepa que existe el sitio**.
Álvaro desarrolla el sitio primero, lo despliega en Vercel con un subdominio de prueba, y
luego lo contacta para vendérselo. Por eso la primera impresión es todo.

- **Stack**: HTML vanilla, CSS en `<style>`, JS en `<script>` — todo en un solo `index.html`
- **Despliegue**: Vercel (sin costo de hosting para el cliente)
- **Control de versiones**: GitHub Desktop → repositorio privado

---

## Paso 1 — Investigar el negocio

Con la información que entregue el usuario (nombre, comuna, link de Instagram, Google Maps u otro), investigar y extraer:

### Desde Instagram (PRIORIDAD MÁXIMA para identidad visual)

**OBLIGATORIO**: Si el usuario entrega un link o handle de Instagram, SIEMPRE navegar al perfil e inspeccionar las publicaciones antes de diseñar. La paleta de colores del sitio se define aquí.

- **Paleta de colores real del negocio**: analizar las últimas 9-12 publicaciones del feed. Identificar:
  - Color dominante de fondo/ambiente en las fotos
  - Color de acento que usan en textos, logos o gráficas
  - Tonalidad general: ¿es cálido, frío, oscuro, luminoso, pastel, vibrante?
  - Si tienen logo visible, extraer los colores exactos del logo
- **Imágenes**: intentar descargar fotos reales del negocio para usar en la landing. Si no se puede descargar directamente, usar las URLs de las imágenes embebidas.
- **Nombre real y slogan** si existe
- **Servicios** mencionados en publicaciones o en la bio
- **Número de WhatsApp** si está en la bio
- **Estilo visual general**: ¿usan filtros oscuros? ¿fotos luminosas? ¿estética minimalista o recargada? Esto define el tono del diseño.

### Desde Google Maps
- **Dirección exacta** para la sección de ubicación
- **Horarios de atención**
- **Teléfono**
- **Reseñas reales de clientes** — extraer 3 opiniones reales con nombre y estrellas si están disponibles. Si no hay reseñas, generar 3 opiniones verosímiles y representativas del tipo de negocio.
- **Categoría de servicios**

### Si no hay imágenes reales disponibles
Buscar en la web imágenes de representación del tipo de negocio que sean de alta calidad. Insertar como imágenes de hero o secciones visuales usando URLs directas.

---

## Paso 2 — Definir identidad visual (ANTES de escribir código)

### Regla de oro: los colores los define el negocio, no una plantilla

La identidad visual del sitio debe sentirse como una extensión natural de la marca del negocio. **Nunca usar colores genéricos sin justificación.**

### Prioridad 1: Colores extraídos del Instagram

Si se pudo navegar al Instagram del negocio:
- Usar el **color dominante de su feed** como color de acento principal del sitio
- Usar la **tonalidad general** (cálida/fría/oscura) para definir fondos y textos
- Si el negocio tiene estética dark (fotos oscuras, filtros oscuros), el sitio puede usar fondo oscuro
- Si el negocio tiene estética luminosa/pastel, el sitio debe reflejar eso

### Prioridad 2: Deducción inteligente por rubro

Si NO se pudo acceder al Instagram o el negocio no tiene presencia visual clara, deducir los colores por rubro. **Cada rubro tiene su propia personalidad visual — los colores deben transmitir la energía correcta del negocio:**

| Rubro | Paleta recomendada | Personalidad visual |
|-------|-------------------|---------------------|
| Estética / spa / nail | Rosa suave `#E8A0BF`, dorado `#C9A96E`, crema `#FFF8F0` | Elegante, relajante, femenino, luminoso |
| Clínica dental / salud | Azul claro `#4A9EBF`, verde menta `#2ECC8A`, blanco | Profesional, limpio, confianza |
| Peluquería / barbería clásica | Café cálido `#8B5E3C`, crema, dorado oscuro | Cálido, tradicional, confiable |
| Barbería moderna | Negro `#1A1A1A`, dorado `#D4A537`, blanco | Urbano, premium, masculino |
| Estudio de tatuajes | Negro `#0D0D0D`, rojo oscuro `#8B0000`, gris `#333` | Dark, artístico, contracultural, bold |
| Piercing / body art | Negro, violeta `#6B21A8`, plateado `#C0C0C0` | Edgy, alternativo, moderno |
| Restaurante / comida | Naranja cálido `#E85D26`, rojo `#C0392B`, crema | Apetitoso, cálido, acogedor |
| Café / pastelería | Beige `#F5E6D3`, café suave `#A0785A`, rosa empolvado | Acogedor, artesanal, delicado |
| Gimnasio / crossfit | Negro, naranja energético `#FF6B35`, rojo | Potente, energético, dinámico |
| Yoga / pilates / bienestar | Verde sage `#87AE73`, lavanda `#B4A7D6`, crema | Calma, natural, equilibrio |
| Tienda de ropa / boutique | Depende del estilo — analizar el rubro específico | Varía: streetwear ≠ alta costura ≠ vintage |
| Mecánica / taller | Azul industrial `#1B3A5C`, naranja, gris oscuro | Robusto, confiable, técnico |
| Veterinaria | Verde naturaleza `#4CAF50`, azul cielo, blanco | Cuidado, amigable, natural |

**IMPORTANTE**: Esta tabla es una guía, no una regla rígida. Si el rubro no aparece, deducir la personalidad visual correcta pensando en: ¿qué siente el cliente cuando entra a este tipo de negocio? Los colores del sitio deben evocar esa misma sensación.

### Lo que NUNCA debe pasar
- Un estudio de tatuajes con colores pastel rosa
- Una estética con fondo negro y rojo sangre
- Una clínica dental con colores de restaurante de comida rápida
- Que dos sitios de rubros distintos se vean iguales
- Usar gradientes azul/morado genéricos de template de IA

---

## Paso 3 — Estructura de la landing

El sitio debe tener **estas secciones en este orden**:

1. **Hero** — Nombre del negocio, tagline breve, CTA principal ("Reserva tu hora" / "Contáctanos")
2. **Quiénes somos** — Descripción corta del negocio, valores, años de experiencia si se sabe
3. **Servicios** — Cards o grid con los servicios principales, con icono o imagen representativa
4. **Por qué elegirnos** — 3 o 4 razones diferenciadoras (atención personalizada, productos de calidad, etc.)
5. **Opiniones** — 3 reseñas de clientes reales (desde Google Maps) o verosímiles, con nombre y estrellas. **Agregar el icono de Google (logo multicolor oficial en SVG inline) al lado del nombre del cliente** para reforzar que son reseñas reales extraídas de Google Maps.
6. **Medios de pago** — Iconos o badges de: Débito, Crédito, Transferencia
7. **Ubicación** — Dirección + mapa embebido de Google Maps (iframe)
8. **Contacto** — Teléfono, email si hay, horarios y **botones de contacto directo**: botón de WhatsApp (abre chat prellenado), botón de llamar (`tel:`) y botón de Instagram. **NO incluir formulario de contacto bajo ninguna circunstancia** — solo botones de acción directa.
9. **Footer** — Nombre del negocio, redes sociales, copyright

### Imágenes obligatorias en el demo

El sitio demo **DEBE incluir exactamente 3 imágenes reales del negocio** distribuidas así:

- **1 imagen en el Hero** — imagen principal, grande, de alto impacto. Puede ser fondo completo del hero o imagen destacada al lado del título.
- **2 imágenes en otra sección** — preferentemente en "Quiénes somos", "Servicios" o una sección visual intermedia. Deben complementar el contenido, no ser decorativas al azar.

**Prioridad de origen de las imágenes**:
1. Descargar directamente desde el Instagram del negocio (fotos reales del local, equipo o trabajo)
2. Si no es posible descargar, usar las URLs directas de las publicaciones del Instagram embebidas
3. Si no hay presencia en Instagram accesible, usar imágenes de stock de alta calidad representativas del rubro (Unsplash, Pexels) — pero **siempre 3 imágenes, nunca menos**

Las imágenes deben estar optimizadas visualmente: `object-fit: cover`, altura controlada, sin distorsión, y respetar la paleta visual del sitio.

---

## Paso 4 — Diseño y estilo

### Principios de diseño
- **Moderno pero NUNCA genérico de IA** — evitar: layouts de 3 columnas perfectas simétricas, gradientes azul/morado, tipografías Poppins + Inter combinadas de forma obvia, secciones con fondo gris claro alternas sin criterio, bordes redondeados uniformes en todo, sombras idénticas en todas las cards
- **Cada sitio debe sentirse único** — como si lo hubiera diseñado un diseñador que conoce el negocio, no un template que le cambiaron el color
- **Sencillo y limpio** — mucho espacio en blanco, jerarquía visual clara
- **Coherente con el rubro** — un sitio de tatuajes puede ser más dark y bold, un spa puede ser más aireado y suave. El diseño completo (no solo los colores) debe reflejar el tipo de negocio

### Colores
- **Se definen en el Paso 2** — seguir estrictamente la prioridad: Instagram primero, deducción por rubro segundo
- El color de acento se usa en: CTAs, links hover, bordes destacados, iconos activos
- El fondo general y la tonalidad (clara/oscura) deben ser coherentes con la personalidad visual definida

### Botón flotante de WhatsApp
- Siempre presente, esquina inferior derecha
- Color verde WhatsApp `#25D366`
- Ícono SVG de WhatsApp inline (no usar imagen externa)
- Al hacer click abre: `https://wa.me/56XXXXXXXXX?text=Hola,%20quiero%20más%20información`

### Tipografía
- Usar Google Fonts pero **una sola familia** — no mezclar dos fuentes de display
- Opciones recomendadas según rubro:
  - Estética / spa: `Cormorant Garamond` o `Playfair Display`
  - Dental / salud: `DM Sans` o `Nunito`
  - Tatuajes / piercing: `Space Grotesk` o `Bebas Neue`
  - Barbería moderna: `Oswald` o `Barlow Condensed`
  - Restaurante: `Lora` o `Merriweather`
  - General: `Plus Jakarta Sans`

### Menú móvil
- En desktop: nav superior horizontal con links
- En mobile (< 960px): nav superior con botón hamburguesa que abre un **drawer lateral o overlay full-screen** con los links de navegación
- **Nav superior y drawer deben ser totalmente opacos, sin transparencias ni `backdrop-filter`**. Fondo sólido (color de marca o blanco) para garantizar legibilidad sobre cualquier contenido al hacer scroll
- El drawer debe cerrarse al hacer click en un link o en un botón de cierre (X)

### Animaciones
- Sutiles: fade-in al hacer scroll en las secciones (Intersection Observer, sin librerías externas)
- Sin animaciones exageradas ni efectos de partículas

---

## Paso 5 — Estructura del archivo

Todo en un **único `index.html`** — sin carpetas, sin archivos externos salvo Google Fonts y el iframe de Maps.

### Objeto de datos del negocio
Al inicio del `<script>`, definir un objeto con todos los datos:

```javascript
const negocio = {
  nombre: "Nombre del Negocio",
  slogan: "Tagline corto",
  whatsapp: "56912345678",
  telefono: "+56 9 1234 5678",
  direccion: "Av. Ejemplo 123, Comuna, Santiago",
  horarios: "Lunes a Viernes 9:00 - 19:00 / Sábado 9:00 - 14:00",
  instagram: "@handle",
  colorPrincipal: "#E8A0BF",
  colorSecundario: "#2D2D2D",
  mapaEmbed: "URL_DEL_IFRAME_DE_GOOGLE_MAPS",
  servicios: [
    { nombre: "Servicio 1", descripcion: "Descripción breve" },
    { nombre: "Servicio 2", descripcion: "Descripción breve" },
  ],
  opiniones: [
    { nombre: "María González", estrellas: 5, texto: "Excelente atención, muy profesionales." },
    { nombre: "Carolina López", estrellas: 5, texto: "Super recomendado, volveré pronto." },
    { nombre: "Francisca Muñoz", estrellas: 5, texto: "El mejor lugar de la comuna." },
  ]
}
```

---

## Paso 6 — CTA y conversión

- **CTA principal en el hero**: botón grande que abre WhatsApp
- **CTA secundario** al final de secciones clave: link hacia contacto o WhatsApp
- **Texto de los CTAs**: directo — "Reserva tu hora", "Escríbenos", "Pide tu hora ahora"

---

## Notas importantes

- **No mencionar que fue desarrollado con IA** en ninguna parte del sitio
- **No usar Bootstrap, Tailwind ni ningún framework CSS** — CSS propio únicamente
- **No usar jQuery** — JS vanilla puro
- **Sin formularios de contacto** — nunca incluir `<form>` ni campos de input para contacto. Solo botones directos: WhatsApp, llamar (`tel:`) e Instagram
- **Mobile first** — el sitio debe verse perfecto en celular, responsive con media queries
- **Crédito de desarrollo en el footer** — siempre agregar al final del copyright: `· Desarrollado por <a href="https://alvarocofre.dev" target="_blank" rel="noopener">SICS</a>`. El enlace debe heredar el color del texto y tener `text-decoration: none`. SICS es la agencia de Álvaro.
- **Sin emojis en ninguna parte del sitio** — ni en títulos, botones, cards de servicios ni en ninguna sección
