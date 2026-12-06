# Pulso

Pulso es un reproductor de música para el navegador. Podés escuchar miles de canciones de artistas independientes y también tus propios archivos, todo en una sola app.

La música del catálogo viene de [Audius](https://audius.co), una plataforma abierta donde los artistas publican su música para escucharla gratis. Pulso usa su API pública y no necesita cuenta ni clave.

## Video

[![Video de Pulso: el color de la canción](media/pulso-promo.jpg)](media/pulso-promo.mp4)

32 segundos: Pulso se pinta del color de lo que suena. [Ver el video (MP4)](media/pulso-promo.mp4).

## Cómo usarlo

Abrí `index.html` en el navegador, o publicalo con GitHub Pages (ver más abajo). Necesita conexión a internet para el catálogo; tus archivos propios funcionan igual.

## Qué tiene

**Descubrir**
- Inicio con el N.º 1 de la semana, tendencias, artistas emergentes y lo que escuchaste hace poco.
- 16 géneros con lo más escuchado del mes.
- Búsqueda de canciones y artistas mientras escribís.
- Página de cada artista con sus canciones más populares.

**Escuchar**
- Barra de reproducción siempre visible, con aleatorio, repetir y barra de progreso con vista previa del tiempo.
- Reproductor a pantalla completa con la portada grande y un visualizador.
- Cola de reproducción: reordená arrastrando, quitá canciones, "Reproducir a continuación" y "Agregar a la cola".
- El color de la app se adapta a la portada de lo que está sonando.
- Al volver, encontrás tu cola y la última canción donde la dejaste.

**Tu música**
- Subí canciones o carpetas enteras (MP3, WAV, FLAC, OGG, M4A), con el botón o arrastrándolas.
- Lee título, artista, álbum y portada de las etiquetas del archivo.
- Quedan guardadas en el navegador (IndexedDB). No se suben a ningún lado.

**Favoritas**: tocá el corazón en cualquier canción, del catálogo o propia.

**En el celular**: barra de pestañas abajo, mini reproductor que se abre a pantalla completa, y deslizar la portada para cambiar de canción.

## Atajos de teclado

| Tecla | Acción |
|---|---|
| Espacio | Reproducir / pausar |
| ← → | Retroceder / adelantar 10 s |
| Shift + ← → | Canción anterior / siguiente |
| ↑ ↓ | Volumen |
| / | Buscar |
| L | Favorita |
| Q | Mostrar la cola |
| F | Pantalla completa |
| S / R | Aleatorio / repetir |
| M | Silenciar |
| Esc | Cerrar |

## Publicarlo con GitHub Pages

En el repo: **Settings → Pages → Build and deployment → Deploy from a branch**. Elegí `main` y la carpeta `/ (root)`, y guardá. En un minuto queda en `https://manu-alz.github.io/Pulso/`.

## Técnica

Un solo `index.html`, sin dependencias ni compilación. Usa la API pública de Audius para el catálogo y el streaming, `<audio>` con Web Audio para el visualizador, IndexedDB para tus archivos y `localStorage` para favoritas, cola y preferencias.

Las canciones del catálogo pertenecen a sus artistas y se reproducen desde Audius.
