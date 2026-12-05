# Mundo 1 — Fichas finales para aprobación: props industriales
## OB-04 a OB-07 y OB-11 — diseños v1.1 (OB-04 revisada)

**Estado:** lote presentado para aprobación del usuario. La dirección visual ambiental está aprobada; esta ficha define los diseños concretos propuestos. No equivale a modelos 3D, texturas, colisiones implementadas ni integración en Godot.

**Referencia visual obligatoria:** lámina del usuario “Props Industriales del Terminal Abandonado” (2026-12-05) y `visual-bible/environment-style-guide.md` v0.2.

## Criterio visual común
- Render 3D estilizado-semi-realista; lectura clara del objeto a primera vista.
- Acero envejecido y oxidado, pintura industrial verde apagado, amarillo de seguridad gastado, concreto agrietado, humedad y suciedad acumulada.
- Luz natural cálida, sombras suaves y reflejos húmedos controlados.
- Cámara lateral 2.5D; volumen tridimensional, pero silueta legible desde el costado.
- El carril, trayectoria, zona de efecto y punto seguro deben quedar despejados.
- No incluir a Firulais en las láminas de props. Para calibrar escala, usar exclusivamente FM-P01.

---

## OB-04 — Cinta transportadora industrial
**Ubicación:** N02, sala de equipajes. **Estado:** pendiente de aprobación; sustituye la propuesta anterior. **Función:** transportar equipaje y crear una superficie móvil que altera el desplazamiento horizontal.

**Referencia visual específica:** usar la cinta que aparece en el panel superior izquierdo de la lámina del usuario “Props Industriales del Terminal Abandonado”. Esta referencia prevalece sobre cualquier interpretación o variación posterior.

**Diseño visual que debe conservarse:**
- Cinta recta, larga y elevada sobre patas metálicas; no convertirla en una banda ancha empotrada en el piso.
- Banda negra de goma continua, con rodillo cilíndrico grande y visible en el extremo delantero y el conjunto de retorno en el extremo opuesto.
- Bastidor lateral de acero pintado verde industrial envejecido, con óxido, pintura saltada, arañazos y grasa alrededor de las piezas móviles.
- Dos flechas amarillas grandes pintadas directamente sobre el lateral del bastidor, apuntando en el sentido de transporte.
- Motor eléctrico lateral visible, con carcasa amarilla rectangular y rejilla negra de ventilación; motor auxiliar/caja de transmisión oscura junto al rodillo.
- Patas y soportes metálicos robustos, atornillados al suelo; mantener el espacio libre bajo la cinta.
- No añadir barandas, paneles de control, luces piloto, pantallas ni elementos que no aparecen en la referencia. No cambiar la proporción general ni el lenguaje industrial de la imagen.
- Integración ambiental: terminal de equipajes al fondo, maletas y estructura de estación desenfocadas; el prop se mantiene como protagonista.

**Comportamiento jugable:** la banda se mueve en una sola dirección fija cuando está activa. Apagada, permite caminar normalmente. Activa, transporta suavemente a Firulais en la dirección de las flechas, sin quitarle el control. No invierte dirección mientras el jugador está encima. El encendido se comunica mediante el movimiento visible de la banda y el sonido del motor; no necesita luces añadidas.

**Colisión y reglas:** superficie superior continua y estable; collider independiente del bastidor y los rodillos. Rodillos, motor y soportes no son zonas letales ni absorben al jugador. El espacio bajo la cinta es decorativo/no transitable salvo que el layout autorice expresamente un paso.

**Variantes permitidas:** únicamente cambios de longitud y desgaste manteniendo exactamente la misma construcción, proporciones, materiales, ubicación del motor, flechas y soportes. No crear una variante de diseño.

**Criterios de aprobación:** debe coincidir visualmente con la cinta del panel superior izquierdo de la referencia del usuario; reconocible como transportadora de equipaje; banda, rodillos, flechas, motor amarillo y patas visibles; sin accesorios inventados.

---

## OB-05 — Rejilla y compuerta de mantenimiento
**Ubicación:** N03–N04. **Función:** bloquear un acceso vertical hasta accionar la palanca.

**Diseño visual:** rejilla rectangular de acero oscuro empotrada en concreto, barrotes gruesos paralelos, marco reforzado con placas atornilladas, bisagra industrial y pestillo visible. Pintura amarilla/negra desgastada alrededor, marcas de herramientas, óxido en tornillos y humedad en juntas. Abierta, la hoja queda abatida contra un lateral sin invadir la ruta; debajo se ve una escalera fija que desciende a mantenimiento.

**Comportamiento:** cerrada por defecto, bloquea el paso. La palanca libera el pestillo; apertura mecánica pesada con sonido metálico. Permanece abierta y nunca se cierra sobre Firulais. El hueco y la escalera quedan visibles antes del descenso.

**Colisión y reglas:** cerrada, collider sólido a nivel del suelo. Abierta, la hoja queda fuera del hueco y la escalera tiene colisión propia. El borde del hueco debe distinguirse de las sombras. No se abre al pisarla.

**Variantes:** rejilla horizontal empotrada; compuerta vertical de pared con el mismo marco, bisagra y pestillo.

**Criterios de aprobación:** bisagra y pestillo legibles; profundidad y escalera visibles; apertura segura; marco contrastado con el concreto.

