# Pulso

Pulso es un reproductor de música que funciona en el navegador, con estética de equipo hi-fi. Elegís canciones de tu dispositivo, quedan guardadas en el navegador y las encontrás ahí la próxima vez que entres. Nada se sube a internet.

## Cómo usarlo

1. Abrí `index.html` en el navegador (o la versión publicada en GitHub Pages, si la activás).
2. Tocá ▶ para escuchar una de las tres demos incluidas.
3. Sumá tu música con **Agregar → Elegir canciones** o **Elegir una carpeta**, o arrastrando archivos o carpetas a la ventana.

Formatos: MP3, WAV, OGG, FLAC, M4A/AAC y Opus (según lo que soporte tu navegador).

## Qué tiene

**Biblioteca**
- Las canciones que agregás se guardan en el navegador (IndexedDB) y siguen ahí cuando volvés.
- Retoma la última canción en el punto donde la dejaste.
- Lee título, artista, álbum y portada de las etiquetas ID3. Si no hay etiquetas, usa el nombre del archivo (`Artista - Título.mp3`).
- Búsqueda por canción, artista o álbum, y lista de **Favoritas** (♥).
- Arrastrá el ⋮⋮ para reordenar la cola (con mouse o con el dedo), u ordenala por título, artista o fecha.
- Menú de cada canción: reproducir ahora, reproducir a continuación, favorita, mover, quitar.
- Al quitar una canción podés **deshacer**. Detecta duplicados.

**Reproducción**
- Aleatorio, repetir (toda la cola o una canción), tarjeta de "A continuación".
- Transición suave entre canciones (0–10 s).
- Temporizador para dormir: 15 min, 30 min, 1 hora o al terminar la canción.
- Ecualizador de 5 bandas con presets (Más graves, Voces claras, Brillo, Noche, Auriculares).
- Vúmetros L/R, visualizador con tres modos y pantalla completa.
- Controles del sistema (teclas multimedia, pantalla de bloqueo) mediante Media Session.

**Fácil de usar**
- Guía de bienvenida la primera vez.
- En el celular: pestañas **Sonando / Cola**, deslizá la portada para cambiar de canción y tocala para pausar.
- Tema automático, claro u oscuro.
- Atajos de teclado (tocá `?` en la app para verlos todos).

| Tecla | Acción |
|---|---|
| Espacio | Reproducir / pausar |
| ← → | Retroceder / adelantar 5 s |
| Shift + ← → | Canción anterior / siguiente |
| ↑ ↓ | Volumen |
| M | Silenciar |
| L | Favorita |
| S / R | Aleatorio / repetir |
| E / V / F | Ecualizador / visualizador / pantalla completa |
| / | Buscar |

## Demos

Las tres demos (*Neón en la Rambla*, *Siesta en Cabo Polonio* y *Candombe Digital*) son música original que Pulso compone en el momento con la Web Audio API. No usan archivos de audio.

## Publicarlo con GitHub Pages

En el repo: **Settings → Pages → Build and deployment → Deploy from a branch**, elegí `main` y la carpeta `/ (root)`. Queda en `https://<usuario>.github.io/Pulso/`.

## Técnica

Un solo archivo `index.html`, sin dependencias ni paso de compilación. Usa Web Audio API (decodificación, ecualizador, análisis), IndexedDB para la biblioteca y `localStorage` para las preferencias.
