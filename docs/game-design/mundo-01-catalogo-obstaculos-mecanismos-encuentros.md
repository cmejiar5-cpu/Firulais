# Mundo 1 — Catálogo de obstáculos, mecanismos y encuentros
## Diseño funcional y guía para fichas visuales — borrador 0.2

**Estado:** propuesta funcional revisada con una decisión expresa del usuario. Los conceptos ambientales siguen pendientes de fichas visuales/técnicas y aprobación individual.  
**Se deriva de:** guion `docs/historia/mundo-01-terminal-guion-completo.md` y layouts `docs/game-design/mundo-01-mapa-maestro-y-layouts.md`.

## Decisión aprobada por el usuario: combate del Mundo 1

**Opción A — No habrá enemigos vivos en el Mundo 1.**

- Firulais usará el ladrido/ataque de forma contextual contra objetos, barreras y mecanismos.
- No habrá enemigos orgánicos ni encuentros de entrenamiento contra criaturas en este mundo.
- No se diseñarán enemigos vivos para los diez niveles de la terminal.
- El aprendizaje de ataque se hará con objetos rompibles o mecanismos vulnerables, sin convertirlos en personajes.
- Esta decisión se limita al Mundo 1; no determina cómo será el combate de los mundos posteriores.

## 1. Principios de diseño

1. Cada obstáculo enseña una regla clara y ofrece una oportunidad justa de reaccionar.
2. Los peligros se anticipan con forma, movimiento, luz, sonido o señal ambiental.
3. Ningún elemento debe ocultar la pista narrativa principal ni forzar a leer durante una acción de precisión.
4. La variedad se consigue cambiando combinaciones y contexto, no acumulando peligros arbitrarios.
5. La dificultad aumenta por combinación, ritmo y presión espacial, no por daño inevitable.
6. Las animaciones de Firulais (correr, saltar, ladrar/ataque, esquiva, recibir daño, olfatear) deben tener un uso claro; no se asume que estén ya integradas.
7. Los elementos de fondo no colisionan salvo que estén identificados como parte jugable.
8. El lenguaje visual sigue `visual-bible/environment-style-guide.md`: escenarios 3D estilizados/semi-realistas, riqueza ambiental, profundidad por capas, iluminación atmosférica y desgaste.
9. **No introducir enemigos vivos en ningún nivel del Mundo 1.**

## 2. Estados y clasificación

- **Decisión aprobada:** no hay enemigos vivos; ataque contextual contra objetos y mecanismos.
- **Propuesta funcional:** concepto de obstáculo o mecanismo aún por evaluar.
- **Diseño visual/técnico pendiente:** no se define todavía su apariencia final, dimensiones, colisión o parámetros.
- **Aprobado para producción:** solo después de confirmar ficha visual/técnica coherente.

Este catálogo no crea personajes nuevos ni modifica los diseños del elenco. Las imágenes de referencia de conjunto en `visual-bible/character-lineup/` son la fuente del elenco; no se deben sustituir por animales genéricos generados.

---

## 3. Catálogo de obstáculos ambientales

### OB-01 — Equipaje atravesado
- **Aparece:** N01–N02.
- **Función:** obstáculo fijo de baja altura para enseñar salto y lectura del suelo.
- **Comportamiento:** permanece inmóvil; no daña por sí solo. Puede bloquear parcialmente el paso.
- **Aviso visual:** silueta separada del fondo, sombra de contacto y espacio suficiente para ver el borde.
- **Respuesta:** saltar o rodear.
- **Variantes:** maleta individual, dos maletas escalonadas, equipaje sobre banco.
- **Pendiente:** dimensiones, collider, altura mínima de salto, material y sonido.

### OB-02 — Carrito de equipaje rodante
- **Aparece:** N02, N03, N06.
- **Función:** obstáculo móvil que enseña observación de ciclos.
- **Comportamiento:** recorre un tramo corto entre topes; pausa visible antes de invertir dirección.
- **Aviso:** ruedas giran y emiten sonido metálico antes de moverse.
- **Respuesta:** esperar, saltar o usar cobertura.
- **Variantes:** carrito vacío (rápido) y cargado (lento, mayor volumen).
- **Regla:** no persigue al jugador ni cambia de dirección impredeciblemente.
- **Pendiente:** velocidad, aceleración, distancia, pausa, daño/retroceso y frecuencia.

