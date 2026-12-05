# FM-AN02 — Excavación

**Estado:** concepto aprobado para prototipo; storyboard visual preliminar generado; frames individuales aún no extraídos ni aprobados.

## Objetivo
Definir una habilidad de excavación de Firulais que aporte exploración y combate táctico. No se clasifica como arma convencional: es una habilidad de movimiento/interacción que puede tener aplicaciones ofensivas.

## Usos de diseño propuestos
1. **Excavar para ocultarse:** Firulais se entierra brevemente y reaparece en un punto cercano.
2. **Ataque sorpresa:** emerge bajo un enemigo y lo desequilibra.
3. **Trampa de terreno:** crea un hoyo temporal que ralentiza o hace caer a enemigos.
4. **Buscar objetos:** descubre huesos, piezas, monedas o pistas enterradas.
5. **Atravesar obstáculos:** excava un túnel bajo cajas, barricadas y ciertos obstáculos del escenario.
6. **Ataque sorpresa:** puede pasar bajo ciertos enemigos y emerger detrás de ellos para desequilibrarlos; no funcionará contra enemigos voladores, enormes, anclados o jefes salvo que el diseño lo permita.
7. **Proyectar tierra:** al salir puede lanzar tierra como distracción de corto alcance.

Estos usos son propuestas para prototipar; no todos tienen que estar presentes en la primera versión.

## Reglas de balance propuestas
- Tiempo de preparación y recuperación para que el movimiento sea legible.
- No permitir atravesar cualquier superficie: solo terrenos marcados como excavables.
- En combate, usar enfriamiento y vulnerabilidad durante la excavación.
- Los jefes no deben quedar indefinidamente incapacitados.
- La habilidad no debe sustituir esquivas, reflejos ni selección de armas.

## FM-AN02 — secuencia de 16 frames
1. Posición alerta.
2. Baja el cuerpo y orienta el hocico al suelo.
3. Apoya las patas delanteras.
4–7. Excava alternando patas; la tierra se desplaza hacia atrás.
8–11. Avanza bajo tierra por un túnel lateral; la superficie y el obstáculo permanecen arriba, visibles en corte transversal.
12. Se acerca al punto de salida al otro lado del obstáculo/enemigo.
13–14. Emerge con tierra volando y recupera el equilibrio.
15–16. Termina detrás del obstáculo, mira hacia atrás y adopta una pose satisfecha.

## Requisitos visuales
- Mantener identidad FM-P01: pelaje caramelo, parche alrededor del mismo ojo, orejas asimétricas y pañuelo rojo triangular.
- Cámara lateral fija y escala constante.
- No cambiar la anatomía entre frames.
- Tierra y partículas separadas del personaje cuando sea posible.
- Para el recurso final: 16 imágenes individuales, mismo lienzo y pivote; fondo con alfa real.
- La cuadrícula ilustrada con números y textos sirve como storyboard, no como spritesheet de producción.

## Próximo paso exacto
Crear una cuadrícula limpia 4×4 sin textos, números ni paneles; luego extraer y revisar los 16 frames. Validar que la excavación sea visualmente legible antes de implementarla.


## Actualización de storyboard — paso bajo obstáculos/enemigos

El usuario pidió que la excavación permita pasar por debajo del suelo de un obstáculo o enemigo. Se incorpora como comportamiento central de FM-AN02.

- La cuadrícula final de storyboard es 4×4, 16 paneles.
- Debe mostrar corte transversal del terreno durante el túnel.
- Firulais entra al subsuelo, avanza horizontalmente bajo el obstáculo y emerge al otro lado.
- La posibilidad de pasar bajo enemigos dependerá del tamaño, tipo y patrón del enemigo; no se aplica automáticamente a jefes ni enemigos no compatibles.
- La imagen generada es storyboard conceptual, no spritesheet técnica: los paneles aún deben recortarse, limpiarse y revisarse.


## Bitácora — extracción preliminar v1

- Se recortaron las 16 celdas de la cuadrícula 4×4 en orden de lectura.
- Se normalizaron a lienzos de 512×384 px.
- Se generó hoja de contacto y paquete ZIP.
- Se conservó fondo blanco: la fuente es storyboard con paneles y numeración, no arte con transparencia alfa.
- Estado: extracción preliminar para revisión; no es spritesheet lista para juego.

Archivos de trabajo entregados en la conversación:
- `FM-AN02_frames_extracted_v1.zip`
- `FM-AN02_contact_sheet_v1.png`

**Siguiente acción:** revisar la hoja de contacto; luego limpiar fondos, paneles y numeración en los recortes sin dañar el personaje ni la sección del túnel.
