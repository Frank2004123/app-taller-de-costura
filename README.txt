# Mi Taller de Costura

Aplicación web local para administrar clientes, órdenes de trabajo, inventario, ventas, caja y respaldos.

## Archivos
- `index.html`: aplicación completa.
- `manifest.webmanifest`: permite instalarla como aplicación web.
- `sw.js`: almacena los archivos necesarios para abrirla sin conexión después de la primera carga.

## Publicarla una sola vez para instalarla
1. Crea un repositorio en GitHub.
2. Sube los tres archivos a la raíz del repositorio.
3. En Settings > Pages, activa GitHub Pages desde la rama `main` y carpeta `/ (root)`.
4. Abre el enlace HTTPS generado en Safari en el iPad.
5. Pulsa Compartir > Añadir a pantalla de inicio.
6. Abre la aplicación una vez con internet para que se guarde el funcionamiento sin conexión.

## Importante
- El registro de clientes, órdenes, inventario y caja se guarda en el almacenamiento local del navegador/dispositivo.
- No se sincroniza automáticamente entre dispositivos.
- Usa la sección **Respaldo** para descargar periódicamente un archivo JSON y guardarlo en Archivos/iCloud Drive o en otro lugar seguro.
- WhatsApp necesita conexión a internet para abrir el chat y enviar el mensaje.
- No borres los datos del sitio/navegador sin antes exportar un respaldo.
- Este es un primer prototipo funcional; pruébalo con datos ficticios y verifica los tickets y respaldos antes de usarlo con información real del negocio.
