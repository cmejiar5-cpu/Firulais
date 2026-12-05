# Mundo 1 — Lote 03: obstáculos restantes y mecanismos de progresión
## OB-08 a OB-10, OB-12 y ME-01 a ME-05 — diseños para aprobación v1.0

**Estado:** propuesta visual y funcional completa para aprobación. No representa modelos 3D producidos ni integración en Godot. Se aplican las decisiones aprobadas: sin enemigos vivos en Mundo 1, dirección ambiental de la lámina “Props Industriales del Terminal Abandonado” y respeto estricto a las fichas oficiales del elenco.

## Lenguaje visual común
- Escenarios 3D estilizados-semi-realistas, cámara lateral 2.5D y profundidad por capas.
- Concreto húmedo y agrietado, acero oxidado, pintura industrial desgastada, madera usada, papel envejecido y señalética funcional.
- Luz natural cálida donde haya aperturas; zonas interiores con iluminación industrial tenue, sin perder legibilidad jugable.
- Los objetos interactivos deben distinguirse mediante forma, desgaste localizado, contraste y respuesta física. Evitar iconos flotantes.
- El fondo nunca debe confundirse con plataformas, rutas o elementos examinables.
- No incluir a Firulais en los diseños de props. Para escala se consulta FM-P01.

---

## OB-08 — Estantería metálica inestable
**Ubicación:** N03, N05 y N07. **Función:** peligro ambiental localizado que enseña a reconocer señales y abandonar una zona de caída.

**Diseño visual:** estantería industrial alta de acero pintado verde apagado, con montantes perforados, travesaños atornillados, bandejas metálicas y refuerzos diagonales. Óxido en uniones y bases, pintura saltada en bordes, polvo acumulado y etiquetas de inventario genéricas sin texto narrativo. Algunas cajas y archivadores están colocados de forma irregular, pero sujetos visualmente por el borde de la bandeja. La estantería presenta una ligera inclinación perceptible, no una caída inminente permanente.

**Comportamiento:** permanece estable hasta que un golpe ambiental o mecanismo cercano activa la vibración. Primero cruje y tiembla; cae polvo y un objeto pequeño se desplaza unos centímetros. Después, si el jugador permanece en el área marcada, uno o dos objetos ligeros caen en una zona delimitada. La estantería no colapsa por completo en su uso normal. La secuencia se reinicia tras una pausa o queda en estado quieto después de la caída, según el layout.

**Colisión y reglas:** collider fijo para la estructura; zona de peligro separada y visible bajo el tramo de caída. Los objetos caídos son obstáculos pequeños, no proyectiles perseguidores. Nunca pueden destruir pistas obligatorias, bloquear la única salida ni golpear al jugador sin aviso.

**Señales:** chirrido metálico, vibración visible, polvo y desplazamiento previo de carga. Todas las señales son legibles sin audio.

**Criterios de aprobación:** se identifica qué estante está inestable; la zona de caída se entiende antes del impacto; no parece un enemigo ni una criatura; conserva lectura clara de pasillo y pistas.

---

## OB-09 — Corriente superficial de lluvia
**Ubicación:** N08, patio de buses y despacho. **Función:** modificar temporalmente el avance y crear una secuencia de recorrido bajo lluvia.

**Diseño visual:** lámina poco profunda de agua que recorre una canaleta abierta o una pendiente de concreto. Superficie irregular con reflejos de luz, ondas al pasar junto a rejillas y pequeñas acumulaciones de hojas, papeles y polvo. La corriente se integra con el charco y las filtraciones OB-06. El agua no debe parecer un río profundo: se ve el pavimento bajo la superficie.

**Comportamiento:** la corriente llega en pulsos suaves y previsibles. Antes de aumentar, hojas y papeles empiezan a desplazarse en la dirección del flujo. Durante el pulso, Firulais conserva el control, pero el movimiento horizontal recibe un empuje leve. Al terminar, el agua vuelve a escurrir lentamente. La ruta puede cruzarse caminando o mediante una plataforma baja; el salto es una alternativa, no una exigencia de precisión.

**Colisión y reglas:** zona de efecto superficial independiente del material visual. El empuje no puede arrastrar al jugador fuera de cámara ni hacia una caída. No causa daño por sí mismo. Debe existir un tramo seguro para detenerse y observar la corriente.

**Criterios de aprobación:** dirección del flujo evidente; aviso previo suficiente; profundidad superficial clara; empuje moderado y controlable; papeles narrativos importantes no se pierden con la corriente.

---

## OB-10 — Puerta / portón de embarque
**Ubicación:** N01, N05, N07 y N10. **Función:** cerrar rutas y comunicar progresión mediante llaves, códigos o mecanismos.

