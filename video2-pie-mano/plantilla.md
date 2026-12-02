# Plantilla de producción: estilo "pie-mano"

Guía para que Claude genere un video nuevo **con el estilo del video 2** (ver [README.md](README.md) y las hojas de fotogramas de esta carpeta). Todo lo produce Claude: imágenes, animación, voz, subtítulos y el MP4 final.

**Cómo pedirlo:**
> Haz un video sobre **[TEMA]** usando la plantilla de `video2-pie-mano/plantilla.md`.

Opcional: duración, tono, dato curioso concreto, frase de cierre.

---

## 1. Especificaciones técnicas

| Parámetro | Valor |
|---|---|
| Resolución | 1080×1920 (vertical 9:16); exportar también 720×1280 si hace falta |
| FPS | 30 |
| Duración | 45–55 s |
| Códec | H.264 (`libx264`, `yuv420p`, `crf 18`), audio AAC 192 kbps |
| Zona segura | Subtítulos entre el 8% y el 22% de la altura; nada importante en el 15% inferior (lo tapa la interfaz de TikTok/Reels) |

## 2. Estructura del guion ("sándwich" en bucle)

| Bloque | Tiempo | Mundo visual | Objetivo |
|---|---|---|---|
| **A. Gancho / reto** | 0–4 s | Cálido | Plantear un reto o una pregunta que el espectador pueda probar ya ("Si giras el pie…") |
| **B. Pruébalo** | 4–17 s | Cálido | Instrucciones paso a paso; la animación se repite en bucle mientras el espectador lo intenta. Cerrar con "¿A que te pasa?" |
| **C. Giro** | ~17 s | Corte → frío | Frase puente: "No es que seas torpe: es cómo está conectado tu cerebro." |
| **D. Explicación** | 17–42 s | Frío | 3–4 ideas cortas, una por plano; cada orden o proceso se ve como un **pulso de luz** que viaja. Un momento climático ("las dos órdenes **chocan**") con estallido |
| **E. Solución / contraste** | dentro de D | Frío | "Prueba con el otro lado: ahí sí sale." |
| **F. Cierre en bucle** | 42–51 s | Corte → cálido | Volver a la escena inicial con la misma composición del primer fotograma + llamada a compartir ("Envíaselo a ese amigo que…") |

**Reglas del guion:**
- Frases cortas, segunda persona ("tu pie", "tu cerebro"), lenguaje coloquial.
- 130–150 palabras en total (≈ 2.8 palabras por segundo).
- Cada frase tiene **una palabra clave** que se resalta en el subtítulo y dispara un evento visual.
- El último fotograma debe enlazar con el primero (bucle perfecto).

## 3. Dirección de arte

### Mundo cálido (la experiencia)
- Vista **en primera persona desde arriba** (como mirando tus propias piernas y manos).
- Objetos 3D estilizados con materiales táctiles: tela de zapatilla, vaquero, punto de jersey, mano tipo **maniquí de madera** (sin rasgos realistas).
- Fondo: alfombra redonda violeta peluda sobre suelo de madera oscura.
- Luz cálida suave desde arriba, sombras de contacto suaves, viñeta fuerte.

### Mundo frío (la explicación)
- **Cuerpo holográfico** azul translúcido visto de espaldas: bordes más brillantes (efecto Fresnel), líneas de nervios y médula brillando.
- Órganos protagonistas (cerebro, corazón…) en 3D con color propio (rosa) para que destaquen.
- Fondo: espacio azul marino casi negro con estrellas y polvo sutil; un círculo de luz en el "suelo" bajo los pies.

### Paleta (muestreada del video original)

| Token | Hex | Uso |
|---|---|---|
| `calido-fondo` | `#1f101e` | Sombra / madera oscura |
| `alfombra-1` | `#433a6d` | Alfombra violeta |
| `alfombra-2` | `#5d4d87` | Alfombra violeta, zonas iluminadas |
| `vaquero` | `#2f4a8a` | Pantalón |
| `frio-fondo` | `#050513` | Fondo espacio |
| `frio-medio` | `#0c102f` | Degradado del fondo |
| `holo-cuerpo` | `#3a4672` | Relleno del holograma |
| `holo-borde` | `#a4add1` | Bordes Fresnel |
| `luz-nervio` | `#eef0f8` | Pulsos y líneas encendidas |
| `trazo-azul` | `#7fb8ff` | Trazo del pie (frío) |
| `trazo-calido` | `#ffb38a` | Trazo de la mano (cálido) |
| `cerebro` | `#e89ab0` | Órgano protagonista |

