# Flujograma Maestro de Producción de Videojuegos

**Documento vivo y reutilizable.** Versión 1.0  
**Proyecto piloto:** Firulais Manía  
**Proceso piloto:** FM-AN01 — correr y saltar  
**Estado:** flujo definido; prueba comparativa de herramientas pendiente.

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
| Extracción y corrección de frames | Pendiente |
| Spritesheet final | Pendiente |
| Integración en Godot/PWA | Pendiente |

### Siguiente acción exacta

Revisar la cuadrícula experimental, recortar sus 16 celdas en archivos individuales y comprobar alineación, escala, continuidad y transparencia. No iniciar todavía la comparación de proveedores hasta tener referencias y requisitos comunes preparados.

## Plantilla para futuros juegos

Para reutilizar este proceso, crear una copia de este documento y sustituir:
- nombre del proyecto y personaje;
- ficha maestra y referencias;
- acción y secuencia de frames;
- herramientas disponibles;
- motor y plataformas de destino;
- criterios de calidad y rendimiento.

Conservar el flujo general y registrar cualquier cambio como una nueva versión del procedimiento.
