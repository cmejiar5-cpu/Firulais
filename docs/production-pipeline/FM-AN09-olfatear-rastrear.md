# FM-AN09 — Olfatear y rastrear

**Versión:** storyboard conceptual v1 · **Estado:** propuesta generada para revisión; todavía no aprobada por el usuario ni animada en Google Flow.

## Objetivo
Animación de exploración en la que Firulais detecta un olor, examina el suelo, identifica un rastro de huellas, lo sigue y localiza una pista.

## Referencia visual
- Ficha maestra FM-P01 como fuente de identidad.
- Cuadrícula general 4×4 (16 poses) generada el 2026-12-05 para revisión.
- Fondo verde uniforme #00FF00.
- La cuadrícula es una guía de movimiento, no una spritesheet final.

## Secuencia de 16 poses
1. Firulais en postura alerta.
2. Percibe un olor y dirige la atención hacia abajo.
3. Flexiona las patas delanteras y acerca el hocico al suelo.
4. Olfatea con el hocico casi tocando el suelo.
5. Mantiene el olfateo y mueve ligeramente el hocico.
6. Descubre las primeras huellas del rastro.
7. Avanza lentamente siguiendo las huellas.
8. Continúa rastreando con una pata delantera levantada.
9. Se detiene y levanta la cabeza al detectar un olor más intenso.
10. Olfatea el aire para precisar la dirección.
11. Reacciona al encontrar el origen del olor.
12. Muestra una expresión de descubrimiento.
13. Mueve la cola con entusiasmo.
14. Hace una breve pausa satisfecho.
15. Vuelve a postura de exploración alerta.
16. Termina en una pose estable que permita enlazar con reposo o caminar.

## Reglas visuales
- Mantener la identidad FM-P01: pelaje caramelo, parche oscuro alrededor del mismo ojo, orejas asimétricas, cola peluda curvada y pañuelo rojo triangular con huella negra.
- Cámara lateral fija, cuerpo completo y escala constante.
- Fondo chroma-key verde uniforme #00FF00, sin escenario ni sombras proyectadas.
- No convertir las huellas/símbolos de olor en parte del cuerpo del personaje.
- Movimiento natural y legible, sin saltos de posición ni deformaciones.
- La pose final debe enlazar razonablemente con idle o caminar.

## Prompt propuesto para Google Flow (inglés)
```text
Create one continuous 8-second 3D character animation for the Firulais Manía game. Use the official FM-P01 character reference sheet as the absolute source of truth and the FM-AN09 4x4 storyboard as action guidance.

Preserve Firulais exactly: the same caramel-colored mixed-breed dog, the distinctive dark patch around the same eye, asymmetrical ears (one upright and one floppy), expressive brown eyes, fluffy curled tail, and red triangular bandana with the black paw-print emblem. Keep the exact face, fur colors, body proportions, and recognizable silhouette from FM-P01.

Animate a natural sniffing and scent-tracking action: begin in an alert standing pose, notice an interesting smell, lower the head and shoulders, bring the nose close to the ground, sniff carefully, discover a trail of paw prints, slowly follow the trail with small deliberate steps, pause, raise the head to sniff the air and locate the scent, react with a curious happy expression, wag the tail, then return to a stable alert exploration stance. Keep the action fluid and continuous.

Use a perfectly uniform solid chroma-key green background (#00FF00). No scenery, floor, horizon, props, gradients, textures, cast shadows, text, numbers, labels, grid lines, or storyboard panels. Fixed side-view camera, full character visible at all times, consistent scale and lighting. Do not change Firulais's identity or accessories. No extra characters, no camera cuts, no sudden position jumps, no duplicated limbs, and no anatomy deformation.
```

## Criterios de aprobación
El usuario debe revisar la cuadrícula antes de generar el video. Después de generar en Flow, revisar el clip antes de declararlo aprobado.

## Próximos pasos
1. Obtener aprobación o correcciones de la cuadrícula.
2. Generar un único clip en Google Flow con el prompt anterior.
3. Revisar el clip y registrar aprobación explícita.
4. Conservar MP4 original; luego extraer frames, eliminar verde, verificar alfa real y preparar spritesheet.