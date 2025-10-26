# La Pana Relax — PWA

App de consejos tipo "La Pana Relax". Tamaño iPhone (390×844), sin scroll ni zoom. Incluye PWA (manifest + service worker).

## Deploy en GitHub Pages
1. Sube el contenido de esta carpeta a un repo (por ejemplo `pana-relax`).
2. Activa **Settings → Pages → Deploy from branch** y selecciona la rama con carpeta raíz (`/`).
3. Abre la URL de Pages y **añade a pantalla de inicio** en móvil.


## Desarrollo local
Solo abre `index.html` con un servidor estático (necesario para registrar el SW). Por ejemplo:

```bash
python3 -m http.server 8080
# luego visita http://localhost:8080
```

## Notas
- Los assets (fondo, logo y personajes) se cargan desde Imgur; el SW los cachea en runtime para uso offline tras la primera visita.
- Si cambias las imágenes, actualiza `CHARACTERS` en `index.html`.
