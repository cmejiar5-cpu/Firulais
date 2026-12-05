# Flujograma Maestro de Producción de Videojuegos

**Documento vivo y reutilizable.** Versión 1.0  
**Proyecto piloto:** Firulais Manía  
**Proceso piloto:** FM-AN01 — correr y saltar  
**Estado:** 16 fotogramas extraídos y limpiados preliminarmente; revisión visual humana pendiente.

## Objetivo

Documentar un procedimiento repetible para diseñar personajes, generar animaciones mediante IA, convertirlas en recursos utilizables por el motor del juego y validarlas dentro de una PWA.

## Flujograma general

```mermaid
flowchart TD
    A[Definir personaje y ficha maestra] --> B[Definir acción y requisitos]
    B --> C[Crear storyboard / cuadrícula de frames]
    C --> D[Preparar referencias individuales]
    D --> E[Generar movimiento con herramientas IA]
    E --> F[Comparar resultados]
    F --> G[Extraer fotogramas]
    G --> H[Corregir identidad y continuidad]
    H --> I{¿Frames consistentes y utilizables?}
    I -- No --> H
    I -- Sí --> J[Normalizar tamaño, fondo y pivote]
    J --> K[Construir spritesheet]
    K --> L[Integrar en motor]
    L --> M[Probar en juego y PWA]
    M --> N{¿Calidad y rendimiento aprobados?}
    N -- No --> B
    N -- Sí --> O[Versionar y documentar recurso aprobado]
```

## Procedimiento operativo

| Paso | Actividad | Entregable | Criterio para avanzar |
|---|---|---|---|
| 1 | Confirmar ficha maestra del personaje | Referencia visual aprobada | Rasgos identificadores definidos |
| 2 | Definir acción, duración y uso | Especificación de animación | Movimiento descrito sin ambigüedad |
| 3 | Crear cuadrícula de frames | Storyboard numerado | Secuencia y poses clave claras |
| 4 | Preparar referencias individuales | Imágenes inicial/final y poses clave | Misma identidad, escala y orientación |
| 5 | Generar con Flow, OpenAI y Gemini | Clips comparables | Mismas referencias e instrucciones |
| 6 | Evaluar herramientas | Matriz comparativa | Elegir por calidad utilizable y costo |
| 7 | Extraer frames | Imágenes individuales ordenadas | Secuencia completa |
| 8 | Corregir y normalizar | Frames limpios | Sin deformaciones ni cambios de identidad |
| 9 | Crear spritesheet | Hoja de sprites y metadatos | Celdas uniformes y orden correcto |
| 10 | Integrar en motor | Animación reproducible | Ciclo, velocidad y pivote correctos |
| 11 | Probar en plataformas objetivo | Registro de pruebas | Rendimiento y controles aceptables |
| 12 | Aprobar y versionar | Recurso final documentado | Revisión humana aprobada |

## Reglas de producción

- La ficha maestra es la fuente de verdad para la identidad del personaje.
- No mezclar storyboard, clip generado, frames corregidos y spritesheet final: conservarlos en carpetas separadas.
- Las herramientas IA son intercambiables; el proceso y los formatos de salida deben ser independientes del proveedor.
- No asumir que un fondo de cuadrícula visual equivale a transparencia alfa real. Verificar el canal alfa antes de integrar.
- Mantener el mismo tamaño de celda, orientación, escala y punto de apoyo entre frames.
- Eliminar o corregir frames que alteren anatomía, accesorios o rasgos identificadores.
- No integrar clips de video completos como sustituto de sprites de gameplay sin una decisión técnica expresa.
- Registrar herramienta, modelo/versión, parámetros relevantes, fecha, costo y resultado de cada prueba.
- No guardar claves API ni secretos en GitHub.
- Un recurso solo se considera aprobado después de probarlo dentro del juego.

## Piloto FM-AN01 — Firulais corre y salta

### Parámetros iniciales

- Personaje: Firulais, ficha FM-P01.
- Acción: preparación, carrera, impulso, vuelo, aterrizaje y recuperación.
- Cuadrícula conceptual: 4 columnas × 4 filas; 16 frames.
- Duración orientativa del clip generado: 3–4 segundos.
- Estética: cartoon híbrido.
- Animación: expresiva.
- Herramientas a comparar: Google Flow, OpenAI y Gemini.
- Uso final: animación de gameplay en la PWA.

