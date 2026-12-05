# Mundo 1 — Mapa maestro y layouts laterales
## Documento de diseño espacial — borrador 0.1

**Estado:** propuesta espacial para revisión; no es plano final de producción.  
**Fuente narrativa:** `docs/historia/mundo-01-terminal-guion-completo.md`.  
**Guía ambiental:** `visual-bible/environment-style-guide.md`.  
**Formato de juego:** 2.5D lateral; cámara sigue al jugador en el recorrido principal.

> Los diagramas son mapas funcionales de recorrido y ritmo, no arte conceptual final ni planos arquitectónicos a escala. **No habrá enemigos vivos en el Mundo 1 (decisión aprobada por el usuario).** Los peligros representados son mecanismos y obstáculos ambientales; el ataque de Firulais se aplica solo a objetos y mecanismos interactivos.

---

## 1. Convenciones de lectura

### Leyenda

| Símbolo | Significado |
|---|---|
| S | Inicio del nivel |
| E | Salida / transición |
| P | Plataforma elevada |
| # | Suelo o estructura sólida |
| ^ | Peligro ambiental (pinchos no letales, vapor, borde, etc.; definir por nivel) |
| H | Obstáculo móvil |
| I | Pista narrativa principal |
| i | Pista secundaria / detalle opcional |
| C | Punto de control |
| M | Mecanismo, palanca o interruptor |
| D | Puerta o acceso bloqueado |
| R | Ruta alternativa / secreto |
| B | Zona de diálogo o beat cinematográfico |
| ? | Elemento aún por definir |

Las letras representan funciones de diseño, no sprites definitivos. La lectura de cada esquema es de izquierda a derecha. La altura de cada fila es relativa; no equivale aún a metros ni a unidades del motor.

### Reglas de layout

- Mantener un carril principal legible y, cuando proceda, una ruta secundaria con recompensa.
- Toda pista principal debe quedar en el recorrido principal o ser obligatoria para abrir la salida.
- La pista debe tener un momento de lectura/observación seguro: no colocar texto importante durante un salto o persecución.
- Los peligros deben anunciarse visualmente antes de exigir una reacción.
- El fondo puede tener profundidad y detalle, pero no debe confundirse con plataformas transitables.
- Firulais debe conservar espacio de silueta y lectura; evitar utilería que tape el personaje o la ruta.
- Los personajes mantienen sus fichas oficiales. No se especifican rasgos visuales de Michi ni de figuras misteriosas aquí.

---

## 2. Mapa maestro del mundo

### Conexión de zonas

```mermaid
flowchart LR
    A["N01 · Andén principal"] --> B["N02 · Sala de equipajes"]
    B --> C["N03 · Almacén de carga"]
    C --> D["N04 · Mantenimiento inferior"]
    D --> E["N05 · Archivo auxiliar"]
    E --> F["N06 · Patio de servicio"]
    F --> G["N07 · Archivo de carga"]
    G --> H["N08 · Patio de buses y despacho"]
    H --> I["N09 · Sala de investigación"]
    I --> J["N10 · Plataforma antigua"]
    J --> K["Salida hacia Mundo 2"]
    D -. "atajo desbloqueable" .-> F
    E -. "conexión de retorno" .-> C
    H -. "ruta elevada opcional" .-> I
```

### Lectura del mapa maestro

1. **Frente público:** andén principal y sala de equipajes. Presenta la terminal y enseña exploración/rastreo.
2. **Zona logística:** almacén y mantenimiento. Introduce obstáculos móviles, plataformas y accesos mecánicos.
3. **Zona documental:** archivo auxiliar, patio de servicio y archivo de carga. Introduce a Michi y convierte la exploración en investigación.
4. **Zona de despacho:** patio de buses y sala de investigación. La lluvia y el silbato elevan la tensión; se cruzan documentos.
5. **Zona de cierre:** plataforma antigua. Se obtiene el registro parcial y se abre el siguiente objetivo narrativo.

Las conexiones punteadas son atajos potenciales para una versión con exploración interconectada. Si cada nivel se implementa como escena independiente, se conservan como puertas/rutas que reaparecen visualmente, sin exigir continuidad física entre escenas.

---

## 3. Layouts laterales por nivel

### FM-M1-N01 — El andén silencioso

**Objetivo espacial:** enseñar movimiento, salto e interacción; llevar al jugador desde el acceso público hasta la placa marcada.  
**Ritmo:** entrada segura → primer salto → observación → pista → puerta de servicio.

```text
FONDO: techo alto · buses detenidos · señalética · luz nublada
          P P P P                 P (decorativa)
S ____     ____       ____       __________ I ____ D ____ E
     #____#    #_____^    #_____#             #___________
      banco     maleta         placa
```

