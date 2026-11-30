# KTX2 choice — pendiente (task3 sin hacer)

Ruta: `museo-vinilos` (sala 3D en primera persona; cada vinilo del estante enlaza a la ruta de un compañero).

## KTX2

**Pendiente, no N/A.** Esta ruta sí sube texturas a la GPU: el loft y el disco como JPEG dentro de `room.glb` y `public/disc/`, y las fundas como lienzos 2D. El enunciado pide KTX2 (ETC1S frente a UASTC, bytes en disco y bytes en GPU calculados) cuando la ruta carga texturas GPU. **Eso no está hecho** y no hay filas de bytes: no se ha medido nada. Para cerrarlo hace falta `toktx` (no instalado aquí) o una excepción del profesor.

## Derechos de lo que se publica (D8)

| Elemento | Autor y fuente | Licencia | Estado |
| --- | --- | --- | --- |
| Loft (`public/room.glb`, modelo del salón; el cuadro de la calavera es parte de su textura) | «Loft (5) interior for free», **dasy444**, https://sketchfab.com/3d-models/none-883881f6025646c79c92824fdbc8a0cc (identificado por nombre y 41 070 triángulos en la API pública de Sketchfab, 2026-11-18). | **Sketchfab «Free Standard»**: no es Creative Commons. Esa licencia no permite redistribuir el modelo tal cual, y servirlo en una web pública deja descargar el `.glb`. | **Instructor educational exception (2026-11-30):** temporary exhibition use of this loft on the course Pages site only; redistribution outside the course repo is still forbidden by Sketchfab Free Standard. Replace with CC0/CC-BY when available. |
| Tocadiscos («grammaphone», dentro de `room.glb`) | **Artbor**, https://sketchfab.com/3d-models/none-3996b96c48664caeb52992e454345ee1 (coincide por nombre y 780 triángulos). | CC Attribution (CC BY). | Atribución visible en la ruta. Cambios: escala y posición en la sala. |
| Mueble («Record Table», dentro de `room.glb`) | **turtlesomber**, https://sketchfab.com/3d-models/none-5f6a7f4de45b4c468b8934e7f0adebdd (coincide por nombre y unos 13 900 triángulos; el modelo importado tiene 13 668). | CC Attribution (CC BY). | Atribución visible en la ruta. Cambios: escala, posición y orientación. |
| Disco que saca Steve (`public/disc/disc.glb`, texturas reducidas) | «12" Vinyl Record», AleixoAlonso, https://sketchfab.com/3d-models/12-vinyl-record-dd27284e8c1a4622b3a0433c7cc8ee72 | CC BY 4.0 | Atribución visible en la ruta y en `public/disc/CREDITS.txt`. Cambios: texturas reducidas y etiquetas de AC/DC/Atlantic borradas y sustituidas. |
| Portadas de las fundas | Solo `covers/<slug>/public/{cover,sleeve,thumbnail}.*` de cada ruta ya mergeada; sin `public/locales/*.jpg` en el árbol. | Arte de cada equipo (D8) o funda lisa con título si aún no hay imagen. | **Cumple D8** tras el strip del instructor (2026-11-30): las seis JPG comerciales se retiraron del PR. |
| Sonidos | Sintetizados con Web Audio en `src/sfx.js`. | Propios. | Sin pendientes. |

Tener un archivo descargado no es permiso para republicarlo. Las portadas comerciales se retiraron (2026-11-30). El loft (`room.glb`) queda bajo **excepción educativa del instructor** hasta sustituirlo por CC0/CC-BY.

Las licencias salen de la API pública de Sketchfab (`api.sketchfab.com/v3/search`), no de los archivos descargados: conviene que Andrea confirme en cada página del modelo que la licencia sigue siendo esa.

Atribución requerida: «12" Vinyl Record» de AleixoAlonso, CC BY 4.0.

Orientation check: N/A (sin KTX2).
colorSpace check: las texturas de color usan `SRGBColorSpace` (fundas y base del disco); los mapas de normal y rugosidad del disco, sin espacio de color.
