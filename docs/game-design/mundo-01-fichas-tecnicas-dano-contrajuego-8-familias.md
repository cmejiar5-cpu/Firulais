# Mundo 1 — fichas técnicas de daño y contrajuego
## Ocho familias F1–F8 — propuesta funcional v0.1

**Ámbito:** Mundo 1 — La terminal de los olvidados.  
**Base:** sistema consolidado v1.1 y matriz N01–N10 v0.1, más las fichas existentes OB-01 a OB-11.  
**Estado:** propuesta de revisión funcional. No es implementación, balance final ni aprobación de cambios visuales.

## 1. Jerarquía de decisiones

- La dirección más reciente del usuario prevalece: todos los obstáculos jugables deben poder causar daño. Las reglas antiguas que indicaban “no causa daño” para OB-01, OB-02, OB-04, OB-06 u otros quedan pendientes de sustitución funcional por esta propuesta.
- La regla de daño no convierte en peligrosos todos los props decorativos, documentos ni mecanismos seguros. Solo los elementos que el layout marque como obstáculos jugables tienen un estado dañino.
- La caja narrativa OB-03C T-?7 es una excepción explícita: no se ataca, no se destruye, no causa daño y se mantiene protegida en zona segura.
- Se conserva la construcción visual aprobada de la cinta OB-04 y de los props industriales. Los estados de peligro se resuelven con comportamiento, movimiento, ubicación, animación y audio; no se agregan accesorios visuales no aprobados.
- Mundo 1 no tiene enemigos vivos. No convertir obstáculos en perseguidores inteligentes ni en criaturas.
- El daño debe ser anunciado, evitable y recuperable. No hay daño oculto, inevitable ni muerte instantánea por un solo error.

## 2. Escala común de balance — valores iniciales propuestos

Para poder comparar familias, se propone una escala de prueba independiente del motor:

- **Salud de referencia del jugador:** 100 puntos.
- **Daño leve:** 8 puntos.
- **Daño medio:** 12 puntos.
- **Daño alto:** 16 puntos.
- **Daño de secuencia avanzada:** hasta 18 puntos por impacto, nunca por tick continuo mientras el jugador no pueda escapar.
- **Invulnerabilidad tras recibir daño:** 0,9 segundos como punto de partida. Durante este intervalo no se acumulan nuevos impactos de la misma secuencia.
- **Recuperación de control:** 0,25–0,45 segundos después del impacto, salvo que una animación de recuperación ya forme parte del movimiento; nunca debe bloquear una esquiva que el jugador sí podría ejecutar.
- **Aviso previo:** al menos 0,9 segundos en tutoriales N01–N04; al menos 0,65 segundos en combinaciones N05–N07; al menos 0,5 segundos en secuencias avanzadas N08–N10. Son mínimos iniciales para probar, no tiempos definitivos de motor.
- **Regla anti-encadenamiento:** dos peligros no pueden golpear al jugador dentro del mismo intervalo de invulnerabilidad. Tras el primer impacto, la secuencia debe ofrecer salida y espacio de recuperación.
- **Unidades:** los valores son puntos de una escala hipotética de 100 de salud; no fijan HUD, motor, tamaño de barra ni economía. Ajustar tras pruebas de control y duración real de nivel.

## 3. Fichas por familia

### F1 — Equipaje y carga atravesada
**Integra:** OB-01, OB-03A y OB-03B. T-?7 queda excluida.

**Estado dañino**
- OB-01: en niveles de aprendizaje puede ser equipaje rígido atravesado. Si el jugador corre y choca frontalmente, provoca tropiezo/impacto leve de **8 puntos**. Caminar, saltar o rodear evita el daño. No se mueve por sí sola.
- OB-03B: la caja deslizante de rampa golpea por **12 puntos** si alcanza al jugador en su carril. Tras el aviso, completa su recorrido fijo y se detiene en el tope visible.
- OB-03A solo causa daño si el layout la define como carga inestable que se inclina o cae; una caja decorativa no se convierte automáticamente en amenaza.

**Aviso**
- OB-01: silueta rígida y posición en el carril; no requiere una señal de movimiento porque es estática.
- OB-03B: vibración, crujido y pequeño desplazamiento antes de deslizarse.
- Carga inestable: inclinación, polvo y sonido de madera/cartón antes de caer.

**Contrajuego**
- Saltar, rodear, salir del carril o colocarse bajo una zona de cobertura ya presente en el escenario.
- No se exige FM-AN04; ladrido no mueve ni destruye cajas comunes.
- No apilar carga sobre T-?7 ni situarla en la trayectoria de una caída.

