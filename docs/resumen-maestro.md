# Resumen maestro de continuidad — Firulais Manía

**Actualizado:** 2026-12-05

## Objetivo
Desarrollar un videojuego de aventura y acción protagonizado por Firulais, con humor familiar, misterio, combate basado en habilidad y campaña de 100 niveles. Experiencia objetivo: PWA adaptable a Windows, Android e iPhone.

## Estado real
- Repositorio: `cmejiar5-cpu/Firulais`, rama `main`.
- Proyecto en fase de diseño; no existe prototipo jugable integrado. El usuario ha indicado que no desea más pruebas visuales ni rondas exploratorias que consuman créditos.
- Ficha visual FM-P01 establecida.
- Nueve clips de animación FM-AN01 a FM-AN09 v1 aprobados; los nueve MP4 originales están cargados en `assets/animations/originals/` (30.972.990 bytes). No hay spritesheets finales ni integración.
- No se han autorizado despliegues ni gastos externos.
- Biblia narrativa v0.1: `docs/historia/biblia-narrativa-maestra.md`.
- Guion Mundo 1 v0.1: `docs/historia/mundo-01-terminal-guion-completo.md`; introducción cinematográfica, diez niveles, diálogos, pistas progresivas, cierres, ganchos y necesidades visuales.
- Mapa maestro y layouts laterales v0.1: `docs/game-design/mundo-01-mapa-maestro-y-layouts.md`; conexiones entre diez zonas y un esquema lateral por nivel.
- Catálogo inicial v0.2: `docs/game-design/mundo-01-catalogo-obstaculos-mecanismos-encuentros.md` (referencia histórica; su enfoque de doce obstáculos individuales queda supersedido por la consolidación en ocho familias reutilizables). Sin enemigos vivos en Mundo 1 (decisión aprobada).\n- Primer paquete de fichas técnicas v0.2: `docs/game-design/mundo-01-fichas-tecnicas-objetos-obstaculos-01.md`; OB-01 equipaje, OB-02 carrito, OB-03 cajas y AC-01 barrera. Decisiones aprobadas: el carrito empuja ligeramente a Firulais hacia atrás; AC-01 requiere exactamente dos ataques (primero dañada, segundo rota).: `docs/game-design/mundo-01-fichas-tecnicas-objetos-obstaculos-01.md`; OB-01 equipaje, OB-02 carrito, OB-03 cajas y AC-01 barrera atacable. Incluye criterios de aceptación y bloque gris N01–N03.
- Guion y mapas siguen siendo propuestas pendientes de revisión; la regla de combate sin enemigos vivos sí está aprobada.
- El significado del pañuelo, identidad del silbato, destino C.H., manipulación del registro y verdad de la separación familiar siguen sin decidirse.
- Guía ambiental v0.2: `visual-bible/environment-style-guide.md`; escenarios 3D estilizados/semi-realistas, detalle ambiental, profundidad por capas, luz atmosférica y narrativa ambiental. Dirección visual de props industriales aprobada mediante la lámina aportada por el usuario el 2026-12-05: cinta transportadora, rejilla/compuerta, charco/filtración, tuberías y plataforma móvil.
- La dirección visual ambiental de la lámina de props industriales está aprobada como estándar. El usuario aprobó OB-05, OB-06, OB-07 y OB-11. OB-04 quedó pendiente de corrección y se revisó en v1.1 para ajustarla estrictamente a la cinta de la referencia aportada por el usuario (panel superior izquierdo de “Props Industriales del Terminal Abandonado”). La ficha actualizada está en `docs/game-design/mundo-01-fichas-finales-props-industriales-02.md`; OB-04 espera aprobación explícita. Las fichas no equivalen a modelos 3D producidos ni assets integrados. No hay storyboard final.

