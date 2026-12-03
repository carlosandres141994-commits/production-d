# Production D · Policía MT

Generador de alertas para pantallas digitales. Eliges el proveedor (Pixelate, GPO Vallas, OHH, ARCOS), escribes el mensaje y descargas un ZIP con todos los formatos en **PNG**, **MP4 de 8 segundos** o ambos.

Funciona en computadora y en celular. Todo se genera dentro del navegador: no hay servidor y no se sube nada a internet.

## Novedades de la v17

- **Tipografía por bloque**: fuente, negrita, cursiva y alineación (izquierda, centro, derecha y **justificado**) para el titular y para el texto estandarizado.
- **Fuentes incluidas**: Montserrat, Roboto, Open Sans, Poppins, Lato, Oswald, Barlow Condensed, Bebas Neue y Anton.
- **Fuente propia**: puedes subir un archivo `.ttf`, `.otf`, `.woff` o `.woff2` (por ejemplo, la fuente oficial de la marca). Queda guardada en ese navegador.
- **Tamaño del logo** de 40% a 250%. En 2 secciones, el texto estandarizado se acomoda para dejarle espacio al logo. En 1 sección, el titular se aparta del logo.
- **MP4 sin instalar nada**: ya no hacen falta Python, el `.command` ni la Terminal. El MP4 se crea en el navegador (H.264, 8 s, 30 fps, sin audio, resolución nativa).
- **Celular**: diseño adaptado, vista previa fija arriba mientras editas, descarga del ZIP y, si el teléfono lo permite, botón para compartirlo.
- Los ajustes y los textos se recuerdan en ese navegador.

## Cómo usarla

1. Abre la página (ver “Publicar con GitHub Pages”).
2. Elige proveedor y, si es OHH, la subred.
3. Escribe el titular y el texto estandarizado. Ajusta fuente, alineación, colores, logo y tamaño del logo.
4. Elige el formato de salida (PNG, MP4 o ambos) y toca **GENERAR LOTE + ZIP**.
5. En Chrome o Edge de computadora puedes elegir antes una carpeta de salida. En celular, el ZIP se descarga (Descargas o la app Archivos). Si no se descargó, toca **DESCARGAR ZIP**.

> Consejo para celular: en iPhone, abre la página en Safari y usa **Compartir → Agregar a pantalla de inicio** para tenerla como app. En Android, usa el menú de Chrome → **Agregar a la pantalla principal**.

## Publicar con GitHub Pages

1. Sube el contenido de esta carpeta a un repositorio de GitHub (`index.html` debe quedar en la raíz).
2. En el repositorio ve a **Settings → Pages**.
3. En **Build and deployment** elige **Deploy from a branch**, rama `main` y carpeta `/ (root)`. Guarda.
4. En uno o dos minutos la página queda en `https://TU-USUARIO.github.io/NOMBRE-DEL-REPO/`. Ese enlace funciona en computadora y en celular.

Con una cuenta gratuita de GitHub, Pages solo funciona si el repositorio es **público**.

## Motor de video (MP4)

- **Principal: WebCodecs.** Usa el codificador de video del propio equipo o celular. Es rápido y genera H.264 4:2:0 BT.709 estándar.
- **Alterno: ffmpeg.wasm.** Se usa solo si el navegador no trae codificador H.264 o si no soporta algún tamaño (por ejemplo 4320×720 en algunos celulares). La primera vez descarga unos 31 MB desde un CDN público (jsDelivr o unpkg) y es más lento. Usa el mismo comando de ffmpeg que el antiguo `server.py`. El motor alterno solo funciona si la página se abre desde internet (https), no como archivo local.

El estado del motor se muestra en la barra lateral, en **04 · Motor MP4**.

## Abrirla sin internet

Puedes abrir `index.html` con doble clic en Chrome o Edge. PNG y MP4 funcionan con el motor principal. El motor alterno necesita la versión publicada en internet.

## Estructura

```
index.html              La app completa (interfaz, diseño de los artes, ZIP y MP4)
fonts/                  Fuentes incluidas (woff2) y sus licencias
vendor/mp4-muxer.js     Empaquetador MP4 (MIT)
vendor/ffmpeg/          Cargador de ffmpeg.wasm para el motor alterno (MIT)
icons/                  Íconos para pantalla de inicio
manifest.webmanifest    Datos para “Agregar a pantalla de inicio”
```

## Licencias de terceros

- Fuentes: SIL Open Font License 1.1 / Apache 2.0 (archivos `*.LICENSE` en `fonts/`), vía [Fontsource](https://fontsource.org).
- [mp4-muxer](https://github.com/Vanilagy/mp4-muxer): MIT.
- [@ffmpeg/ffmpeg](https://github.com/ffmpegwasm/ffmpeg.wasm): MIT. El núcleo `@ffmpeg/core` (GPL-2.0-or-later) no se incluye en este repositorio: se descarga del CDN solo cuando hace falta.

El logo de Policía MT pertenece a su titular.

---

Powered by **Pross**
