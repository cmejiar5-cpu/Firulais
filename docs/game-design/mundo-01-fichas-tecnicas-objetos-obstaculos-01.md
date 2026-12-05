# Mundo 1 — Primer paquete de fichas técnicas de producción
## OB-01, OB-02, OB-03 y AC-01 — borrador 0.2

**Estado:** especificaciones funcionales iniciales para revisión. No son arte final ni parámetros definitivos de Godot.  
**Ámbito:** tutoriales y desafíos de FM-M1-N01 a FM-M1-N03.  
**Regla narrativa/jugable aprobada:** en Mundo 1 no existen enemigos vivos; el ataque de Firulais se aplica contextualmente a objetos y mecanismos.

## 0. Referencias obligatorias

### Escenario
Aplicar `visual-bible/environment-style-guide.md`:
- entorno 3D estilizado con tratamiento semi-realista;
- riqueza ambiental y profundidad por capas;
- luz natural/atmosférica y sombras suaves;
- materiales con desgaste, uso y señales de historia;
- densidad ambiental controlada para no perder la lectura del carril jugable.

### Protagonista
Aplicar `visual-bible/firulais/FM-P01.md` sin reinterpretaciones:
- perro criollo, pelaje caramelo dorado y zonas crema;
- ojos grandes marrones;
- orejas asimétricas (una levantada y otra caída);
- parche oscuro alrededor del mismo ojo de la referencia oficial;
- pañuelo rojo triangular;
- cola peluda ligeramente curvada;
- cabeza grande, cuerpo compacto y ágil;
- acabado cartoon híbrido y animación expresiva.

**No generar ni adjuntar una imagen de Firulais a partir de una descripción textual si no se dispone de la referencia visual original en el proceso.** En pruebas de escala se usará la referencia oficial FM-P01. No añadir accesorios, cambiar anatomía, parche, orejas, pañuelo o paleta.

### Convenciones
- Escala, medidas y velocidades se expresan inicialmente en unidades relativas; se calibran tras elegir resolución de juego, tamaño de personaje y motor.
- Colisión simple y separada de la geometría visual.
- Objetos interactivos se distinguen del decorado mediante forma, contraste local, desgaste o señalización diegética; evitar iconos flotantes excesivos.
- Ningún obstáculo móvil inicia movimiento fuera de cámara.
- Ninguna pista narrativa obligatoria puede destruirse.
- Audio y vibración son complementarios: toda señal importante debe tener alternativa visual.

---

## Ficha OB-01 — Equipaje atravesado

**Uso:** N01 y N02.  
**Tipo:** obstáculo fijo, no hostil, no destructible en su versión tutorial.  
**Propósito:** enseñar lectura del suelo, salto y decisión entre saltar/rodear.

### Forma y lenguaje visual
- Maleta de viaje antigua, volumen compacto y silueta reconocible a tamaño pequeño.
- Material candidato: carcasa rígida o cuero/vinilo envejecido, esquinas metálicas, asa y ruedas discretas.
- Desgaste: rozaduras, polvo, etiquetas viejas sin nombres legibles ni marcas que creen lore no aprobado.
- Paleta: tonos apagados propios del entorno de terminal; contraste suficiente respecto del suelo.
- Variación secundaria: dos maletas de distinto tamaño, sin apilarlas de forma que parezcan una plataforma.

### Comportamiento
- Permanece completamente inmóvil.
- En N01 se coloca una unidad aislada y fácil de leer.
- En N02 puede formar una pequeña agrupación que conduzca la ruta de rastreo sin bloquear la pista.

### Colisión
- Collider rectangular/cápsula simplificada que cubra el volumen bajo de la maleta.
- No usar la geometría de asas, ruedas o correas como colisión independiente.
- No causar daño. El contacto solo bloquea el paso.

### Criterios de aceptación
- Se distingue del fondo en silueta y valor.
- El jugador entiende si debe saltar o rodear.
- No tapa a Firulais ni la ruta.
- No parece un objeto atacable.
- La pista del nivel queda visible y accesible.

### Pendiente
Medidas finales, materiales PBR/estilizados, textura, LOD y collider calibrado.

---

## Ficha OB-02 — Carrito de equipaje rodante

**Uso:** N02; reutilización controlada en N03/N06.  
**Tipo:** obstáculo móvil con ciclo fijo.  
**Propósito:** enseñar observación de patrones, anticipación y salto/espera.