## Decisiones aprobadas
- Nombre de trabajo: Firulais Manía.
- Plataforma objetivo PWA; presentación 2.5D con cámara lateral.
- Dirección artística cartoon híbrido; animación expresiva.
- Desarrollo vertical: completar un mundo modelo antes de escalar.
- Campaña: 10 mundos × 10 niveles.
- Combate basado en habilidad; las mejoras amplían opciones, no sustituyen destreza.
- Cada nivel debe avanzar la historia mediante pista, descubrimiento, cambio de relación, consecuencia o pregunta nueva.
- **Mundo 1: opción A aprobada por el usuario. No habrá enemigos vivos. Firulais utilizará ataque/ladrido contextual contra objetos, barreras y mecanismos. Esta decisión no define el combate de los mundos posteriores.**
- Respetar estrictamente fichas oficiales; no inventar ni modificar rasgos de personajes.
- Referencia de escenarios aprobada como dirección visual de producción: usar la lámina “Props Industriales del Terminal Abandonado” como estándar de materiales, iluminación, desgaste, encuadre y calidad, sin copiar activos de terceros.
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
- Catálogo v0.2 propone 12 obstáculos ambientales (equipaje, carritos, cajas rodantes, cintas, rejillas, charcos, tuberías, estanterías, corrientes de agua, puertas, plataformas móviles y paneles documentales).
- Nueve mecanismos de progresión/puzle: palanca, interruptores, caja de herramientas, cerradura T-17, mesa de fragmentos, tablero de despacho, caja de seguridad, doble interruptor y compartimento olfativo.
- Ataque contextual sin enemigos vivos: AC-01 barrera de madera debilitada (N03), AC-02 pestillo metálico resonante (N06/N10, opcional) y AC-03 caja de archivo frágil (N03/N07, opcional). Son propuestas funcionales; falta ficha técnica y aprobación.
- No diseñar ni introducir enemigos vivos en Mundo 1. El Tuerto y la figura del silbato no aparecen como enemigos.
- Se recomienda enseñar primero el ataque con AC-01 y mantener los documentos/pistas importantes intactos.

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

## Regla de entrega visual acordada el 2026-12-05
- El usuario solicita avanzar directamente con diseños finales para aprobación, siguiendo la lámina de props industriales que aportó y aprobó.
- No realizar más rondas de pruebas, variantes exploratorias ni generación de imágenes intermedias para experimentar; evitar consumo innecesario de créditos.
- Presentar lotes coherentes de diseños completos para aprobación. Distinguir “dirección visual aprobada” de “diseño individual aprobado” y de “asset integrado”.
- La lámina aprobada fija el estándar visual de los escenarios y props; no autoriza modificar la ficha FM-P01 ni inventar personajes.

## Sistema consolidado de obstáculos — nueva dirección aprobada para diseño
- Documento `docs/game-design/mundo-01-sistema-consolidado-8-obstaculos.md`: ocho familias reutilizables para Mundo 1. Agrupa equipaje/carga, carritos, cinta transportadora, rejillas/portones, agua/corrientes, tuberías de vapor/agua, estanterías/carga inestable y plataformas móviles.
- Corrección del usuario: todas las familias de obstáculos jugables deben poder causar daño. El reto combina armas/herramientas, habilidad del jugador y poder del obstáculo; las familias se reutilizan y combinan con mayor frecuencia, fuerza y exigencia. Las ayudas deben ser estratégicas y hacer más viable el avance, sin compra forzada. La dificultad sin ayudas aumenta progresivamente. Los peligros mantienen avisos y contrajuego real.
- Mundo 1 conserva la decisión previa de no incluir enemigos vivos; aquí el poder enemigo corresponde a los obstáculos. En mundos posteriores se podrá diseñar la combinación con enemigos cuando se apruebe.
- Panel documental pasa a ser prop narrativo/puzle; ME-01 a ME-09 siguen como mecanismos; AC-01 a AC-03 siguen como ataques contextuales contra objetos.
- Se mantienen las reglas específicas previamente aprobadas para OB-01, OB-02, OB-03C y OB-04.

## Lote 03 — obstáculos y mecanismos para aprobación
- Documento `docs/game-design/mundo-01-lote-03-obstaculos-mecanismos.md`: fichas v1.0 de OB-08 estantería inestable, OB-09 corriente superficial de lluvia, OB-10 puerta/portón de embarque, OB-12 panel de rutas/documentos y ME-01 a ME-05 (palanca, interruptores, caja de herramientas, cerradura T-17 y mesa de fragmentos).
- Estado: presentado para aprobación; no se consideran aprobados hasta confirmación expresa del usuario. No se generaron imágenes exploratorias.


