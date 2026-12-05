# Registro de animaciones FM-AN01 a FM-AN08

**Fecha de registro:** 2026-12-05  
**Estado:** ocho pruebas visuales v1 generadas con Google Flow y aprobadas expresamente por el usuario. No están aún integradas al motor ni validadas como spritesheets finales.

## Reglas acordadas
- FM-P01 es la referencia maestra de identidad visual de Firulais.
- Una cuadrícula 4×4 de 16 poses sirve como referencia general de movimiento; no se animan los cuadros individualmente.
- Se genera una secuencia de video por acción con Google Flow, modo Reference-guided video.
- Desde FM-AN03 se prefiere fondo verde uniforme #00FF00 para facilitar la separación.
- Chroma-key verde no equivale a transparencia alfa. La extracción y comprobación del canal alfa son tareas posteriores.
- Conservar clips aprobados como versiones independientes; nunca sobrescribirlos.
- Aprobación del usuario significa clip de prueba visual aceptado, no recurso listo para integrar.

## Registro
| Código | Acción | Versión | Estado del usuario | Notas |
|---|---|---:|---|---|
| FM-AN01 | Carrera | v1 | Aprobada | Primera prueba incluía paisaje; conservada como prueba. |
| FM-AN02 | Excavación y paso bajo obstáculo | v1 | Aprobada | Excava túnel bajo caja y emerge al otro lado. |
| FM-AN03 | Salto | v1 | Aprobada | Salto sobre caja baja; fondo verde. |
| FM-AN04 | Ataque mediante ladrido | v1 | Aprobada | Onda sonora estilizada hacia delante; fondo verde. |
| FM-AN05 | Esquiva rodando | v1 | Aprobada | Flow produjo voltereta hacia delante con fase aérea; usuario aceptó esta interpretación. |
| FM-AN06 | Recibir daño | v1 | Aprobada | Impacto caricaturesco, aturdimiento con estrellas y recuperación; sin gore. |
| FM-AN07 | Victoria y celebración | v1 | Aprobada | Salto/pose de victoria con confeti y estrellas. |
| FM-AN08 | Reposo y espera (idle) | v1 | Aprobada | Respiración, miradas, orejas, olfateo, sentarse/bostezar y volver a postura de pie. |

## Pendientes técnicos comunes
1. Consolidar MP4 originales y cuadrículas de referencia en el repositorio.
2. Guardar prompts y parámetros exactos de Flow cuando estén disponibles.
3. Extraer frames individuales.
4. Eliminar chroma-key y verificar transparencia alfa real.
5. Revisar bordes de pelaje, orejas, cola, pañuelo y patas.
6. Separar efectos (onda sónica, estrellas, confeti) cuando convenga.
7. Normalizar tamaño, escala, pivote y orientación.
8. Crear spritesheets y metadatos.
9. Integrar al motor y probar ciclos, tiempos y rendimiento.
10. Versionar recursos sin sobrescribir los clips aprobados.

## Próxima animación
FM-AN09 — Olfatear y rastrear. Propuesta todavía no generada ni aprobada: bajar hocico, olfatear el suelo, seguir un rastro y avanzar con curiosidad.

## Limitación de esta actualización
Este registro no afirma que los MP4 binarios estén guardados en GitHub. Los clips adjuntos a la conversación deben transferirse como archivos binarios en una carga de assets posterior; no se crean placeholders que aparenten contener videos.