### Estado actual del piloto

| Elemento | Estado |
|---|---|
| Ficha y rasgos principales de Firulais | Definidos |
| Storyboard de 16 frames | Generado, experimental |
| Cuadrícula limpia | Generada, requiere revisión |
| Transparencia alfa real | No verificada |
| Comparación Flow / OpenAI / Gemini | Pendiente |
| Extracción inicial de 16 frames | Realizada, versión preliminar 425×208 px |
| Frames normalizados con transparencia | Realizado, 512×384 px, v1 |
| Limpieza preliminar de fondo y artefactos | Realizada con segmentación asistida; revisar bordes |
| Transparencia alfa | Generada en los 16 PNG; requiere control de calidad en bordes |
| Spritesheet final | Pendiente |
| Integración en Godot/PWA | Pendiente |

### Siguiente acción exacta

Revisar visualmente los 16 PNG limpiados, especialmente contornos de pelo, patas y pañuelo. Si se aprueban, preparar imágenes de referencia para comparar Flow / OpenAI / Gemini.

## Plantilla para futuros juegos

Para reutilizar este proceso, crear una copia de este documento y sustituir:
- nombre del proyecto y personaje;
- ficha maestra y referencias;
- acción y secuencia de frames;
- herramientas disponibles;
- motor y plataformas de destino;
- criterios de calidad y rendimiento.

Conservar el flujo general y registrar cualquier cambio como una nueva versión del procedimiento.


## Bitácora de ejecución — FM-AN01

### Paso completado: extracción preliminar (2026-12-05)

- Se inspeccionó la imagen fuente de 1774×887 px.
- Se identificaron 16 celdas en orden de lectura.
- Se generaron 16 recortes PNG individuales normalizados a 425×208 px, manteniendo proporciones mediante ajuste y relleno.
- Se creó una hoja de contacto para revisión.
- Se detectó que la fuente no tiene transparencia alfa limpia: el fondo contiene píxeles opacos/semitransparentes.
- Algunas celdas conservan rastros de las líneas divisorias y requieren limpieza.
- Resultado: extracción preliminar, NO aprobada para integración en el juego.

**Paquete de trabajo local:** `FM-AN01_frames_extracted_v1.zip` (16 PNG, hoja de contacto y README).

**Siguiente paso exacto:** limpiar fondo y artefactos de cuadrícula de los 16 recortes; verificar canal alfa y consistencia de escala antes de generar la spritesheet.


### Paso completado: limpieza preliminar y normalización (2026-12-05)

- Se procesaron los 16 recortes individuales.
- Se aplicó segmentación asistida para separar personaje y fondo.
- Se generó canal alfa en cada PNG.
- Cada frame se normalizó a un lienzo transparente de 512×384 px, con personaje centrado y apoyado cerca de la base.
- Se generó hoja de contacto para inspección visual.
- Resultado: versión experimental v1; requiere aprobación humana de bordes y continuidad. La segmentación automática puede haber eliminado o suavizado algunos detalles finos del pelaje y conservar residuos de polvo/sombra.

**Archivos de trabajo:** `FM-AN01_cleaned_frames_v1.zip` y `FM-AN01_cleaned_contact_sheet_v1.png`.

**Siguiente acción exacta:** revisar la hoja de contacto y aprobar o solicitar correcciones puntuales. Después preparar el paquete de referencias comunes para Flow, OpenAI y Gemini.


## Nuevo caso de uso: FM-AN02 — Excavación

Se documentó la habilidad de excavación como movimiento/interacción con posibles usos tácticos y de exploración. No se clasifica como arma convencional. Ver `docs/production-pipeline/FM-AN02-excavacion.md`.

- Storyboard 4×4 de 16 poses generado.
- Estado: concepto y storyboard preliminar; no son frames finales.
- Siguiente: separar fotogramas, revisar consistencia y transparencia, y probar si la excavación resulta legible en cámara lateral.


### Ejecución FM-AN02 — extracción preliminar

- Storyboard de excavación bajo obstáculo/enemigo: generado.
- Extracción de 16 celdas: realizada.
- Lienzo normalizado: 512×384 px por frame.
- Fondo alfa: no disponible; se conservó blanco para evitar borrar partes del personaje y del corte transversal del terreno.
- Estado: revisión visual y limpieza pendientes.
