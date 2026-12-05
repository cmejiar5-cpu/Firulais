# Mundo 1 — Catálogo de obstáculos, mecanismos y encuentros
## Diseño funcional y guía para fichas visuales — borrador 0.1

**Estado:** propuesta para revisión. Ningún elemento de este catálogo está aprobado para arte final o implementación.  
**Se deriva de:** guion `docs/historia/mundo-01-terminal-guion-completo.md` y layouts `docs/game-design/mundo-01-mapa-maestro-y-layouts.md`.

## 1. Principios de diseño

1. Cada obstáculo enseña una regla clara y ofrece una oportunidad justa de reaccionar.
2. Los peligros se anticipan con forma, movimiento, luz, sonido o señal ambiental.
3. Ningún elemento debe ocultar la pista narrativa principal ni forzar a leer durante una acción de precisión.
4. La variedad se consigue cambiando combinaciones y contexto, no acumulando peligros arbitrarios.
5. La dificultad aumenta por combinación, ritmo y presión espacial, no por daño inevitable.
6. Las animaciones disponibles de Firulais (correr, saltar, ladrar/ataque, esquiva, recibir daño, olfatear) deben tener un uso claro; no se asume que estén ya integradas.
7. Los elementos de fondo no colisionan salvo que estén identificados como parte jugable.
8. El lenguaje visual de escenarios sigue `visual-bible/environment-style-guide.md`: 3D estilizado/semi-realista, riqueza ambiental, profundidad por capas, iluminación atmosférica y desgaste.

## 2. Estados y clasificación

- **Propuesta funcional:** concepto de jugabilidad que puede evaluarse.
- **Diseño visual pendiente:** no se define todavía su apariencia final.
- **Aprobado:** solo después de confirmación expresa del usuario y ficha visual/técnica coherente.

Este catálogo no crea personajes nuevos ni modifica los diseños del elenco. Las imágenes de referencia de conjunto en `visual-bible/character-lineup/` son la fuente del elenco; no se deben sustituir por animales genéricos generados.

---

## 3. Catálogo de obstáculos ambientales

### OB-01 — Equipaje atravesado
- **Aparece:** N01–N02.
- **Función:** obstáculo fijo de baja altura para enseñar salto y lectura del suelo.
- **Comportamiento:** permanece inmóvil; no daña por sí solo. Puede bloquear parcialmente el paso.
- **Aviso visual:** silueta separada del fondo, sombra de contacto y espacio suficiente para ver el borde.
- **Respuesta del jugador:** saltar o rodear.
- **Variantes:** maleta individual, dos maletas escalonadas, equipaje sobre banco.
- **Riesgo de diseño:** evitar pilas con silueta confusa o que parezcan plataformas transitables si no lo son.
- **Ficha técnica pendiente:** dimensiones, collider, altura de salto mínima, material y sonido al rozar.

### OB-02 — Carrito de equipaje rodante
- **Aparece:** N02, N03, N06.
- **Función:** obstáculo móvil que enseña observación de ciclos.
- **Comportamiento:** recorre un tramo corto entre dos topes; pausa visible antes de invertir dirección.
- **Aviso:** ruedas giran y emiten sonido metálico antes de moverse.
- **Respuesta:** esperar, saltar o usar cobertura.
- **Variantes:** carrito vacío (rápido) y carrito cargado (lento, mayor volumen).
- **Regla:** no perseguir al jugador ni cambiar de dirección de forma impredecible.
- **Ficha técnica pendiente:** velocidad, aceleración, distancia, pausa, daño/retroceso y frecuencia.

### OB-03 — Caja deslizante en rampa
- **Aparece:** N03, N10.
- **Función:** obstáculo móvil con patrón de ida y vuelta.
- **Comportamiento:** cae o se desliza por una rampa tras un aviso breve; termina en una zona de detención clara.
- **Aviso:** vibración, crujido y polvo antes de iniciar el movimiento.
- **Respuesta:** salir del carril, saltar una caja pequeña o esperar el ciclo.
- **Variantes:** caja pequeña y rápida; caja grande y lenta que cambia el espacio disponible.
- **Regla:** nunca iniciar el movimiento fuera de cámara.
- **Ficha técnica pendiente:** masa visual, velocidad, daño, tiempo de aviso y destrucción sí/no.

