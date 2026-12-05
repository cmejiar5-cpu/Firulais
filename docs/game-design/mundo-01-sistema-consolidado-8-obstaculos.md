# Mundo 1 — Sistema consolidado de obstáculos
## Ocho familias reutilizables — diseño revisado v1.1

**Dirección de diseño corregida por el usuario:** reducir la variedad a ocho familias reconocibles y hacer que todas las familias de obstáculos jugables tengan capacidad real de causar daño. La dificultad crece al combinar obstáculos, armas/herramientas disponibles, habilidad del jugador y poder del peligro; las combinaciones se vuelven más frecuentes y exigentes. El jugador debe sentir que avanzar sin ayudas será cada vez más difícil, pero querer continuar para descubrir la historia de Firulais.

**Ámbito:** Mundo 1 — La terminal de los olvidados. No habrá enemigos vivos.

## Las ocho familias

### F1 — Equipaje y carga atravesada
**Integra:** OB-01 equipaje y OB-03 cajas.
- Maletas, cajas y bultos fijos o desplazables en carriles de paso.
- Función: saltar, rodear, usar cobertura y leer el movimiento de carga.
- La caja narrativa T-?7 permanece intacta, no atacable y no destructible.
- Las variantes cambian tamaño, agrupación, peso y posición; no se crean familias nuevas.

### F2 — Carritos rodantes
**Integra:** OB-02.
- Carritos vacíos o cargados, con recorrido visible y pausas previsibles.
- El contacto causa daño por impacto además del retroceso. El empuje leve previamente definido se conserva como respuesta física, pero deja de ser la única consecuencia.
- En niveles posteriores se pueden combinar dos carritos o estrechar el espacio, sin hacerlos perseguidores impredecibles.

### F3 — Cinta transportadora
**Integra:** OB-04.
- Se conserva exactamente la referencia aprobada por el usuario: cinta elevada, banda negra, bastidor verde envejecido, dos flechas amarillas, motor amarillo con rejilla negra, rodillos grandes y patas metálicas.
- Solo se permiten cambios de longitud, desgaste y ubicación; no reinterpretar su construcción.
- Cambia el sentido del reto por ubicación y combinación, no por rediseño.

### F4 — Rejillas, compuertas y portones
**Integra:** OB-05 y OB-10.
- Rejillas de mantenimiento y puertas/portones de embarque controlan rutas y accesos.
- Sus partes móviles y cierres pueden causar daño por golpe o atrapamiento si se cruza en el momento incorrecto; el mecanismo debe anunciar el movimiento y dejar una oportunidad de evasión. No se permite cierre inevitable sobre el jugador.
- Se abren con palancas, llaves, códigos o interruptores; una vez abiertas no se cierran sobre Firulais.
- Se mantiene una sola familia visual de metal industrial y mecanismos visibles.

### F5 — Agua, charcos y corrientes
**Integra:** OB-06 y OB-09.
- Filtraciones, charcos superficiales/profundos y corrientes de lluvia.
- El contacto con agua/corriente puede causar daño por impacto, arrastre o caída contra superficies peligrosas; el nivel de daño depende de la fuerza y la combinación. Charcos y filtraciones también afectan tracción y velocidad.
- El agua no causa daño por sí sola en sus primeras apariciones; en combinaciones avanzadas puede conducir hacia un peligro ambiental anunciado, nunca hacia daño inevitable.
- La corriente se anuncia con hojas y papeles desplazándose.

### F6 — Tuberías de vapor y agua
**Integra:** OB-07.
- Tuberías oxidadas, válvulas, fugas y descargas de vapor cíclicas.
- Son una de las familias de mayor daño potencial en el mundo.
- Señal previa obligatoria: vibración, condensación y descarga audible/visible antes de la zona peligrosa.
- La ventana segura se conserva; el daño aumenta en niveles avanzados por mayor duración de exposición o combinación espacial, no eliminando el aviso.

### F7 — Estanterías y carga inestable
**Integra:** OB-08.
- Estanterías industriales con cajas/archivadores que pueden vibrar y dejar caer carga ligera.
- La caída se anuncia con crujido, polvo y movimiento de los objetos.
- La intensidad crece de objetos pequeños a cargas mayores en niveles avanzados.
- Nunca destruye pistas obligatorias ni colapsa sin aviso.

### F8 — Plataformas móviles
**Integra:** OB-11.
- Plataformas elevadoras o de mantenimiento de recorrido fijo.
- Sus bordes, movimiento y zonas mecánicas pueden causar daño por golpe o atrapamiento si se aborda mal.
- El recorrido y las zonas de riesgo se anuncian; el jugador puede anticiparse con salto, esquiva, arma/herramienta o habilidad.
- Se conserva el diseño industrial aprobado de la plataforma móvil.

