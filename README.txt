OPEN CITY 3D — PAQUETE PARA APLICACIÓN ANDROID

Archivos:
- index.html: juego actual completo.
- manifest.webmanifest: nombre, icono, modo aplicación y orientación vertical.
- sw.js: caché básica de la carcasa de la aplicación.
- icon.svg: icono provisional original.
- README.txt: estas instrucciones.

PRÓXIMO PASO:
Publicar el contenido de esta carpeta en un repositorio GitHub y activar GitHub Pages.
Después, abrir la URL HTTPS en Chrome Android y elegir:
Menú ⋮ > Instalar aplicación (o Añadir a pantalla de inicio).

IMPORTANTE:
Esta primera entrega es una PWA instalable, no un APK nativo todavía.
El motor Three.js se carga desde CDN, por lo que la primera carga del juego requiere Internet.
La caché del service worker conserva la carcasa web, pero no descarga automáticamente todo el motor 3D.
