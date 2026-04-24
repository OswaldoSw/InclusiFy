# 📱 InclusiFy PWA — Guía de instalación

## Archivos incluidos

| Archivo | ¿Para qué sirve? |
|---|---|
| `index.html` | Tu app web (ya modificada) |
| `manifest.json` | Le dice al celular cómo instalar la app |
| `sw.js` | Service Worker — hace que funcione offline |
| `icon-192.png` | Icono que verás en tu pantalla de inicio ⚠️ |
| `icon-512.png` | Icono en alta resolución ⚠️ |

> ⚠️ **Los íconos los tienes que crear tú** (ver instrucciones abajo)

---

## 🚀 Paso 1 — Sube los archivos a un servidor web

La PWA **necesita HTTPS** para funcionar. Opciones gratuitas:

### Opción A — GitHub Pages (recomendado, gratis)
1. Crea cuenta en [github.com](https://github.com)
2. Nuevo repositorio → sube los 4 archivos
3. Settings → Pages → Branch: main
4. Tu app estará en: `https://tuusuario.github.io/inclusify`

### Opción B — Netlify (más fácil, gratis)
1. Ve a [netlify.com](https://netlify.com)
2. Arrastra la carpeta con todos los archivos
3. ¡Listo! Te da URL automáticamente

### Opción C — Vercel (gratis)
1. Ve a [vercel.com](https://vercel.com)
2. Import → sube archivos
3. Deploy

---

## 🎨 Paso 2 — Crear los íconos

Necesitas 2 imágenes PNG con el logo de InclusiFy:
- `icon-192.png` → 192×192 px
- `icon-512.png` → 512×512 px

**Herramienta rápida**: [realfavicongenerator.net](https://realfavicongenerator.net)
- Sube una imagen cuadrada con tu logo
- Descarga el paquete
- Renombra los archivos según arriba

---

## 📲 Paso 3 — Instalar en el celular

### Android (Chrome)
1. Abre la URL de tu app en Chrome
2. Aparece un banner "Agregar a pantalla de inicio" → toca **Instalar**
3. O: menú ⋮ → "Instalar aplicación"

### iPhone (Safari)
1. Abre la URL en Safari
2. Toca el botón compartir **⬆️**
3. "Añadir a pantalla de inicio" → **Añadir**

---

## ✅ ¿Cómo sé que funciona?

- Aparece en tu pantalla de inicio como app nativa
- Se abre sin barra del navegador (pantalla completa)
- Funciona **sin internet** (modo offline)
- El ícono y nombre "InclusiFy" aparecen igual que una app

---

## 🔧 Estructura final de archivos

```
inclusify/
├── index.html       ✅ modificado
├── manifest.json    ✅ nuevo
├── sw.js            ✅ nuevo
├── icon-192.png     ⚠️ créalo tú
└── icon-512.png     ⚠️ créalo tú
```
