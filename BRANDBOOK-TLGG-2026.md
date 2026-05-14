# Brand Book & Design System — TLGG (The Lead Generation Guys)

> **Web:** https://www.tlggpartners.com/
>
> **Propósito:** Guía completa del sistema de diseño de TLGG. Define paleta de colores, tipografía, logo, componentes, espaciado, voz de marca y reglas visuales. Este documento es la fuente de verdad para cualquier pieza de diseño o comunicación de TLGG.
>
> **Versión:** 2026.1 — Mayo 2026. Reemplaza toda versión anterior.

---

## Contenido del Kit

Este paquete incluye:

| Carpeta/Archivo | Contenido |
|-----------------|-----------|
| `BRANDBOOK-TLGG-2026.md` | Este documento — fuente de verdad del sistema de diseño |
| `logos/logo-TLGG-2026-full-claro.svg` | Logo completo (isotipo + LEAD GENERATION) para fondos oscuros |
| `logos/logo-TLGG-2026-full-oscuro.svg` | Logo completo para fondos claros |
| `logos/logo-TLGG-2026-iso-claro.svg` | Isotipo solo (TLGG.) para fondos oscuros |
| `logos/logo-TLGG-2026-iso-oscuro.svg` | Isotipo solo para fondos claros |
| `fonts/Inter-VariableFont_opsz,wght.ttf` | Inter Variable (pesos 100-900) |
| `fonts/Inter-Italic-VariableFont_opsz,wght.ttf` | Inter Variable Italic |
| `fonts/OFL.txt` | Licencia Open Font License |

---

## 1. Filosofía de Diseño

TLGG es una agencia B2B de prospección con IA. URL: https://www.tlggpartners.com/

El posicionamiento es **consultor senior, no vendedor**. La identidad visual comunica:

- **Autoridad sin pretensión** — frases directas, sin hype, sin exclamaciones
- **Modernidad sin frialdad** — tipografía contemporánea contrastada con un acento cálido (coral)
- **Resultados, no software** — vendemos servicio done-for-you, no herramientas
- **Less is more** — solo lo justo y necesario

**Principios fundamentales:**

1. **Bloques de color sólidos por sección.** Cada sección tiene un color de fondo propio. El cambio de color marca cambio de narrativa.
2. **Tipografía como protagonista.** Inter Black 900 lleva el peso visual. El coral funciona como acento puntual.
3. **Contraste invertido.** Fondo oscuro → texto marfil. Fondo marfil → texto oscuro.
4. **Espacio respiratorio.** No saturamos. Generoso espacio entre elementos.
5. **Coral con cuentagotas.** El acento coral nunca cubre grandes áreas. Solo CTAs, punto final de títulos, separadores activos, cifras destacadas.

---

## 2. Paleta de Colores

### 2.1 Los 5 Colores Oficiales

Estos son los ÚNICOS 5 colores permitidos. No se permite ningún color fuera de estos cinco. De estos 5 se derivan todos los estados, opacidades y variaciones.

| Nombre | Hex | RGB | Rol |
|--------|---------|-----|-----|
| **Gris topo** | `#2a2d35` | rgb(42, 45, 53) | Fondo oscuro principal |
| **Gris medio** | `#4a5568` | rgb(74, 85, 104) | Fondo neutro / acento |
| **Blanco marfil** | `#f7f7f5` | rgb(247, 247, 245) | Fondo claro / texto sobre oscuro |
| **Coral** | `#e85d4a` | rgb(232, 93, 74) | Acento principal · CTAs · marca |
| **Azulino** | `#3d5a80` | rgb(61, 90, 128) | Acento secundario · uso puntual |

### 2.2 Cómo Aplicar Cada Color

**Gris topo (`#2a2d35`)**
- Fondo principal del sitio, presentaciones, propuestas
- Es el color "default" — cuando dudes, usa topo
- Sobre topo, el texto va en marfil