### OB-03 — Caja deslizante en rampa
- **Aparece:** N03, N10.
- **Función:** obstáculo móvil con patrón de ida y vuelta.
- **Comportamiento:** cae o se desliza por una rampa tras aviso; termina en zona de detención clara.
- **Aviso:** vibración, crujido y polvo.
- **Respuesta:** salir del carril, saltar una caja pequeña o esperar.
- **Variantes:** caja pequeña/rápida y grande/lenta.
- **Regla:** nunca inicia movimiento fuera de cámara.
- **Pendiente:** velocidad, daño, aviso y posibilidad de destrucción.

### OB-04 — Cinta transportadora detenida/activa
- **Aparece:** N02.
- **Función:** modifica movimiento horizontal.
- **Comportamiento:** segmentos activos mueven a Firulais; apagados son suelo normal.
- **Aviso:** flechas pintadas, vibración y motor.
- **Respuesta:** avanzar con el movimiento, saltar entre segmentos o esperar.
- **Pendiente:** fuerza, longitud, ciclo y fricción.

### OB-05 — Rejilla/compuerta de mantenimiento
- **Aparece:** N03–N04.
- **Función:** transición vertical y bloqueo de ruta.
- **Comportamiento:** abre con palanca; no se cierra sobre el jugador.
- **Aviso:** luces mecánicas, vibración y pestillo.
- **Pendiente:** tiempo de apertura, persistencia, collider y animación.

### OB-06 — Filtración y charco
- **Aparece:** N04, N08.
- **Función:** diferencia suelo seguro, resbaladizo y zona profunda.
- **Comportamiento:** charco pequeño reduce tracción; profundo ralentiza o fuerza ruta elevada. No mata instantáneamente.
- **Aviso:** reflejo, goteo, ondas y borde iluminado.
- **Respuesta:** saltar, rodear o usar plataforma.
- **Pendiente:** fricción, velocidad, profundidad, duración y efecto sobre salto.

### OB-07 — Tubería de vapor/agua
- **Aparece:** N04.
- **Función:** obstáculo rítmico temporizado.
- **Comportamiento:** emite ráfaga por ciclos con pausa suficiente para cruzar.
- **Aviso:** silbido ascendente, vibración y condensación.
- **Respuesta:** esperar ventana segura o usar cobertura.
- **Regla:** no colocar texto/pista en el tramo de cruce.
- **Pendiente:** aviso, emisión, pausa, alcance y efecto.

### OB-08 — Estantería inestable
- **Aparece:** N03, N05, N07.
- **Función:** peligro contextual que modifica el espacio.
- **Comportamiento:** tiembla si el jugador golpea o activa mecanismo cercano; puede dejar caer objetos pequeños en área marcada.
- **Aviso:** chirrido, polvo y movimiento.
- **Respuesta:** retirarse, usar cobertura o activar desde otro ángulo.
- **Regla:** no colapsa sin aviso ni destruye pista obligatoria.
- **Pendiente:** zona de caída, activador, efecto y recuperación.

### OB-09 — Charco de lluvia con corriente
- **Aparece:** N08.
- **Función:** presión de recorrido durante persecución ambiental.
- **Comportamiento:** corriente superficial empuja objetos ligeros y modifica el paso; Firulais conserva control.
- **Aviso:** hojas y papeles se desplazan antes de que llegue la corriente.
- **Respuesta:** usar plataforma, saltar o aprovechar intervalo.
- **Pendiente:** fuerza, duración, dirección y recuperación.

### OB-10 — Puerta/portón de embarque
- **Aparece:** N01, N05, N07, N10.
- **Función:** cerrar sección y dar sentido a la exploración.
- **Comportamiento:** abre mediante llave, código o interruptores.
- **Aviso:** señalización, mecanismo visible y estado legible.
- **Pendiente:** tipo de apertura, persistencia y transición de cámara.