**Diseño visual:** portón industrial de dos hojas o puerta corredera pesada, construido con paneles de acero envejecido y refuerzos horizontales. Pintura verde/gris gastada, zonas de óxido en bisagras y rieles, placa de identificación genérica y señalización de embarque parcialmente desgastada. El mecanismo de apertura queda visible: bisagras robustas en versión abatible o riel superior/inferior en versión corredera. La cerradura o lector se presenta como una pieza diferenciada, sin símbolos que revelen prematuramente la trama.

**Comportamiento:** comienza cerrado y muestra claramente qué mecanismo lo controla. Al usar llave, código o interruptores correspondientes, libera el pestillo y abre con movimiento lento y completo. Permanece abierto tras desbloquearse. No se cierra automáticamente mientras Firulais cruza. En N10 puede funcionar como cierre cinematográfico de nivel, sin cambiar su lenguaje visual.

**Colisión y reglas:** cerrado, collider sólido; durante apertura, transición bloquea el paso hasta que exista espacio suficiente; abierto, collider desplazado fuera del carril. No aplasta ni empuja al jugador. El lector o cerradura tiene zona de interacción amplia y accesible en móvil.

**Criterios de aprobación:** estado cerrado/abierto inequívoco; mecanismo que lo controla visible; apertura no bloquea ni golpea; se diferencia de una pared decorativa.

---

## OB-12 — Panel de rutas y documentos
**Ubicación:** N07–N09. **Función:** puzle de observación y deducción, sin peligro físico.

**Diseño visual:** tablero de despacho montado sobre pared o estructura metálica, con marco de acero pintado y superficie de corcho oscuro o lámina esmaltada envejecida. Contiene un mapa esquemático de rutas, tarjetas de cartón, fragmentos de manifiesto, sujetadores metálicos y marcas de lápiz. Los documentos tienen desgaste, dobleces y manchas de humedad, pero la información jugable se mantiene nítida. Los códigos narrativos aprobados —incluido T-17 cuando corresponda— deben respetar exactamente el guion y no inventar nombres, destinos ni conclusiones.

**Comportamiento:** permite examinar piezas, comparar marcas y colocar fragmentos en espacios señalados. El panel ofrece respuesta visual al ubicar una pieza: encaje correcto, posición incorrecta o falta de información. La solución completa revela el dato parcial previsto por el guion; no confirma por sí sola identidades o teorías que la historia mantiene abiertas.

**Interacción y accesibilidad:** zona de examen segura; piezas grandes para pantalla táctil; selección por toque o navegación; no exige arrastrar con precisión de píxel. Se puede revisar cada fragmento sin límite de tiempo. Una pista de ayuda opcional puede señalar qué rasgo comparar sin entregar automáticamente la solución.

**Criterios de aprobación:** textos y códigos legibles en móvil; documentos importantes no se destruyen ni se pierden; solución deducible con pistas disponibles; feedback claro; no introduce información narrativa no aprobada.

---

## ME-01 — Palanca de mantenimiento
**Ubicación:** N04. **Función:** abrir la rejilla/compuerta OB-05 y habilitar el descenso.

**Diseño visual:** palanca mecánica fijada a una caja de control de acero, con base atornillada, brazo robusto, empuñadura aislante oscura y placa de posición marcada de forma simple. Pintura industrial amarilla gastada en el brazo y óxido en tornillos. Debe parecer una pieza real del sistema de mantenimiento, no un botón moderno.

**Interacción:** Firulais activa la palanca desde una zona estable. El brazo recorre un arco corto hasta el tope; se oye un golpe mecánico y se ve una luz/indicador físico cambiar de posición. La compuerta OB-05 se libera y queda abierta.

**Reglas:** una sola activación basta; la palanca permanece en posición activada. No requiere fuerza sostenida ni combinación de botones. No se puede activar desde el borde del hueco.

**Criterios de aprobación:** estado inicial/final legible; alcance accesible; animación breve; vínculo causal claro con OB-05.

---

## ME-02 — Interruptores de patio
**Ubicación:** N06. **Función:** activar una secuencia que cambia el estado de barreras o plataformas del patio.

**Diseño visual:** dos cajas de interruptores industriales separadas en el espacio, montadas en postes o muros bajos. Cada una tiene carcasa metálica, tapa protectora, palanca corta y una luz física pequeña detrás de cristal opaco. Numeración neutra (A/B) o símbolos geométricos simples, sin añadir códigos narrativos.

**Interacción:** el jugador activa ambos puntos en el orden indicado por pistas ambientales del nivel. Cada interruptor queda enclavado y su indicador cambia de apagado a encendido. Al completar la pareja, se activa el mecanismo de patio previsto en el layout.

