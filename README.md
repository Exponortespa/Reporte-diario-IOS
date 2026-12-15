# Sistema de Reportes de Faena — Explonorte Spa

App PWA (instalable, offline) para crear reportes de faena, exportarlos a Excel y
enviarlos por WhatsApp con un enlace público generado en su propio servidor.
Incluye la **lista de 83 patentes** (patentes2.xlsx) precargada con **autocompletado**:
al escribir letras o números en el campo PATENTE se filtra y muestra la lista de
coincidencias; al elegir una se autocompletan equipo, marca, modelo y año. Si la
patente no está registrada, el conductor llena los datos manualmente.

---

## Estructura de carpetas

```
download/
├── README.md                   ← este archivo
├── APK_INDEPENDIENTE.md         ← cómo hacer la APK independiente del petrolero — LEER
├── IOS_INSTALL.md             ← instalar en iPhone (iOS) vía GitHub Pages + PWA — LEER
├── GUIA_DESPLIEGUE.docx        ← guía paso a paso (cPanel + GitHub + APK) — LEER
├── reportes_app.html           ← app en un solo archivo (fuente master, solo edición)
│
├── pwa/                        ← APP: archivos para subir al hosting / GitHub / APK
│   ├── index.html              (APP COMPLETA: HTML+CSS+JS + registro de SW — un solo index)
│   ├── manifest.webmanifest    (manifest PWA, start_url="./", scope="./")
│   ├── sw.js                   (Service Worker, caché v4)
│   ├── icon-192.png
│   ├── icon-512.png
│   ├── icon-maskable-512.png
│   ├── apple-touch-icon.png
│   ├── favicon-32.png
│   └── README.md               (documentación de la PWA)
│
└── servidor/                   ← SERVIDOR: endpoint PHP para subir Excel (cPanel)
    ├── upload_excel.php        (recibe el Excel + token, lo guarda, devuelve el enlace)
    ├── README.md               (paso a paso del enlace + solución de problemas)
    ├── uploads/                (carpeta donde se guardan los Excel subidos)
    │   ├── .htaccess           (seguridad: sin listado, sin ejecución de PHP)
    │   └── index.html          (página vacía para evitar listado del directorio)
    └── .well-known/
        └── assetlinks.json     (declara las apps Android que abren el dominio en TWA)
```

> **Un solo index, sin redirección**: `pwa/index.html` ES la app. Ya no hay
> `reportes_app.html` ni página de redirección en el bundle, lo que evita el conflicto
> al generar el APK con PWABuilder/Bubblewrap.

---

## Qué subir a cada sitio

### A) App (archivos estáticos) → carpeta `pwa/`
Suba **todo el contenido de `pwa/`** a su hosting. Opciones:
- **cPanel**: súbalos a `public_html/despachos/` (junto a la config del camión petrolero)
  o a una carpeta propia como `public_html/reportes/`.
- **GitHub Pages**: ponga el contenido de `pwa/` en la raíz del repo (o en `/docs`)
  y active Pages.
- **APK (Android)**: publique la PWA por HTTPS y use https://www.pwabuilder.com
  (Android → Package → Generate). Al haber un solo `index.html` con `start_url="./"`
  no hay conflicto de paquete. **Use un Package ID ÚNICO** (`spa.explonorte.reportesfaena`)
  y una **clave de firma nueva**, distintos a los de la APK del camión petrolero, para
  que ambas convivan como apps independientes (ver **APK_INDEPENDIENTE.md**).

La app es 100 % estática (HTML + JS). No necesita PHP para funcionar; el PHP solo se
usa para generar el enlace público del Excel al enviar por WhatsApp.

### B) Servidor (endpoint PHP) → carpeta `servidor/`
Suba **`upload_excel.php` y la carpeta `uploads/`** a `public_html/despachos/` en cPanel
(junto a la configuración del camión petrolero). Esto es lo que recibe los Excel y
devuelve el enlace. **Use el mismo token** que ya tiene configurado para el camión
petrolero (edite la línea `$TOKEN_CLAVE` dentro de `upload_excel.php`).

> **Importante**: la carpeta `uploads/` debe tener permisos de escritura (755 o 777).
> Si no existe, el script PHP intenta crearla.

---

## Configuración dentro de la app (una vez instalada)

1. Inicie sesión como **admin** (`admin` / `explo26`).
2. Vaya a la **pestaña CONFIGURAR** (solo admin).
3. Complete:
   - **ENDPOINT DE SUBIDA**: `https://www.explonortespa.com/despachos/upload_excel.php`
   - **TOKEN DE ACCESO**: el mismo token del camión petrolero.
4. Pulse **GUARDAR CONFIGURACIÓN** y luego **PROBAR SUBIDA**. Debe aparecer
   `✓ Servidor OK. Enlace: https://...`. El **DIAGNÓSTICO** de esa pestaña muestra el
   estado del endpoint, el token y la última subida.

Esto queda guardado en el dispositivo. En móvil, el Excel se adjunta directamente en
WhatsApp (Web Share API); en escritorio se sube al servidor y el enlace se incluye
automáticamente en el mensaje.

---

## Credenciales

- Administrador: `admin` / `explo26`
- Conductor: `conductor` / `Explonorte`

---

## Lista de patentes (flota) — autocompletado

Los **83 vehículos** de `patentes2.xlsx` se cargan automáticamente al abrir la app por
primera vez. Gestión (solo admin) en **PERSONAL → VEHÍCULOS / FLOTA**:
- Añadir un vehículo nuevo (patente, equipo, marca, modelo, año).
- **IMPORTAR LISTA**: pegar texto con una línea por vehículo
  `patente, equipo, marca, modelo, año` (coma o tabulación).
- Quitar un vehículo.

En el formulario de reporte, el campo **PATENTE** tiene **autocompletado**:
- Al enfocar el campo se muestran las patentes registradas.
- Al escribir letras o números (ej: `LRVR`, `89`, `mercedes`) se **filtra y muestra**
  la lista de coincidencias en un desplegable.
- Al hacer clic en una coincidencia (o navegar con ↑↓ + Enter) se llenan
  automáticamente **equipo, marca, modelo y año**.
- Si la patente **no está registrada**, los campos quedan vacíos y editables para
  llenarlos manualmente. Si cambió de una patente registrada a una no registrada,
  los datos del vehículo anterior se limpian automáticamente (no así lo que el
  conductor ya escribió a mano).

---

## Instalación en iPhone (iOS)
La misma PWA se instala en iOS; **no se necesita una APK diferente** ni App Store. La app
ya cumple los requisitos iOS: HTTPS, manifest, etiquetas Apple (`apple-mobile-web-app-capable`,
`apple-touch-icon`, `apple-mobile-web-app-title`, `theme-color`, `viewport-fit=cover`),
Service Worker (offline) y CSS `env(safe-area-inset-*)` para el notch / Dynamic Island.

Pasos: publique en **GitHub Pages** (o cPanel), abra la URL en **Safari** (no Chrome:
iOS solo instala PWAs desde Safari), pulse **Compartir → Añadir a pantalla de inicio**.
Queda como app nativa en pantalla completa y funciona offline. Detalle y solución de
problemas en **IOS_INSTALL.md**.

---

## Ver paso a paso completo

Vea **GUIA_DESPLIEGUE.docx** para las instrucciones detalladas de despliegue en
cPanel (carpeta `despachos`), GitHub y generación del APK, configuración del token
y pruebas.
