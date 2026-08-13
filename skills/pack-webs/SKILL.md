---
name: pack-webs
description: >
  Genera un pack de sitios web estáticos (HTML vanilla + CSS + JS) para negocios locales chilenos
  que NO tienen sitio web registrado en Google Maps. Busca negocios en Google Maps por tipo (estética,
  dental, comida, etc.) y comuna, filtra los que no tienen web, revisa su Instagram para confirmar
  ausencia de sitio web y extraer el handle, y genera una carpeta por negocio con landing completa.

  Úsalo siempre que el usuario mencione: "pack de webs", "generar webs para negocios",
  "buscar negocios sin sitio web", "hacer landing para [tipo de negocio]", "crear webs en serie",
  "necesito webs para vender", o cuando describa querer generar múltiples sitios web para negocios
  locales de un mismo rubro. También actívalo si el usuario dice "quiero hacer lo mismo que con
  las estéticas" o "busca negocios sin web en [ciudad/comuna]".
---

# Skill: Pack de Webs para Negocios Locales

Genera múltiples sitios web para negocios locales que no tienen presencia web, listos para desplegar en Vercel.

---

## FLUJO COMPLETO

### PASO 1 — Recopilar parámetros (PREGUNTAR SIEMPRE)

Antes de hacer nada, pregunta al usuario:

1. **¿Qué tipo de negocio?** (estética, dental, comida, peluquería, veterinaria, etc.)
2. **¿En qué comuna(s) de Santiago?** (Maipú, Pudahuel, La Florida, etc.)
3. **¿Cuántos sitios quiere generar?** (recomendado: 5–15)

No avances hasta tener estas 3 respuestas.

---

### PASO 2 — Buscar negocios en Google Maps

Usa la herramienta `places_search` con múltiples queries para obtener negocios del tipo y comuna indicados.

Por cada negocio retornado, registra:
- `name`
- `address`
- `phone_number`
- `place_id`
- `rating` y `rating_count`
- `weekday_hours`
- `website` (campo clave — si existe, el negocio TIENE web y se descarta)
- `reviews` (los 3–5 mejores para testimonios)

**Filtro obligatorio:** Descartar cualquier negocio que tenga campo `website` en su ficha de Places. Solo continuar con los que NO tienen web registrada.

Si después de filtrar quedan menos negocios que los solicitados, hacer más búsquedas en comunas cercanas o con variaciones del query.

---

### PASO 3 — Verificar Instagram (por cada negocio)

Para cada negocio que pasó el filtro:

1. Buscar en web: `site:instagram.com "[nombre negocio]" [comuna]`
2. Si se encuentra el perfil de Instagram:
   - Revisar la descripción/bio buscando URL de sitio web
   - Si tiene URL en bio → **descartar** el negocio (tiene web)
   - Si NO tiene URL → **conservar** y guardar el handle (@usuario)
3. Si no se encuentra Instagram → conservar el negocio, marcar Instagram como "No encontrado"

Registrar por negocio:
- `instagram_handle` (ej: `@centro_almamaipu`) o `null`
- `instagram_url` (ej: `https://instagram.com/centro_almamaipu`) o `null`

---

### PASO 4 — Seleccionar los mejores prospectos

Con los negocios validados, seleccionar los N solicitados priorizando:
1. Mayor cantidad de reseñas (prueba social = más fácil de convencer)
2. Rating alto (4.5+)
3. Tiene Instagram activo (más presencia = más motivados en tener web)
4. Nombre de marca claro (no solo nombre de persona)

Mostrar al usuario la lista final con nombre, dirección, teléfono, rating y Instagram antes de generar las webs. Esperar confirmación.

---

### PASO 5 — Asignar paleta de colores

Cada negocio recibe una paleta **única**. Nunca repetir la misma combinación.

Consulta el archivo `references/paletas.md` para las paletas disponibles por tipo de negocio.

Asignar en orden rotativo, asegurando variedad visual entre todas las webs del pack.

---

### PASO 6 — Generar las webs

Por cada negocio, crear una carpeta `NN-nombre-negocio/` con:

```
NN-nombre-negocio/
├── index.html
├── style.css
├── script.js
└── img/
    └── logo-placeholder.svg
```

Leer `references/estructura-web.md` para la estructura HTML exacta, secciones requeridas y código base.

Leer `references/diseno.md` para las reglas de diseño: tipografías, animaciones, componentes.

**Reglas críticas de generación:**
- Stack: HTML vanilla + CSS + JS puro. Sin frameworks, sin npm.
- Diseño limpio, moderno, humano — NO estética genérica de IA
- Hero con imagen de fondo (gradiente CSS que simula foto hasta que el cliente la reemplace)
- Botón WhatsApp flotante con número extraído de Google Maps
- 3 testimonios reales con nombre del autor extraídos de Google Maps reviews
- Botón "Ver reseñas en Google" con link directo: `https://www.google.com/maps/place/?q=place_id:PLACE_ID`
- Ícono y link de Instagram si se encontró el handle
- Mensaje pre-cargado en WhatsApp: `Hola! Vi su página web y me gustaría agendar una hora`
- Meta tags SEO: title, description, og:title, og:description
- Año dinámico en footer via JS

**Responsividad OBLIGATORIA — sin excepciones:**
- Mobile-first: diseñar desde 375px hacia arriba
- Breakpoints: 375px (mobile), 768px (tablet), 1024px (desktop)
- NUNCA usar `h-screen` — siempre `min-height: 100dvh`
- NUNCA usar posicionamiento absoluto en mobile sin fallback
- Menú hamburguesa obligatorio bajo 768px — overlay pantalla completa
- Imágenes con `max-width: 100%` y `object-fit: cover` siempre
- Hero en mobile: columna única, texto legible sobre fondo oscuro (no depender de foto)
- Grids de 2+ columnas → colapsan a 1 columna bajo 768px
- Padding mínimo lateral en mobile: `1.2rem`
- Botón WhatsApp flotante: siempre visible en mobile, nunca tapado por contenido

**UX OBLIGATORIA — estándares mínimos:**
- Nav fija con transición al hacer scroll (transparente → sólida)
- Scroll suave entre secciones (`scroll-behavior: smooth`)
- Fade-in al entrar en viewport con IntersectionObserver (sin librerías)
- Hover states en TODOS los elementos interactivos (links, botones, cards)
- Transiciones de 0.3s ease en hover — nunca instantáneas, nunca lentas
- Botón primario con feedback visual en `:active` (`transform: scale(0.98)`)
- Formularios con labels visibles (nunca solo placeholder)
- Mapa embed para la dirección — nunca solo texto
- Sección de testimonios/reseñas siempre presente (prueba social)
- Footer con dirección, horario y teléfono — información mínima de contacto
- Todas las imágenes con atributo `alt` descriptivo
- Contraste de texto mínimo AA (texto claro sobre fondos oscuros y viceversa)
- Sin layout shift visible al cargar (reservar espacio para imágenes con aspect-ratio)

---

### PASO 7 — Resumen final

Al terminar, mostrar tabla con:

| # | Negocio | Comuna | Teléfono | Instagram | Carpeta |
|---|---------|--------|----------|-----------|---------|
| 1 | Nombre  | Maipú  | +56 9... | @handle   | `01-nombre/` |

---

## ARCHIVOS DE REFERENCIA

- `references/paletas.md` — Paletas de colores por tipo de negocio
- `references/estructura-web.md` — HTML base, secciones y componentes
- `references/diseno.md` — Reglas de diseño, tipografías, animaciones

Lee el archivo relevante justo antes de necesitarlo, no todos al inicio.