**Reglas:** el primer interruptor conserva su estado mientras se alcanza el segundo. No hay temporizador oculto ni reinicio injusto. La secuencia puede reiniciarse manualmente si el diseño del nivel lo requiere, con feedback claro.

**Criterios de aprobación:** los dos puntos se distinguen; estado activo visible; recorrido entre ellos seguro; no exige precisión táctil excesiva.

---

## ME-03 — Caja de herramientas
**Ubicación:** N06. **Función:** entregar la llave T-17 tras activar los mecanismos del patio.

**Diseño visual:** caja metálica portátil de mantenimiento, rectangular y robusta, con tapa superior, bisagras traseras, cierres frontales, asa plegable y pintura industrial azul/gris muy desgastada. Marcas de golpes, óxido en bisagras y una etiqueta de inventario genérica. La llave no se ve hasta abrir la caja.

**Interacción:** bloqueada al inicio por un cierre sencillo vinculado a ME-02. Al completar la secuencia de interruptores, el cierre se libera. Firulais puede examinar y abrir la tapa; se revela la llave T-17 como objeto recogible.

**Reglas narrativas:** la llave T-17 debe mantener el mismo identificador y función descritos en el guion. No añadir llaves duplicadas ni explicar todavía el origen del código. La caja no se rompe con FM-AN04.

**Criterios de aprobación:** la caja se diferencia de cajas de carga OB-03; el cierre comunica bloqueo; la apertura muestra la llave claramente; el objeto se recoge sin perder control del jugador.

---

## ME-04 — Cerradura T-17
**Ubicación:** N07, archivo de carga. **Función:** usar la llave/código T-17 para abrir el cajón de archivo correspondiente.

**Diseño visual:** cerradura industrial de cajón archivador, con placa metálica rectangular, cilindro de llave, pequeña ventanilla de código y grabado “T-17” solo donde el guion lo establece. Metal envejecido y marcas de uso; la inscripción es legible y no se replica en otros props por decoración.

**Interacción:** el jugador usa la llave T-17 o introduce/selecciona el código según el flujo final del guion. La cerradura muestra un breve giro del cilindro, libera el pestillo y permite abrir el cajón. Si se usa la llave recogida, no se plantea un minijuego de adivinar el código.

**Reglas:** no aceptar códigos arbitrarios ni introducir números adicionales. La pista que permite reconocer T-17 debe estar disponible antes de la interacción. La apertura no revela información que el guion reserve para niveles posteriores.

**Criterios de aprobación:** T-17 legible; relación entre llave/código y cerradura clara; uso sencillo en móvil; el cajón abre una sola vez y conserva documentos intactos.

---

## ME-05 — Mesa de fragmentos
**Ubicación:** N07. **Función:** ordenar tres piezas para reconstruir un manifiesto parcial.

**Diseño visual:** mesa de trabajo de madera oscura con patas metálicas, superficie marcada por cortes y manchas, lámpara industrial cálida y tres zonas de colocación delimitadas por ranuras o marcos de papel. Los fragmentos son documentos envejecidos con bordes rasgados, sellos incompletos y líneas que continúan de una pieza a otra. No añadir texto legible nuevo que no esté en el guion.

**Interacción:** el jugador selecciona y coloca tres fragmentos en el orden correcto. El juego permite inspeccionarlos en primer plano, comparar bordes, líneas y marcas. Al completar la secuencia, las piezas se alinean y muestran el manifiesto parcial.

**Reglas:** sin límite de tiempo. Las piezas pueden recolocarse. Error de orden produce feedback neutral, sin castigo ni pérdida de fragmentos. La solución debe apoyarse en señales visibles del propio documento.

**Criterios de aprobación:** piezas distinguibles; lectura cómoda en móvil; colocación accesible; solución lógica; manifiesto resultante no confirma teorías aún abiertas de la historia.

---

## Reglas de producción y continuidad
- OB-08 a OB-10 y OB-12 no son enemigos ni criaturas; Mundo 1 continúa sin enemigos vivos.
- ME-01 a ME-05 se activan desde zonas seguras y comunican claramente su estado.
- Ningún objeto destruye, altera o hace ilegible una pista obligatoria.
- No inventar texto narrativo, códigos, destinos ni rasgos de personajes.
- OB-04 conserva la referencia específica del panel superior izquierdo de la lámina del usuario; no reinterpretarla.
- No generar imágenes exploratorias ni variantes para este paquete. La aprobación se solicita sobre estas fichas; el arte final se producirá después, siguiendo el estándar visual ya aprobado.

## Decisión solicitada
Aprobar el lote OB-08, OB-09, OB-10, OB-12 y ME-01 a ME-05 como diseños visuales/funcionales, o señalar únicamente los IDs que requieren cambios.
