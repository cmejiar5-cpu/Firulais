# FM-AN09 — Olfatear y rastrear

**Versión:** video v1 · **Estado:** APROBADO EXPRESAMENTE POR EL USUARIO.

## Objetivo
Animación de exploración en la que Firulais detecta un olor, examina el suelo, identifica un rastro de huellas, lo sigue y localiza una pista. Esta habilidad puede apoyar la exploración narrativa: encontrar rastros, objetos o indicios relacionados con la búsqueda de Firulais, sin sustituir las acciones de combate.

## Referencia visual
- Ficha maestra FM-P01 como fuente obligatoria de identidad.
- Cuadrícula general 4×4 (16 poses) como guía de movimiento.
- Fondo verde uniforme #00FF00 solicitado para facilitar la separación posterior.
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
- Fondo chroma-key verde uniforme #00FF00.
- No convertir las huellas/símbolos de olor en parte del cuerpo del personaje.
- Movimiento natural y legible, sin saltos de posición ni deformaciones.
- La pose final debe enlazar razonablemente con idle o caminar.

## Prompt utilizado para Google Flow (inglés)
```text
Create one continuous 8-second 3D character animation for the Firulais Manía game. Use the official FM-P01 character reference sheet as the absolute source of truth and the FM-AN09 4x4 storyboard as action guidance.

Preserve Firulais exactly: the same caramel-colored mixed-breed dog, the distinctive dark patch around the same eye, asymmetrical ears (one upright and one floppy), expressive brown eyes, fluffy curled tail, and red triangular bandana with the black paw-print emblem. Keep the exact face, fur colors, body proportions, and recognizable silhouette from FM-P01.

Animate a natural sniffing and scent-tracking action: begin in an alert standing pose, notice an interesting smell, lower the head and shoulders, bring the nose close to the ground, sniff carefully, discover a trail of paw prints, slowly follow the trail with small deliberate steps, pause, raise the head to sniff the air and locate the scent, react with a curious happy expression, wag the tail, then return to a stable alert exploration stance. Keep the action fluid and continuous.

Use a perfectly uniform solid chroma-key green background (#00FF00). No scenery, floor, horizon, props, gradients, textures, cast shadows, text, numbers, labels, grid lines, or storyboard panels. Fixed side-view camera, full character visible at all times, consistent scale and lighting. Do not change Firulais's identity or accessories. No extra characters, no camera cuts, no sudden position jumps, no duplicated limbs, and no anatomy deformation.
```

## Aprobación del usuario
- **Estado:** video v1 aprobado expresamente por el usuario.
- **Fecha de aprobación registrada:** 2026-12-05.
- **Archivo recibido en la conversación:** `Dog_sniffing_scent_tracking_anim…_e0f95d38_1080p.mp4`.
- **Tamaño del archivo recibido:** 2,664,246 bytes.
- El archivo MP4 fue recibido como adjunto en la conversación. Esta actualización documental no significa que el binario MP4 haya sido cargado al repositorio GitHub.
- La aprobación corresponde al clip visual v1; no significa que esté convertido a spritesheet, integrado en el motor ni validado como recurso final de gameplay.

## Observaciones técnicas para la siguiente etapa
- Revisar el fondo y las sombras aparentes antes de retirar el chroma-key.
- Extraer fotogramas individuales.
- Verificar canal alfa real y revisar bordes de pelaje, orejas, cola, patas y pañuelo.
- Normalizar tamaño, escala y pivote; preparar spritesheet y metadatos.
- Probar la animación dentro del motor antes de declararla lista para juego.

## Próximos pasos
1. Conservar el MP4 original sin sobrescribirlo.
2. Incorporar el binario original al repositorio cuando se realice la carga de assets.
3. Extraer y limpiar frames, verificar alfa y crear spritesheet.
4. Integrar y validar en el motor.