## Regla narrativa de cierre y escena postcréditos — aprobada por el usuario el 2026-12-05
- El nivel 10 de cada mundo debe generar el clímax narrativo y resolver o transformar el conflicto del mundo actual. El nuevo enemigo NO participa en el nivel 10 ni en el clímax.
- Después de completar el mundo y sus créditos/cierre, se presenta una escena postcréditos breve que introduce por primera vez al enemigo que tendrá relevancia en el mundo siguiente.
- La escena postcréditos funciona como gancho narrativo: deja una intriga, señal o amenaza que conecte con el siguiente mundo, sin interferir en la resolución del mundo que acaba de terminar.
- Esta regla se aplica a los diez mundos. La identidad, diseño, habilidades y papel narrativo de cada enemigo se definen al desarrollar el mundo correspondiente, respetando la continuidad y evitando revelar misterios antes de tiempo.
- Excepción de ejecución para Mundo 1: se mantiene intacta la decisión aprobada de que no habrá enemigos vivos combatibles durante sus diez niveles. El enemigo del Mundo 2 solo se presenta en la escena postcréditos, nunca dentro del gameplay ni del clímax del Mundo 1.

## Progresión N01–N10 y postcréditos — propuesta v0.1
- Nuevo documento: `docs/game-design/mundo-01-progresion-obstaculos-dano-narrativa.md`. Matriz por nivel de familias F1–F8, daño, señales, contrajuego, habilidades/ayudas y función narrativa.
- La matriz mantiene las ocho familias y distribuye su introducción y combinación progresiva. Todas las amenazas deben avisar y permitir respuesta; no hay daño inevitable.
- N10 es exclusivamente clímax ambiental/mecánico y cierre del conflicto de la terminal. Elimina cualquier encuentro de combate contra enemigo genérico.
- La presentación del nuevo enemigo sucede únicamente en una escena postcréditos independiente, después de los créditos. No aparece ni participa en N10. Identidad y diseño quedan pendientes.
- Se actualizaron `docs/historia/mundo-01-terminal-guion-completo.md` y `docs/game-design/mundo-01-mapa-maestro-y-layouts.md` para separar el clímax y la escena postcréditos.
- Estado: propuesta v0.1 pendiente de aprobación del usuario; no es gameplay implementado, arte ni assets finales.

## Fichas técnicas de daño y contrajuego — propuesta v0.1
- Nuevo documento: `docs/game-design/mundo-01-fichas-tecnicas-dano-contrajuego-8-familias.md`.
- Define por familia F1–F8 estados dañinos, señales, contrajuego, parámetros iniciales de daño/ciclos, recuperación e implicaciones sobre fichas anteriores.
- Propone escala de balance de 100 puntos de salud; impactos de 8/12/16 puntos, invulnerabilidad de referencia 0,9 s y tiempos de aviso graduales. Son valores iniciales de diseño, no parámetros implementados ni aprobados.
- Resuelve el conflicto de fichas antiguas: OB-02 añade daño al empuje; OB-03B puede golpear; OB-04 amenaza mediante carga transportada que cae (no rodillos); OB-05 sigue abriendo de forma segura y F4 dañina se expresa en portón móvil OB-10; OB-06 no daña por contacto y F5 daña por corriente/caída; OB-07 descarga cíclica dañina; OB-08 carga que cae; OB-11 golpe lateral anunciado. T-?7 permanece segura y protegida.
- Estado: propuesta pendiente de aprobación. No se modificaron fichas antiguas, arte ni código en esta entrega.

## Próximo paso exacto
1. Obtener aprobación o correcciones de la matriz N01–N10 y de las fichas técnicas de daño/contrajuego F1–F8.
2. Definir el inventario concreto de ayudas/herramientas sin compras forzadas y su forma de obtención.
3. Diseñar en un paquete separado la escena postcréditos y el enemigo que será relevante en Mundo 2.
4. Mantener mecanismos y props narrativos separados; no aumentar las familias de obstáculos. Respetar FM-P01 y la regla de cero enemigos vivos combatibles en Mundo 1.
