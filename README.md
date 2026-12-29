# NEXO PRO — WAKANDA GLOBAL EMPIRE

Versión conectada a Supabase del storefront PWA negro/dorado.

## Funciones incluidas
- Catálogo público con búsqueda, categorías, orden por precio/nombre y productos destacados.
- Carrito con cantidades, subtotal y total.
- Registro e inicio de sesión mediante Supabase Auth.
- Perfil de administrador leído desde `public.profiles.role` (no desde `localStorage`).
- Panel de administración para crear, editar y eliminar productos y categorías.
- Gestión de inventario y disponibilidad.
- Creación de pedidos en Supabase y consulta de pedidos.
- Panel de pedidos para cambiar estado y marcar el pago como confirmado manualmente.
- PWA instalable y diseño adaptable a móviles.

## Conexión incluida
`app.js` ya contiene el Project URL y la publishable key que proporcionó el propietario del proyecto. La clave publishable/anon es para uso público en el navegador; las políticas RLS deben proteger las tablas.

**Nunca agregues una `service_role` key o una clave secreta al frontend, a GitHub ni a AppGeyser.**

## Publicar
1. Descomprime este ZIP.
2. Sube el contenido de la carpeta (los archivos `index.html`, `app.js`, `styles.css`, etc.) a la raíz de un repositorio GitHub.
3. En GitHub abre **Settings → Pages**.
4. Selecciona **Deploy from a branch**, rama `main`, carpeta `/ (root)` y guarda.
5. Espera a que GitHub Pages publique la URL HTTPS.
6. Abre esa URL en el teléfono. Para AppGeyser, usa la URL HTTPS como sitio web que se mostrará dentro de la app.

No subas solamente el ZIP al repositorio: deben quedar los archivos individuales en la raíz.

## Primer inicio
- Inicia sesión con la cuenta que se promovió a `admin` en `public.profiles`.
- La primera carga administrativa crea categorías iniciales si la tabla de categorías está vacía.
- Los clientes deben registrarse e iniciar sesión para enviar pedidos.
- Si Supabase tiene confirmación de correo activada, el cliente debe confirmar su dirección antes de iniciar sesión.

## Límites importantes antes de aceptar pedidos reales
- El flujo Yappy **no cobra ni verifica automáticamente**. El pedido queda pendiente y el comercio debe confirmar el pago por separado. Para cobros automáticos hace falta una integración oficial de Yappy para comercios.
- El checkout actual crea el pedido y sus líneas desde el navegador. Antes de producción, debe trasladarse la validación de precio, total y stock a una función backend/Edge Function transaccional. No confíes en totales enviados por el navegador.
- La actualización de inventario tras la compra debe hacerse de forma transaccional en backend antes de operar a escala.
- Configura y prueba RLS en Supabase con una cuenta cliente distinta y la cuenta administradora. Nunca des permisos de administrador a usuarios desde el frontend.
- Las imágenes de productos se introducen mediante URL pública. Para subir archivos desde el panel hace falta configurar Supabase Storage y sus políticas.
- El service worker puede servir archivos previamente guardados sin conexión; las operaciones de cuenta, catálogo y pedidos requieren conexión a internet.

## Categorías y artículos
Este proyecto está preparado para artículos generales y apropiados para todas las edades. No incluye venta de alcohol, productos para adultos ni otros bienes sujetos a restricciones de edad.


## Emblema dorado
La portada utiliza el archivo `Black and Gold Panther Empire Emblem.png` ubicado en la raíz del repositorio. Si ya existe en GitHub, consérvalo al subir esta versión. Si falta, vuelve a subir ese PNG a la raíz con exactamente ese nombre (respetando espacios y mayúsculas).


## Actualización de catálogo (v3)
- Los productos con stock 0 aparecen como "Agotado" y no se pueden agregar al carrito.
- Guardar un producto ya no lo oculta automáticamente cuando su stock es 0.
- `admin.html` dirige al panel integrado en `index.html`.
- Se incrementó la versión de caché para que el navegador descargue los archivos actualizados.
- Si Supabase no permite leer categorías o productos, el sitio muestra el mensaje de error.

Esta actualización no cambia las políticas RLS ni el esquema de Supabase. Los permisos de acceso siguen dependiendo de la configuración del proyecto y deben probarse antes de producción.