- **Ruta principal:** suelo continuo con tres pequeñas variaciones de altura; la placa I queda en una plataforma amplia.
- **Interacción:** examinar la placa sin presión temporal.
- **Peligros:** ninguno letal; la maleta es un obstáculo de salto tutorial.
- **Punto narrativo:** B junto a la placa; plano breve del pañuelo y la marca.
- **Checkpoint:** no necesario si el nivel es corto.
- **Fondo/arte:** andén con bancos, columnas, reloj detenido, techo, buses en segundo plano. La utilería no debe bloquear el carril.

### FM-M1-N02 — El olor que no se fue

**Objetivo espacial:** enseñar FM-AN09 rastreo y llevar al fragmento de tela detrás de la cinta transportadora.  
**Ritmo:** sala abierta → bifurcación → rastreo → hallazgo.

```text
FONDO: ventanales · cinta transportadora elevada · maletas apiladas
             P P P P P
S ____   ____       _________       ____ R i
     #__#    #_____^         #_____#   #____
        maletas       H→       I       E
```

- **Ruta principal:** rodear la pila central y seguir el rastro hasta I.
- **Ruta secundaria R:** pequeño hueco detrás de maletas; contiene detalle ambiental opcional, no una pista imprescindible.
- **Obstáculos:** cinta detenida y maletas; H puede ser un carrito que se desplaza lentamente, siempre con aviso visual.
- **Punto narrativo:** I en un rincón iluminado, fuera de la trayectoria del carrito.
- **Fondo/arte:** etiquetas viejas, casilleros, bancos, cinta transportadora y luz entrando por ventanas altas.

### FM-M1-N03 — Cajas fuera de lugar

**Objetivo espacial:** primer desafío de lectura de patrones y recuperación de la caja marcada.  
**Ritmo:** entrada → patrón de cajas → mecanismo → caja/pista → rejilla de salida.

```text
FONDO: estanterías altas · vigas · montacargas inmóvil
       P P P P          P P
S ____     ____      _________      ____ I ____ M ____ E
     #____#    #____#  ^  H→  #____#    #____#______
          cajas       rampa       caja T-?7  rejilla
```

- **Ruta principal:** pasar por debajo de una estantería, esquivar la caja rodante y llegar a I.
- **Ruta secundaria:** plataforma superior para observar el patrón antes de cruzar.
- **Obstáculos:** H caja rodante; rampa inclinada; carritos. El movimiento debe ser predecible.
- **Ataque contextual:** barrera de madera debilitada que Firulais rompe con FM-AN04 para abrir el paso. No es un enemigo.
- **Pista:** caja de archivo con código parcial T-?7; debe quedar intacta y protegida del área de impacto.
- **Salida:** M libera la rejilla hacia mantenimiento.
- **Regla:** no colocar enemigos vivos. El único objetivo de ataque es la barrera de madera interactiva; cajas y documentos narrativos no deben confundirse con objetivos rompibles.

### FM-M1-N04 — Bajo la terminal

**Objetivo espacial:** plataformas en sección de mantenimiento y activación de la palanca.  
**Ritmo:** descenso → plataformas → riesgo anunciado → palanca → archivo auxiliar.

```text
FONDO: vigas, tuberías, raíces y estructura inferior de la terminal
          P_____       P_____       P P P
S ____          #_____^     #____       ____ M
     #__________#   agua     #   #_______# 
                #____   _____#             D ____ E
                     #_#
```

- **Ruta principal:** descenso escalonado por plataformas metálicas; evitar zona húmeda marcada.
- **Ruta secundaria:** pequeña plataforma elevada R con coleccionable cosmético provisional.
- **Obstáculos:** charcos, tuberías y vapor/agua solo si su patrón se anuncia con sonido y animación.
- **Pista:** marca de nivel de agua en pared, con calendario deteriorado visible en una zona segura.
- **Mecanismo:** palanca M abre D.
- **Punto narrativo:** B ante la marca de humedad; no se fuerza exposición larga durante el plataformeo.

### FM-M1-N05 — La gata del archivo

**Objetivo espacial:** presentar a Michi y resolver un puzle cooperativo de acceso.  
**Ritmo:** entrada silenciosa → encuentro → cooperación → armario → pista.

```text
FONDO: archivadores, estantes, lámparas y papeles suspendidos
       P P P P P (ruta alta de Michi)
S ____       ____ B ________ M(high)
     #_______#       #_______# 
        cajas       armario I       D ____ E
             R ____#_________#
```