### OB-11 — Plataforma metálica móvil
- **Aparece:** N04, N06, N10.
- **Función:** plataforma de salto con trayectoria fija.
- **Comportamiento:** recorre carril corto, espera en extremos y mantiene patrón.
- **Aviso:** motor, luces y riel visible.
- **Respuesta:** subir en ventana segura y saltar al destino.
- **Pendiente:** velocidad, espera, capacidad, caída y checkpoint.

### OB-12 — Panel de rutas/documentos
- **Aparece:** N07–N09.
- **Función:** puzle cognitivo, no peligro físico.
- **Comportamiento:** colocar fragmentos, comparar sellos y activar mecanismo al completar secuencia.
- **Aviso:** ranuras, marcas y feedback audiovisual.
- **Respuesta:** observar, comparar y probar combinaciones.
- **Regla:** símbolos y códigos grandes; legibilidad en pantalla pequeña; pistas opcionales.
- **Pendiente:** piezas, solución, feedback y ayuda.

---

## 4. Ataque contextual de Firulais — sin enemigos vivos

El ataque/ladrido es una interacción con el entorno, no un ataque contra criaturas.

### AC-01 — Barrera de madera debilitada
- **Nivel:** N03 (propuesta prioritaria).
- **Función:** enseñar el ataque de forma segura.
- **Interacción:** el jugador se acerca a una barrera marcada por grietas; usa ataque contextual. Tras uno o varios impactos claramente indicados, la barrera se rompe y abre el paso.
- **Feedback:** astillas, vibración breve y sonido de madera; sin daño ni reacción de personaje.
- **Regla:** no permitir atacar cualquier utilería decorativa; solo objetos identificados como interactivos.

### AC-02 — Pestillo metálico resonante
- **Nivel:** N06 o N10 (propuesta).
- **Función:** aplicar el ataque a un mecanismo, no para destruirlo sino para hacerlo vibrar y liberar un pestillo atascado.
- **Interacción:** ladrido/impacto contextual frente a una pieza con resonancia visual; el pestillo se desplaza y habilita palanca o puerta.
- **Feedback:** onda de vibración, sonido metálico y cambio de estado.
- **Regla:** no requiere fuerza realista ni convierte el ladrido en un poder mágico; es una solución caricaturesca del mundo.

### AC-03 — Caja de archivo frágil
- **Nivel:** N03 o N07 (opcional).
- **Función:** revelar un objeto escondido o abrir un contenedor secundario.
- **Interacción:** ataque contextual rompe solo la caja marcada; la pista narrativa obligatoria no puede quedar dañada.
- **Regla:** documentos importantes se recuperan intactos.

**Control de diseño:** limitar el ataque a objetos expresamente marcados por grietas, brillo, sonido o señal contextual. Mantener la misma animación aprobada FM-AN04 cuando se integre; no inventar una animación distinta sin autorización.

---

## 5. Mecanismos y objetos interactivos

| ID | Nombre | Niveles | Acción | Resultado | Estado |
|---|---|---|---|---|---|
| ME-01 | Palanca de mantenimiento | N04 | Interactuar | Abre acceso al archivo auxiliar | Propuesta |
| ME-02 | Interruptores de patio | N06 | Activar secuencia | Cambia barreras/plataformas | Propuesta |
| ME-03 | Caja de herramientas | N06 | Abrir tras activar mecanismos | Recupera llave T-17 | Propuesta |
| ME-04 | Cerradura T-17 | N07 | Introducir/seleccionar código | Abre cajón de archivo | Propuesta |
| ME-05 | Mesa de fragmentos | N07 | Ordenar tres piezas | Reconstruye manifiesto parcial | Propuesta |
| ME-06 | Tablero de despacho | N08 | Examinar | Revela traslado nocturno de animales | Propuesta |
| ME-07 | Caja de seguridad | N09 | Resolver deducción | Recupera hoja de ruta | Propuesta |
| ME-08 | Doble interruptor | N10 | Activar dos puntos | Abre compartimento final | Propuesta |
| ME-09 | Compartimento olfativo | N10 | Usar rastreo | Encuentra libro/hoja de salidas | Propuesta |

