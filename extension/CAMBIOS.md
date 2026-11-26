# Versión modificada (0.7.2-mod-recorte): volumen, sincronía y editor de recorte

Basada en "Stickers con sonido" 0.7.2 de Shirtep:
https://github.com/Shirtep/WA-audio-stickers
Se distribuye con la misma licencia (PolyForm Noncommercial 1.0.0, ver LICENSE.md).

Required Notice: Copyright Shirtep (https://github.com/Shirtep/WA-audio-stickers)

## Qué se cambió y por qué

El audio de los stickers sonaba más bajo que el original por tres motivos:

1. **No se ajustaba el volumen.** El tramo se enviaba tal cual. WhatsApp reproduce
   el sonido de los stickers bajito, así que un audio "normal" se oía débil.
2. **Mezcla a mono.** Al pasar de estéreo a mono, WebAudio promedia los canales
   (0.5·(L+R)); con audio estéreo amplio eso baja el nivel.
3. **Opus en modo "voip/voice".** Ese modo está pensado para llamadas: filtra
   graves y procesa como voz, lo que hace sonar más débil la música y los efectos.

Cambios (en `src/convert.js` y `src/ui.js`):

- Nueva función `adjustVolume`: mide el volumen medio del tramo (ventanas de 400 ms
  con puertas de silencio, al estilo EBU R128), lo sube hasta un objetivo y aplica
  un limitador con anticipación (techo -1 dBFS) para que los picos no saturen.
  Solo sube, nunca baja, y como máximo +30 dB.
- Opus ahora se codifica con `application: "audio"` en lugar de `voip`/`voice`.
- Nuevo selector **Volumen del audio** en el panel:
  - Original (sin cambios) — el comportamiento anterior
  - Normal (recomendado) — objetivo ≈ -16 dBFS
  - Alto — ≈ -13 dBFS
  - Muy alto — ≈ -10 dBFS (más comprimido)
- El registro de diagnóstico guarda el evento `audio:volumen` con la ganancia aplicada.

## Desfase entre audio e imagen

Medido con el video de calibración del repo (`dev/calibracion`), comparando la
versión original con esta:

1. **El audio y la animación no duraban lo mismo.** El Ogg/Opus se decodifica
   ≈6.5 ms más corto de lo pedido (pre-skip) y el último paquete de 20 ms se
   rellenaba; según el reproductor el audio quedaba unos ms más corto o hasta
   ~20 ms más largo que la animación. WhatsApp repite audio y animación cada uno
   por su lado, así que la diferencia se sumaba en cada vuelta del bucle.
   Ahora se compensa el pre-skip, se completa hasta el borde de un paquete y la
   animación toma la duración real del audio decodificado (diferencia medida: 0 ms
   en Chrome y en ffmpeg).
2. **"Compensar desfase" alargaba el bucle.** Se sumaba al primer cuadro, así que
   la animación quedaba esos ms más larga que el audio: en cada repetición la
   imagen se "paraba" y el desfase crecía (con 200 ms: 206 ms más por vuelta).
   Ahora lo que se agrega al inicio se recorta del final.
3. **El desfase cambiaba con los fps.** Para cada cuadro se tomaba la imagen del
   inicio de su intervalo; ahora la del centro, así que bajar los fps ya no
   atrasa la imagen respecto al audio.
4. **La opción recomendada ya prefiere 20 fps** en vez de 25–30: en muchos
   celulares WhatsApp no alcanza a decodificar 512 px a 30 fps y la animación
   se atrasa o se traba al repetirse.

Limitación: WhatsApp reproduce el audio y la animación por separado y el tiempo
que tarda en reiniciar la animación en cada vuelta depende del celular. Eso no se
puede controlar desde el archivo; con menos fps o resolución se nota menos.

## Editor de encuadre (nuevo)

En "Mover, hacer zoom o recortar la imagen" (debajo de "Encuadre"), en las tres pestañas:

- Vista del cuadro donde empieza el tramo (o el primer cuadro del GIF, o la imagen)
  con un recuadro de recorte.
- Arrastrar el recuadro lo mueve; sus esquinas y bordes cambian el tamaño; arrastrar
  fuera de él dibuja uno nuevo.
- Zoom con la rueda del mouse (hacia el punto del cursor) o con la barra.
- Forma del recorte: Libre, 1:1, 4:3, 3:4, 16:9 o 9:16. Se recuerda la última elegida.
- "Restablecer" vuelve a la imagen completa.
- Vista previa de cómo quedará el sticker y aviso si el recorte tiene poca resolución.
- El sticker siempre es cuadrado (512×512): un recorte rectangular con "Ajustar" deja
  bordes transparentes; con "Recortar" llena el cuadro.

Internamente, el encuadre pasa de ser "ajustar"/"recortar" a { fit, crop } (en
fracciones de la imagen original) y se aplica en drawFrame, así que vale para video,
GIF e imagen y la estimación de peso lo tiene en cuenta.

## Instalación

Igual que la original: `chrome://extensions` → Modo de desarrollador → Cargar sin
empaquetar → elige esta carpeta. Si tienes la original instalada, desactívala
para no tener dos paneles.