**Parámetros**
- Caja deslizante: velocidad inicial baja en N03; aumentar gradualmente hasta un máximo de 1,35× la velocidad inicial en N07–N10.
- Daño por impacto: 12 puntos; carga pesada de niveles avanzados: 16 puntos.
- Recuperación de caja: vuelve a posición inicial solo después de que el carril esté libre; nunca reaparece sobre Firulais.

### F2 — Carritos rodantes
**Integra:** OB-02.

**Estado dañino**
- Contacto frontal o lateral con el cuerpo/plataforma del carrito: **12 puntos** y empuje breve hacia atrás.
- Contacto con carrito cargado en secuencias avanzadas: **16 puntos**.
- El empuje conserva la decisión previa de ser leve y controlable; el daño es la nueva consecuencia añadida por la regla general.

**Aviso y ciclo**
1. Pausa visible en el tope.
2. Rueda empieza a girar y estructura vibra.
3. Traqueteo metálico breve.
4. Desplazamiento lineal hasta el tope opuesto.
5. Parada completa y pausa de retorno.

**Contrajuego**
- Saltar por encima, esperar ventana segura o activar un mecanismo que interrumpa/desvíe el recorrido si el layout lo incluye.
- No persigue, no cambia de dirección aleatoriamente ni encajona al jugador.
- Si el jugador recibe el impacto, el retroceso nunca puede empujarlo hacia otra zona dañina.

**Parámetros**
- N02: velocidad base 1,0×, pausa mínima de 2,0 s, aviso mínimo 1,0 s.
- N03/N06: velocidad hasta 1,2×, pausa 1,6 s, aviso mínimo 0,8 s.
- Combinaciones posteriores: máximo 1,35×; nunca reducir el aviso por debajo del mínimo de tramo.
- Daño 12/16 según carga y tramo.

### F3 — Cinta transportadora
**Integra:** OB-04. Su referencia visual no cambia.

**Estado dañino**
- La banda conserva una sola dirección fija, superficie continua y transporte suave que no quita el control.
- El peligro se produce por equipaje que la propia cinta transporta: una maleta/carga suelta llega al extremo y cae dentro de una zona de descarga marcada por la propia trayectoria y sombra del objeto. Si golpea a Firulais causa **8 puntos** en N02 y hasta **12 puntos** en secuencias posteriores.
- No se consideran letales los rodillos, motor, patas ni el espacio bajo la cinta. No hay absorción ni trituración del personaje.
- Si no hay carga en movimiento, la banda por sí sola no daña: desplaza a Firulais y exige control de posición. La familia cuenta como amenaza cuando se combina con carga transportada, no por daño arbitrario del rodillo.

**Aviso**
- La carga se ve acercarse al extremo antes de caer.
- Sonido de rodamiento y vibración de la propia carga; no agregar luces, paneles ni accesorios a la cinta.
- La zona de caída debe quedar visible y nunca coincidir con un punto obligatorio de lectura.

**Contrajuego**
- Salir de la trayectoria, saltar sobre la carga solo si el espacio está despejado o esperar el paso.
- Detener la banda únicamente si existe un mecanismo real del nivel; no inventar un botón incorporado al prop.
- El jugador conserva control horizontal y puede abandonar la banda.

**Parámetros**
- N02: una carga, separación amplia, caída de 8 puntos.
- N08/N10: cargas espaciadas en secuencia, máximo 12 puntos cada impacto; no lanzar una segunda carga durante recuperación/invulnerabilidad.
- Mantener diseño, flechas, motor, rodillos, patas y proporciones exactamente como la referencia.

### F4 — Rejillas, compuertas y portones
**Integra:** OB-05 y OB-10.

**Estado dañino**
- OB-05 de acceso vertical: mantiene apertura con palanca y queda abierta; no se cierra sobre Firulais. El daño de la familia se implementa en las variantes móviles de compuerta/portón y no cambiando esta rejilla segura.
- OB-10 portón móvil: golpe por cierre/apertura anunciado, **12 puntos**; portón pesado avanzado, **16 puntos**.
- Si un portón ya está abierto y bloqueado en estado seguro, no causa daño.

**Aviso**
- Pestillo vibra, bisagra cruje y hoja comienza a moverse antes de entrar en zona de impacto.
- Marcas de desgaste y recorrido visible indican el arco de movimiento.
- Aviso mínimo según tramo; no iniciar movimiento fuera de cámara.

