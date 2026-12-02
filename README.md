# Análisis de animación de videos cortos

Análisis de la técnica de animación, las transiciones y los efectos de videos verticales de divulgación (cuenta @curiosfer), con hojas de fotogramas extraídas de cada video.

| Video | Duración | Estilo | Análisis |
|---|---|---|---|
| En Japón ningún coche duerme en la calle | 53 s | 2.5D: coches 3D sobre fondos ilustrados en capas, muchos cortes secos | [video1-japon-coches](video1-japon-coches/README.md) |
| Gira el pie y dibuja un 6 | 51.5 s | 2.5D: zapatilla y mano 3D + cuerpo holográfico, cámara continua | [video2-pie-mano](video2-pie-mano/README.md) · [plantilla](video2-pie-mano/plantilla.md) |

## Generar un video nuevo con un estilo

En una sesión de Claude con este repositorio, pide:

> Haz un video sobre **[tema]** usando la plantilla de `video2-pie-mano/plantilla.md`.

## Lo que tienen en común

- Formato vertical 720×1280 a 30 fps, de unos 50 segundos.
- Modelos 3D estilizados con iluminación cinematográfica, brillo en las luces, viñeta y grano.
- Subtítulos karaoke palabra por palabra, arriba y centrados.
- El ritmo lo marca la voz: cada cambio visual cae en una palabra clave.
- Efectos de luz (anillos que se expanden, pulsos, trazos que se dibujan) para subrayar ideas.
- Objetos que aparecen con rebote y acercamientos lentos constantes.

## Cómo se generaron las hojas de fotogramas

Con `ffmpeg`:

```bash
ffmpeg -i video.mp4 -vf "fps=1,scale=180:-1,tile=9x3" -frames:v 1 sheet1.jpg
```
```bash
ffmpeg -i video.mp4 -vf "select='gt(scene,0.3)',showinfo" -f null - 2>&1 | grep pts_time
```