### Forma y lenguaje visual
- Carrito de terminal con plataforma metálica, ruedas visibles y asa.
- Carga opcional de una o dos maletas; la carga no debe ocultar ruedas ni centro de masa visual.
- Metal usado con pintura saltada y reflejos suaves; evitar brillo excesivo.
- Silueta lateral limpia para que el sentido de desplazamiento se entienda.

### Comportamiento inicial propuesto
1. Permanece en reposo durante una pausa visible.
2. Ruedas y estructura muestran una señal de preparación.
3. Avanza en línea recta hasta un tope visible.
4. Se detiene por completo.
5. Pausa y regresa por la misma trayectoria.

No persigue a Firulais, no cambia de dirección de forma aleatoria y no acelera para castigar al jugador.

### Colisión y respuesta — decisión aprobada
- Collider simple que cubre plataforma y carga, no ruedas individuales.
- **Al contacto, el carrito empuja ligeramente a Firulais hacia atrás.** No causa daño en esta fase de diseño.
- El retroceso debe ser breve, controlable y nunca lanzar al jugador a un peligro, fuera de cámara o contra una pared sin salida.
- Puede saltarse o esperar. Siempre existe una ventana segura de cruce.

### Señales
- Visual: rueda comienza a girar, carrito vibra ligeramente.
- Sonora: traqueteo metálico breve.
- La señal visual debe bastar sin audio.

### Criterios de aceptación
- Ciclo predecible y visible completo antes de cruzar.
- Nunca aparece desde fuera de cámara en movimiento.
- La trayectoria no coincide con una zona de lectura de pista.
- No puede encajonar al jugador contra una pared sin salida.

### Parámetros pendientes
Velocidad, duración de pausa, distancia, aceleración y magnitud/duración exactas del retroceso. Calibrar después de fijar escala del personaje y controlador.

---

## Ficha OB-03 — Cajas de almacén y caja deslizante

**Uso:** N03; una versión estática puede aparecer como decorado en otros niveles.  
**Tipo:** conjunto de utilería; una variante móvil se comporta como obstáculo.  
**Propósito:** enseñar lectura de patrones y construir el lenguaje visual del almacén.

### Variantes
- **OB-03A — Caja estática:** caja de madera o cartón reforzado, sin colisión salvo que forme parte del recorrido.
- **OB-03B — Caja deslizante:** caja de carga sobre una rampa con recorrido fijo y predecible.
- **OB-03C — Caja de archivo T-?7:** prop narrativo que contiene la pista. No es rompible ni objetivo de ataque.

### Forma y materiales
- Cajas de carga con tablas, listones, refuerzos y etiquetas industriales genéricas.
- Desgaste por humedad, golpes y almacenamiento prolongado.
- Variación de tamaños para lectura espacial, sin construir siluetas ambiguas.
- La caja de archivo T-?7 debe distinguirse por etiqueta/código legible y estar en un área segura.

### Comportamiento OB-03B
- Aviso: vibración, crujido y pequeño movimiento antes de deslizarse.
- Desplazamiento por rampa en línea definida.
- Finaliza en una zona de detención visible.
- No se activa fuera de cámara ni bloquea permanentemente la salida.
- El jugador puede esperar o salir del carril.

### Colisión
- Caja estática: collider simple solo si bloquea ruta.
- Caja deslizante: collider rígido simplificado; sincronizado con el movimiento.
- Caja T-?7: collider de objeto examinable; nunca recibe daño ni se destruye.

### Criterios de aceptación
- Las cajas decorativas, móviles y narrativas se diferencian claramente.
- La caja T-?7 sobrevive a todas las interacciones.
- La trayectoria de la caja móvil es legible antes de exigir reacción.
- No se confunde la parte superior de una caja decorativa con plataforma si no se puede subir.

---

## Ficha AC-01 — Barrera de madera atacable

**Uso:** N03, primer aprendizaje de ataque contextual.  
**Tipo:** objeto interactivo destructible; no es enemigo ni criatura.  
**Propósito:** enseñar FM-AN04 contra un elemento del entorno.

### Forma y lenguaje visual
- Barrera/entablado de madera que bloquea un paso secundario o el acceso a una zona de recorrido.
- Tablas gastadas con dos o tres puntos de unión debilitados, grietas visibles y astillas pequeñas.
- La zona atacable debe tener una lectura clara, pero integrada al entorno: madera agrietada, clavos flojos o una tabla deformada.
- No colocar símbolo parecido al pañuelo ni códigos narrativos en la barrera.