- **Ruta principal:** Firulais despeja cajas a nivel del suelo y activa un mecanismo.
- **Acción de Michi:** alcanza el punto alto M y acciona la palanca; su animación/diseño se definirá con su ficha oficial.
- **Pista:** ficha de inventario con «registro de traslados — consultar archivo de carga».
- **Ruta secundaria:** detrás de estantes, un detalle ambiental sobre la antigüedad del archivo.
- **Nota:** no definir aspecto, tamaño, color o vestuario de Michi en el layout.

### FM-M1-N06 — La llave de carga

**Objetivo espacial:** recorrer patio de servicio, activar tres mecanismos y recuperar llave T-17.  
**Ritmo:** patio abierto → interruptores → plataformas → caja de herramientas → salida.

```text
FONDO: patio, pared de mantenimiento, canaletas y techo parcial
       P P        P P P             P
S ____    ____ M1      ____ M2 _________
     #____#    #_______#   #____________
             H carrito       ____ M3 ____ I ____ E
                           #____________#
```

- **Ruta principal:** M1 abre barrera; M2 desplaza plataforma; M3 libera caja de herramientas.
- **Pista:** llave con etiqueta T-17.
- **Obstáculo:** carrito H; movimiento lento y telegráfico.
- **Checkpoint:** antes de la secuencia M2/M3.
- **Fondo/arte:** herramientas, drenajes, puertas metálicas, señalética industrial envejecida.

### FM-M1-N07 — La marca incompleta

**Objetivo espacial:** resolver el puzle de fragmentos y comparar el emblema con el pañuelo.  
**Ritmo:** acceso por código → exploración de archivadores → mesa central → pista → salida.

```text
FONDO: archivadores altos, polvo en haces de luz, estantes metálicos
       P P P P (ruta secundaria)
S ____       ____       _____________
     #_______#   #_____| mesa / puzle |____ D
                         B + I
     R ____#_____________|____________|____ E
```

- **Ruta principal:** el código T-17 abre el cajón; tres fragmentos se colocan en la mesa.
- **Pista:** manifiesto con emblema incompleto parecido al del pañuelo y nota «Traslado nocturno».
- **Ruta secundaria R:** cajón con anotación administrativa opcional, sin nueva verdad sobre el misterio.
- **Punto narrativo:** cámara/diálogo en zona despejada y quieta.
- **Regla visual:** el símbolo del pañuelo debe proceder del arte oficial aprobado; no redibujarlo ni inventar su geometría.

### FM-M1-N08 — El silbido en la lluvia

**Objetivo espacial:** persecución por el patio de buses bajo lluvia y acceso a la cabina.  
**Ritmo:** aviso sonoro → carrera → saltos entre obstáculos → refugio → tablero.

```text
FONDO: siluetas de buses, luces de cabina, lluvia y lonas agitadas
       P____       P_____       P______
S ____      #_____^     #____H→      #_____ C
     #______#    agua   #____#________# 
                                    ____ I ____ D ____ E
```

- **Ruta principal:** avanzar entre vehículos detenidos, cruzar charcos y entrar en la cabina.
- **Peligros:** charcos profundos, objetos arrastrados por agua y un obstáculo móvil H. Todo debe ser visible antes de la reacción.
- **Pista:** tablero con anotación «traslado de animales» y salida nocturna; destino borrado.
- **Audio:** silbato breve fuera de campo. No mostrar todavía al emisor.
- **Checkpoint:** al entrar en el patio, antes de la persecución.
- **Punto narrativo:** I dentro de la cabina, fuera de peligro.

### FM-M1-N09 — Dos pruebas y una contradicción

**Objetivo espacial:** combinar documentos y abrir caja de seguridad.  
**Ritmo:** sala de investigación → comparar → activar secuencia → encontrar hoja de ruta.

```text
FONDO: ventanal con lluvia cesando, tablero de rutas y archivadores
       P P P (pasarela de observación)
S ____       _____________        _____________
     #_______| mesa de cruce |____| caja / I    |____ E
             B + M1          #____|____________|
     R ____#__________________________#
```

- **Ruta principal:** activar M1 después de ordenar código, fecha y sello; abre el compartimento I.
- **Pista:** hoja de ruta con parada intermedia y señales de modificación.
- **Contradicción:** el documento y el tablero presentan un dato incompatible; se comunica mediante dos evidencias legibles, no por texto diminuto.
- **Ruta secundaria:** pasarela superior con vista del tablero y un coleccionable.
- **Punto narrativo:** Michi y Firulais conversan en la mesa central.

### FM-M1-N10 — La última salida

**Objetivo espacial:** clímax de plataformas, mecanismos y rastreo hasta el libro de salidas.  
**Ritmo:** acceso bloqueado → desafío combinado → rastreo → evidencia final → salida panorámica.