---

## OB-06 — Filtración y charco de terminal
**Ubicación:** N04 y N08. **Función:** comunicar humedad, pérdida moderada de tracción y rutas alternativas.

**Diseño visual:** filtración desde tubería o junta elevada del muro; hilo de agua continuo cae sobre concreto agrietado y forma un charco irregular. Refleja ventanas y estructuras; pequeñas ondas nacen en el punto de impacto. Bordes con suciedad, hojas húmedas y musgo discreto. El agua combina transparencia, profundidad y reflejo; no es un espejo uniforme.

**Comportamiento:** charco superficial reduce ligeramente la tracción y alarga la frenada, sin derribar automáticamente. Charco profundo ralentiza y comunica que conviene saltar o rodear. La filtración es constante o gotea con ritmo reconocible; nunca aparece bajo el jugador sin aviso. En N08, hojas y papeles se desplazan antes de una corriente superficial.

**Colisión y reglas:** volumen de efecto independiente de la malla visual. Sin daño ni muerte instantánea. Límite entre suelo seco y mojado visible por reflejo, ondas y borde irregular. Las rutas alternativas se alcanzan con el salto normal.

**Variantes:** goteo junto a pared; charco extendido; charco con corriente superficial para N08.

**Criterios de aprobación:** agua y extensión legibles desde cámara lateral; reflejos no ocultan límites del suelo; penalización moderada y controlable; no tapa pistas.

---

## OB-07 — Tuberías de agua y vapor
**Ubicación:** N04, mantenimiento inferior. **Función:** obstáculo rítmico temporizado con ventana segura de cruce.

**Diseño visual:** conjunto de tuberías industriales de hierro y acero de distintos diámetros, fijadas a muro de concreto húmedo mediante abrazaderas. Codos, bridas, válvulas manuales, manómetro circular y rueda de cierre roja envejecida. Óxido en juntas y tornillos, pintura amarilla de identificación parcialmente desprendida. Una válvula defectuosa libera vapor blanco; otra unión deja escapar un hilo de agua.

**Comportamiento:** ciclo de preparación, emisión, reducción gradual y pausa segura. Preparación anunciada por vibración visible, silbido ascendente y condensación en válvula. Vapor concentrado en zona delimitada, sin llenar toda la pantalla. La pausa permite cruzar caminando o corriendo, sin salto de precisión. Fuga de agua secundaria es ambiental y alimenta OB-06.

**Colisión y reglas:** volumen de vapor coincide con la nube visible. Si se aplica daño menor o retroceso, nunca empuja a un borde ni encadena daño inevitable. La preparación siempre precede a la emisión. No ubicar pistas ni interacciones obligatorias dentro del tramo afectado.

**Variantes:** descarga horizontal; descarga vertical hacia suelo; tubería con fuga de agua sin vapor.

**Criterios de aprobación:** válvula emisora localizable; nube delimita el área; ciclo anticipable sin audio; ventana segura justa y repetible.

---

## OB-11 — Plataforma metálica móvil de mantenimiento
**Ubicación:** N04, N06 y N10. **Función:** plataforma de recorrido fijo para salvar desniveles y conectar rutas.

**Diseño visual:** plataforma industrial rectangular de acero, superficie antideslizante de placa diamantada, bordes con franjas amarillas/negras gastadas, barandas tubulares en tres lados y panel de control lateral. Se desplaza mediante guías verticales o mecanismo elevador de tijera protegido, con pistones y cadenas visibles. Estructura anclada y oxidada; luces piloto amarillas indican movimiento y parada.

**Comportamiento:** recorre trayectoria fija entre dos alturas visibles y se detiene brevemente en ambos extremos. Arranca y frena gradualmente. Permanece inmóvil mientras Firulais embarca o desciende; no invierte sentido con el jugador en el borde. Puede activarse desde panel o seguir ciclo automático, según el nivel. El destino es visible desde el punto de embarque.

**Colisión y reglas:** collider sólido acompaña exactamente la plataforma. Barandas con colisión simple sin bloquear el acceso. El jugador no resbala durante el recorrido. Si pierde el embarque, regresa a zona segura o checkpoint cercano; no hay caída mortal automática. Pistones y cadenas quedan protegidos.

**Variantes:** elevador vertical de dos alturas; plataforma de mantenimiento en carril horizontal corto. Se mantienen geometría base, materiales, barandas y señalización.

**Criterios de aprobación:** recorrido y paradas comprensibles; plataforma diferenciada del fondo; barandas protectoras sin ocultar al personaje; espacio suficiente para aterrizar; sin puntos de atrapamiento accesibles.

---

## Control de coherencia
- Los cinco elementos comparten materiales, desgaste, iluminación y señalización de la lámina aprobada.
- No se añaden enemigos vivos ni criaturas.
- No se altera FM-P01 ni se representa a Firulais en estas fichas.
- FM-AN04 no se usa contra estos props salvo autorización expresa posterior.
- Velocidades, duraciones y fuerzas se calibrarán al implementar el controlador; no se inventan cifras antes de fijar escala y motor.

## Decisión solicitada
Aprobar OB-04, OB-05, OB-06, OB-07 y OB-11 como diseños visuales/funcionales, o indicar los IDs concretos que requieren modificación. La aprobación de esta ficha no significa que los modelos 3D estén producidos ni integrados.