## 4. Catálogo de efectos

| Efecto | Cuándo | Cómo |
|---|---|---|
| **Trazo de luz** | Dibujar un gesto (círculo, número, flecha) | Recorrido que se va revelando (`stroke-dashoffset` o *trim path*); cabeza brillante; cola que se desvanece en 0.5 s; *glow* con blur 8–20 px en modo aditivo |
| **Pulso nervioso** | Una orden viaja del cerebro al cuerpo | Segmento corto (10% del recorrido) que avanza por la línea de la médula en 0.6–0.9 s con *ease-in-out*; al llegar, un destello pequeño |
| **Hemisferio encendido** | "el lado izquierdo/derecho" | Mitad del órgano pasa a blanco brillante en 0.3 s |
| **Estallido** | El clímax ("chocan") | Flash blanco de 2–3 fotogramas + anillo que se expande (escala 0→3, opacidad 1→0, 0.5 s) + 20–30 chispas radiales |
| **Rayitas de impacto** | Momento de fallo ("¡se da la vuelta!") | 6–8 líneas cortas alrededor del objeto que aparecen y se van en 0.3 s |
| **Recuadro de selección** | Palabras clave del subtítulo | Caja azul `#3d7bff` de 1.5 px con 4 tiradores en las esquinas, aparece al decir la palabra |

**Suavizado:** todo con *ease-in-out* (cúbico); apariciones con un ligero rebote (`back-out`, 1.2).

## 5. Cámara

- **Pocos cortes (2–3 en todo el video):** solo al cambiar de mundo.
- Dentro de cada mundo, **movimiento continuo**: acercamientos a la cabeza o al pie, panorámicas verticales del cuerpo (cabeza → pies) y alejamientos.
- Nunca un plano quieto: deriva lenta constante (escala +2–4% por plano).
- Duración de cada movimiento: 0.8–1.5 s con suavizado; mantener el encuadre al menos 1 s antes del siguiente.

## 6. Subtítulos (karaoke)

- Fuente sans-serif redonda en negrita (p. ej. **Poppins SemiBold** o **Nunito ExtraBold**), 54–60 px a 1080 de ancho.
- Arriba y centrados, máximo 2 líneas y unas 6 palabras visibles.
- Frase en blanco al 45% de opacidad; la palabra actual en blanco al 100%; palabras clave con el **recuadro de selección**.
- Sombra suave negra (0 2 8 px, 50%) para que se lean sobre cualquier fondo.
- Sincronizados por palabra con las marcas de tiempo de la voz.

## 7. Voz y audio

- Voz en español con **ElevenLabs** (conectado en las sesiones de Claude): tono cercano, ritmo ágil, ligera sonrisa. Usar el endpoint con marcas de tiempo (`/with-timestamps`) para sincronizar subtítulos y eventos visuales por palabra.
- Música de fondo suave a −22 dB bajo la voz (opcional); efectos *whoosh* en los cortes y un *impacto* en el estallido.

## 8. Flujo de producción (lo que hace Claude)

1. **Guion**: escribirlo siguiendo la sección 2 y marcar la palabra clave de cada frase.
2. **Voz**: generarla con ElevenLabs y guardar las marcas de tiempo por palabra.
3. **Plan de planos**: tabla tiempo → mundo → encuadre → efecto, atada a las palabras clave.
4. **Escenas**: construirlas como animación por código (HTML + Canvas/SVG o Three.js) con la paleta y los efectos de las secciones 3–4. El tiempo se controla con una variable `t` para poder renderizar fotograma a fotograma.
5. **Render**: capturar cada fotograma con Playwright (Chromium ya está instalado) a 30 fps.
6. **Montaje**: unir fotogramas, voz y subtítulos con `ffmpeg`; añadir grano (`noise=alls=6:allf=t`) y viñeta (`vignette=PI/5`).
7. **Revisión**: generar una hoja de fotogramas del resultado (como las de esta carpeta) y compararla con `sheet1.jpg` / `sheet2.jpg` antes de entregar.

## 9. Lista de comprobación final

- [ ] Gancho que se puede probar en los primeros 3 s
- [ ] 2–3 cortes como máximo; el resto, cámara continua
- [ ] Cada palabra clave tiene un evento visual
- [ ] Un estallido climático en la explicación
- [ ] El último fotograma enlaza con el primero
- [ ] Subtítulos legibles y dentro de la zona segura
- [ ] Llamada a compartir al final
