# Arquitectura PWA y prueba técnica

## Objetivo de plataforma
Entregar una aplicación web progresiva instalable en navegadores compatibles de Windows, Android e iPhone. Una base de juego compartida y presentación adaptable.

## Motor recomendado, pendiente de validación
Godot 4.x, GDScript y renderer Compatibility. No se considera decisión definitiva hasta completar una prueba de exportación web y medir rendimiento en dispositivos reales.

## Requisitos PWA
- Exportación web compatible con navegadores objetivo.
- Entrega por HTTPS.
- Manifiesto e instalación cuando el navegador lo admita.
- Prueba de carga inicial y actualizaciones.
- Comportamiento offline limitado a los recursos almacenados en caché; no asumir que todas las funciones estarán disponibles sin conexión.
- Guardado local y estrategia de respaldo/sincronización por definir.
- Controles adaptables: teclado, mando y pantalla táctil.

## Restricciones técnicas a validar
- Compatibilidad del renderer web y APIs gráficas del navegador.
- Rendimiento en teléfonos de gama baja y media.
- Memoria disponible y tamaño de descarga.
- Audio y políticas de interacción de cada navegador.
- Orientación, escalado y safe areas en móviles.
- Instalación y reanudación de partida en iOS Safari y Android.

## Prueba técnica vertical mínima
1. Escena 2.5D lateral.
2. Personaje provisional con desplazamiento horizontal y salto.
3. Cámara lateral.
4. Plataformas y colisiones.
5. Un enemigo con patrón sencillo.
6. Ataque básico y detección de impacto.
7. Interfaz de vida.
8. Controles de teclado y táctiles.
9. Exportación PWA y pruebas en Windows y Android; verificación en iPhone cuando haya dispositivo disponible.

## Criterios iniciales de evaluación
- Controles consistentes y legibles.
- Cámara estable.
- Combate comprensible.
- Carga y memoria aceptables en equipos objetivo.
- Objetivo de 60 FPS en PC y 30–60 FPS en móvil, sujeto a medición y ajuste.

## No incluido todavía
No implementar tienda, pagos, sincronización en nube, telemetría, campaña completa ni backend hasta validar el prototipo y definir requisitos de privacidad y operación.
