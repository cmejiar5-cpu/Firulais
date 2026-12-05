# Resumen maestro de continuidad — Firulais Manía

## Objetivo
Desarrollar un videojuego de aventura y acción protagonizado por Firulais, con humor familiar, misterio, combate basado en habilidad y campaña de 100 niveles. La experiencia objetivo será una PWA adaptable a Windows, Android e iPhone.

## Estado real
- Concepto y decisiones principales en fase de diseño.
- Repositorio creado e inicializado.
- No hay prototipo de juego ni código funcional todavía.
- No se han autorizado compras, servicios externos ni despliegues.
- No se ha decidido el motor de forma definitiva; Godot 4.x es la opción recomendada pendiente de prueba técnica.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma: PWA.
- Presentación: 2.5D, cámara lateral.
- Dirección artística: cartoon híbrido.
- Animación: expresiva.
- Desarrollo: vertical; completar un mundo modelo antes de expandir.
- Campaña: 10 mundos de 10 niveles.
- Combate híbrido y dificultad progresiva.
- La habilidad del jugador debe decidir los combates; armas y mejoras amplían opciones, no garantizan victorias.
- Monetización híbrida: recursos/mejoras y cosméticos opcionales; completar campaña sin compras reales.
- Eliminar camisetas y referencias a equipos deportivos reales por complejidad de licencias.
- Elementos cosméticos y propiedad intelectual visual deberán ser originales.

## Historia y personajes
Firulais es un perro criollo color caramelo, con orejas asimétricas, una mancha alrededor de un ojo y pañuelo rojo. Parece abandonado, pero existe un misterio sobre su separación de su familia. El pañuelo guarda un símbolo misterioso. El tono principal es cómico, con momentos emotivos.
Personajes previstos: Firulais, Michi, Don Guau, Palomo, El Tuerto y el Señor del silbato. La naturaleza y apariencia definitiva del Señor del silbato siguen abiertas.

## Ficha FM-P01 de Firulais
- Proporciones elegidas: las actuales de la primera referencia (cabeza grande, cuerpo compacto y simpático).
- Mancha: parche oscuro alrededor de un ojo.
- Pañuelo: rojo triangular.
- Pelaje caramelo, hocico y patas crema; cola peluda y curvada.
- Estética cartoon híbrida; animaciones expresivas.
- La lámina visual generada es referencia conceptual, no modelo 3D final ni turnaround técnico aprobado.
- Edad, género, medidas físicas y símbolo definitivo del pañuelo no están aprobados.

## Mundos
Propuesta de diez mundos: La terminal de los olvidados; El mercado de los mil olores; El parque de las travesuras; La carretera sin regreso; El pueblo de las huellas; La casa de la puerta azul; El refugio de los secretos; El festival de los animales; La última pista; La Casa de las Huellas. Estructura narrativa y niveles detallados pendientes.

## Arquitectura y tecnología
- PWA como objetivo de distribución.
- Godot 4.x + GDScript + renderer Compatibility: recomendación pendiente de prueba.
- Un núcleo compartido de juego, interfaz adaptable y controles de teclado/mando/táctiles.
- La exportación web debe probarse en navegadores y teléfonos reales; rendimiento y compatibilidad no se presuponen.
- No hay acceso a Mac; no es necesario para la PWA. Solo sería relevante si se decide crear una aplicación iOS nativa.

## Monetización
- Modelo híbrido aprobado como dirección general.
- Propuesta de 30 niveles gratuitos y 70 desbloqueables no confirmada.
- Economía, precios y balance son provisionales y no deben fijarse antes de pruebas.
- La campaña debe poder completarse sin compras.

## Restricciones y no repetir
- No copiar personajes, historia, arte ni mecánicas distintivas de Burro Peyo.
- No modificar repositorios ajenos de referencia.
- No publicar, desplegar ni contratar servicios sin autorización.
- No asumir licencias de marcas deportivas; se descartaron esos cosméticos.

## Próximo paso exacto
Preparar y ejecutar una prueba técnica mínima en Godot que se exporte como PWA: personaje provisional, desplazamiento lateral, salto, cámara, plataformas, enemigo y controles básicos. Antes de implementar, confirmar las capacidades del PC Windows y disponibilidad de un teléfono Android para pruebas.