## Elementos que dejan de contarse como obstáculos
- **OB-12 Panel de rutas/documentos:** pasa a la categoría de prop narrativo/puzle interactivo, no obstáculo.
- **ME-01 a ME-09:** siguen siendo mecanismos de progresión/puzle, no obstáculos.
- **AC-01 a AC-03:** siguen siendo interacciones contextuales con objetos, no enemigos ni familias de obstáculos.

## Progresión de dificultad, daño y ayudas

Todas las ocho familias deben tener al menos una interacción o estado capaz de causar daño al jugador. No significa que cada pieza decorativa dañe al tocarla: los props narrativos y mecanismos seguros conservan su función; el obstáculo jugable sí debe representar una amenaza concreta.

La experiencia combina tres fuentes de poder:
1. **Armas y herramientas:** permiten romper, desviar, bloquear, activar o neutralizar temporalmente peligros, según el arma y la familia.
2. **Habilidad del jugador:** salto, esquiva, carrera, ladrido/ataque contextual, rastreo, lectura de ciclos y elección de ruta.
3. **Poder del obstáculo o enemigo:** fuerza, velocidad, alcance, resistencia, frecuencia, área de impacto y combinación con otros peligros. En Mundo 1 no hay enemigos vivos; la tercera fuente corresponde a los obstáculos ambientales. En mundos posteriores podrá incluir enemigos cuando su diseño se apruebe.

| Tramo | Frecuencia y combinación | Amenaza y exigencia |
|---|---|---|
| N01–N02 | Una familia por vez; presentación y aprendizaje | Daño leve y ventanas amplias. El jugador aprende a evitar o contrarrestar el peligro |
| N03–N04 | Dos familias combinadas; reaparecen patrones conocidos | Daño moderado; el jugador debe usar habilidad y comprender la relación entre peligros |
| N05–N07 | Dos o tres familias encadenadas; más recurrencia y menos pausas | Daño alto si no se esquiva, bloquea o usa la herramienta adecuada; las ayudas empiezan a ser estratégicas |
| N08–N10 | Combinaciones frecuentes, ciclos superpuestos y obstáculos con mayor poder | Daño muy alto ante errores repetidos; dominar habilidad y usar ayudas puede ser decisivo para avanzar |

### Reglas de daño y contrajuego
1. Cada familia F1–F8 incluye al menos un estado dañino: impacto, golpe, caída de carga, vapor, arrastre, atrapamiento o caída contra una superficie peligrosa.
2. El daño debe tener causa y respuesta legibles; nunca debe ser invisible o inevitable.
3. Las armas/herramientas no son obligatorias para cada obstáculo, pero deben ofrecer ventajas concretas cuando el jugador las consigue o equipa.
4. La habilidad del jugador permite evitar daño, crear ventanas, interrumpir ciclos o escoger rutas.
5. El poder del obstáculo aumenta gradualmente mediante velocidad, fuerza, duración, alcance, resistencia y combinaciones, no solo inflando cifras de salud.
6. El jugador puede intentar avanzar sin ayudas, pero el coste de error y la dificultad aumentan. Las ayudas hacen el avance más viable y estratégico; no deben ser un requisito arbitrario ni una compra forzada.
7. Mantener avisos visuales y oportunidades reales de reacción. En niveles avanzados se acortan ventanas de reacción de forma gradual, sin eliminarlas.
8. La caja narrativa T-?7 sigue protegida: no se ataca, no se destruye y no se usa como fuente de daño.
9. La regla de Mundo 1 sin enemigos vivos permanece vigente; la interacción es contra obstáculos ambientales y objetos.
10. El daño al jugador y el progreso narrativo deben equilibrarse: el reto crea tensión, pero cada nivel entrega un descubrimiento, pista o consecuencia que motive a continuar con la historia de Firulais.

## Cómo se reutilizan sin sentirse repetitivos
- Cambiar el contexto espacial y la combinación, no inventar nuevos obstáculos.
- Reutilizar la misma familia con distinta escala, ritmo, posición o estado (activo/inactivo).
- Alternar recorridos de observación, salto, espera, cobertura y puzle.
- Dejar zonas seguras de lectura narrativa y descanso entre secuencias de mayor presión.
- Mantener la silueta y lenguaje visual de cada familia consistentes en los diez niveles.

## Estado de aprobación
Esta consolidación responde a la nueva dirección de diseño del usuario. Reemplaza la estrategia anterior de seguir aumentando el catálogo de obstáculos individuales. Los detalles de cada familia se refinan dentro de estas ocho; no se abre una nueva familia sin necesidad clara y aprobación.

## Próximo paso
Revisar los layouts N01–N10 para redistribuir estas ocho familias y su frecuencia/intensidad. Mantener mecanismos y props narrativos en sus categorías propias.
