# Resumen maestro de continuidad — Firulais Manía

**Actualizado:** 2026-12-05

## Objetivo
Desarrollar un videojuego de aventura y acción protagonizado por Firulais, con humor familiar, misterio, combate basado en habilidad y campaña de 100 niveles. Experiencia objetivo: PWA adaptable a Windows, Android e iPhone.

## Estado real
- Repositorio: `cmejiar5-cpu/Firulais`, rama `main`.
- Proyecto en fase de diseño y pruebas visuales.
- Ficha visual FM-P01 establecida.
- Nueve clips de animación generados con Google Flow y aprobados expresamente por el usuario (FM-AN01 a FM-AN09, v1).
- Los nueve MP4 originales están cargados y verificados en `assets/animations/originals/`. Total: 30.972.990 bytes.
- No hay extracción final de frames, spritesheets finales ni integración de animaciones al motor.
- No existe prototipo jugable integrado.
- No se han autorizado despliegues ni gastos externos.
- Biblia narrativa maestra v0.1 creada en `docs/historia/biblia-narrativa-maestra.md`; es borrador estructural y separa canon de propuestas.
- Guiones dialogados completos y mapas jugables detallados del Mundo 1 siguen pendientes.
- Se creó `visual-bible/environment-style-guide.md` para registrar la referencia visual de escenarios que el usuario indicó que le gusta.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma objetivo: PWA.
- Presentación 2.5D, cámara lateral.
- Dirección artística cartoon híbrido; animación expresiva.
- Desarrollo vertical: completar un mundo modelo antes de escalar.
- Campaña: 10 mundos × 10 niveles.
- Combate híbrido y dificultad progresiva.
- La habilidad del jugador decide los combates; mejoras amplían opciones, no sustituyen destreza.
- Cada mundo aporta pistas y desarrolla el misterio sin revelar prematuramente la resolución.
- **Cada nivel debe avanzar la historia** mediante una pista, descubrimiento, cambio de relación, consecuencia o pregunta nueva; no puede ser relleno narrativo.
- Respetar estrictamente las fichas oficiales de personajes, empezando por FM-P01. No inventar ni modificar rasgos, anatomía, colores o accesorios establecidos.
- Monetización híbrida como dirección general; campaña completables sin compras reales.
- Cosméticos originales; no usar camisetas ni referencias a clubes deportivos reales.
- **Escenarios:** el usuario aprobó como referencia de gusto el estilo de la captura “Environment Breakdown: Abandoned Tram in Fall”: entornos 3D estilizados/semi-realistas, ricos en detalle ambiental, profundidad por capas, iluminación natural atmosférica, materiales con desgaste y objetos que cuentan historias. Se aplica principalmente a escenarios, no cambia la ficha de personajes ni elimina la presentación 2.5D.
- La referencia orienta el lenguaje visual; no se copian su tranvía, composición ni activos.

## Ficha FM-P01
Perro criollo de pelaje caramelo, hocico/patas crema, ojos grandes, orejas asimétricas, parche oscuro alrededor de un ojo, pañuelo rojo triangular y cola peluda curvada. Cabeza grande y cuerpo compacto. La lámina es referencia visual conceptual, no modelo 3D final ni rig. Edad, género y medidas exactas siguen sin aprobarse.

## Historia
Firulais parece abandonado, pero existe un misterio sobre su separación de su familia. El pañuelo guarda un símbolo misterioso. Tono cómico con momentos emotivos. La investigación conduce a La Casa de las Huellas, relacionada con una noche de tormenta, traslado de animales y expediente incompleto. Elenco previsto: Michi, Don Guau, Palomo, El Tuerto y Señor del silbato.

### Biblia narrativa
Archivo: `docs/historia/biblia-narrativa-maestra.md` (v0.1, borrador).
- Reúne el canon confirmado y los límites de continuidad.
- Propone arquitectura de revelaciones para los diez mundos y una escalera provisional de diez niveles del Mundo 1.
- Define ficha de nivel con objetivo jugable, situación, personajes, pista, interpretación, cierre, gancho y requisitos visuales.
- Las funciones narrativas nuevas son propuestas, no canon aprobado.
- Siguen sin decidirse la verdad sobre la separación familiar, el significado del pañuelo, los detalles del traslado, el expediente y la identidad del Señor del silbato.
- Burropeyo.art es referencia indicada por el usuario para estudiar la introducción y la presentación de mundos. No copiar sus elementos distintivos.

## Dirección visual de escenarios
Archivo: `visual-bible/environment-style-guide.md`.
- Referencia visual compartida: escena de entorno urbano/mercado con tranvía abandonado, puestos, lonas, objetos, vegetación, profundidad y luz cálida otoñal.
- Rasgos que guían los escenarios: 3D estilizado/semi-realista, detalle ambiental, profundidad por capas, iluminación atmosférica, materiales usados y narrativa ambiental.
- Aplicación al Mundo 1: diseñar una terminal original; andenes, zonas de espera, estructuras cubiertas, puestos, equipajes, cajas, bancos, señales y rincones explorables son candidatos sujetos a guion y mapa, no elementos ya aprobados.
- El mapa maestro del mundo y los diez mapas laterales de nivel son entregables separados.
- Mantener personajes conforme a sus fichas oficiales.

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

Los nueve MP4 originales están en `assets/animations/originals/`. Consultar documentos individuales en `docs/production-pipeline/`. Las aprobaciones corresponden a clips de prueba visual, no a sprites integrados. Falta extraer frames, eliminar fondo, verificar alfa, crear spritesheets e integrar.

## Pipeline aprobado
FM-P01 es fuente visual; cuadrícula 4×4 por acción; una generación de video por movimiento; desde FM-AN03 preferencia por fondo chroma-key verde. El verde no es alfa. Conservar originales y versionar iteraciones. Storyboard, video, frames y spritesheet son entregables distintos.

## Tecnología
PWA como objetivo. Godot 4.x + GDScript + renderer Compatibility es recomendación pendiente de prueba técnica. Exportación web y controles deben validarse en dispositivos reales.

## Monetización
Modelo híbrido como dirección. Propuesta 30 niveles gratuitos/70 desbloqueables no confirmada. Economía y precios provisionales; campaña completables sin compras reales.

## Restricciones
No copiar personajes, historia, arte ni mecánicas distintivas de Burro Peyo. No modificar repositorios ajenos. No publicar/desplegar ni contratar servicios sin autorización. No presentar propuestas narrativas o visuales como aprobadas.

## Próximo paso exacto
Avanzar en paralelo: (1) guion narrativo completo de los diez niveles del Mundo 1, con secuencia, diálogos, pistas, cierres y ganchos; (2) mapa maestro de La terminal de los olvidados y diez layouts laterales, con recorridos, plataformas, rutas alternativas, enemigos, obstáculos, coleccionables y ubicación de pistas. Coordinar ambos frentes: toda pista debe tener ubicación visual y todo espacio destacado debe cumplir función narrativa o jugable. Estudiar con capturas adicionales la introducción y selección de mundos de Burropeyo.art.
