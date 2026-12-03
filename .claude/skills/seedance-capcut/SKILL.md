---
name: seedance-capcut
description: Escribe prompts de animación para Seedance 2.5 dentro de CapCut (imagen inicial + prompt) para telenovelas animadas verticales 9:16, con reglas antifallos (toma única, estilo fijo, lip-sync exclusivo, sin miradas a cámara, sin pausas) y revisa videos generados para diagnosticar errores.
---

# Seedance 2.5 en CapCut — prompts antifallos

Úsala cuando el usuario pida un prompt de animación para Seedance (en CapCut o Dreamina), o envíe un video generado con Seedance para corregirlo.

## Cómo es Seedance (por qué el prompt es así)

- **No tiene memoria**: cada generación es independiente. Las reglas van COMPLETAS en cada prompt.
- **Tiende a multitoma** (cortes internos). La regla de toma única va al principio y se repite al final.
- **Obedece más a la imagen inicial que al texto**: el estilo, las posiciones y las miradas se arreglan en la imagen.
- **Prefiere prompts cortos y ordenados**. El cuadro de texto de CapCut puede tener límite de caracteres: entrega siempre la versión COMPACTA; la larga solo si el usuario la pide.

## Reglas de la escena (antes de escribir)

1. Máximo 2 hablantes y 1 frase por hablante. Más turnos = dividir la escena.
2. Una sola acción simple por personaje. Nada de caminar + detenerse + agacharse + hablar.
3. Personajes YA colocados en la imagen inicial, de perfil o tres cuartos, mirándose.
4. Duración ≈ (palabras totales ÷ 3.5) + 1 s, redondeado. Sin segundos de sobra.
5. Un solo movimiento de cámara, motivado, distinto al de la escena anterior.
6. Prompt en inglés; diálogos en español exactamente como en el guion.

## Plantilla COMPACTA (la que se pega en CapCut)

Rellena los corchetes y entrega en un único bloque de código:

```
ONE CONTINUOUS SHOT, NO CUTS, NO MULTI-SHOT. Animate the uploaded image as the first frame. Keep its exact style: premium glossy stylized 3D animated telenovela, sculpted faces, glossy eyes, satin skin, deep focus. Not Pixar, not anime, not realistic, no blur.
Same faces, eyes, hair, clothes, objects and background the whole video. Nobody enters, leaves or swaps sides. Two hands, five fingers each.
[A] ([hair + clothing], left) [one action]. [B] ([hair + clothing], right) [one action].
[A], [voice], says in Spanish: "[line A]"
Then [B], [voice], answers immediately: "[line B]"
Speech starts on the first frame, agile pace, no pauses at punctuation, every word clear. Only the speaker moves lips; listener's mouth closed. Nobody looks at the camera; they look at each other.
Camera: [one smooth movement].
Audio: only this dialogue, no music, no effects, no ambience. Vertical 9:16, no text, no subtitles.
End: [final frame]. One single shot, no cuts.
```

## Ajustes de CapCut que hay que recordar al usuario

- Modelo: Seedance 2.5 · Modo: imagen a video (imagen inicial = primer fotograma).
- Formato 9:16 · Duración calculada · Audio/voz ACTIVADO.
- Si el resultado trae silencio al final o al inicio, recortarlo en la línea de tiempo.

## Revisión de un video generado

Si el usuario envía un video:

1. `ffprobe` para duración/resolución; hoja de fotogramas con `ffmpeg -vf "fps=6,scale=300:-1,tile=7x3"` para detectar cortes, saltos de encuadre, manos y miradas.
2. Transcribir con faster-whisper (`word_timestamps=True`, cargando el audio como array numpy) y `silencedetect` para medir: inicio del diálogo, pausas internas, hueco entre hablantes, palabras omitidas, silencio final.
3. Entregar una tabla de fallos (qué, cuándo, causa) y el prompt compacto corregido. Corregir la CAUSA (acción excesiva, imagen frontal, duración sobrante), no solo añadir negativos.
