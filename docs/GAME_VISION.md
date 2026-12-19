# Documento de visión del juego

> Estado: visión inicial definida; algunos sistemas requieren decisiones adicionales.
> Última actualización: 19 de diciembre de 2026.

## 1. Identidad

- **Nombre de trabajo:** Mob Factory.
- **Concepto:** juego personal que combina automatización de fábricas y defensa de torres (tower defense).
- **Fantasía principal:** construir y automatizar una red de islas flotantes, defender sus portales de oleadas de criaturas y aprovechar los recursos que dejan para producir y vender artículos.
- **Género:** automatización + tower defense.
- **Perspectiva, plataforma y controles:** pendientes de definir.

## 2. Objetivo y principios aprobados

Crear un videojuego exclusivamente para uso personal, priorizando la experiencia que desea el director.

- No se desarrollará con objetivos comerciales, publicitarios ni de publicación.
- No se añadirán monetización, multijugador, cuentas, servidores ni funciones sociales salvo petición expresa.
- La visión creativa y las decisiones de alcance corresponden al director.
- Se priorizará una experiencia funcional antes que el contenido decorativo.
- No se implementarán características importantes sin aprobación.
- El ritmo de desarrollo dependerá de la calidad de la experiencia, no de una fecha de lanzamiento.

## 3. Mundo y estructura de las islas

- El mundo está formado por **islas flotantes**.
- La primera isla contiene un **portal** y un **punto de aparición de mobs**, colocados en esquinas distintas: uno en una esquina superior y el otro en una esquina inferior.
- Los mobs aparecen en su punto de spawn e intentan llegar al portal.
- Las islas que todavía no se han comprado permanecen ocultas.
- Al comprar una isla, esta aparece y queda conectada mediante un puente con las islas vecinas.
- Cada isla puede tener un tipo de mob propio. Puede haber islas de slimes y otras islas con criaturas diferentes; también se contempla que más de una isla comparta el mismo tipo de mob.

## 4. Bucle principal de juego

1. Los mobs aparecen en el spawn de una isla y avanzan hacia el portal.
2. El jugador construye defensas y sistemas de automatización para gestionar la isla y evitar que los mobs alcancen el portal. La defensa combina **torretas, trampas y obstáculos**.
3. Cuando un mob es eliminado, suelta un tipo de ítem. La cantidad exacta y las variaciones de drops quedan pendientes.
4. El jugador puede utilizar cintas transportadoras para llevar los ítems hasta el portal.
5. Cuando un objeto llega al portal, su comportamiento depende de su categoría:
   - Los objetos **no vendibles** se envían al inventario.
   - Los objetos **vendibles** se venden automáticamente y generan dinero.
6. El dinero obtenido permite comprar nuevas islas, ampliar la red y acceder a otros tipos de mobs y recursos.

El portal tiene, por tanto, dos funciones distintas: es el destino que los mobs intentan alcanzar y también el punto de entrega de los objetos transportados.

## 5. Portal y condición de derrota

- El portal tiene una cantidad de vida.
- Cada mob que consigue entrar en el portal le quita vida.
- Cuando la vida del portal llega a cero, el jugador pierde.
- El daño exacto por mob, la vida inicial del portal y las posibles mejoras de este sistema todavía no están definidos.

## 6. Objetos, inventario y economía

Hay dos categorías de objetos:

### Objetos no vendibles

Ejemplos:
- Ítems que sueltan los mobs.
- Cintas transportadoras.
- Muros.
- Otros elementos de construcción y automatización.

Reglas:
- No se venden al llegar al portal.
- Cuando se entregan al portal, pasan al inventario.
- Pueden fabricarse manualmente por el jugador o mediante automatización en la isla. Se interpreta que la palabra «autorización» de la descripción inicial se refiere a «automatización».

### Objetos vendibles

Ejemplos:
- Espadas.
- Escudos.
- Otros productos fabricados.

Reglas:
- Solo pueden fabricarse dentro de la isla; el jugador no puede fabricarlos manualmente.
- Cuando llegan al portal, se venden automáticamente y generan dinero.
- Las máquinas, recetas y cadenas de fabricación concretas todavía están por diseñar.

### Dinero y expansión

