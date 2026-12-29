# Empaquetar NEXO PRO en Android con AppGeyser

1. Publica primero la web con GitHub Pages y confirma que abre con `https://`.
2. En AppGeyser, elige crear una app de tipo **Website** (el nombre del menú puede variar).
3. Pega la URL pública de NEXO PRO.
4. Nombre: `NEXO PRO`; usa el icono `assets/icon.svg` como referencia para el icono de la app.
5. Genera el APK desde tu cuenta de AppGeyser y pruébalo en un dispositivo Android.

El APK es un contenedor WebView de la tienda web; no es un backend nativo independiente. Requiere internet para iniciar sesión, cargar productos y registrar pedidos. AppGeyser controla la generación y firma final del APK.
