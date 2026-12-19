# Lista de tareas — Mob Factory

> Estados permitidos: **Por hacer**, **Haciendo** y **Hecho**.
> Una tarea solo pasa a Hecho cuando cumple su criterio de aceptación.
> Última actualización: 19 de diciembre de 2026.

## Por hacer

| ID | Tarea | Criterio de aceptación | Estado |
|---|---|---|---|
| T-02 | Definir el formato del juego. | Quedan decididos perspectiva, plataforma objetivo y controles principales. | Por hacer |
| T-04 | Seleccionar el motor y la tecnología. | Se aprueba una opción adecuada a la experiencia y plataforma; un proyecto vacío abre y ejecuta correctamente. | Por hacer |
| T-05 | Diseñar el primer prototipo. | Hay una escena objetivo, controles, mecánica central y criterios de aceptación verificables. | Por hacer |
| T-06 | Preparar la estructura base del proyecto. | El repositorio contiene una estructura mínima documentada y los archivos necesarios para abrir el proyecto en el motor elegido. | Por hacer |
| T-07 | Implementar el primer prototipo jugable. | El jugador puede completar y repetir el bucle principal, y se cumplen los criterios aprobados en T-05. | Por hacer |
| T-08 | Realizar la primera prueba personal. | El director puede ejecutar el prototipo, probar los controles y registrar observaciones y errores reproducibles. | Por hacer |
| T-09 | Definir el sistema de defensa contra mobs. | Quedan aprobados los medios de defensa iniciales y se describe cómo detienen o eliminan mobs antes de que entren al portal. | Por hacer |
| T-10 | Definir las reglas de daño y derrota del portal. | Se deciden la vida inicial del portal, el daño por mob y el comportamiento exacto al llegar a cero. | Por hacer |
| T-11 | Definir el primer flujo de producción. | Se documenta un recurso inicial, una receta sencilla y cómo una máquina fabrica un objeto vendible para probar la venta automática. | Por hacer |
| T-12 | Diseñar la expansión de islas. | Se define cómo se compran, aparecen y conectan las primeras islas, sin mostrar las que siguen bloqueadas. | Por hacer |

## Haciendo

| ID | Tarea | Criterio de aceptación | Estado |
|---|---|---|---|
| T-03 | Cerrar el bucle principal de juego. | Queda documentada y aprobada la secuencia completa desde el spawn, defensa y drop hasta la logística, producción, venta y expansión. La decisión sobre cómo defender la isla sigue pendiente. | Haciendo |

## Hecho

| ID | Tarea | Resultado |
|---|---|---|
| D-01 | Revisar el estado inicial del repositorio y los recursos disponibles. | Repositorio ElFast-dev/Mob-Factory confirmado vacío, rama principal main; no se encontró un motor ni código existente. |
| D-02 | Crear el documento inicial de visión. | docs/GAME_VISION.md creado y verificado en GitHub. |
| D-03 | Crear la lista inicial de tareas. | docs/TASKS.md creado y verificado en GitHub. |
| T-01 | Definir la experiencia principal del jugador. | Visión inicial definida: juego personal de automatización + tower defense en islas flotantes, con portal, mobs, logística de ítems, fabricación, venta y expansión. |

## Reglas de mantenimiento

- No marcar tareas como Hecho sin verificar su criterio de aceptación.
- Dividir tareas grandes antes de comenzarlas.
- No empezar tareas que dependan de decisiones importantes todavía no tomadas.
- Añadir nuevas tareas cuando el director apruebe una característica.
- Registrar en el documento de visión las decisiones creativas y técnicas aprobadas.
- Mantener los documentos sincronizados con las decisiones del director.