### OB-04 — Cinta transportadora detenida/activa
- **Aparece:** N02.
- **Función:** modificar el movimiento horizontal y ofrecer una pequeña sección de precisión.
- **Comportamiento:** segmentos activos mueven a Firulais en una dirección; segmentos apagados son suelo normal.
- **Aviso:** flechas pintadas, vibración y sonido de motor.
- **Respuesta:** avanzar con el movimiento, saltar entre segmentos o esperar apagado.
- **Regla:** la dirección debe leerse sin depender de texto.
- **Ficha técnica pendiente:** fuerza de arrastre, longitud, ciclo y fricción.

### OB-05 — Rejilla/compuerta de mantenimiento
- **Aparece:** N03–N04.
- **Función:** transición vertical y bloqueo de ruta.
- **Comportamiento:** abre con palanca o mecanismo; no se cierra sobre el jugador.
- **Aviso:** luces mecánicas, vibración y sonido de pestillo.
- **Respuesta:** activar M y cruzar.
- **Ficha técnica pendiente:** tiempo de apertura, estado persistente, collider y animación.

### OB-06 — Filtración y charco
- **Aparece:** N04, N08.
- **Función:** diferenciar suelo seguro, resbaladizo y zona profunda.
- **Comportamiento:** el charco pequeño reduce tracción; el profundo ralentiza o fuerza una ruta elevada. No debe matar instantáneamente.
- **Aviso:** reflejo, goteo, ondas y borde claramente iluminado.
- **Respuesta:** saltar, rodear o usar plataforma.
- **Variantes:** goteo constante, canaleta desbordada, charco creciente durante lluvia.
- **Ficha técnica pendiente:** fricción, velocidad, profundidad, duración y efecto sobre salto.

### OB-07 — Tubería de vapor/agua
- **Aparece:** N04.
- **Función:** obstáculo rítmico temporizado.
- **Comportamiento:** emite una ráfaga por ciclos; el ciclo tiene pausa suficiente para cruzar.
- **Aviso:** silbido ascendente, vibración y condensación antes de la descarga.
- **Respuesta:** esperar ventana segura o usar cobertura.
- **Regla:** no colocar texto/pista dentro del tramo de cruce.
- **Ficha técnica pendiente:** duración de aviso, emisión, pausa, alcance y daño/retroceso.

### OB-08 — Estantería inestable
- **Aparece:** N03, N05, N07.
- **Función:** peligro contextual que modifica el espacio y genera tensión.
- **Comportamiento:** tiembla si el jugador golpea o activa un mecanismo cercano; puede dejar caer objetos pequeños en un área marcada.
- **Aviso:** chirrido, polvo y movimiento visible.
- **Respuesta:** retirarse del área, usar cobertura o activar desde otro ángulo.
- **Regla:** no colapsar sin interacción/aviso; nunca destruir una pista obligatoria.
- **Ficha técnica pendiente:** zona de caída, activador, daño y recuperación.

### OB-09 — Charco de lluvia con corriente de agua
- **Aparece:** N08.
- **Función:** añadir presión de recorrido en la persecución.
- **Comportamiento:** corriente superficial empuja objetos ligeros y modifica el paso; Firulais conserva control.
- **Aviso:** hojas y papeles se desplazan antes de que la corriente alcance la ruta.
- **Respuesta:** usar plataforma, saltar o aprovechar un intervalo.
- **Regla:** el flujo no arrastra al jugador fuera de cámara ni impide recuperar control.
- **Ficha técnica pendiente:** fuerza, duración, dirección y recuperación.

### OB-10 — Puerta/portón de embarque
- **Aparece:** N01, N05, N07, N10.
- **Función:** cerrar una sección y dar sentido a la exploración de mecanismos.
- **Comportamiento:** abre mediante llave, código o dos interruptores.
- **Aviso:** señalización de acceso, mecanismo visible y estado bloqueado/desbloqueado legible.
- **Respuesta:** resolver el objetivo asociado.
- **Ficha técnica pendiente:** tipo de apertura, persistencia y transición de cámara.

### OB-11 — Plataforma metálica móvil
- **Aparece:** N04, N06, N10.
- **Función:** plataforma de salto con trayectoria fija.
- **Comportamiento:** recorre un carril corto, espera en ambos extremos y no cambia su patrón.
- **Aviso:** motor, luces de estado y riel visible.
- **Respuesta:** subir en la ventana segura y saltar al destino.
- **Ficha técnica pendiente:** velocidad, espera, capacidad, caída y checkpoint asociado.

