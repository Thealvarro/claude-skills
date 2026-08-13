# Reglas de diseño — Pack de Webs

Estas reglas garantizan que cada web se vea profesional y humana, nunca genérica de IA.

---

## TIPOGRAFÍAS

Usar siempre Google Fonts. Dos fuentes por web: una para títulos, una para cuerpo.

### Combinaciones por tipo de negocio

**Estética / Spa / Belleza:**
- Título: `Cormorant Garamond` (serif elegante)
- Cuerpo: `DM Sans`

**Dental / Salud:**
- Título: `Plus Jakarta Sans` (semi-bold, moderno)
- Cuerpo: `Inter`

**Restaurante / Comida:**
- Título: `Playfair Display` (serif editorial)
- Cuerpo: `Inter`

**Peluquería / Barbería:**
- Título: `Bebas Neue` (display impactante)
- Cuerpo: `DM Sans`

**Veterinaria / Mascota:**
- Título: `Nunito` (redondeado, amigable)
- Cuerpo: `Inter`

**Genérica:**
- Título: `Outfit` (moderno neutro)
- Cuerpo: `Inter`

---

## REGLAS DE DISEÑO

### Lo que NO hacer (anti-clichés de IA)
- No usar gradientes morado/azul/rosa neón
- No usar cards con sombras pesadas y esquinas muy redondeadas
- No emojis en UI
- No textos tipo "Eleva tu experiencia", "Descubre la diferencia", "Transforma tu vida"
- No contadores animados con números
- No layouts de 3 columnas iguales

### Lo que SÍ hacer
- Layout asimétrico en hero (texto a la izquierda, visual a la derecha)
- Tipografía con jerarquía clara: un titular grande, subtítulo más pequeño
- Secciones con suficiente espacio blanco
- Transiciones `ease-out` de 0.3–0.5s en hover states
- Fade-in al scroll con IntersectionObserver (no usar librerías)
- Botón primario: fondo sólido color accent, sin sombra exterior, hover más oscuro
- Botón secundario: outline 1–2px, fondo transparente

---

## CSS — Variables base

```css
:root {
  /* Colores — reemplazar con paleta asignada */
  --bg: #F8F7F4;
  --text: #181614;
  --accent: #4A6858;
  --accent-dark: #2C4036;
  --soft: #E0EBE4;

  /* Tipografía */
  --font-title: 'Playfair Display', serif;
  --font-body: 'Inter', sans-serif;

  /* Espaciado */
  --max-w: 1200px;
  --section-py: 5rem;
  --gap: 2rem;
}
```

---

## CSS — Patrones reutilizables

### Nav
```css
nav {
  position: fixed;
  top: 0; left: 0; right: 0;
  z-index: 100;
  padding: 1.4rem 3rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
  transition: background 0.4s ease, padding 0.4s ease;
}
nav.scrolled {
  background: var(--bg);
  padding: 0.9rem 3rem;
  border-bottom: 1px solid rgba(0,0,0,0.06);
}
```

### Fade-in
```css
.fade {
  opacity: 0;
  transform: translateY(20px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade.visible {
  opacity: 1;
  transform: translateY(0);
}
.fade.d1 { transition-delay: 0.1s; }
.fade.d2 { transition-delay: 0.2s; }
.fade.d3 { transition-delay: 0.3s; }
```

### Botón primario
```css
.btn-primary {
  display: inline-block;
  padding: 0.85rem 2rem;
  background: var(--accent);
  color: #fff;
  font-size: 0.85rem;
  font-weight: 500;
  letter-spacing: 0.04em;
  border: none;
  cursor: pointer;
  transition: background 0.3s ease;
  text-decoration: none;
}
.btn-primary:hover { background: var(--accent-dark); }
```

### WhatsApp flotante
```css
.whatsapp-float {
  position: fixed;
  bottom: 2rem;
  right: 2rem;
  z-index: 999;
  width: 56px;
  height: 56px;
  background: #25D366;
  color: #fff;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 16px rgba(37,211,102,0.35);
  transition: transform 0.2s ease;
}
.whatsapp-float:hover { transform: scale(1.08); }
```

### Testimonios — grid asimétrico
```css
.testimonios-grid {
  display: grid;
  grid-template-columns: 1.2fr 1fr;
  gap: 1.5rem;
}
.testimonios-grid .testimonio:first-child {
  grid-row: 1 / 3;
}
@media (max-width: 768px) {
  .testimonios-grid { grid-template-columns: 1fr; }
  .testimonios-grid .testimonio:first-child { grid-row: auto; }
}
```

---

## RESPONSIVE — CSS obligatorio

Mobile-first. Todo layout se escribe para 375px primero, luego se expande con `@media (min-width: 768px)`.