**Contrajuego**
- Esperar el ciclo, cruzar cuando la hoja esté detenida o activar el mecanismo de control.
- Una vez abierto el paso seguro, no cerrar sobre Firulais ni atraparlo contra una pared.
- La colisión móvil debe coincidir con la parte de la hoja que realmente se mueve.

**Parámetros**
- OB-10: movimiento inicial 1,0×; hasta 1,25× en N07–N10.
- Daño 12/16 puntos.
- El ciclo siempre incluye una parada completa y ventana de cruce.

### F5 — Agua, charcos y corrientes
**Integra:** OB-06 y OB-09.

**Estado dañino**
- OB-06 charco superficial: reduce tracción y alarga frenada; por sí solo no causa daño de contacto.
- OB-09 corriente superficial: arrastra a Firulais hacia una zona de impacto ambiental visible (por ejemplo, borde bajo o estructura fija ya presente en el layout). El choque causa **8 puntos** al inicio y hasta **12 puntos** en niveles avanzados.
- Charco profundo puede causar **8 puntos** solo si el jugador pierde apoyo y golpea una superficie peligrosa visible; el agua no aplica daño continuo.
- No añadir pinchos, maquinaria o accesorios no aprobados solo para crear daño. La superficie de impacto debe formar parte del entorno ya diseñado y estar claramente señalada.

**Aviso**
- Reflejo, ondas, límite húmedo visible.
- Hojas y papeles se desplazan en la dirección de la corriente antes de que el flujo afecte al jugador.
- La corriente no aparece bajo Firulais ni cambia de dirección sin aviso.

**Contrajuego**
- Saltar entre apoyos, elegir ruta seca, avanzar contra la corriente solo si el control permite mantener posición o cerrar/desviar el flujo mediante mecanismo existente.
- El jugador puede abandonar el agua; no hay succión inevitable.
- No ubicar documentos obligatorios dentro del tramo de corriente.

**Parámetros**
- Charco superficial: fricción objetivo 0,8× la superficie seca; no aplicar daño directo.
- Corriente inicial: desplazamiento lateral moderado, daño 8.
- Corriente avanzada: fuerza hasta 1,3× la inicial, daño máximo 12.
- Una sola colisión dañina por cruce; no daño por segundo.

### F6 — Tuberías de vapor y agua
**Integra:** OB-07.

**Estado dañino**
- Descarga concentrada de vapor/agua a presión: **12 puntos** por exposición/impacto.
- Variante avanzada: hasta **16 puntos** por impacto.
- No aplicar daño por cada frame ni mantener al jugador atrapado en una nube continua. Una exposición produce un solo impacto por ciclo.
- La fuga de agua secundaria alimenta OB-06 y no aplica daño por sí misma.

**Aviso y ciclo**
1. Vibración de la tubería.
2. Condensación visible en válvula/unión.
3. Silbido ascendente.
4. Descarga concentrada y delimitada.
5. Reducción gradual.
6. Pausa segura de cruce.

**Contrajuego**
- Esperar ventana segura, saltar/cruzar si la geometría lo permite o cerrar válvula accesible.
- La ventana segura permite cruzar caminando o corriendo, sin salto de precisión.
- No ubicar pista obligatoria en el área de descarga.

**Parámetros**
- N04: aviso 1,0 s, emisión 1,2 s, pausa segura 2,0 s, daño 12.
- N08/N10: aviso mínimo 0,65 s, emisión máxima 1,5 s, pausa segura mínima 1,2 s, daño máximo 16.
- Nunca solapar dos descargas que cubran todas las rutas de salida.

### F7 — Estanterías y carga inestable
**Integra:** OB-08.

**Estado dañino**
- Una carga que cae dentro del área de impacto causa **12 puntos**.
- Carga pesada avanzada: **16 puntos**.
- No se derrumba toda la estantería sin aviso; el peligro se limita a una sección/carga identificable.
- Pistas obligatorias, documentos y T-?7 no pueden estar en la zona de caída.

**Aviso**
- Crujido, vibración de estante, objeto que se desplaza y polvo que cae.
- Delimitación visual mediante la propia sombra/proyección de la carga; no usar iconos flotantes.
- Aviso completo antes de que la caja abandone el estante.

**Contrajuego**
- Salir del área marcada, pasar a cobertura ya existente o estabilizar/desviar la carga mediante mecanismo aprobado.
- No atacar la estantería con FM-AN04 salvo que un objeto concreto esté marcado como atacable y aprobado.

