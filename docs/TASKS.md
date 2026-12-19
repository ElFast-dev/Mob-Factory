# Lista de tareas — Mob Factory

> Estados permitidos: **Por hacer**, **Haciendo** y **Hecho**.
> Una tarea solo pasa a Hecho cuando cumple su criterio de aceptación.
> Última actualización: 19 de diciembre de 2026.

## Por hacer

| ID | Tarea | Criterio de aceptación | Estado |
|---|---|---|---|
| T-04 | Seleccionar el motor y la tecnología. | Se aprueba una opción adecuada para Android, 2.5D cenital y pixel art; un proyecto vacío abre y ejecuta correctamente. | Por hacer |
| T-05 | Diseñar el primer prototipo. | Hay una escena objetivo, controles táctiles, mecánicas centrales y criterios de aceptación verificables. | Por hacer |
| T-06 | Preparar la estructura base del proyecto. | El repositorio contiene una estructura mínima documentada y los archivos necesarios para abrir el proyecto en el motor elegido. | Por hacer |
| T-07 | Implementar el primer prototipo jugable. | El jugador puede completar y repetir el bucle principal, y se cumplen los criterios aprobados en T-05. | Por hacer |
| T-08 | Realizar la primera prueba personal. | El director puede ejecutar el prototipo en Android, probar los controles y registrar observaciones y errores reproducibles. | Por hacer |
| T-10 | Definir las reglas de daño y derrota del portal. | Se deciden la vida inicial del portal, el daño por mob y el comportamiento exacto al llegar a cero. | Por hacer |
| T-11 | Definir el primer flujo de producción. | Se documenta un recurso inicial, una receta sencilla, el consumo de maná y cómo una máquina fabrica un objeto vendible para probar la venta automática. | Por hacer |
| T-12 | Diseñar la expansión de islas. | Se define cómo se compran, aparecen y conectan las islas de 16 × 16 tiles mediante puentes, manteniendo ocultas las no compradas y permitiendo separar zonas de combate y producción. | Por hacer |

| T-14 | Diseñar el sistema de energía de maná. | Se especifica generación de maná al absorber almas dentro del área de un generador, conexión entre postes, radio de cobertura para alimentar máquinas, integración de baterías y consumo de dispositivos. | Por hacer |

| T-16 | Diseñar controles e interfaz táctil. | Se define cómo mover la cámara, seleccionar objetos, construir y gestionar la interfaz en Android. | Por hacer |
| T-17 | Definir las reglas de trampas y obstáculos. | Se define cómo se activan las trampas, cómo afectan a los mobs los obstáculos y cómo encajan con su recorrido. | Por hacer |

## Haciendo

| ID | Tarea | Criterio de aceptación | Estado |
|---|---|---|---|
| T-02 | Definir el formato del juego. | Género, ambientación, Android, presentación 2.5D, vista cenital y pixel art están aprobados. Falta concretar controles táctiles generales. | Haciendo |
| T-15 | Definir las reglas de construcción por tiles. | Están aprobados el tamaño base de 1 × 1 celda, los tamaños multibloque, la selección desde menú, la vista previa translúcida, el ajuste automático a la cuadrícula y la validación de espacio/celdas ocupadas. Falta concretar la orientación/rotación y las reglas específicas de colocación. | Haciendo |
| T-19 | Definir la navegación del Slime pequeño. | Se define cómo el Slime elige y sigue su ruta desde el spawn hasta el portal. Ya están aprobados su movimiento de tile en tile sin diagonales, su velocidad de 1 tile cada 2 segundos y la búsqueda automática de una ruta alternativa cuando un muro bloquee el camino. | Haciendo |

## Hecho

| ID | Tarea | Resultado |
|---|---|---|
| T-13 | Definir el comportamiento de ballestas y armas. | Se aprueba orientación fija, corredor recto de un tile de ancho, alcance de 7 tiles, selección del mob más cercano a la ballesta, 7 puntos de daño por disparo y cadencia de un disparo cada 3 segundos. |
| T-18 | Definir la vida del Slime pequeño inicial. | Slime pequeño inicial con 35 puntos de vida; necesita 5 impactos de la ballesta aprobada para ser eliminado. |
| D-01 | Revisar el estado inicial del repositorio y los recursos disponibles. | Repositorio ElFast-dev/Mob-Factory confirmado vacío, rama principal main; no se encontró un motor ni código existente. |
| D-02 | Crear el documento inicial de visión. | docs/GAME_VISION.md creado y verificado en GitHub. |
| D-03 | Crear la lista inicial de tareas. | docs/TASKS.md creado y verificado en GitHub. |
| T-01 | Definir la experiencia principal del jugador. | Visión definida: automatización + tower defense en islas flotantes, con portal, mobs, logística de ítems, fabricación, venta y expansión. |
| T-03 | Definir el bucle principal del juego. | Queda aprobada la secuencia de spawn, defensa automática, drops y almas, generación/distribución de maná, transporte de objetos, fabricación, venta y expansión. Los parámetros y balances se controlan en tareas específicas. |
| T-09 | Elegir las familias principales de defensa. | El director aprobó ballestas, trampas y obstáculos como los tres tipos de defensa del juego. |

## Reglas de mantenimiento

- No marcar tareas como Hecho sin verificar su criterio de aceptación.
- Dividir tareas grandes antes de comenzarlas.
- No empezar tareas que dependan de decisiones importantes todavía no tomadas.
- Añadir nuevas tareas cuando el director apruebe una característica.
- Registrar en el documento de visión las decisiones creativas y técnicas aprobadas.
- Mantener los documentos sincronizados con las decisiones del director.
