# FM-AN02 — Paquete de generación comparativa

**Objetivo:** generar una animación comparable de Firulais excavando y atravesando un obstáculo por debajo, usando Google Flow, OpenAI y Gemini/Veo.

## Referencias comunes
- Personaje: ficha FM-P01.
- Storyboard: cuadrícula 4×4 FM-AN02.
- Acción: Firulais se agacha, excava, entra bajo tierra, avanza por un túnel horizontal bajo una caja/obstáculo, emerge al otro lado y recupera la postura.
- Cámara: lateral fija, plano de perfil.
- Estética: cartoon híbrido, materiales y pelaje consistentes.
- Duración objetivo: 4–5 segundos.
- No cambiar anatomía, parche alrededor del mismo ojo, orejas asimétricas, pelaje caramelo ni pañuelo rojo triangular.

## Prompt maestro
Usar la imagen de referencia del personaje y el storyboard FM-AN02 como guía de identidad y secuencia. Generar un clip continuo en vista lateral fija. Firulais observa una caja de madera que bloquea el camino, baja el cuerpo y comienza a excavar con sus patas delanteras. La tierra se desplaza hacia atrás mientras abre una entrada. Firulais se introduce bajo la superficie y avanza horizontalmente por un túnel visible mediante un corte transversal del terreno; la caja permanece arriba, sin moverse. Firulais sale al otro lado de la caja, sacude un poco la tierra y termina de pie, satisfecho. Mantener exactamente el mismo diseño del personaje en todo el clip: perro criollo color caramelo, cabeza grande y cuerpo compacto, parche oscuro alrededor de un ojo, una oreja levantada y otra caída, pañuelo rojo triangular. Movimiento fluido, legible y caricaturesco. No hacer cortes de cámara, no cambiar de escala, no deformar patas ni hocico, no duplicar extremidades, no cambiar el pañuelo, no añadir personajes ni objetos nuevos. Fondo y terreno sencillos, con corte lateral claro para entender el túnel.

## Ajuste para Google Flow
- Usar el frame inicial como imagen de inicio y el frame final como imagen de final si la interfaz lo permite.
- Añadir la cuadrícula como referencia de secuencia, no pedir que la herramienta reproduzca literalmente las 16 celdas.
- Generar un clip continuo; revisar que el túnel y la caja mantengan su posición.

## Ajuste para OpenAI
- Usar imagen de Firulais aprobada como referencia de entrada si el endpoint/modelo disponible lo admite.
- Describir la acción completa en el prompt maestro.
- Si la herramienta no conserva bien al personaje, probar con una referencia visual más limpia y reducir la acción a dos clips: excavación/entrada y recorrido/salida.

## Ajuste para Gemini/Veo
- Usar hasta las imágenes de referencia admitidas por el modelo disponible: personaje, frame inicial y frame final/storyboard recortado.
- Mantener prompt y duración comparables a las otras pruebas.
- Si no admite la combinación de referencias en la modalidad disponible, usar la imagen del personaje como referencia principal y describir el resto en texto.

## Evaluación
Puntuar cada resultado de 1 a 5:
1. Identidad constante de Firulais.
2. Lectura clara de la trayectoria bajo el obstáculo.
3. Continuidad y fluidez.
4. Anatomía y contacto con el suelo.
5. Facilidad de extraer frames aprovechables.
6. Tiempo/costo por resultado utilizable.

## Criterio de selección
No seleccionar por belleza cinematográfica solamente. Gana la herramienta que entregue el mayor número de frames consistentes y utilizables para gameplay, con menor trabajo correctivo.

## Estado
Paquete de prompts preparado. Generaciones comparativas aún no ejecutadas. La cuadrícula y los 16 recortes actuales son storyboard/frames preliminares, no assets aprobados.
