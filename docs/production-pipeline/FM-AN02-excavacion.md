# FM-AN02 — Excavación

**Estado:** concepto aprobado para prototipo; storyboard visual preliminar generado; frames individuales aún no extraídos ni aprobados.

## Objetivo
Definir una habilidad de excavación de Firulais que aporte exploración y combate táctico. No se clasifica como arma convencional: es una habilidad de movimiento/interacción que puede tener aplicaciones ofensivas.

## Usos de diseño propuestos
1. **Excavar para ocultarse:** Firulais se entierra brevemente y reaparece en un punto cercano.
2. **Ataque sorpresa:** emerge bajo un enemigo y lo desequilibra.
3. **Trampa de terreno:** crea un hoyo temporal que ralentiza o hace caer a enemigos.
4. **Buscar objetos:** descubre huesos, piezas, monedas o pistas enterradas.
5. **Proyectar tierra:** al salir puede lanzar tierra como distracción de corto alcance.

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
8–11. Continúa excavando; el hoyo aumenta gradualmente.
12. Se detiene y empieza a salir.
13–14. Levanta cabeza y cuerpo, sacudiendo tierra.
15–16. Recupera postura y mira el hoyo con expresión satisfecha.

## Requisitos visuales
- Mantener identidad FM-P01: pelaje caramelo, parche alrededor del mismo ojo, orejas asimétricas y pañuelo rojo triangular.
- Cámara lateral fija y escala constante.
- No cambiar la anatomía entre frames.
- Tierra y partículas separadas del personaje cuando sea posible.
- Para el recurso final: 16 imágenes individuales, mismo lienzo y pivote; fondo con alfa real.
- La cuadrícula ilustrada con números y textos sirve como storyboard, no como spritesheet de producción.

## Próximo paso exacto
Crear una cuadrícula limpia 4×4 sin textos, números ni paneles; luego extraer y revisar los 16 frames. Validar que la excavación sea visualmente legible antes de implementarla.