```text
FONDO: gran nave de embarque, techo alto, ventanales y andenes antiguos
       P____       P______       P_______
S ____      #_____^      #____H→       #____ M1
     #______#    #_______#    #_________#
                 R ____#_____ C ____#________
                                    M2 ____ I ____ B ____ E
```

- **Ruta principal:** activar M1 y M2, superar obstáculos ambientales anunciados, usar rastreo en el compartimento y llegar al libro. El reto final es mecánico/ambiental; no incluye enemigos vivos ni combate contra personajes.
- **Ruta secundaria R:** atajo opcional que evita un tramo de plataformas, pero exige resolver un mecanismo y no omite la pista obligatoria.
- **Pista final:** hoja de salidas con traslado de animales, noche de tormenta, T-17 y referencia C. H.; firma/sello ilegible.
- **Clímax:** la pista se examina en una plataforma amplia con encuadre cinematográfico.
- **Cierre:** salida elevada que permite una vista de la terminal y transición al mapa del Mundo 2.
- **No revelar:** no se confirma que Firulais viajara en ese traslado, ni que C. H. sea definitivamente la Casa de las Huellas.
- **Separación obligatoria:** no incluir sombra, silueta, silbato ni presentación del nuevo enemigo en el layout ni durante el clímax. La presentación sucede únicamente en una escena postcréditos independiente, después de los créditos del mundo.

---

## 4. Revisión de continuidad espacial y narrativa

| Nivel | Zona | Pista obligatoria | Mecánica principal | Beat narrativo |
|---|---|---|---|---|
| N01 | Andén principal | Marca del andén | Movimiento, salto, interacción | Firulais reconoce una forma |
| N02 | Sala de equipajes | Etiqueta dañada | Olfateo/rastreo | Encuentra tela y etiqueta |
| N03 | Almacén | Código parcial T-?7 | Esquiva y patrones | La terminal contiene registros |
| N04 | Mantenimiento | Marca de agua/calendario | Plataformas | La tormenta dejó huella |
| N05 | Archivo auxiliar | Ficha de inventario | Puzle cooperativo | Michi se suma a la búsqueda |
| N06 | Patio de servicio | Llave T-17 | Mecanismos | Se confirma un código recurrente |
| N07 | Archivo de carga | Emblema incompleto | Investigación | La marca se parece al pañuelo |
| N08 | Patio de buses | Tablero de traslado | Persecución | Hubo traslado nocturno de animales |
| N09 | Sala de investigación | Hoja de ruta alterada | Puzle de deducción | Hay una contradicción documental |
| N10 | Plataforma antigua | Libro de salidas parcial | Desafío combinado | Terminal conectada con C. H. |

---

## 5. Biblioteca ambiental candidata

Elementos que pueden reutilizarse entre niveles, sujetos a modelado y revisión:
- módulos de andén, columnas, vigas y techos;
- bancos, relojes, señales y paneles de información;
- lonas, toldos, canaletas y cables;
- maletas, cajas, carritos y estanterías;
- cinta transportadora y mobiliario de equipajes;
- tuberías, rejillas, pasarelas y puertas de servicio;
- archivadores, cajones, carpetas, mesas y lámparas;
- buses detenidos, cabina de despacho y plataformas de embarque;
- charcos, filtraciones, polvo, hojas y vegetación espontánea.

**Criterio de arte:** riqueza de detalle en primer plano y fondo, pero silueta limpia en el plano de juego. Las piezas de fondo no deben parecer plataformas accesibles si no lo son.

---

## 6. Pendientes antes de arte final o implementación

1. Validar la distribución general de la terminal y si los niveles son escenas separadas o una zona interconectada.
2. Definir escala del personaje y unidades de salto/movimiento en el motor.
3. Aprobar cada layout y ajustar dificultad.
4. Diseñar fichas técnicas de obstáculos y mecanismos: tamaño, colisión, patrón, anticipación, daño/efecto, audio y recuperación.
5. Crear catálogo y fichas de enemigos solo después de definir sus funciones; no hay enemigos con diseño aprobado en este documento.
6. Revisar que el arte de Firulais use exclusivamente FM-P01.
7. Obtener/crear fichas oficiales de Michi antes de generar su arte.
8. Hacer storyboard de los beats narrativos y verificar legibilidad en pantallas pequeñas.
9. Probar las rutas en bloque gris antes de producir arte detallado.

## 7. Criterio de aprobación

Un mapa se considera aprobado cuando el usuario valida:
- recorrido principal y salidas;
- rutas opcionales;
- ubicación y legibilidad de la pista;
- obstáculos y mecanismos;
- espacio de las escenas;
- relación con la secuencia narrativa;
- claridad de cámara y plataformas.

Hasta entonces, este documento es un plano de trabajo editable, no especificación final.