### Reglas para mecanismos
- Interacción desde zona estable y segura.
- Estado comunicado con animación, sonido y cambio visual.
- No exigir precisión de píxel en pantallas táctiles.
- Mecanismos narrativos obligatorios no se ocultan detrás de rutas opcionales.
- Si un mecanismo requiere Michi, validar primero su ficha oficial y lógica de cooperación.

---

## 6. Distribución por nivel — sin enemigos vivos

| Nivel | Obstáculos principales | Mecanismos/ataque contextual | Enemigos vivos | Aprendizaje |
|---|---|---|---|---|
| N01 | Equipaje atravesado | Placa examinable | Ninguno | Movimiento, salto, interacción |
| N02 | Carrito, cinta transportadora | Rastreo de equipaje | Ninguno | Olfatear y leer ciclos |
| N03 | Cajas en rampa, estantería | AC-01 barrera de madera; rejilla | Ninguno | Esquiva y ataque contextual |
| N04 | Charcos, vapor, plataformas | ME-01 palanca | Ninguno | Plataformas y ritmo |
| N05 | Cajas y estantes | Cooperación con Michi | Ninguno | Puzle cooperativo |
| N06 | Carrito, plataforma móvil | ME-02/03 y AC-02 opcional | Ninguno | Secuencia y ataque a mecanismo |
| N07 | Archivadores, puerta | ME-04/05; AC-03 opcional | Ninguno | Investigación y símbolo |
| N08 | Lluvia, corriente, objetos arrastrados | ME-06 | Ninguno | Persecución ambiental |
| N09 | Acceso a caja de seguridad | ME-07 | Ninguno | Deducción |
| N10 | Plataformas, cajas y portones | ME-08/09; sin combate | Ninguno | Síntesis de habilidades |

---

## 7. Fichas visuales/técnicas a producir

Cada ficha deberá contener:
- ID y nombre;
- escala relativa a Firulais, usando FM-P01 como referencia;
- vistas necesarias;
- silueta a tamaño de juego;
- materiales, desgaste y paleta;
- estados/animaciones;
- colisión y zona de interacción;
- comportamiento y temporización;
- señales visuales y sonoras;
- accesibilidad y contraste;
- niveles donde aparece;
- vínculo con la pista narrativa;
- estado de aprobación.

### Orden recomendado
1. Bloque gris de OB-01, OB-02 y OB-03.
2. Bloque gris de OB-06, OB-07 y OB-11.
3. Prototipo de AC-01 para enseñar ataque sin enemigo vivo.
4. Mecanismos ME-01 a ME-05.
5. Props narrativos: placa, etiqueta, caja T-17, manifiesto, tablero y hoja de salidas.
6. Biblioteca modular de terminal: columnas, andenes, lonas, bancos, equipajes, cajas, archivadores, buses, puertas y utilería.

No crear arte de enemigos para este mundo.

## 8. Riesgos y controles

- Exceso de detalle ambiental: mantener ruta jugable limpia y reducir contraste del fondo.
- Peligros injustos: avisos visuales/sonoros; no lanzar objetos desde fuera de cámara.
- Confusión de colisiones: distinguir suelo, plataforma, fondo e interactivo.
- Lectura narrativa interrumpida: pista en zona segura; pausar presión durante diálogo.
- Repetición: variar contexto y combinación.
- Personajes no aprobados: no generar animales/figuras nuevas.
- Continuidad: no usar a El Tuerto ni a la figura del silbato como enemigo visible en el Mundo 1.

## 9. Decisiones cerradas y pendientes

**Cerrada por decisión del usuario:** opción A, sin enemigos vivos en Mundo 1; ataque contextual contra objetos y mecanismos.

**Pendiente de revisión:** selección final de obstáculos, ubicaciones exactas, parámetros, diseño visual y técnico, y aprobación de cada ficha antes de producción.
