# Instalar la app en iPhone (iOS) vía GitHub Pages + PWA

La app **ya es una PWA** y funciona en iPhone **sin generar una APK diferente**: el mismo
`pwa/index.html` que usa Android sirve para iOS. No existe un "HTML aparte para iOS"; el
archivo único sirve para Android, iPhone y escritorio. En iOS la instalación se hace desde
**Safari** ("Añadir a pantalla de inicio"), no desde una tienda ni desde una APK.

---

## Requisitos (ya cumplidos por la app)
- **HTTPS** — GitHub Pages lo da automáticamente. iOS **exige** HTTPS para instalar PWAs.
- `manifest.webmanifest` con `name`, `icons`, `start_url="./"`, `scope="./"`,
  `display: standalone`.
- Etiquetas Apple en el `<head>` de `index.html` (ya presentes):
  - `<meta name="apple-mobile-web-app-capable" content="yes">`
  - `<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">`
  - `<meta name="apple-mobile-web-app-title" content="Reportes Faena">`
  - `<link rel="apple-touch-icon" href="apple-touch-icon.png">` (180×180, sin transparencia)
  - `<meta name="viewport" content="...,viewport-fit=cover">` (manejo del notch)
  - `<meta name="theme-color" content="#0b2537">`
- **Service Worker** (`sw.js`) registrado → funciona **offline**.
- CSS con `env(safe-area-inset-*)` → el contenido no queda bajo el notch / Dynamic Island
  ni el home indicator al abrirse como app instalada.

---

## Paso 1 — Publicar la app en GitHub Pages
1. Cree un repo en GitHub (ej: `reportes-faena`).
2. Suba **el contenido de la carpeta `pwa/`** a la raíz del repo (o a `/docs`). Deben quedar
   en la raíz de lo publicado: `index.html`, `manifest.webmanifest`, `sw.js` y los PNG.
3. En el repo: **Settings → Pages**. Source: *Deploy from a branch*.
   Branch: `main` / `(root)` (o `main` / `/docs` si los puso ahí). **Save**.
4. Espere 1–2 minutos. La app quedará en:
   `https://USUARIO.github.io/reportes-faena/`

> También puede subirla a cPanel (`public_html/despachos/`) y usar esa URL; el proceso de
> instalación en iPhone es idéntico. Lo importante es que la URL sea HTTPS.

---

## Paso 2 — Instalar en el iPhone
1. Abra **Safari**. (Importante: Chrome y Firefox de iOS **no** pueden instalar PWAs; solo
   Safari.)
2. Vaya a la URL de la app: `https://USUARIO.github.io/reportes-faena/`.
3. Inicie sesión una vez (para que cargue datos y el Service Worker cachee la app).
4. Pulse el botón **Compartir** (el cuadrado con la flecha hacia arriba, abajo en Safari).
5. Elija **"Añadir a pantalla de inicio"** (Add to Home Screen).
6. Confirme el nombre (**Reportes Faena**) y pulse **Añadir**.
7. Aparece el ícono en la pantalla de inicio. Al abrirlo, la app se lanza **en pantalla
   completa, como una app nativa**, sin la barra de Safari, y funciona **sin conexión**.

---

## Paso 3 — Configurar el servidor de Excel (una vez instalada)
Igual que en Android:
1. Entre como **admin** / `explo26`.
2. Pestaña **CONFIGURAR**.
3. Complete:
   - **ENDPOINT DE SUBIDA**: `https://www.explonortespa.com/despachos/upload_excel.php`
   - **TOKEN DE ACCESO**: el mismo token del camión petrolero.
4. **GUARDAR CONFIGURACIÓN** → **PROBAR SUBIDA**. Debe aparecer `✓ Servidor OK`.
   Queda guardado en el dispositivo.

---

## Notas iOS
- **Actualizaciones**: cuando suba cambios a GitHub, al abrir la app con Internet el
  Service Worker trae la nueva versión (network-first). Si no se actualiza, cierre la app
  del todo (app switcher) y ábrala de nuevo con conexión.
- **WhatsApp**: en iPhone el Excel se adjunta al compartir por WhatsApp vía la Web Share
  API (igual que Android). Si iOS no permite adjuntar en algún caso, la app usa el enlace
  público del servidor.
- **Icono**: iOS usa `apple-touch-icon.png` (180×180). iOS le pone las esquinas redondeadas
  automáticamente; el PNG **no debe tener transparencia**. Use el incluido en `pwa/`.
- **Sin App Store**: no necesita publicar en ninguna tienda para uso interno. Si más
  adelante la quiere en la App Store, se empaqueta con Capacitor, pero no es necesario.

---

## Solución de problemas iOS
| Síntoma | Causa / solución |
| --- | --- |
| No aparece "Añadir a pantalla de inicio" | Use **Safari** (no Chrome/Firefox) y cargue la página completa. |
| Se abre en Safari con barra, no como app | iOS no leyó el manifest o se instaló antes de tenerlo. Borre el ícono, abra Safari, fuerce recarga y vuelva a "Añadir a pantalla de inicio". |
| El ícono se ve blanco/negro | El `apple-touch-icon.png` debe ser 180×180 **sin transparencia**. Use el incluido. |
| No funciona offline | Abra la app **una vez con Internet** para que el Service Worker cachee; luego funciona sin conexión. |
| No actualiza tras subir cambios | Cierre la app del todo (app switcher) y ábrala con conexión; el SW trae la nueva versión. |
| El topbar queda bajo la muesca/notch | Ya corregido: la app usa `env(safe-area-inset-top)`. Si pasa en una versión vieja, vuelva a "Añadir a pantalla de inicio" tras actualizar. |
