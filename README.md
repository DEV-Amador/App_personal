# App_personal

pwa_personal

## Organizador Personal — PWA

App para organizar **horarios, tareas, eventos y recordatorios**.
Funciona sin internet y guarda todo en tu propio dispositivo (IndexedDB, con
respaldo automático a `localStorage` si el navegador no soporta IndexedDB).

## Archivos

```
index.html      → estructura de la app (las 5 secciones)
style.css       → estilos
app.js          → lógica: guardado de datos, render, formularios
manifest.json   → metadatos de instalación (PWA)
sw.js           → service worker: cachea la app para uso sin conexión
icons/          → íconos de la app (192 y 512 px)
```

## Cómo probarla

Un service worker **no funciona abriendo el `index.html` directamente con
doble clic** (protocolo `file://`). Necesitas servirlo por `http://`.
Formas rápidas, desde la carpeta del proyecto:

```bash
# Con Python
python3 -m http.server 8080

# O con Node
npx serve .
```

Luego abre `http://localhost:8080` en el navegador.

## Instalarla como app

Con la página abierta por `http://` o `https://`:

- **Android / Chrome de escritorio**: aparecerá el botón "Instalar app" en la
  barra lateral, o el ícono de instalación en la barra de direcciones.
- **iPhone / Safari**: botón compartir → "Agregar a pantalla de inicio".

Una vez instalada, abre sin conexión y seguirá funcionando: el service worker
guarda en caché el HTML, CSS, JS e íconos la primera vez que la visitas.

## Publicarla en internet (para instalarla desde cualquier dispositivo)

Sube esta carpeta tal cual a cualquier hosting estático con HTTPS, por ejemplo:

- **GitHub Pages**: crea un repositorio, sube estos archivos y activa Pages.
- **Netlify / Vercel**: arrastra la carpeta al panel de "deploy" (drag & drop).

No necesita backend ni base de datos: todo el almacenamiento vive en el
navegador de cada usuario.

## Publicarla en Microsoft Store

Primero publica la PWA en una URL pública con HTTPS. Después puedes generar el
paquete de Microsoft Store con PWABuilder y enviarlo desde Partner Center. Usa
**Organizador Personal** como nombre de la ficha de la tienda.

## Notas

- Los datos son **locales a cada navegador/dispositivo**. Puedes conectarlos a
  tu backend configurando las metas `agenda-sync-url`,
  `agenda-push-subscribe-url` y `agenda-vapid-public-key` en `index.html`.
- La cola de cambios usa IndexedDB y `localStorage` como respaldo. `POST`
  enviado a `agenda-sync-url` contiene `{ id, action, store, item, createdAt }`;
  `action` es `upsert` o `delete`.
- Para Push real necesitas HTTPS, una clave pública VAPID y un backend que:
  - reciba `POST` con la suscripción del navegador y guarde el endpoint;
  - envíe mensajes mediante Web Push con la clave privada VAPID;
  - envíe JSON como `{ "title": "...", "body": "...", "tag": "...", "url": "./index.html" }`.
  Si no hay backend configurado, la app puede pedir permiso y mostrar
  notificaciones locales; estas no llegan desde un servidor cerrado.
- Si borras los datos del sitio en el navegador (o "borrar datos de
  navegación"), se perderá lo guardado.
- Los íconos son un punto de partida (`icons/icon.svg`); reemplázalos por tu
  propio diseño cuando quieras.