### Interacción — decisión aprobada: dos ataques
1. Firulais se acerca a distancia contextual.
2. La barrera ofrece una señal discreta de que puede romperse (grietas y leve sonido ambiental).
3. Primer ataque: se reproduce FM-AN04 y la barrera pasa a estado dañado; aparecen grietas más marcadas y algunas astillas, pero el paso sigue bloqueado.
4. Segundo ataque: se reproduce FM-AN04 y la barrera pasa a estado roto; las tablas caen fuera del carril y liberan el paso.
5. No se requiere una animación nueva de Firulais; solo estados/efectos del objeto.

### Integridad narrativa
- No puede sustituir ni confundirse con la caja T-?7.
- No contiene documentos imprescindibles.
- No se destruye con contacto normal ni por el paso del carrito.
- El ataque solo se activa dentro de un rango y orientación razonables.
- El jugador no puede atacar decoración no interactiva.

### Estados
- **Intacta:** tablas completas con grietas.
- **Impacto 1 / dañada:** primera respuesta visual, con grietas ampliadas y astillas; barrera aún bloquea.
- **Impacto 2 / rota:** piezas caídas fuera del carril; el paso queda libre.
- No requiere regeneración durante el nivel.

### Feedback
- Visual: astillas pequeñas, polvo moderado, cambio claro de silueta.
- Sonoro: golpe seco de madera.
- Háptico: vibración opcional y breve.
- Sin explosión, fuego ni efectos mágicos.

### Criterios de aceptación
- La barrera requiere exactamente dos ataques válidos para romperse.
- El estado intermedio tras el primer ataque se distingue claramente del estado intacto y del roto.
- Se entiende que es un objeto atacable sin texto tutorial largo.
- FM-AN04 conserva la identidad y silueta oficial de Firulais.
- La barrera no parece un personaje ni se anima como criatura.
- La destrucción no tapa el camino ni la cámara.
- El paso queda abierto y el jugador puede continuar.

---

## 5. Prueba de bloque gris N01–N03

### N01 — El andén silencioso
- Suelo principal ancho y seguro.
- Una maleta OB-01 como primer obstáculo de salto.
- Placa narrativa en espacio despejado, sin peligro activo.
- No introducir carrito ni objeto rompible todavía.

### N02 — El olor que no se fue
- Agrupación pequeña de OB-01.
- Un OB-02 con ciclo lento y ventana segura amplia.
- La ruta olfativa conduce a la etiqueta/trozo de tela.
- La pista se lee en un espacio fuera de la trayectoria del carrito.

### N03 — Cajas fuera de lugar
- OB-03A para formar el almacén.
- Un OB-03B para enseñar patrón de movimiento.
- Una caja narrativa OB-03C con T-?7, protegida en zona segura.
- Una barrera AC-01 en una ruta clara.
- El jugador aprende el ataque contextual tras observar la señal de la barrera.
- No hay enemigos vivos.

### Condiciones comunes de prueba
- Comprobar legibilidad a tamaño móvil.
- Probar sin audio.
- Revisar que el fondo no se confunda con colisiones.
- Verificar que el jugador siempre dispone de una reacción segura.
- Medir duración y dificultad solo tras disponer de movimiento y salto calibrados.
- No fijar unidades de motor antes de establecer escala del personaje y resolución objetivo.

---

## 6. Lista de assets derivados

- OB-01: maleta individual; pareja de maletas; variación de equipaje.
- OB-02: carrito vacío; carrito cargado; ruedas/materiales y estados de movimiento.
- OB-03: caja estática; caja deslizante; caja de archivo T-?7 con etiqueta legible.
- AC-01: barrera intacta; estado de impacto; estado roto; piezas desprendidas.
- Props de apoyo: etiquetas genéricas, cinta de embalaje, polvo, astillas y señales industriales.

No producir todavía hojas de sprites, atlas, animaciones de Firulais ni imágenes promocionales a partir de estas fichas. Primero revisar y aprobar los conceptos y las escalas.

## 7. Próxima validación

1. Aprobar o corregir forma/materiales de cada ficha.
2. Confirmar si el carrito empuja/retrocede o solo bloquea el paso.
3. Confirmar si AC-01 se rompe con un solo ataque o requiere más de uno.
4. Revisar la ubicación exacta de AC-01 en el layout N03.
5. Después preparar los siguientes elementos: cinta transportadora, rejilla, charcos, tuberías y plataforma móvil.