**Parámetros**
- N03/N05: objeto pequeño, aviso 1,0 s, daño 12.
- N07/N09: carga mayor, aviso mínimo 0,65 s, daño 16.
- Un solo objeto cae por ciclo; siguiente caída espera recuperación del jugador y limpieza de la zona.

### F8 — Plataformas móviles
**Integra:** OB-11.

**Estado dañino**
- La plataforma conserva recorrido fijo, arranque/frenado gradual y paradas visibles.
- Daño solo por golpe lateral de la plataforma cuando el jugador permanece en su corredor de desplazamiento después del aviso: **12 puntos**.
- Variante avanzada: **16 puntos** si la plataforma lleva mayor carga/masa, sin aumentar el tamaño ni añadir accesorios.
- Pistones, cadenas y mecanismos inferiores siguen protegidos; no existe atrapamiento accesible ni caída mortal automática.
- Si Firulais pierde el embarque, vuelve a zona segura/checkpoint cercano conforme a la ficha original.

**Aviso**
- Vibración de estructura, inicio de movimiento visible y sonido mecánico.
- La trayectoria y el corredor de riesgo se ven desde el punto de embarque.
- No arrancar fuera de cámara ni cambiar el sentido con Firulais a bordo.

**Contrajuego**
- Embarcar en la parada, abandonar el corredor antes del arranque, saltar a la plataforma desde una superficie segura o usar el control existente para detenerla.
- Barandas y panel no se modifican sin aprobación visual.

**Parámetros**
- N04: velocidad 1,0×, aviso 1,0 s, daño 12.
- N06/N10: velocidad hasta 1,25×, aviso mínimo 0,65 s, daño máximo 16.
- Mantener parada completa en ambos extremos.

## 4. Reglas globales de salud, recuperación y checkpoints

1. La salud de 100 puntos es una escala de balance propuesta, no una decisión de interfaz.
2. Un jugador sin ayudas debe poder superar cada peligro si lee y ejecuta correctamente el contrajuego.
3. Las ayudas reducen riesgo o abren una ventana; no son la única manera de sobrevivir a un patrón.
4. Tras recibir daño, aplicar invulnerabilidad breve de referencia de 0,9 s y feedback visual/sonoro claro sin alterar la ficha FM-P01.
5. Si dos obstáculos se combinan, sus zonas de impacto no deben cubrir simultáneamente todo el espacio de evasión.
6. N06, N08 y N10 conservan checkpoints antes de las secuencias más exigentes. N01–N05 usan recorridos cortos o recuperación cercana.
7. No permitir que el retroceso de un obstáculo empuje directamente hacia otro daño garantizado.
8. En la fase de prueba se registran: impactos por intento, daños recibidos, tiempo de reacción, porcentaje de cruces sin ayuda y uso efectivo de ayudas.

## 5. Correcciones necesarias en documentos anteriores

- OB-01: retirar “no causar daño” para variantes que bloquean activamente el carril; contacto frontal en carrera puede causar tropiezo leve. La variante tutorial debe tener carril amplio y alternativa visible.
- OB-02: conservar empuje leve, añadir daño por impacto (12/16 puntos).
- OB-03B: añadir daño por golpe de caja deslizante. OB-03C T-?7 permanece completamente segura.
- OB-04: conservar diseño y superficie de transporte aprobados; introducir riesgo por carga transportada que cae, no por rodillos/motor ni absorción.
- OB-05: conservar apertura segura permanente; el daño F4 corresponde a OB-10 móvil.
- OB-06: conserva charco sin daño de contacto; F5 causa daño mediante corriente/caída/impacto ambiental anunciados.
- OB-07: convertir su descarga cíclica en daño medible por impacto, no por daño continuo.
- OB-08: daño por carga que cae con aviso.
- OB-11: daño por golpe lateral en corredor de movimiento anunciado; no habilitar puntos de atrapamiento accesibles.

## 6. Pendientes de aprobación

- Confirmar escala de salud 100 y los valores iniciales 8/12/16/18.
- Confirmar que OB-01 puede causar tropiezo leve al chocar corriendo, manteniendo alternativas de salto/rodear.
- Confirmar que OB-04 puede causar daño mediante carga transportada que cae, sin convertir rodillos en zona letal.
- Confirmar que F5 causa daño solo por corriente/caída/impacto, no por tocar agua.
- Confirmar los tiempos de aviso, invulnerabilidad y ciclos propuestos.
- Revisar OB-10 y OB-08 con ficha funcional completa; no asumir que el comportamiento está aprobado por el lote visual.

**No hay cambios de arte, modelos, sprites ni código en esta entrega.**