```css
/* Contenedor base */
.container {
  width: 100%;
  max-width: var(--max-w);
  margin: 0 auto;
  padding: 0 1.2rem;
}
@media (min-width: 768px) {
  .container { padding: 0 2rem; }
}
@media (min-width: 1024px) {
  .container { padding: 0 3rem; }
}

/* Hero mobile — texto siempre legible */
.hero {
  min-height: 100dvh;   /* NUNCA h-screen */
  position: relative;
  display: flex;
  flex-direction: column;
  justify-content: flex-end;
  padding: 7rem 1.2rem 3rem;
}
.hero-bg {
  position: absolute;
  inset: 0;
  z-index: 0;
  background: var(--accent-dark); /* fallback sin foto */
}
/* Si hay imagen de fondo */
.hero-bg img {
  width: 100%; height: 100%;
  object-fit: cover;
  opacity: 0.35; /* asegura legibilidad del texto */
}
.hero-content { position: relative; z-index: 1; }

@media (min-width: 768px) {
  .hero {
    display: grid;
    grid-template-columns: 1fr 1fr;
    padding: 0;
  }
  .hero-content {
    padding: 8rem 3rem 4rem;
  }
  .hero-bg {
    position: relative;
    grid-column: 2;
  }
  .hero-bg img { opacity: 1; }
}

/* Nav hamburguesa */
.nav-links {
  display: none;
}
.nav-links.open {
  display: flex;
  flex-direction: column;
  position: fixed;
  inset: 0;
  background: var(--text);
  justify-content: center;
  align-items: center;
  gap: 2rem;
  z-index: 150;
}
@media (min-width: 768px) {
  .nav-links {
    display: flex;
    flex-direction: row;
    position: static;
    background: none;
    gap: 2.5rem;
  }
  .nav-burger { display: none; }
}

/* Grids que colapsan */
.grid-2col {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.5rem;
}
@media (min-width: 768px) {
  .grid-2col { grid-template-columns: 1fr 1fr; }
}

.grid-3col {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1.2rem;
}
@media (min-width: 768px) {
  .grid-3col { grid-template-columns: 1fr 1fr; }
}
@media (min-width: 1024px) {
  .grid-3col { grid-template-columns: 1fr 1fr 1fr; }
}
```

---

## UX — Patrones obligatorios

### Feedback interactivo
```css
/* Todo elemento clickeable necesita estado hover y active */
.btn-primary:hover  { background: var(--accent-dark); }
.btn-primary:active { transform: scale(0.98); }

a, button { transition: all 0.3s ease; }
/* NUNCA transition: all 0s — siempre suavizar */
```

### Fade-in al scroll (IntersectionObserver — sin librerías)
```css
.fade {
  opacity: 0;
  transform: translateY(18px);
  transition: opacity 0.6s ease, transform 0.6s ease;
}
.fade.visible { opacity: 1; transform: translateY(0); }
.fade.d1 { transition-delay: 0.1s; }
.fade.d2 { transition-delay: 0.22s; }
.fade.d3 { transition-delay: 0.35s; }

/* En mobile reducir el desplazamiento */
@media (max-width: 768px) {
  .fade { transform: translateY(10px); }
}
```

### Nav scroll
```css
nav {
  position: fixed; top: 0; left: 0; right: 0;
  z-index: 100;
  transition: background 0.4s ease, padding 0.4s ease;
  padding: 1.4rem 1.2rem;
}
nav.scrolled {
  background: var(--bg);
  padding: 0.9rem 1.2rem;
  border-bottom: 1px solid rgba(0,0,0,0.07);
}
@media (min-width: 768px) {
  nav { padding: 1.6rem 3rem; }
  nav.scrolled { padding: 1rem 3rem; }
}
```

### Imágenes sin layout shift
```css
/* Reservar espacio antes de cargar */
.img-wrap {
  position: relative;
  overflow: hidden;
}
.img-wrap::before {
  content: '';
  display: block;
  padding-top: 66.67%; /* aspect ratio 3:2 */
}
.img-wrap img {
  position: absolute;
  inset: 0;
  width: 100%; height: 100%;
  object-fit: cover;
}
```

### Accesibilidad mínima
- Todo `<img>` lleva `alt` descriptivo (no vacío, no "imagen")
- Botón WhatsApp lleva `aria-label="Contactar por WhatsApp"`
- Nav hamburguesa lleva `aria-label="Abrir menú"` y `aria-expanded`
- Colores de texto: mínimo 4.5:1 contraste sobre el fondo

---

## HERO — gradientes por tipo de negocio (cuando no hay foto)

```css
/* Estética */
.hero { background: linear-gradient(135deg, #8C4A3C 0%, #C97D6E 60%, #F2E8E4 100%); }

/* Dental */
.hero { background: linear-gradient(135deg, #1A4A80 0%, #2B6CB0 60%, #DAEAF8 100%); }

/* Restaurante */
.hero { background: linear-gradient(135deg, #5C2218 0%, #8B3A2A 65%, #F5F0E8 100%); }

/* Peluquería */
.hero { background: linear-gradient(135deg, #14120A 0%, #B8962E 70%, #F0E8CC 100%); }

/* Veterinaria */
.hero { background: linear-gradient(135deg, #963C10 0%, #D4622A 65%, #FAE4D2 100%); }

/* Genérica */
.hero { background: linear-gradient(135deg, #2C4036 0%, #4A6858 65%, #E0EBE4 100%); }
```
