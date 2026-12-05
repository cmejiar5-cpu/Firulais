# FM-AN02 — Excavación y paso bajo obstáculo

**Versión:** v1 · **Estado:** clip generado con Google Flow y aprobado por el usuario el 2026-12-05. Prueba visual aprobada; extracción e integración pendientes.

## Objetivo
Habilidad de exploración y movimiento: Firulais excava un túnel, pasa por debajo de una caja/obstáculo y emerge al otro lado.

## Usos de diseño propuestos
Buscar objetos enterrados, cruzar ciertos obstáculos, ocultarse brevemente o sorprender a enemigos compatibles. No todas estas aplicaciones están aprobadas para la primera implementación. Solo terrenos marcados como excavables; jefes y enemigos grandes/no compatibles no deben ser atravesados automáticamente.

## Secuencia visual de 16 poses
Acercamiento, inspección del suelo, apoyo de patas delanteras, excavación alternada, entrada al túnel, avance horizontal bajo obstáculo en corte transversal, aproximación a la salida, emergencia con partículas de tierra y recuperación de postura.

## Reglas visuales
- Mantener identidad FM-P01: pelaje caramelo, parche alrededor del mismo ojo, orejas asimétricas, pañuelo rojo triangular.
- Cámara lateral fija y escala constante.
- Obstáculo estable y túnel continuo.
- La cuadrícula es storyboard conceptual, no spritesheet final.
- Los frames finales deben tener dimensiones/pivote comunes y alfa real.

## Prompt base
```text
Create a continuous 3D animation using the official FM-P01 Firulais reference and the FM-AN02 storyboard. Preserve the exact caramel dog, dark eye patch, asymmetrical ears, curled tail and red triangular paw-print bandana.

Show Firulais approaching a wooden crate, inspecting the ground, digging energetically, entering an underground tunnel, crawling horizontally underneath the obstacle and emerging on the opposite side. Keep the side-view camera fixed. The crate remains stationary and the tunnel is physically continuous. Do not let Firulais pass through the crate or jump over it.

Maintain consistent proportions, fur, face and accessories. Smooth family-friendly 3D animation, small soil particles, consistent lighting, no scene cuts or duplicated/deformed dog.
```

## Evaluación
Clip FM-AN02 v1 generado con Flow y aprobado por el usuario. La secuencia de excavación, paso bajo el obstáculo y salida fue aceptada.

## Próximo paso
Conservar video, cuadrícula, StartFrame y EndFrame; extraer frames, limpiar artefactos y validar antes de integrar.