### OB-12 — Panel de rutas/documentos interactivo
- **Aparece:** N07–N09.
- **Función:** obstáculo cognitivo/puzle, no peligro físico.
- **Comportamiento:** el jugador coloca fragmentos, compara sellos y activa un mecanismo cuando la secuencia es correcta.
- **Aviso:** ranuras, marcas y respuesta audiovisual al colocar una pieza.
- **Respuesta:** observar, comparar y probar combinaciones.
- **Regla:** usar símbolos y códigos grandes; accesibilidad para pantalla pequeña; pistas opcionales si el jugador se atasca.
- **Ficha técnica pendiente:** número de piezas, solución, feedback y sistema de ayuda.

---

## 4. Mecanismos y objetos interactivos

| ID | Nombre | Niveles | Acción | Resultado | Estado |
|---|---|---|---|---|---|
| ME-01 | Palanca de mantenimiento | N04 | Interactuar | Abre acceso al archivo auxiliar | Propuesta |
| ME-02 | Interruptor de patio | N06 | Activar en secuencia | Cambia barreras/plataformas | Propuesta |
| ME-03 | Caja de herramientas | N06 | Abrir tras activar mecanismos | Recupera llave T-17 | Propuesta |
| ME-04 | Cerradura T-17 | N07 | Introducir/seleccionar código | Abre cajón de archivo | Propuesta |
| ME-05 | Mesa de fragmentos | N07 | Ordenar tres piezas | Reconstruye manifiesto parcial | Propuesta |
| ME-06 | Tablero de despacho | N08 | Examinar | Revela traslado nocturno de animales | Propuesta |
| ME-07 | Caja de seguridad | N09 | Resolver deducción | Recupera hoja de ruta | Propuesta |
| ME-08 | Doble interruptor | N10 | Activar dos puntos | Abre compartimento final | Propuesta |
| ME-09 | Compartimento olfativo | N10 | Usar rastreo | Encuentra libro/hoja de salidas | Propuesta |

### Reglas para mecanismos
- La interacción se realiza desde una zona estable y segura.
- El estado de cada mecanismo se comunica con animación, sonido y cambio visual.
- No exigir precisión de píxel en pantallas táctiles.
- Los mecanismos narrativos obligatorios no pueden ocultarse detrás de una ruta opcional.
- Si un mecanismo requiere Michi, primero validar la ficha oficial y la lógica de cooperación; no definir aquí su apariencia.

---

## 5. Encuentros con enemigos — propuesta funcional, sin diseños aprobados

### Límite de canon y personajes
El elenco oficial de referencia incluye a Firulais, Michi, Don Guau, Palomo, El Tuerto y una figura misteriosa. El Tuerto pertenece a la línea narrativa del mercado en los documentos existentes; no se traslada al Mundo 1 sin revisión de continuidad. La figura del silbato no se revela. No se crea un enemigo con nombre, especie, anatomía, vestuario o historia nuevos en este catálogo.

Por ahora, el Mundo 1 puede funcionar con desafíos ambientales y mecanismos. Si se confirma que hace falta enseñar el combate antes del Mundo 2, se propone un único **encuentro de prueba no canónico**:

### EN-01 — Encuentro de entrenamiento sin identidad fijada
- **Aparece:** opción N03 o N10; no colocar en ambos hasta probar ritmo.
- **Rol:** enseñar ataque FM-AN04 y esquiva FM-AN05, sin añadir un antagonista a la historia.
- **Identidad visual:** deliberadamente no definida. Usar solo un marcador de bloque gris en el prototipo; no generar imagen ni asignar especie hasta que el usuario apruebe el concepto.
- **Patrón funcional candidato:** aproximación telegráfica → pausa de preparación → embestida corta → recuperación. El jugador esquiva y responde durante la ventana de recuperación.
- **Reglas:** una amenaza a la vez; arena despejada; no combinar con caja rodante o vapor en el primer aprendizaje; derrota sin muerte gráfica; reintento rápido.
- **Narrativa:** no habla, no tiene nombre y no se relaciona con el traslado ni con el silbato.
- **Aprobación pendiente:** confirmar si el Mundo 1 necesita un enemigo orgánico, un obstáculo mecánico atacable o ningún combate antes del Mundo 2.

