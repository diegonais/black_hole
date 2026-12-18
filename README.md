# Black Hole Explorer

**[Probar Black Hole Explorer en el navegador ↗](https://diegonais.github.io/black_hole/)**

Explora un agujero negro en tiempo real desde el navegador. Puedes girar la cámara, cambiar la masa y el giro, seguir una caída hacia el horizonte o ver cómo la gravedad curva la luz del disco de acreción.

![Vista de Gargantúa con el disco de acreción, los controles de la simulación y el panel de datos físicos](docs/black-hole-explorer.png)

## Cómo abrirlo sin conexión

Descarga [index.html](https://github.com/diegonais/black_hole/raw/refs/heads/main/index.html) y ábrelo en un navegador moderno con JavaScript y Canvas 2D. También puedes clonar el proyecto y abrir el archivo con doble clic.

```sh
git clone https://github.com/diegonais/black_hole.git
cd black_hole
```

Toda la aplicación está en `index.html`. Funciona sin conexión, servidor, bibliotecas externas ni pasos de compilación. La imagen de `docs/` solo se usa en este README.

## Compatibilidad

**Puedes explorar la escena sin tarjeta gráfica dedicada e incluso sin WebGL.** Abre **Ajustes → Motor** para ver qué motor eligió la aplicación o para cambiarlo sin perder la posición de la cámara.

| Motor | Requisito | Cómo dibuja la escena |
| --- | --- | --- |
| Kerr | WebGL 2 | Integra rayos por píxel y muestrea un volumen de plasma. |
| Ligero | WebGL 1 | Usa un shader simplificado y tablas de trayectorias precalculadas. |
| CPU | Canvas 2D | Calcula los píxeles en JavaScript a resolución reducida, sin depender de WebGL. |

**Automático** evalúa las capacidades del navegador y el rendimiento. Si la animación se mantiene por debajo de 18 FPS durante tres intervalos de medición, pasa al siguiente motor más económico. Si se pierde el contexto WebGL, continúa en CPU. Para volver a probar otro motor, selecciónalo en **Ajustes**.

Los tres motores conservan los controles, los recorridos, el sonido y las capturas. Ligero y CPU representan el plasma como un disco fino y aproximan la caída con un acercamiento. El giro anima el gas, pero la tabla de curvatura usa Schwarzschild incluso cuando el panel muestra los datos físicos de Kerr.

## Primera exploración

1. Empieza con **Gargantúa** y arrastra la cámara hasta ver el disco casi de canto.
2. Abre **Capas** y desactiva **Lente gravitacional**. Vuelve a activarla y observa los arcos alrededor de la sombra. Son imágenes del mismo disco formadas por distintos recorridos de la luz.
3. Selecciona **Schwarzschild** y aumenta el **Spin** sin mover la cámara. El panel actualiza los radios calculados y la imagen muestra cómo cambia la simetría de la sombra.

### Qué observar en M87\*

[Abrir la vista de los chorros polares](https://diegonais.github.io/black_hole/#chorros) inicia el perfil M87\* con un ángulo ilustrativo y los paneles laterales ocultos.

El gas gira alrededor del agujero negro y se desplaza poco a poco hacia el centro. El sentido de giro por sí solo no indica si el gas se acerca al horizonte. En la simulación, los filamentos siguen una espiral hacia dentro y los nudos brillantes de los chorros viajan hacia fuera por ambos polos.

Mueve la cámara de arriba abajo hasta cruzar el plano del disco. Observa cómo cambia el chorro que queda detrás. En **Ajustes → Capas**, desactiva **Disco de acreción** para ver qué parte del chorro lejano ocultaba el gas. Desactivar **Efectos relativistas** permite comparar la diferencia de brillo debida al movimiento.

Los chorros representan plasma del entorno exterior al horizonte. En Kerr se acumula su luz a lo largo de cada rayo y el gas que está delante la atenúa. Ligero y CPU estiman esa atenuación a partir del cruce con el disco fino. La forma, la velocidad y la emisión de los chorros son ilustrativas. Para una explicación de estos fenómenos, consulta la [guía de la NASA sobre la anatomía de los agujeros negros](https://science.nasa.gov/universe/black-holes/anatomy/).

### Controles

| Acción | Control |
| --- | --- |
| Orbitar e inclinar la cámara | Arrastrar con el ratón o un dedo |
| Acercar o alejar | Rueda del ratón o gesto de pinza |
| Pausar o reanudar | Botón de pausa o barra espaciadora |
| Ocultar o recuperar la interfaz | Tecla **H** o doble clic sobre la escena |
| Activar el sonido | Altavoz de la barra inferior. El volumen se ajusta en **Sonificación** |
| Guardar una imagen | Botón de cámara. Descarga la escena en PNG sin los paneles |
| Salir de un recorrido | **Esc** o el botón de cierre junto a la línea de tiempo |

**Órbita** mueve la cámara de forma continua. **Cine** recorre distintos ángulos en 56 segundos. **Caída libre** dura 28 segundos y, con el motor Kerr, se detiene justo fuera del horizonte, a unas 1,015 veces su radio. En estos dos últimos recorridos puedes arrastrar la línea de tiempo para volver a un instante concreto.

## Cómo se genera la imagen

JavaScript controla la cámara, el tiempo y los parámetros. En el **motor Kerr**, WebGL 2 envía esos valores a dos programas de sombreado GLSL que se ejecutan en la GPU.

1. **Trayectorias de luz.** El primer programa sigue un rayo por píxel desde la cámara. Con la lente en 1, integra las ecuaciones de luz de Kerr mediante Runge–Kutta de cuarto orden. Con giro cero se obtiene el caso de Schwarzschild. Un rayo puede cruzar el disco varias veces antes de escapar hacia el fondo o alcanzar el horizonte.
2. **Plasma volumétrico.** En cada cruce se acumulan la emisión y la opacidad del gas. Una textura tridimensional de ruido generada al iniciar la aplicación produce los filamentos. Las zonas interiores giran más rápido y dos patrones de flujo se alternan para que los filamentos no se estiren indefinidamente.
3. **Fondo y luz.** La dirección de salida del rayo determina qué parte del cielo procedural se ve. El segundo programa combina versiones de la escena a distintas resoluciones para extender el resplandor de las zonas brillantes y ajustar el color final.

**Ligero y CPU** generan una tabla de trayectorias de luz y dos texturas procedurales al iniciarse por primera vez. Cada fotograma consulta la tabla para ubicar las imágenes del disco y desviar el fondo estelar. Ligero hace las consultas en la GPU. CPU escribe el resultado en un búfer de píxeles reutilizable y lo presenta con Canvas 2D.

El sonido se sintetiza con **Web Audio**. La masa modifica el tono base, el giro y la densidad cambian el timbre, y la posición de la cámara influye en la distribución estéreo. Empieza en silencio.

## Qué representan los datos

El panel calcula el radio gravitacional `r_g = GM/c²`, el radio del horizonte, la órbita circular estable más interna (ISCO) prógrada y las órbitas ecuatoriales de fotones. **Sombra ref.** muestra el radio aparente de referencia para giro cero, `3√3 r_g`.

**Gargantúa** es una interpretación artística. **Schwarzschild** y **Kerr** son modelos ideales. **Sagitario A\*** y **M87\*** usan masas aproximadas y giros hipotéticos. Modificar un parámetro activa el perfil **Personalizado**.

La integración tiene resolución y pasos limitados. El color, la dinámica del gas, el efecto Doppler, los chorros y el ritmo de caída son aproximaciones visuales. El tamaño y el tiempo están adaptados para comparar masas muy distintas. La escena sirve para explorar estos fenómenos y no para obtener mediciones astronómicas.

Para profundizar en las trayectorias de luz, consulta [Null Geodesics of the Kerr Exterior](https://arxiv.org/abs/1910.12881), de Samuel E. Gralla y Alexandru Lupsasca.

## Rendimiento

El selector superior cambia la **calidad** dentro del motor activo. La aplicación adapta la resolución según los FPS. Si el movimiento se entrecorta, prueba **Media** o **Baja**. En equipos antiguos, el modo CPU puede seguir siendo lento incluso a baja resolución.

---

Desarrollado por [diegonais ↗](https://diegonais.vercel.app/).
