# Lista de tareas — Mob Factory

> Los estados válidos son **Por hacer**, **Haciendo** y **Hecho**.
> Una tarea solo pasa a Hecho cuando cumple su criterio de aceptación.
> Última actualización: 19 de diciembre de 2026.

## Por hacer

| ID | Tarea | Criterio de aceptación | Estado |
|---|---|---|---|
| T-01 | Definir la experiencia principal del jugador. | El director describe qué hace el jugador habitualmente, qué intenta conseguir y qué hace atractiva esa experiencia. | Por hacer |
| T-02 | Definir el formato del juego. | Quedan decididos género, perspectiva, modo de juego y plataforma objetivo. | Por hacer |
| T-03 | Definir el bucle principal. | Existe una secuencia concreta de acciones del jugador, respuestas del juego y resultado que se puede repetir. | Por hacer |
| T-04 | Seleccionar el motor y la tecnología. | Se aprueba una opción adecuada a la experiencia y plataforma; un proyecto vacío abre y ejecuta correctamente. | Por hacer |
| T-05 | Diseñar el primer prototipo. | Hay una escena objetivo, controles, mecánica central y criterios de aceptación verificables. | Por hacer |
| T-06 | Preparar la estructura base del proyecto. | El repositorio contiene una estructura mínima documentada y los archivos necesarios para abrir el proyecto en el motor elegido. | Por hacer |
| T-07 | Implementar el primer prototipo jugable. | El jugador puede completar y repetir el bucle principal, y se cumplen los criterios aprobados en T-05. | Por hacer |
| T-08 | Realizar la primera prueba personal. | El director puede ejecutar el prototipo, probar los controles y registrar observaciones y errores reproducibles. | Por hacer |

## Haciendo

Actualmente no hay tareas en curso.

## Hecho

| ID | Tarea | Resultado |
|---|---|---|
| D-01 | Revisar el estado inicial del repositorio y los recursos disponibles. | Repositorio ElFast-dev/Mob-Factory confirmado vacío, rama principal main; no se encontró un motor ni código existente. |
| D-02 | Crear el documento inicial de visión. | docs/GAME_VISION.md registra los principios aprobados y deja sin asumir las decisiones creativas y técnicas. |
| D-03 | Crear la lista inicial de tareas. | Este documento establece tareas pequeñas con criterios de aceptación y tres estados. |

## Reglas de mantenimiento

- No marcar tareas como Hecho sin verificar su criterio de aceptación.
- Dividir tareas grandes antes de comenzarlas.
- No empezar tareas que dependan de decisiones importantes todavía pendientes.
- Añadir nuevas tareas cuando el director apruebe una característica.
- Registrar en el documento de visión las decisiones creativas y técnicas aprobadas.
