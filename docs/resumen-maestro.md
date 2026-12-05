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
- Biblia narrativa v0.1: `docs/historia/biblia-narrativa-maestra.md`.
- Guion Mundo 1 v0.1: `docs/historia/mundo-01-terminal-guion-completo.md`; introducción cinematográfica, diez niveles, diálogos, pistas progresivas, cierres, ganchos y necesidades visuales.
- Mapa maestro y layouts laterales v0.1: `docs/game-design/mundo-01-mapa-maestro-y-layouts.md`; conexiones entre diez zonas y un esquema lateral por nivel.
- Catálogo funcional v0.1: `docs/game-design/mundo-01-catalogo-obstaculos-mecanismos-encuentros.md`; doce obstáculos, nueve mecanismos, distribución por nivel, propuesta opcional de un encuentro de entrenamiento y criterios para fichas técnicas/visuales.
- Guion, mapas y catálogo son propuestas pendientes de revisión/aprobación, no especificaciones finales.
- El significado del pañuelo, identidad del silbato, destino C.H., manipulación del registro y verdad de la separación familiar siguen sin decidirse.
- Guía ambiental: `visual-bible/environment-style-guide.md`; escenarios 3D estilizados/semi-realistas, detalle ambiental, profundidad por capas, luz atmosférica y narrativa ambiental.
- No existen todavía fichas aprobadas de enemigos, obstáculos y mecanismos ni storyboard final.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma objetivo PWA; presentación 2.5D con cámara lateral.
- Dirección artística cartoon híbrido; animación expresiva.
- Desarrollo vertical: completar un mundo modelo antes de escalar.
- Campaña: 10 mundos × 10 niveles.
- Combate basado en habilidad; las mejoras amplían opciones, no sustituyen destreza.
- Cada nivel debe avanzar la historia mediante pista, descubrimiento, cambio de relación, consecuencia o pregunta nueva.
- Respetar estrictamente fichas oficiales; no inventar ni modificar rasgos de personajes.
- Referencia de escenarios aprobada como gusto visual, sin copiar activos ni composición.
- Burropeyo.art es referencia para estudiar introducción y presentación de mundos; no copiar sus personajes, historia, ilustraciones, textos ni elementos distintivos.

## Ficha FM-P01
Perro criollo caramelo dorado, hocico y zonas claras crema, ojos grandes marrones, orejas asimétricas, parche oscuro alrededor de un ojo, pañuelo rojo triangular y cola peluda ligeramente curvada. Cabeza grande y cuerpo compacto. Ficha conceptual; modelo 3D/rig final pendientes.

## Historia canónica existente
Firulais parece haber sido abandonado, pero detrás de su separación de su familia hay una historia inesperada. El pañuelo guarda un símbolo misterioso. La investigación conduce a La Casa de las Huellas, vinculada con una noche de tormenta, un traslado de animales y un expediente incompleto. Elenco: Firulais, Michi, Don Guau, Palomo, El Tuerto y Señor del silbato.

## Mundo 1 — La terminal de los olvidados
El borrador propone registros fragmentados de un traslado nocturno de animales durante una tormenta. Aparecen código T-17, un manifiesto con marca parecida a la del pañuelo, silbato lejano, ruta posiblemente alterada y hoja parcial con C. H. No se afirma que Firulais estuviera en el traslado ni que C. H. sea definitivamente La Casa de las Huellas.
Niveles: N01 El andén silencioso; N02 El olor que no se fue; N03 Cajas fuera de lugar; N04 Bajo la terminal; N05 La gata del archivo; N06 La llave de carga; N07 La marca incompleta; N08 El silbido en la lluvia; N09 Dos pruebas y una contradicción; N10 La última salida.

### Diseño espacial
- Zonas: andén principal, sala de equipajes, almacén, mantenimiento inferior, archivo auxiliar, patio de servicio, archivo de carga, patio de buses/despacho, sala de investigación y plataforma antigua.
- Mapa maestro y esquemas laterales N01–N10 están en el documento de layouts.
- Símbolos son funciones espaciales, no arte final; deben probarse en bloque gris.

### Obstáculos y mecanismos
- Catálogo propone 12 obstáculos ambientales (equipaje, carritos, cajas rodantes, cintas, rejillas, charcos, tuberías de vapor/agua, estanterías, corrientes de agua, puertas, plataformas móviles y paneles documentales).
- Incluye 9 mecanismos de progresión/puzle (palanca, interruptores, caja de herramientas, cerradura T-17, mesa de fragmentos, tablero de despacho, caja de seguridad, doble interruptor y compartimento olfativo).
- No hay enemigos visualmente aprobados. Se recomienda primero enseñar ataque rompiendo una barrera/objeto y reservar enemigo vivo; como alternativa queda un encuentro de entrenamiento sin identidad visual, sujeto a decisión del usuario.
- El Tuerto y la figura del silbato no se trasladan al Mundo 1 sin aprobación narrativa expresa.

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
- No confundir video, storyboard, frames y spritesheet.
- No iniciar integración final de animaciones antes de validar extracción, alfa y spritesheets.

## Próximo paso exacto
1. Revisar el catálogo y decidir si el Mundo 1 enseña combate contra enemigo vivo o solo ataque contextual contra objetos/mecanismos.
2. Aprobar/corregir obstáculos y mecanismos prioritarios.
3. Crear fichas visuales/técnicas de los obstáculos seleccionados y probar layouts en bloque gris.
4. Preparar storyboard de introducción y escenas, usando FM-P01 sin alterar su diseño.
5. Revisar el arco narrativo y los diez mapas; no convertir propuestas en canon sin confirmación.
