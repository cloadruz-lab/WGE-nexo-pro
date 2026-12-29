# NEXO PRO — WAKANDA GLOBAL EMPIRE

Tienda web móvil/PWA con catálogo público, carrito, cuentas de clientes, panel administrativo y pedidos. Preparada para publicar desde GitHub Pages y cargar su URL HTTPS en AppGeyser como base de una app Android.

## Incluye

- Diseño negro/dorado y emblema de pantera.
- Catálogo con búsqueda, categorías, precios, fotos y etiquetas de agotado.
- Carrito con cantidades y totales.
- Registro, inicio de sesión y recuperación de contraseña por correo.
- Panel admin para crear, editar y eliminar productos y categorías.
- Inventario y pedidos con estados.
- Checkout que valida precio y stock en Supabase mediante una función SQL transaccional.
- PWA adaptable a móviles y archivos de manifest/service worker.

## 1. Publicar en GitHub Pages

1. Descarga y descomprime este ZIP.
2. Abre el repositorio GitHub de NEXO PRO.
3. Sube **todos los archivos y carpetas** de esta carpeta a la raíz de la rama `main`, reemplazando los archivos antiguos.
4. Conserva `assets/`, `supabase/`, `index.html`, `app.js`, `styles.css`, `manifest.webmanifest`, `sw.js` y `admin.html`.
5. En GitHub: **Settings → Pages → Deploy from a branch → main → /(root) → Save**.
6. Espera a que GitHub Pages publique la web HTTPS.

La portada y el panel usarán la misma web. Atajos:
- Tienda: `https://cloadruz-lab.github.io/WGE-nexo-pro/`
- Admin: `https://cloadruz-lab.github.io/WGE-nexo-pro/admin.html`

## 2. Preparar Supabase (una vez)

El proyecto ya está configurado con su URL y su publishable key pública en `app.js`. Esa clave puede estar en el navegador. **Nunca pongas una `service_role` key ni otra clave secreta en GitHub, JavaScript o AppGeyser.**

En Supabase → SQL Editor:

1. Ejecuta `supabase/fix-permissions-and-orders.sql`. Esto concede permisos de tabla mínimos y crea `place_order`, que calcula el total y descuenta inventario de forma transaccional. Las políticas RLS siguen protegiendo las filas.
2. Asegúrate de que la cuenta administradora ya se registró y confirmó su correo.
3. Ejecuta `supabase/promote-admin.sql` para dar el rol admin al correo configurado en ese archivo. Si la cuenta admin usa otro correo, cambia ese correo antes de ejecutar.
4. Verifica que el resultado muestre `admin` para la cuenta correcta.

No ejecutes `supabase/schema.sql` sobre una base existente sin revisar primero las tablas: ese archivo es una referencia para instalaciones nuevas. Este ZIP no borra tus productos ni tus cuentas.

## 3. Primer inicio

1. Abre la web y crea/inicia sesión con la cuenta administradora.
2. Abre `/admin.html` o el menú **Administración**.
3. En **Productos**, pulsa **Nuevo producto** y completa nombre, categoría, precio, stock, URL de imagen y descripción.
4. En **Categorías/Negocios**, puedes crear o editar categorías.
5. En **Pedidos**, revisa las órdenes y actualiza su estado.
6. Prueba la tienda con otra cuenta de cliente para confirmar que el catálogo y el checkout funcionan.

Las imágenes se agregan mediante una URL pública. El almacenamiento directo de archivos se puede añadir después configurando Supabase Storage.

## 4. Yappy: estado real

El checkout permite seleccionar Yappy, crea el pedido como **pendiente** y deja el pago para coordinar/verificar por el comercio. **No cobra ni confirma Yappy automáticamente.** Para pagos automáticos se necesita una integración oficial para comercios, sus credenciales privadas y un backend seguro. No pegues PIN, contraseñas, códigos ni credenciales privadas en esta web.

## 5. AppGeyser / APK

AppGeyser empaqueta la web publicada dentro de una app Android. Cuando GitHub Pages esté funcionando:

1. Entra a AppGeyser y crea una app tipo **Website**.
2. Pega la URL HTTPS de GitHub Pages.
3. Pon nombre `NEXO PRO`, icono de marca y pantalla de inicio si el plan lo permite.
4. Genera el APK y pruébalo en tu propio teléfono antes de compartirlo.

Este repositorio no contiene un APK precompilado: AppGeyser debe generarlo desde tu cuenta. Las funciones de catálogo, cuentas y pedidos requieren internet.

## Seguridad y límites

- Las cuentas nuevas son `customer` por defecto; nunca se autoconceden rol admin desde el navegador.
- Las escrituras de productos/categorías dependen de las políticas RLS admin ya existentes.
- El pago se mantiene pendiente hasta una verificación real del comercio.
- Diseñado para artículos generales apropiados para todas las edades; no incorpora categorías ni flujos para productos sujetos a restricciones de edad.
- Antes de operar comercialmente, prueba RLS, permisos, stock y pedidos con cuentas separadas y revisa los requisitos legales/comerciales aplicables.
