# Landing Flatpack – Muebles Deutschland

Proyecto listo para correr con **Vite + React + Tailwind**.

## 1) Ejecutar en tu PC

```bash
# Requisitos: Node.js 18+
npm install
npm run dev
```

Abre la URL que te mostrará la consola (por defecto http://localhost:5173).

## 2) Personalizar rápido

Edita `src/App.jsx` en la sección **BRAND**, **PRODUCTS** y **SHIPPING_RATES_BOB**:

```js
const BRAND = {
  name: "Muebles Deutschland",
  whatsappNumber: "591TU_NUMERO_AQUI",
  email: "ventas@mueblesdeutschland.bo",
  primary: "#000000",
  secondary: "#dd0000",
  accent: "#ffcc00",
  cityDefault: "Santa Cruz de la Sierra",
};
```

- Cambia `whatsappNumber` por tu número real (con código país **591**).
- Ajusta precios y textos en el array `PRODUCTS`.
- Ajusta costos de envío en `SHIPPING_RATES_BOB`.

## 3) Construir para producción

```bash
npm run build
npm run preview
```

Esto genera la carpeta `dist/`. Sube ese contenido a **Vercel**, **Netlify**, **Cloudflare Pages**, **GitHub Pages** o tu hosting.

## 4) SEO & Píxeles

- Abre `index.html` y edita `<title>` y la meta `description`.
- Inserta tus scripts de **GA4** y **Meta Pixel** en `index.html` antes de `</head>`.

## 5) Dominio

- En el panel de tu hosting (Vercel/Netlify), apunta tu dominio (ej. `flatpack.mueblesdeutschland.bo`) a la web.
- Agrega SSL (automático en Vercel/Netlify).

---

Si necesitas, puedo dejar ya configurado tu WhatsApp, logo y textos finales.
