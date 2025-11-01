# Proyecto: Fundamentos de HTML y CSS

Resumen
-------
Colección mínima de ejemplos y ejercicios para practicar estructuras HTML básicas y selectores CSS. Incluye páginas de ejemplo, una hoja de estilos principal y recursos en carpetas auxiliares.

Estructura del proyecto
-----------------------
- [blog.html](blog.html) — Página de ejemplo tipo blog.
- [home1.html](home1.html) — Ejemplos básicos de etiquetas, listas, imágenes y enlaces.
- [home2.html](home2.html) — Ejemplo de uso de la hoja de estilos [Main.css](Main.css).
- [home3.html](home3.html) — (archivo presente en el workspace; contenido de ejemplo).
- [Main.css](Main.css) — Hoja de estilos con selectores por etiqueta, clase e id.
- [carpeta2/](carpeta2/) — Carpeta para recursos (ej. imagenes como `Kirby.jpg`).
- [CSS_FUNDAMENTALS/](CSS_FUNDAMENTALS/) — Carpeta con ejercicios o referencias CSS.

Descripción de archivos
-----------------------
- [home1.html](home1.html)
  - Demuestra cabeceras (`h1`..`h6`), párrafos (`p`), listas no ordenadas (`ul`) y ordenadas (`ol`), imágenes (`img`) y divisiones (`div`).
- [home2.html](home2.html)
  - Muestra la aplicación de la hoja de estilos [Main.css](Main.css). Contiene ejemplos de uso de clases e ids.
- [blog.html](blog.html)
  - Plantilla sencilla con `header`, `section`, `article` y `footer`. Incluye imágenes y párrafos de muestra.
- [Main.css](Main.css)
  - Contiene selectores por etiqueta y selectores específicos. Selectores y símbolos relevantes:
    - [`body`](Main.css)
    - [`h1`](Main.css), [`h2`](Main.css)
    - [`div p`](Main.css) (párrafos dentro de `div`)
    - [`article p`](Main.css)
    - [`.texto-article`](Main.css)
    - [`.texto-plano`](Main.css)
    - [`#subtitulo`](Main.css)

Cómo usar / Ejecutar
--------------------
1. Abrir cualquiera de los archivos HTML en un navegador (doble clic o "Abrir con..." desde el explorador de archivos).
2. Para ver estilos aplicados, abrir [home2.html](home2.html) o [blog.html](blog.html) en el navegador; ambos enlazan o muestran estilos de [Main.css](Main.css).
3. Ver recursos (imágenes) en [carpeta2/](carpeta2/).

Comprobaciones y problemas conocidos
-----------------------------------
- En [home1.html](home1.html) falta el cierre correcto del elemento `body` (`</body>`). Revisar la última línea del archivo.
- En [home2.html](home2.html) la etiqueta `<article class="texto-article"` carece del `>` de apertura y provocará errores de parseo; corregir a `<article class="texto-article">`.
- Revisar rutas de imágenes y enlaces relativos en [blog.html](blog.html) y [home1.html](home1.html) para asegurar que [carpeta2/](carpeta2/) contiene `Kirby.jpg`.

Sugerencias de mejora
---------------------
- Añadir meta descripción y título más descriptivo en cada HTML.
- Añadir un archivo `index.html` con enlaces de navegación a las páginas del proyecto.
- Mover estilos a una carpeta `css/` y actualizar rutas si el proyecto crece.
- Añadir validación HTML (validator.w3.org) y organizar imágenes en `assets/images/`.

Contribuir
----------
1. Hacer una copia del repositorio o trabajar en una rama nueva.
2. Corregir los problemas nombrados o agregar nuevas páginas/estilos.
3. Probar abriendo las páginas en varios navegadores.

Licencia
--------
Proyecto de ejemplo / ejercicios personales. Agregar una licencia explícita si se planea compartir públicamente.

Archivos y símbolos referenciados
--------------------------------
- Archivos: [blog.html](blog.html), [home1.html](home1.html), [home2.html](home2.html), [home3.html](home3.html), [Main.css](Main.css), [carpeta2/](carpeta2/), [CSS_FUNDAMENTALS/](CSS_FUNDAMENTALS/)
- Selectores en [Main.css](Main.css): [`body`](Main.css), [`h1`](Main.css), [`h2`](Main.css), [`div p`](Main.css), [`article p`](Main.css), [`.texto-article`](Main.css), [`.texto-plano`](Main.css), [`#subtitulo`](Main.css)