# Artekaju · página web

Landing page de **Artekaju / Arte Kajú**: mascotas personalizadas en cerámica pintadas a mano y flores eternas en limpiapipas. Los pedidos se cotizan por WhatsApp.

## Contenido

- `index.html`: toda la página (HTML, Tailwind por CDN y JavaScript sin dependencias).
- `img/`: fotos de productos en WebP.
- `logo.webp`, `favicon.png`: logo de la marca.
- `_headers`: cabeceras de seguridad para **Cloudflare Pages**.
- `amplify-cabeceras-seguridad.yml`: las mismas cabeceras para **AWS Amplify** (Hosting → Custom headers).

## Cambios frecuentes

En `index.html`, dentro del `<script>` final:

- `WHATSAPP_NUMBER`: número que recibe los pedidos.
- `PRODUCTOS`: figuras y materas (nombre, medidas, precio, extras).
- `FLORES`: ramos, materas de flores y floreros.

Las fotos de cada producto van en `img/<id>.webp`, con el mismo `id` que tiene en la lista.

## Publicar

**Cloudflare Pages**: Workers & Pages → proyecto `artekaju` → Create deployment → subir el contenido de esta carpeta (sin `README.md` ni el `.yml`, aunque no estorban).

## Probar en local

```
python -m http.server 5173
```

y abrir http://localhost:5173
