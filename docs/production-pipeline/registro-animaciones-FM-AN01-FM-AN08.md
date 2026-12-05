# Registro de animaciones FM-AN01 a FM-AN09

**Fecha:** 2026-12-05  
**Estado:** nueve clips v1 generados y aprobados expresamente por el usuario. Son pruebas visuales aceptadas; aún no son spritesheets finales ni están integradas al motor.

## Reglas acordadas
- FM-P01 es la referencia de identidad visual de Firulais.
- Respetar las fichas oficiales de todos los personajes; no inventar ni alterar identidades, rasgos o accesorios aprobados.
- Una cuadrícula general 4×4 de 16 poses guía cada acción; no se generan 16 videos separados.
- Se usa Google Flow, modo Reference-guided video.
- Desde FM-AN03 se prefiere fondo chroma-key verde uniforme (#00FF00).
- El verde no equivale a transparencia alfa: eliminarlo y verificar alfa real después.
- Conservar videos aprobados como v1; no sobrescribirlos.
- Separar storyboard, clip generado, frames extraídos y spritesheet final.
- Solo declarar un recurso listo para juego después de integrarlo y probarlo en motor.

## Estado de aprobación
| Código | Acción | Versión | Estado |
|---|---|---:|---|
| FM-AN01 | Carrera | v1 | Aprobada |
| FM-AN02 | Excavación y paso bajo obstáculo | v1 | Aprobada |
| FM-AN03 | Salto | v1 | Aprobada |
| FM-AN04 | Ataque mediante ladrido | v1 | Aprobada |
| FM-AN05 | Esquiva rodando / voltereta | v1 | Aprobada |
| FM-AN06 | Recibir daño | v1 | Aprobada |
| FM-AN07 | Victoria y celebración | v1 | Aprobada |
| FM-AN08 | Reposo y espera (idle) | v1 | Aprobada |
| FM-AN09 | Olfatear y rastrear | v1 | Aprobada |

## Observaciones por animación
- **FM-AN01:** primera prueba incluye paisaje campestre; aceptada como prueba v1. En adelante preferir personaje aislado.
- **FM-AN02:** excavación con paso por túnel bajo una caja y salida al otro lado.
- **FM-AN03:** salto sobre caja baja; fondo verde.
- **FM-AN04:** ladrido con ondas sonoras concéntricas hacia delante; fondo verde.
- **FM-AN05:** Flow produjo voltereta hacia delante con fase aérea; usuario aceptó expresamente esta interpretación como esquiva.
- **FM-AN06:** impacto caricaturesco, caída/aturdimiento con estrellas y recuperación; sin gore.
- **FM-AN07:** celebración con salto, confeti/estrellas y pose triunfal.
- **FM-AN08:** respiración, miradas, orejas, olfateo, sentarse/bostezar y volver a estar de pie. Loop perfecto pendiente de validación.
- **FM-AN09:** olfatea el suelo, descubre huellas, sigue el rastro, olfatea el aire y vuelve a una postura alerta. Video v1 aprobado expresamente el 2026-12-05.

## Conservación de fuentes
**Verificado en GitHub:** los nueve MP4 originales están cargados en `assets/animations/originals/` de la rama `main`. Se comprobó que hay nueve archivos MP4 y que sus tamaños coinciden con los originales registrados (total: 30.972.990 bytes). El listado y los tamaños por código están en [estado-produccion-animaciones.md](estado-produccion-animaciones.md).

## Pendientes técnicos comunes
1. Conservar las cuadrículas/fichas fuente relevantes y registrar prompts y parámetros completos de Flow.
2. Extraer frames individuales.
3. Eliminar chroma-key y verificar alfa real.
4. Revisar contornos de pelaje, orejas, cola, pañuelo y patas.
5. Separar efectos (onda sonora, estrellas, confeti) cuando convenga.
6. Normalizar tamaño, escala, pivote y orientación.
7. Crear spritesheets y metadatos.
8. Integrar en el motor y probar ciclos, tiempos y rendimiento.

## Nota sobre assets binarios
Los nueve MP4 ya están almacenados como binarios reales en el repositorio; este registro no implica que estén extraídos, limpiados, convertidos en spritesheets ni integrados al juego.
