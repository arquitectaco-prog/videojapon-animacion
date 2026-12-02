# Instrucciones para Claude

Este repositorio guarda análisis de estilos de videos verticales cortos y plantillas para producir videos nuevos con esos estilos. Responde siempre en español.

## Generar un video con un estilo

Si piden un video "con el estilo / la plantilla de pie-mano" (o "del video 2"):
1. Lee `video2-pie-mano/plantilla.md` y síguela paso a paso.
2. Mira `video2-pie-mano/README.md` y las hojas de fotogramas (`sheet1.jpg`, `sheet2.jpg`, `trans.jpg`) como referencia visual.
3. Todo lo genera Claude: guion, voz (ElevenLabs), escenas animadas por código, render y montaje con ffmpeg.
4. Guarda cada video nuevo en `producciones/AAAA-MM-DD-tema/` con el guion, el plan de planos, el código de las escenas y una hoja de fotogramas del resultado. No subas los MP4 a git; entrégalos al usuario directamente.

## Estilos disponibles

- `video1-japon-coches/`: 2.5D, coches 3D sobre fondos ilustrados en capas, muchos cortes (solo análisis, sin plantilla todavía).
- `video2-pie-mano/`: mundo cálido en primera persona + cuerpo holográfico, cámara continua (análisis + plantilla).