**Gris medio (`#4a5568`)**
- Bloques secundarios, secciones intermedias
- Sirve para alternar sin saltar a un color claro
- También funciona como color de borde sutil

**Blanco marfil (`#f7f7f5`)**
- Fondo claro cuando queremos romper la intensidad
- Color de texto sobre fondos oscuros
- **Nunca usar blanco puro (#ffffff)** — siempre marfil

**Coral (`#e85d4a`)**
- El acento de marca. Es lo que el ojo busca primero.
- CTAs (botones primarios)
- Punto final del título hero (ej: "Aceleramos ingresos**.**")
- Separadores de sección activos (línea de 1px)
- Cifras destacadas, highlights
- **Nunca usar coral como fondo de área grande.** Es un acento puntual.

**Azulino (`#3d5a80`)**
- Acento secundario, opcional
- Se usa cuando necesitas un segundo highlight diferenciado del coral
- Útil en gráficos, datos comparativos, badges secundarios

### 2.3 Regla del 60-30-10

- **60% gris topo** (#2a2d35) — el color dominante
- **30% marfil** (#f7f7f5) — texto y bloques de respiro
- **10% coral** (#e85d4a) — acentos puntuales: CTAs, números, punto final de títulos

El gris medio y el azulino se reservan para acentos secundarios o piezas específicas.

### 2.4 Colores Derivados (Opacidades de los 5 base)

```css
:root {
  /* Colores primarios */
  --color-topo: #2a2d35;
  --color-medio: #4a5568;
  --color-marfil: #f7f7f5;
  --color-coral: #e85d4a;
  --color-azulino: #3d5a80;

  /* Texto sobre fondos oscuros (topo, medio) */
  --text-on-dark: #f7f7f5;
  --text-on-dark-secondary: rgba(247, 247, 245, 0.7);
  --text-on-dark-muted: rgba(247, 247, 245, 0.45);

  /* Texto sobre fondos claros (marfil) */
  --text-on-light: #2a2d35;
  --text-on-light-secondary: rgba(42, 45, 53, 0.7);
  --text-on-light-muted: rgba(42, 45, 53, 0.45);

  /* Bordes y divisores */
  --border-on-dark: rgba(247, 247, 245, 0.15);
  --border-on-light: rgba(42, 45, 53, 0.15);
  --border-active: #e85d4a;

  /* Tarjetas */
  --card-on-dark-bg: rgba(247, 247, 245, 0.04);
  --card-on-dark-border: rgba(247, 247, 245, 0.10);
  --card-on-light-bg: #ffffff;
  --card-on-light-border: rgba(42, 45, 53, 0.10);

  /* Hover */
  --hover-lighten: rgba(247, 247, 245, 0.08);
  --hover-darken: rgba(42, 45, 53, 0.08);
}
```

### 2.5 Mapa de Secciones por Color

| Tipo de bloque | Fondo | Texto | Acento |
|----------------|-------|-------|--------|
| Hero / Apertura | topo | marfil | coral (CTAs, punto final) |
| Sección institucional | topo | marfil | coral |
| Servicios | medio o topo | marfil | coral |
| Resultados / datos | marfil | topo | coral (cifras destacadas) |
| Testimonios | medio | marfil | coral |
| CTA final | topo | marfil | coral (botón) |
| Footer | topo | marfil | coral (link activo) |

**Regla de alternancia:** Si dos secciones consecutivas tienen el mismo color de fondo, agregar un divider sutil (línea coral de 1px) o cambiar a medio para una.

### 2.6 Lo que NO se Hace con Color

- NO usar negro puro (#000000) — siempre topo
- NO usar blanco puro (#ffffff) — siempre marfil (excepto bg de tarjeta sobre marfil)
- NO agregar verdes, amarillos, rosas, púrpuras, olivas u otros colores
- NO degradados de color (a lo sumo, fundidos suaves de opacidad)
- NO usar coral como fondo de sección o área grande
- NO mezclar más de 3 colores en un mismo bloque

---

## 3. Tipografía

### 3.1 Familia Única: Inter

Toda la marca usa **Inter** (Google Fonts). **No hay tipografía serif. No hay Playfair Display, ni cursivas decorativas.** El brandbook 2026 eliminó por completo el uso de serifs.

```
Familia:  Inter
Web:      https://fonts.google.com/specimen/Inter
Pesos:    300, 400, 500, 600, 700, 900
```

Los archivos de fuente variable están incluidos en la carpeta `fonts/` de este kit.

**Fallback CSS:**
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

### 3.2 Jerarquía Tipográfica

| Nivel | Peso | Tamaño | Line-height | Letter-spacing | Uso |
|-------|------|--------|-------------|----------------|-----|
| **H1 Hero** | Black 900 | 38-70px | 1.05 | -0.02em | Título principal de página/slide |
| **H1 Sección** | Black 900 | 32-56px | 1.1 | -0.02em | Título de sección |
| **H2** | Black 900 | 24-36px | 1.15 | -0.02em | Sub-secciones |
| **H3 Tarjeta** | Bold 700 | 18-22px | 1.35 | normal | Títulos de tarjeta / bloque |
| **Label** | Medium 500, uppercase | 11-14px | 1.4 | 0.12em | Etiquetas de sección |
| **Body** | Regular 400 | 15-18px | 1.65 | normal | Texto principal |
| **Body small** | Regular 400 | 13-15px | 1.6 | normal | Texto secundario, captions |
| **Quote** | Regular 400, italic | 15-18px | 1.6 | normal | Citas/testimonios |

### 3.3 Reglas Tipográficas Críticas

1. **H1 SIEMPRE en Black 900.** Es la regla más importante del brandbook. El peso 900 es el carácter de la marca.
2. **Letter-spacing negativo en titulares.** `letter-spacing: -0.02em` en H1/H2 — los titulares deben sentirse densos.
3. **Letter-spacing positivo solo en labels uppercase.** `letter-spacing: 0.12em` en labels.
4. **Italic solo para citas.** Nunca para énfasis dentro de un párrafo. Si necesitas enfatizar algo, usa Semibold 600.
5. **Uppercase solo en labels.** Nunca en títulos H1/H2 ni en body text.
6. **Línea de altura:** 1.05-1.15 para titulares, 1.6-1.7 para body.
7. **Ancho máximo de línea:** 65-70 caracteres en body.
8. **El acento coral en titulares:** Solo el punto final puede ir en coral. Ej: "No solo generamos leads. Aceleramos ingresos." — el punto final va en coral.

### 3.4 CSS de Referencia

```css
/* H1 Hero */
.hero-h1 {
  font-family: 'Inter', sans-serif;
  font-weight: 900;
  font-size: clamp(2.4rem, 5vw, 4.4rem);
  line-height: 1.05;
  letter-spacing: -0.02em;
  color: var(--color-marfil);
}

/* Label de sección */
.section-label {
  font-family: 'Inter', sans-serif;
  font-weight: 500;
  font-size: clamp(0.7rem, 1.2vw, 0.9rem);
  letter-spacing: 0.12em;
  text-transform: uppercase;
  color: rgba(247, 247, 245, 0.7);
}

/* Body */
.body-text {
  font-family: 'Inter', sans-serif;
  font-weight: 400;
  font-size: clamp(0.95rem, 1.5vw, 1.125rem);
  line-height: 1.65;
  color: var(--color-marfil);
}

/* Cifras destacadas */
.metric {
  font-family: 'Inter', sans-serif;
  font-weight: 900;
  font-size: clamp(2.5rem, 5vw, 4rem);
  color: var(--color-coral);
  letter-spacing: -0.02em;
  line-height: 1;
}

.metric-label {
  font-weight: 500;
  font-size: 0.85rem;
  text-transform: uppercase;
  letter-spacing: 0.08em;
  color: rgba(247, 247, 245, 0.7);
  margin-top: 8px;
}
```

### 3.5 Sustitutos por Plataforma

| Plataforma | Sustituto |
|-----------|-----------|
| Email signatures | Arial Black (títulos), Arial Regular (body) |
| Sistemas Apple | Helvetica Neue |
| Sistemas Microsoft | Segoe UI |
| Documentos Word/Docs | Arial |

---

## 4. Logo

### 4.1 Versiones Disponibles

Los logos están en la carpeta `logos/` de este kit:

| Archivo | Cuándo usarlo |
|---------|---------------|
| `logo-TLGG-2026-full-claro.svg` | Logo completo "TLGG." + "LEAD GENERATION" para fondos OSCUROS (topo, medio) |
| `logo-TLGG-2026-full-oscuro.svg` | Logo completo para fondos CLAROS (marfil) |
| `logo-TLGG-2026-iso-claro.svg` | Isotipo "TLGG." (sin texto LEAD GENERATION) sobre fondos OSCUROS |
| `logo-TLGG-2026-iso-oscuro.svg` | Isotipo sobre fondos CLAROS |

**Estructura del logo:** El isotipo "TLGG." va dentro de un contenedor con esquinas redondeadas. Las letras TLGG van en el color del fondo (topo sobre claro, marfil sobre oscuro), y **el punto final va siempre en coral** — es la firma de marca.

### 4.2 Reglas de Uso del Logo

- **Espacio de aire (clearspace):** Reservar alrededor del logo un área mínima equivalente al alto del propio logo. Nada debe invadir ese espacio.
- **Tamaño mínimo en pantalla:** 24px de altura (isotipo) / 80px de ancho (full).
- **Tamaño mínimo en impreso:** 8mm de altura.
- **El punto final del logo va siempre en coral.** Esa es la firma de marca.

### 4.3 Lo que NO se Hace con el Logo

- NO cambiar los colores del logo
- NO estirar, comprimir o deformar
- NO agregar sombras, brillos, contornos
- NO rotar
- NO usar el logo sobre imágenes/fotos sin un overlay sólido detrás
- NO usar PNG cuando hay SVG disponible
- NO reemplazar el punto coral por otro color

### 4.4 Posición del Logo

- **Sitio web:** Logo en el navbar, top-left
- **Presentaciones portada/cierre:** Logo full centrado o inferior izquierda
- **Presentaciones contenido:** Isotipo pequeño en esquina inferior izquierda
- **Carruseles LinkedIn:** Isotipo abajo derecha

---

## 5. Componentes

### 5.1 Section Header (Encabezado de Sección)

El patrón más recurrente en el sitio y presentaciones:

```
LABEL EN UPPERCASE
━━━━━━  (línea coral 1px, 48-80px de ancho)
Título en Inter Black 900.
```

- Label: Inter Medium 500, uppercase, letter-spacing 0.12em, color marfil al 70%
- Línea: 1px de alto, color coral, ancho 48-80px
- Título: Inter Black 900, letter-spacing -0.02em, color marfil

### 5.2 Botones

**Primario (filled coral):**
- Background: #e85d4a
- Border: 1px solid #e85d4a
- Text: #f7f7f5 (marfil)
- Padding: 14px 28px
- Border-radius: 4px
- Font: Inter SemiBold 600, 0.95rem
- Hover: #d44a37 (10% más oscuro)

**Secundario (ghost):**
- Background: transparent
- Border: 1px solid rgba(247, 247, 245, 0.25)
- Text: #f7f7f5
- Padding: 14px 28px
- Border-radius: 4px
- Font: Inter SemiBold 600, 0.95rem
- Hover: border-color rgba(247, 247, 245, 0.45)

### 5.3 Tarjetas

**Sobre fondo oscuro (topo/medio):**
- Background: rgba(247, 247, 245, 0.04)
- Border: 1px solid rgba(247, 247, 245, 0.10)
- Border-radius: 8px
- Padding: 32px

**Sobre fondo claro (marfil):**
- Background: #ffffff
- Border: 1px solid rgba(42, 45, 53, 0.10)
- Border-radius: 8px
- Padding: 32px

**Hover (cualquier tarjeta):**
- transform: translateY(-4px)
- box-shadow: 0 12px 32px rgba(0, 0, 0, 0.15)

### 5.4 Bloque de Cita / Testimonio

- Texto: Inter Regular 400, italic, line-height 1.6, color marfil
- Atribución: Inter SemiBold 600, 0.95rem, color marfil al 70%

### 5.5 Tabla de Datos

- Header: Inter Bold 700, 0.8rem, uppercase, letter-spacing 0.05em, fondo medio, texto marfil
- Celdas: Inter Regular 400, 0.9rem, border-bottom 1px solid border-on-dark, texto marfil

---

## 6. Iconografía

### 6.1 Estilo General

Los iconos son **outline/stroke** (contorno). Nunca rellenos sólidos, nunca 3D, nunca con gradientes.

- **Librería:** Lucide (lucide.dev)
- **Formato:** SVG inline preferido
- **Stroke width:** 1.5px
- **Fill:** none (NUNCA fill sólido)

### 6.2 Tamaños

| Contexto | Tamaño |
|----------|--------|
| Inline con texto | 16px |
| En tarjetas | 24px |
| Feature icon | 32-40px |
| Hero decorativo | 48px |

### 6.3 Colores de Iconos

- Sobre fondo oscuro → marfil al 70%
- Sobre fondo claro → topo al 70%
- Iconos de acento → coral (uso puntual)

---

## 7. Espaciado y Layout

### 7.1 Escala de Espaciado

| Token | Valor |
|-------|-------|
| xs | 4px |
| sm | 8px |
| md | 16px |
| lg | 24px |
| xl | 32px |
| 2xl | 48px |
| 3xl | 64px |
| 4xl | 96px |
| 5xl | 128px |

### 7.2 Contenedor

- Max-width: 1200px
- Padding lateral: 24px (mobile) / 48px (desktop 1024px+)
- Centrado con margin auto

### 7.3 Secciones

- Padding vertical: 96px
- Cada sección usa ancho completo con su color de fondo propio

### 7.4 Breakpoints

| Nombre | Ancho mínimo |
|--------|-------------|
| sm | 640px |
| md | 768px |
| lg | 1024px |
| xl | 1280px |

---

## 8. Animaciones y Transiciones

### 8.1 Scroll Reveal

- Entrada: fade-up (opacity 0 → 1, translateY 30px → 0)
- Duración: 0.6s ease
- Activación: al entrar en viewport (Intersection Observer)

### 8.2 Staggered Reveal (tarjetas en grids)

- Delay entre elementos: 100ms incremental
- Máximo 4 niveles de delay (0, 100, 200, 300ms)

### 8.3 Timing Functions

- Default: ease
- Out soft: cubic-bezier(0.25, 0.46, 0.45, 0.94)
- In-out: cubic-bezier(0.4, 0, 0.2, 1)

---

## 9. Voz y Tono de Marca

### 9.1 Reglas de Copy

- **Español neutro.** Sin voseo. "Tú", "puedes", "agenda", "escríbenos" — nunca "vos", "podés", "agendá".
- **Sin exclamaciones.** Punto final.
- **Frases cortas.** El consultor senior no necesita gritar.
- **Números como hechos, no como hype.** "11 deals en 8 meses" — no "11 INCREÍBLES deals".
- **Posicionamiento done-for-you.** Vendemos servicio, no software. Nunca "nuestra herramienta", siempre "nuestro equipo".

### 9.2 Léxico TLGG

| Sí usar | No usar |
|---------|---------|
| Pipeline | Embudo (en B2B) |
| Reuniones agendadas | Demos / leads calientes |
| Equipo de prospección | Equipo de ventas |
| Done-for-you | Software / plataforma |
| Conversación | Pitch |
| Caso de éxito | Story |
| ICP | Buyer persona |

---

## 10. Navegación Web

### 10.1 Navbar

- Position: fixed, top, full width, z-index 1000
- Background: rgba(42, 45, 53, 0.85) con backdrop-filter blur(12px)
- Links: Inter Medium 500, 0.85rem, uppercase, letter-spacing 0.08em, color marfil
- Hover: opacity 0.7

### 10.2 Estructura del sitio (tlggpartners.com)

**Navbar:** Servicios | Resultados | Quiénes somos | FAQ | [CTA: Agenda una llamada]

**Páginas:**
- Home (9 secciones)
- Servicios — Toolkit completo
- LinkedIn AI SDRs (página dedicada)
- Email Outreach (página dedicada)
- Inbound + Ads
- SalesVelocity
- Resultados / Casos de éxito
- Quiénes somos
- Contacto
- FAQ

**Footer:** 4 columnas (Servicios, Empresa, Recursos, Contacto)

---

## 11. DO's y DON'Ts

### DO's (Hacer)

- Usar Inter Black 900 para TODOS los H1/H2
- Respetar el patrón: label uppercase + línea coral + título Black 900 en cada sección
- Usar solo los 5 colores de la paleta + opacidades derivadas
- Coral solo para CTAs, cifras, puntos finales y separadores activos
- Animar entradas con fade-up al scroll
- Escalonar la aparición de tarjetas en grids
- Mantener generoso espacio entre secciones
- Usar iconos Lucide outline exclusivamente (stroke 1.5px, fill none)

### DON'Ts (No Hacer)

- NO usar Playfair Display ni ninguna serif (eliminado del brandbook 2026)
- NO usar negro puro (#000000) — siempre topo
- NO usar blanco puro (#ffffff) como color de texto — siempre marfil
- NO usar coral como fondo de sección entera
- NO usar iconos con relleno sólido (filled icons)
- NO usar sombras duras en tarjetas (solo sombras suaves en hover)
- NO usar animaciones llamativas (bounce, spin, slide agresivos)
- NO mezclar más de 3 colores en un mismo bloque
- NO usar itálica para énfasis (solo para citas/testimonios)
- NO usar exclamaciones en el copy
- NO usar voseo ni argentinismos
- NO mostrar precios en el sitio
- NO usar degradados de color

---

## 12. Referencia Rápida de CSS Variables

```css
:root {
  /* === PALETA (5 colores, no agregar más) === */
  --color-topo: #2a2d35;
  --color-medio: #4a5568;
  --color-marfil: #f7f7f5;
  --color-coral: #e85d4a;
  --color-azulino: #3d5a80;

  /* === TEXTO === */
  --text-on-dark: #f7f7f5;
  --text-on-dark-secondary: rgba(247, 247, 245, 0.7);
  --text-on-dark-muted: rgba(247, 247, 245, 0.45);
  --text-on-light: #2a2d35;
  --text-on-light-secondary: rgba(42, 45, 53, 0.7);
  --text-on-light-muted: rgba(42, 45, 53, 0.45);

  /* === BORDES === */
  --border-on-dark: rgba(247, 247, 245, 0.15);
  --border-on-light: rgba(42, 45, 53, 0.15);
  --border-active: #e85d4a;

  /* === TARJETAS === */
  --card-on-dark-bg: rgba(247, 247, 245, 0.04);
  --card-on-dark-border: rgba(247, 247, 245, 0.10);
  --card-on-light-bg: #ffffff;
  --card-on-light-border: rgba(42, 45, 53, 0.10);

  /* === TIPOGRAFÍA === */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;

  /* === ESPACIADO === */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  --space-2xl: 48px;
  --space-3xl: 64px;
  --space-4xl: 96px;
  --space-5xl: 128px;

  /* === TRANSICIONES === */
  --transition-fast: 0.2s ease;
  --transition-default: 0.3s ease;
  --transition-reveal: 0.6s ease;
}
```

---

*Brandbook TLGG · Versión 2026.1 · Mayo 2026 · https://www.tlggpartners.com/*
