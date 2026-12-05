# Resumen maestro de continuidad — Firulais Manía

**Actualizado:** 2026-12-05

## Objetivo
Desarrollar un videojuego de aventura y acción protagonizado por Firulais, con humor familiar, misterio, combate basado en habilidad y campaña de 100 niveles. Experiencia objetivo: PWA adaptable a Windows, Android e iPhone.

## Estado real
- Repositorio: `cmejiar5-cpu/Firulais`, rama `main`.
- Proyecto en fase de diseño y pruebas visuales; no existe prototipo jugable integrado.
- Ficha visual FM-P01 establecida.
- Nueve clips de animación FM-AN01 a FM-AN09 v1 aprobados; los nueve MP4 originales están cargados en `assets/animations/originals/` (30.972.990 bytes). No hay spritesheets finales ni integración.
- No se han autorizado despliegues ni gastos externos.
- Biblia narrativa maestra v0.1: `docs/historia/biblia-narrativa-maestra.md`.
- Guion del Mundo 1 v0.1: `docs/historia/mundo-01-terminal-guion-completo.md`. Incluye introducción cinematográfica, diez niveles con secuencia y diálogos, diez pistas progresivas, cierres, ganchos, necesidades de mapa, zonas, elementos interactivos, audio y criterios de aceptación.
- Mapa maestro y diez layouts laterales v0.1: `docs/game-design/mundo-01-mapa-maestro-y-layouts.md`. Incluye conexiones entre zonas, diagramas de recorrido de cada nivel, leyenda, ubicación de pistas, mecanismos, peligros y reglas de legibilidad.
- Guion y mapas son propuestas de trabajo pendientes de revisión/aprobación, no especificaciones finales.
- El significado del pañuelo, la identidad del silbato, el destino C.H., la manipulación del registro y la verdad de la separación familiar siguen sin decidirse.
- Guía de escenarios: `visual-bible/environment-style-guide.md`. Registra el estilo ambiental que el usuario indicó que le gusta: entornos 3D estilizados/semi-realistas, detallados, con profundidad por capas, luz atmosférica y narrativa ambiental.
- No existen todavía fichas aprobadas de enemigos, obstáculos y mecanismos ni storyboard final.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma objetivo PWA; presentación 2.5D con cámara lateral.
- Dirección artística cartoon híbrido; animación expresiva.
- Desarrollo vertical: completar un mundo modelo antes de escalar.
- Campaña: 10 mundos × 10 niveles.
- Combate basado en habilidad; las mejoras amplían opciones, no sustituyen destreza.
- Cada mundo aporta pistas y desarrolla el misterio sin revelar prematuramente la resolución.
- **Cada nivel debe avanzar la historia** con una pista, descubrimiento, cambio de relación, consecuencia o pregunta nueva; no puede ser relleno narrativo.
- Respetar estrictamente las fichas oficiales de personajes. No inventar ni modificar rasgos, anatomía, colores o accesorios.
- Monetización híbrida como dirección general; campaña completables sin compras reales.
- Escenarios: usar la referencia de estilo compartida por el usuario como orientación, sin copiar activos ni composición.
- Burropeyo.art es referencia indicada para estudiar la introducción y la presentación de mundos. No copiar personajes, historia, ilustraciones, textos ni elementos distintivos.

## Ficha FM-P01
Perro criollo caramelo dorado, hocico y zonas claras crema, ojos grandes marrones, orejas asimétricas, parche oscuro alrededor de un ojo, pañuelo rojo triangular y cola peluda ligeramente curvada. Cabeza grande y cuerpo compacto. Ficha conceptual; modelo 3D/rig final pendientes.

## Historia canónica existente
Firulais parece haber sido abandonado, pero detrás de su separación de su familia hay una historia inesperada. El pañuelo guarda un símbolo misterioso. La investigación conduce a La Casa de las Huellas, vinculada con una noche de tormenta, un traslado de animales y un expediente incompleto. Elenco: Firulais, Michi, Don Guau, Palomo, El Tuerto y Señor del silbato. La resolución no debe revelarse demasiado pronto.

## Mundo 1 — La terminal de los olvidados
El borrador v0.1 propone que Firulais descubra registros fragmentados de un traslado nocturno de animales durante una tormenta. La secuencia de niveles introduce rastros, código T-17, un manifiesto con marca parecida a la del pañuelo, un silbato lejano, una ruta posiblemente alterada y una hoja parcial con la abreviatura C. H. No se afirma que Firulais estuviera en el traslado ni que C. H. sea definitivamente La Casa de las Huellas. Son propuestas narrativas sujetas a aprobación.
- N01 El andén silencioso.
- N02 El olor que no se fue.
- N03 Cajas fuera de lugar.
- N04 Bajo la terminal.
- N05 La gata del archivo.
- N06 La llave de carga.
- N07 La marca incompleta.
- N08 El silbido en la lluvia.
- N09 Dos pruebas y una contradicción.
- N10 La última salida.

### Diseño espacial v0.1
- Zonas conectadas: andén principal, sala de equipajes, almacén, mantenimiento inferior, archivo auxiliar, patio de servicio, archivo de carga, patio de buses/despacho, sala de investigación y plataforma antigua.
- El documento de layouts contiene un mapa maestro de conexiones y esquemas laterales N01–N10.
- Los símbolos del mapa son funciones espaciales, no arte final. Los peligros son ambientales provisionales; no hay enemigos con diseño aprobado.
- Los mapas deben validarse en bloque gris antes de producir arte detallado.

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
La estructura detallada de los 100 niveles sigue pendiente.

## Animaciones y pipeline
FM-AN01 Carrera; AN02 Excavación; AN03 Salto; AN04 Ladrido; AN05 Esquiva rodando; AN06 Recibir daño; AN07 Victoria; AN08 Reposo; AN09 Olfatear/rastrear. FM-P01 es referencia visual; cuadrícula 4×4 por acción; una generación de video por movimiento; desde AN03 se prefiere chroma-key verde (no es alfa). Conservar originales y versionar. Falta extraer frames, eliminar fondo, verificar alfa, crear spritesheets e integrar.

## Tecnología y monetización
Godot 4.x + GDScript + Compatibility renderer es recomendación pendiente de prueba. Modelo híbrido como dirección; propuesta 30 niveles gratuitos/70 desbloqueables no confirmada.

## Restricciones y no repetir
- No inventar ni generar personajes que contradigan fichas oficiales.
- No presentar borradores narrativos o visuales como aprobados.
- No copiar la obra de Burropeyo.art.
- No gastar, contratar servicios ni desplegar sin autorización.
- No confundir video, storyboard, frames y spritesheet: son entregables distintos.
- No iniciar integración final de animaciones antes de validar extracción, alfa y spritesheets.

## Próximo paso exacto
1. Revisar con el usuario el guion v0.1 del Mundo 1 y aprobar/corregir el arco y las pistas.
2. Validar el mapa maestro y los diez layouts; ajustar rutas, dificultad, checkpoints y pistas.
3. Diseñar fichas técnicas de obstáculos, mecanismos y enemigos (si se requieren) sin inventar diseños de personajes no aprobados.
4. Preparar storyboard de introducción y escenas.
5. Actualizar este resumen con decisiones aprobadas; no convertir propuestas en canon sin confirmación.