**Alternativa recomendada:** enseñar el ladrido/ataque rompiendo una barrera de madera o activando un mecanismo frágil en N03, y reservar el primer enemigo vivo para un mundo posterior. Así no se inventa un personaje enemigo prematuramente.

---

## 6. Distribución por nivel

| Nivel | Obstáculos principales | Mecanismos | Encuentro/enemigo | Objetivo de aprendizaje |
|---|---|---|---|---|
| N01 | Equipaje atravesado | Placa examinable | Ninguno | Movimiento, salto, interacción |
| N02 | Carrito, cinta transportadora | Ruta de equipajes | Ninguno | Rastreo, esperar ciclos |
| N03 | Cajas en rampa, estantería | Rejilla/compuerta | EN-01 opcional o barrera atacable | Esquiva, ataque contextual |
| N04 | Charcos, vapor, plataformas | Palanca ME-01 | Ninguno | Plataformas y ritmo |
| N05 | Cajas y estantes | Cooperación con Michi | Ninguno | Puzle cooperativo |
| N06 | Carrito, plataforma móvil | ME-02/ME-03 | Ninguno | Secuencia de mecanismos |
| N07 | Archivadores, puerta | ME-04/ME-05 | Ninguno | Investigación y símbolo |
| N08 | Lluvia, corriente, objetos arrastrados | Tablero ME-06 | Presión ambiental, no enemigo nuevo | Persecución |
| N09 | Acceso a caja de seguridad | ME-07 | Ninguno | Deducción |
| N10 | Plataformas, cajas y portones | ME-08/ME-09 | EN-01 solo si no se usó en N03; preferible evitar duplicación | Síntesis de habilidades |

---

## 7. Fichas visuales a producir

Cada ficha visual/técnica deberá contener:
- nombre e ID;
- referencia de escala junto a Firulais (usando solo FM-P01);
- vistas necesarias;
- silueta en tamaño de juego;
- materiales y desgaste;
- paleta;
- animaciones/estados;
- colisión y zona de interacción;
- comportamiento y temporización;
- señales visuales/sonoras;
- accesibilidad y contraste;
- nivel donde aparece;
- vínculo con pista narrativa;
- estado de aprobación.

### Orden recomendado de producción
1. Bloque gris de OB-01, OB-02 y OB-03 para probar tutorial y lectura.
2. Bloque gris de OB-06, OB-07 y OB-11 para probar plataformas.
3. Mecanismos ME-01 a ME-05.
4. Props narrativos: placa, etiqueta, caja T-17, manifiesto, tablero y hoja de salidas.
5. Solo después, decidir si EN-01 es necesario y aprobar su identidad visual.
6. Construir biblioteca modular de terminal (columnas, andenes, lonas, bancos, cajas, equipajes, archivadores, buses, puertas y utilería).

---

## 8. Riesgos y controles

- **Exceso de detalle ambiental:** mantener la ruta jugable limpia; desenfocar o bajar contraste en el fondo.
- **Peligros injustos:** avisos visuales y sonoros; no lanzar objetos desde fuera de cámara.
- **Confusión de colisiones:** marcar claramente qué es suelo, plataforma, fondo y objeto interactivo.
- **Lectura narrativa interrumpida:** pista en zona segura; congelar presión ambiental durante diálogo.
- **Repetición:** no reutilizar el mismo patrón sin cambiar contexto o combinación.
- **Enemigos no aprobados:** no generar imágenes de criaturas o personajes hasta validar su concepto; priorizar bloque gris o peligros ambientales.
- **Contradicción de canon:** no usar a El Tuerto ni a la figura del silbato como enemigo visible del Mundo 1 sin decisión narrativa expresa.

## 9. Decisiones solicitadas para aprobación

1. ¿En Mundo 1 enseñamos combate contra un enemigo vivo, o basta con usar ladrido/ataque contra objetos y mecanismos?
2. ¿Los obstáculos deben ser mayormente ambientales y mecánicos, como propone este catálogo?
3. ¿Se conserva la secuencia de diez niveles y la ubicación de las pistas del guion v0.1?

Hasta recibir aprobación, todos los elementos permanecen en estado de propuesta.
