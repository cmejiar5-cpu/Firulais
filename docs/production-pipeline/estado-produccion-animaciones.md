# Estado de producción — Animaciones de Firulais

**Fecha:** 2026-12-05 · **Clips v1 aprobados:** 9 (FM-AN01 a FM-AN09).

| Código | Acción | Estado | Observaciones |
|---|---|---|---|
| FM-AN01 | Carrera | Aprobada v1 | Clip inicial con paisaje. |
| FM-AN02 | Excavación | Aprobada v1 | Túnel bajo caja y salida al otro lado. |
| FM-AN03 | Salto | Aprobada v1 | Fondo verde. |
| FM-AN04 | Ladrido/ataque | Aprobada v1 | Onda sónica estilizada. |
| FM-AN05 | Esquiva rodando | Aprobada v1 | Voltereta con fase aérea. |
| FM-AN06 | Recibir daño | Aprobada v1 | Impacto caricaturesco y estrellas. |
| FM-AN07 | Victoria | Aprobada v1 | Celebración con confeti/estrellas. |
| FM-AN08 | Reposo/idle | Aprobada v1 | Loop perfecto por validar. |
| FM-AN09 | Olfatear y rastrear | Aprobada v1 | Clip recibido y aprobado expresamente por el usuario. |

## Conservación de los videos originales

**Verificado en GitHub:** los nueve videos MP4 están cargados en `assets/animations/originals/` de la rama `main`. Se comprobó el listado de la carpeta y el tamaño registrado por GitHub para cada archivo.

| Código | Archivo almacenado | Tamaño |
|---|---|---:|
| FM-AN01 | `Dog_running_animation_sequence_59f71c52_1080p.mp4` | 2.645.294 bytes |
| FM-AN02 | `Character_digging_underneath_woo…_c869771a_1080p.mp4` | 7.514.716 bytes |
| FM-AN03 | `Character_jumping_3D_animation_6e1007bc_1080p.mp4` | 2.908.133 bytes |
| FM-AN04 | `Character_attack_bark_animation_2b218abc_1080p.mp4` | 2.708.876 bytes |
| FM-AN05 | `FM-AN05-esquiva.mp4` | 3.458.947 bytes |
| FM-AN06 | `Character_receiving_damage_anima…_cd45c5ff_1080p.mp4` | 3.268.714 bytes |
| FM-AN07 | `Create_character_victory_celebra…_1893ebc7_1080p.mp4` | 3.288.058 bytes |
| FM-AN08 | `Create_idle_animation_for_character_43d909de_1080p.mp4` | 2.516.006 bytes |
| FM-AN09 | `Dog_sniffing_scent_tracking_anim…_e0f95d38_1080p.mp4` | 2.664.246 bytes |

**Total verificado:** 30.972.990 bytes (aprox. 29,54 MiB). Los archivos se conservan en su formato MP4; no se reporta recompresión.

## Próxima animación
No se inicia otra animación automáticamente. Primero se debe planificar el uso narrativo y jugable de las acciones pendientes, respetando las fichas oficiales de personajes.

## Pendientes técnicos comunes
- Conservar también storyboards, cuadrículas y referencias fuente relevantes.
- Registrar prompts y parámetros completos de Flow cuando estén disponibles.
- Extraer frames individuales.
- Eliminar chroma-key y comprobar alfa real.
- Revisar bordes del pelaje, orejas, cola y pañuelo.
- Separar efectos cuando convenga.
- Normalizar tamaño, escala y pivote.
- Crear spritesheets y metadatos.
- Integrar en motor y validar ciclos, controles y rendimiento PWA.

## Alcance del registro
La aprobación de un clip es aprobación visual de prueba, no integración ni aprobación técnica final.