- El dinero procede de la venta automática de objetos vendibles.
- Se utiliza para comprar nuevas islas.
- Las islas compradas aparecen conectadas por puentes; las no compradas permanecen ocultas.

## 7. Automatización y defensa

### Definido
- Las cintas transportadoras permiten mover objetos hacia el portal.
- La automatización de la isla puede fabricar objetos no vendibles.
- La defensa de las islas combina tres familias de construcciones:
  - **Torretas:** estructuras defensivas que atacan a los mobs.
  - **Trampas:** dispositivos defensivos que afectan a los mobs cuando interactúan con ellas.
  - **Obstáculos:** construcciones que bloquean o condicionan el avance y el recorrido de los mobs.
- La isla combinará producción automatizada con defensa frente a mobs.

### Pendiente de diseño
- Tipos, costes, alcance, daño y cadencia de las torretas.
- Tipos y efectos de las trampas.
- Reglas de colocación de obstáculos y su efecto sobre el recorrido de los mobs.
- Cómo se determina el camino de los mobs cuando el jugador modifica el terreno con construcciones.
- Máquinas, recetas, velocidades y reglas de distribución de objetos.
- Cómo se desbloquean y conectan las islas dentro de la red.

## 8. Enfoque del primer prototipo

Recomendación: empezar con **una única isla de slime** y validar el ciclo esencial antes de crear expansión y variedad de contenido.

El prototipo inicial debería permitir:
1. Ver aparecer un slime en el spawn y avanzar hacia el portal.
2. Construir y probar al menos una defensa representativa del sistema aprobado: torreta, trampa u obstáculo. Las otras familias se incorporarán al prototipo de defensa en iteraciones pequeñas.
3. Verificar que el portal pierde vida si el slime consigue entrar y que llegar a cero causa la derrota.
4. Recoger el objeto que deja el slime y transportarlo con una cinta hasta el portal.
5. Comprobar que el objeto no vendible entra al inventario.

En una iteración posterior del prototipo se puede añadir una máquina sencilla que fabrique un objeto vendible y comprobar que el portal lo vende automáticamente. La compra y aparición de nuevas islas se deja para después de validar el ciclo básico.

No se desarrollarán todavía muchas islas, numerosas recetas, progresión extensa ni contenido decorativo.

## 9. Decisiones aprobadas y pendientes

### Aprobadas
- Juego personal, sin objetivos comerciales.
- Combinación de automatización y tower defense.
- Mundo compuesto por islas flotantes.
- La isla inicial tiene un spawn de mobs y un portal en esquinas distintas.
- Los mobs intentan llegar al portal; cada entrada daña su vida y llegar a cero derrota al jugador.
- Al morir, cada mob suelta un tipo de ítem.
- Las cintas transportadoras pueden llevar ítems hasta el portal.
- El portal envía objetos no vendibles al inventario y vende automáticamente los vendibles.
- Los objetos no vendibles pueden fabricarse manualmente o con automatización en la isla.
- Los objetos vendibles solo se fabrican en la isla, no manualmente.
- El dinero de las ventas sirve para comprar islas.
- Las islas no compradas permanecen ocultas; al comprarlas aparecen y se conectan mediante puentes.
- Las islas pueden tener diferentes tipos de mobs o compartirlos.
- La defensa combina **torretas, trampas y obstáculos**.

### Pendientes
- Características, comportamiento y equilibrio de cada tipo de torreta, trampa y obstáculo.
- Perspectiva, plataforma y controles.
- Valores de vida del portal y daño de los mobs.
- Cantidades y reglas exactas de drops.
- Máquinas, recetas y cadenas de producción.
- Inventario y reglas de transferencia de objetos.
- Precios, orden y condiciones de compra de islas.
- Motor, lenguaje y arquitectura técnica.

## 10. Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-19 | Creación del documento inicial con los principios del proyecto. |
| 2026-12-19 | Se incorpora la visión de automatización + tower defense, las islas flotantes, el portal, los mobs, las categorías de objetos, la economía y la expansión. |
| 2026-12-19 | Se aprueba que la defensa combine torretas, trampas y obstáculos. Se actualizan el bucle principal, el diseño de defensas y los criterios del primer prototipo. |
