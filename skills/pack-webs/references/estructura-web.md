# Estructura HTML base para webs de negocios locales

Cada web se genera en 3 archivos: `index.html`, `style.css`, `script.js`.

---

## index.html — Estructura de secciones (en orden)

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>[NOMBRE NEGOCIO] — [TIPO] en [COMUNA]</title>
  <meta name="description" content="[DESCRIPCIÓN SEO 155 chars]">
  <meta property="og:title" content="[NOMBRE NEGOCIO]">
  <meta property="og:description" content="[DESCRIPCIÓN OG]">
  <meta property="og:type" content="website">
  <link rel="stylesheet" href="style.css">
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <!-- Font link según diseno.md -->
</head>
<body>

  <!-- 1. NAV -->
  <!-- Logo (texto) + links ancla + botón CTA -->

  <!-- 2. HERO -->
  <!-- Fondo: gradiente CSS (reemplazable con foto real)
       Headline fuerte + subtítulo + botón WhatsApp CTA primario
       Rating de Google Maps si tiene 4.0+ -->

  <!-- 3. SERVICIOS -->
  <!-- Lista de 4–6 servicios reales del negocio
       Extraídos de Google Maps reviews o nombre del negocio
       Sin precios (el cliente los agrega) -->

  <!-- 4. NOSOTROS / HISTORIA -->
  <!-- 2–3 párrafos sobre el negocio
       Si hay reseñas, extraer datos para construir historia creíble
       Si no, usar texto genérico pero cálido para el tipo de negocio -->

  <!-- 5. TESTIMONIOS -->
  <!-- 3 reseñas reales de Google Maps
       Nombre, estrellas en SVG, texto de la reseña
       Botón "Ver todas las reseñas en Google" → link directo al place_id -->

  <!-- 6. CONTACTO / UBICACIÓN -->
  <!-- Dirección, teléfono, horarios (de Google Maps)
       Mapa embed: https://maps.google.com/maps?q=[DIRECCIÓN URL-ENCODED]&output=embed
       Botón WhatsApp secundario -->

  <!-- 7. FOOTER -->
  <!-- Nombre, Instagram si tiene, año dinámico via JS -->

  <!-- FLOTANTE: botón WhatsApp fijo -->
  <!-- href="https://wa.me/56[NÚMERO]?text=Hola%21+Vi+su+p%C3%A1gina+web+y+me+gustar%C3%ADa+agendar+una+hora" -->

  <script src="script.js"></script>
</body>
</html>
```

---

## Sección HERO — variantes de fondo

**Sin foto real** (cliente la reemplaza después):
```css
.hero {
  background: linear-gradient(135deg, var(--accent-dark) 0%, var(--accent) 60%, var(--soft) 100%);
}
```

**Con foto de Unsplash** (solo si se sabe que existe):
No usar. Preferir el gradiente CSS — es más seguro y el cliente reemplaza con sus fotos.

---

## Botón WhatsApp flotante

```html
<a class="whatsapp-float" 
   href="https://wa.me/56XXXXXXXXX?text=Hola%21+Vi+su+p%C3%A1gina+web+y+me+gustar%C3%ADa+agendar+una+hora"
   target="_blank" rel="noopener" aria-label="Contactar por WhatsApp">
  <svg viewBox="0 0 24 24" fill="currentColor" width="28" height="28">
    <path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347z"/>
    <path d="M12 0C5.373 0 0 5.373 0 12c0 2.117.549 4.106 1.51 5.833L0 24l6.335-1.652A11.954 11.954 0 0012 24c6.627 0 12-5.373 12-12S18.627 0 12 0zm0 21.818a9.818 9.818 0 01-5.007-1.375l-.36-.214-3.727.977.994-3.634-.235-.374A9.818 9.818 0 012.182 12C2.182 6.58 6.58 2.182 12 2.182S21.818 6.58 21.818 12 17.42 21.818 12 21.818z"/>
  </svg>
</a>
```

---

## Testimonios — estructura HTML

```html
<div class="testimonio">
  <div class="t-stars">
    <!-- 5 SVG estrellas filled -->
  </div>
  <p class="t-text">"[TEXTO RESEÑA DE GOOGLE MAPS]"</p>
  <span class="t-autor">— [NOMBRE AUTOR GOOGLE MAPS]</span>
</div>
```

---

## script.js — base mínima

```js
// Año dinámico en footer
document.getElementById('year').textContent = new Date().getFullYear();

// Nav transparente → sólido al hacer scroll
const nav = document.querySelector('nav');
window.addEventListener('scroll', () => {
  nav.classList.toggle('scrolled', window.scrollY > 60);
}, { passive: true });

// Fade-in al entrar en viewport
const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => {
    if (e.isIntersecting) {
      e.target.classList.add('visible');
      observer.unobserve(e.target);
    }
  });
}, { threshold: 0.1 });

document.querySelectorAll('.fade').forEach(el => observer.observe(el));
```
