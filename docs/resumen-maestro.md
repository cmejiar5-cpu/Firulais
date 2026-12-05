# Resumen maestro de continuidad — Firulais Manía

**Actualizado:** 2026-12-05

## Objetivo
Desarrollar un videojuego de aventura y acción protagonizado por Firulais, con humor familiar, misterio, combate basado en habilidad y campaña de 100 niveles. Experiencia objetivo: PWA adaptable a Windows, Android e iPhone.

## Estado real
- Repositorio propio: `cmejiar5-cpu/Firulais`, rama `main`.
- Proyecto en fase de diseño y pruebas visuales.
- Ficha visual FM-P01 establecida.
- Nueve clips de animación generados con Google Flow y aprobados expresamente por el usuario (FM-AN01 a FM-AN09, v1).
- **Los nueve MP4 originales ya están cargados y verificados** en `assets/animations/originals/` de GitHub. Total: 30.972.990 bytes.
- No hay aún extracción final de frames, spritesheets finales ni integración de las nueve animaciones al motor.
- No existe prototipo jugable integrado.
- No se han autorizado despliegues ni gastos externos.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma objetivo: PWA.
- Presentación 2.5D, cámara lateral.
- Dirección artística cartoon híbrido; animación expresiva.
- Desarrollo vertical: completar un mundo modelo antes de escalar.
- Campaña: 10 mundos × 10 niveles.
- Combate híbrido y dificultad progresiva.
- La habilidad del jugador debe decidir los combates; mejoras amplían opciones, no sustituyen destreza.
- La aventura narrativa es un pilar: cada mundo aporta pistas y desarrolla el misterio sin revelar prematuramente la resolución.
- Cada nivel debe avanzar la historia mediante su cierre narrativo, no limitarse a una pantalla de victoria.
- Respetar estrictamente las fichas oficiales de personajes, empezando por FM-P01. No inventar ni modificar rasgos, anatomía, colores o accesorios establecidos.
- Monetización híbrida como dirección general; campaña completables sin compras reales.
- Cosméticos originales; no usar camisetas ni referencias a clubes deportivos reales.

## Ficha FM-P01
Perro criollo de pelaje caramelo, hocico/patas crema, ojos grandes, orejas asimétricas, parche oscuro alrededor de un ojo, pañuelo rojo triangular y cola peluda curvada. Cabeza grande y cuerpo compacto. La lámina es referencia visual conceptual, no modelo 3D final ni rig. Edad, género y medidas exactas siguen sin aprobarse.

## Historia
Firulais parece abandonado, pero existe un misterio sobre su separación de su familia. El pañuelo guarda un símbolo misterioso. Tono cómico con momentos emotivos. La investigación conduce a La Casa de las Huellas, relacionada con una noche de tormenta, traslado de animales y expediente incompleto. Elenco previsto: Michi, Don Guau, Palomo, El Tuerto y Señor del silbato.

## Mundos propuestos
1. La terminal de los olvidados.
2. El mercado de los mil olores.
3. El parque de las travesuras.
4. La carretera sin regreso.
5. El pueblo de las huellas.
6. La casa de la puerta azul.
7. El refugio de los secretos.
8. El festival de los animales.
9. La última pista.
10. La Casa de las Huellas.
La estructura detallada y los 100 niveles siguen pendientes.

## Animaciones aprobadas v1
FM-AN01 Carrera; FM-AN02 Excavación; FM-AN03 Salto; FM-AN04 Ladrido; FM-AN05 Esquiva rodando; FM-AN06 Recibir daño; FM-AN07 Victoria/celebración; FM-AN08 Reposo/espera; FM-AN09 Olfatear y rastrear.

Los nueve MP4 originales están en `assets/animations/originals/`. Consultar los documentos individuales en `docs/production-pipeline/`. Las aprobaciones corresponden a clips de prueba visual, no a sprites integrados. Falta extraer frames, eliminar fondo, verificar alfa, crear spritesheets e integrar.

## Pipeline aprobado
FM-P01 es fuente visual; una cuadrícula 4×4 por acción; una generación de video por movimiento; desde FM-AN03 preferencia por fondo chroma-key verde. El verde no es alfa. Conservar originales y versionar iteraciones. Storyboard, video, frames y spritesheet son entregables distintos.

## Tecnología
PWA como objetivo. Godot 4.x + GDScript + renderer Compatibility es recomendación pendiente de prueba técnica. Exportación web y controles deben validarse en dispositivos reales.

## Monetización
Modelo híbrido como dirección. Propuesta 30 niveles gratuitos/70 desbloqueables no confirmada. Economía y precios provisionales; campaña completables sin compras reales.

## Restricciones
No copiar personajes, historia, arte ni mecánicas distintivas de Burro Peyo. No modificar repositorios ajenos. No publicar/desplegar ni contratar servicios sin autorización.

## Próximo paso
Planificar la estructura narrativa y jugable del primer mundo, La terminal de los olvidados, con cierres narrativos para sus diez niveles y respetando las fichas de personajes. Con los MP4 originales ya conservados, el siguiente trabajo técnico será extraer y limpiar frames, verificar alfa, crear spritesheets e integrar tras validación.
