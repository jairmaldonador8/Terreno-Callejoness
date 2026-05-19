# Hacienda Los Callejones · Montana Realty Co.

Landing page exclusiva para la propiedad **EB-VM8027** de Montana Realty Co., ubicada en Zona de Los Callejones, San Pedro Garza García.

**Propiedad:** Terreno de 6,700 m² + 400 m² de calles privadas, con residencia estilo hacienda de 1,888 m² firmada por el arquitecto **Eduardo Padilla**. Privada cerrada · alberca · jardín maduro · estacionamiento techado.

**Precio:** $11,200,000 USD

**Pincali:** <https://www.pincali.com/inmobiliarios/montanar_1/inmueble/terreno-en-venta-11-200-000-usd-en-san-pedro-garza-garcia>

---

## Stack

Sin build, sin dependencias, sin framework. Todo en un solo archivo HTML con CSS y JS inline. Las imágenes se cargan directamente desde el CDN de EasyBroker (las mismas que ve Pincali).

- **HTML + CSS + JS vanilla** (un solo `index.html`)
- **Imágenes:** servidas vía `assets.easybroker.com` (siempre actualizadas si el broker las actualiza en EasyBroker)
- **Tipografías:** Playfair Display (display/serif) + Outfit (sans), vía Google Fonts
- **Mapa:** iframe de Google Maps centrado en Los Callejones, San Pedro Garza García
- **Deploy:** Vercel, GitHub Pages, Netlify, o cualquier servidor estático

Mismo lenguaje visual que `Casa-Alfonso-Reyes` (paleta crema/grafito, tipografía editorial, animaciones suaves) pero con copy reorientado al ángulo del producto: **terreno + casa con doble vocación residencial/desarrollo**.

---

## Secciones

1. **Hero** — Vista aérea + título "Hacienda Los Callejones" + precio + CTAs
2. **Ribbon de stats** — 7 datos clave (6,700 m², 1,888 m², arquitecto, etc.)
3. **Position** — Doble lectura: refugio o lienzo en blanco
4. **Overview** — Vista interior + descripción narrativa + 2 pilares (habitar / invertir)
5. **Galería carrusel** — 12 imágenes con scroll horizontal + lightbox al tocar
6. **Ficha técnica** — 2 bloques (Superficie / Comercial) + grid de 8 amenidades con iconos
7. **Potential** — 3 caminos (residencia, desarrollo, adquisición patrimonial)
8. **Ubicación** — Mapa Google + amenidades cercanas (Calzada del Valle, Tec, hospitales)
9. **CTA / Formulario** — 3 pasos con scoring interno y dispatch a WhatsApp
10. **Footer**
11. **Sticky WhatsApp FAB** abajo a la derecha

---

## Formulario · filtrado de leads → WhatsApp

El formulario califica al lead en 3 pasos:

- **Paso 1 — Identidad:** nombre, WhatsApp, correo
- **Paso 2 — Intent:** perfil (chips: residencia / desarrollo / inversión / explorando), urgencia, forma de compra
- **Paso 3 — Budget:** rango de inversión ($9-11M / $11-13M / $13M+ USD) + mensaje

Score interno (A · HOT / B · WARM / C · NURTURE) basado en urgencia + forma de compra + presupuesto. Al enviar, arma un mensaje formateado y abre `wa.me/528123532365` en nueva pestaña.

---

## Cómo modificar el número de WhatsApp

Buscar y reemplazar `528123532365` en el archivo. Aparece en:

- Sticky FAB
- Footer (`tel:` y `wa.me`)
- Función submit del formulario

---

## Cómo intercambiar fotos

Las imágenes están servidas desde `assets.easybroker.com/property_images/5858027/...`. Si el broker sube nuevas fotos a EasyBroker, se reflejan automáticamente. Para usar otras fotos, busca el `src` en `index.html` y reemplázalo.

---

## Deploy

### Vercel (recomendado)

```bash
npx vercel --prod
```

### GitHub Pages

1. Push a GitHub
2. Settings → Pages → Branch: `main`, folder: `/`

### Netlify

Drag & drop en <https://app.netlify.com/drop>

---

## Créditos

- **Diseño & desarrollo:** VITA Studio
- **Cliente:** Montana Realty Co.
- **Propiedad:** EB-VM8027 · Hacienda Los Callejones, San Pedro Garza García
- **Año:** 2026
