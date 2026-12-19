# Documento de visión del juego

> Estado: visión inicial definida; algunos sistemas requieren decisiones adicionales.
> Última actualización: 19 de diciembre de 2026.

## 1. Identidad

- **Nombre de trabajo:** Mob Factory.
- **Concepto:** juego personal que combina automatización de fábricas y tower defense.
- **Ambientación:** fantasía medieval con magia y maná.
- **Fantasía principal:** construir y automatizar una red de islas flotantes, defender sus portales de oleadas de criaturas y aprovechar los recursos que dejan para producir y vender artículos.
- **Plataforma objetivo:** Android.
- **Presentación:** 2.5D, vista cenital y pixel art.
- **Construcción:** mundo organizado en tiles de 1 × 1 metro. La cuadrícula no permanece visible todo el tiempo; se muestra al construir o colocar elementos, por ejemplo cintas transportadoras.
- **Controles:** pendientes de definir en detalle para pantalla táctil.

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
2. El jugador coloca **ballestas, trampas y obstáculos** para defender la isla y evitar que los mobs alcancen el portal.
3. Cuando un mob es eliminado, suelta un tipo de ítem. La cantidad exacta y las variaciones de drops quedan pendientes.
4. El jugador puede utilizar cintas transportadoras para llevar los ítems hasta el portal.
5. Cuando un objeto llega al portal, su comportamiento depende de su categoría:
   - Los objetos **no vendibles** se envían al inventario.
   - Los objetos **vendibles** se venden automáticamente y generan dinero.
6. El maná alimenta las máquinas que fabrican objetos y funciona como una forma de energía para la automatización.
7. El dinero obtenido permite comprar nuevas islas, ampliar la red y acceder a otros tipos de mobs y recursos.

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
- Pueden fabricarse manualmente por el jugador o mediante automatización en la isla.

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

## 7. Maná y automatización

### Definido
- El maná es una forma de energía del juego.
- Se utiliza para hacer funcionar máquinas, por ejemplo las que fabrican objetos.
- Las cintas transportadoras permiten mover objetos hacia el portal.
- La automatización de la isla puede fabricar objetos no vendibles y objetos vendibles; los vendibles solo se fabrican en la isla.

### Pendiente de diseño
- Cómo se obtiene o genera el maná.
- Si el maná se almacena, y cómo se distribuye a las máquinas.
- Si las máquinas consumen maná continuamente, por ciclo o de otra forma.
- Qué ocurre cuando una máquina se queda sin maná.
- Máquinas, recetas, velocidades y reglas de distribución de objetos.

## 8. Defensa y construcción por tiles

### Definido
- Las defensas aprobadas para el juego son **ballestas, trampas y obstáculos**.
- Las construcciones se colocan sobre una cuadrícula lógica de tiles de **1 × 1 metro**.
- La cuadrícula no debe estar visible permanentemente durante el juego normal. Se muestra como ayuda visual al construir o colocar objetos, por ejemplo una cinta transportadora.

### Pendiente de diseño
- Si las ballestas disparan automáticamente, requieren apuntado manual u otra forma de activación.
- Alcance, daño, cadencia, munición y coste de las ballestas.
- Tipos y efectos de las trampas.
- Reglas de colocación de obstáculos y su efecto sobre el recorrido de los mobs.
- Si todas las construcciones ocupan un tile o pueden usar varias celdas.
- Reglas de rotación, validación y vista previa al colocar construcciones con controles táctiles.

## 9. Presentación y plataforma

- **Plataforma objetivo:** Android.
- **Estilo visual:** pixel art.
- **Dimensión visual:** 2.5D.
- **Cámara:** vista cenital.
- **Escala de construcción:** cada tile representa 1 × 1 metro.
- **Visualización de la cuadrícula:** aparece durante la construcción o colocación, no como una superposición permanente.
- **Interfaz y controles táctiles:** pendientes de diseñar.

## 10. Enfoque del primer prototipo

Recomendación: empezar con **una única isla de slime** y validar el ciclo esencial antes de crear expansión y variedad de contenido.

El prototipo inicial debería permitir:
1. Ver aparecer un slime en el spawn y avanzar hacia el portal.
2. Construir y probar una ballesta, una trampa y un obstáculo, implementándolos progresivamente si hace falta.
3. Verificar que el portal pierde vida si el slime consigue entrar y que llegar a cero causa la derrota.
4. Recoger el objeto que deja el slime y transportarlo con una cinta hasta el portal.
5. Comprobar que el objeto no vendible entra al inventario.
6. Probar una máquina que consuma maná para fabricar un producto; el comportamiento exacto se diseñará antes de implementarla.
7. Mostrar la cuadrícula de 1 × 1 metro durante la colocación de construcciones.

En una iteración posterior se añadirá un producto vendible y se comprobará que el portal lo vende automáticamente. La compra y aparición de nuevas islas se deja para después de validar el ciclo básico.

No se desarrollarán todavía muchas islas, numerosas recetas, progresión extensa ni contenido decorativo.

## 11. Decisiones aprobadas y pendientes

### Aprobadas
- Juego personal, sin objetivos comerciales.
- Combinación de automatización y tower defense.
- Ambientación de fantasía medieval con maná.
- Plataforma objetivo Android.
- Presentación 2.5D, vista cenital y pixel art.
- Cuadrícula lógica de tiles de 1 × 1 metro, visible al construir o colocar elementos.
- Mundo compuesto por islas flotantes.
- La isla inicial tiene un spawn de mobs y un portal en esquinas distintas.
- Los mobs intentan llegar al portal; cada entrada daña su vida y llegar a cero derrota al jugador.
- Al morir, cada mob suelta un tipo de ítem.
- Las cintas transportadoras pueden llevar ítems hasta el portal.
- El portal envía objetos no vendibles al inventario y vende automáticamente los vendibles.
- Los objetos no vendibles pueden fabricarse manualmente o con automatización en la isla.
- Los objetos vendibles solo se fabrican en la isla, no manualmente.
- El maná funciona como energía para las máquinas de producción.
- El dinero de las ventas sirve para comprar islas.
- Las islas no compradas permanecen ocultas; al comprarlas aparecen y se conectan mediante puentes.
- Las islas pueden tener diferentes tipos de mobs o compartirlos.
- Las defensas elegidas son **ballestas, trampas y obstáculos**.

### Pendientes
- Funcionamiento, alcance, daño y equilibrio de ballestas, trampas y obstáculos.
- Obtención, almacenamiento, distribución y consumo del maná.
- Controles táctiles e interfaz para Android.
- Valores de vida del portal y daño de los mobs.
- Cantidades y reglas exactas de drops.
- Máquinas, recetas y cadenas de producción.
- Inventario y reglas de transferencia de objetos.
- Reglas completas de construcción y ocupación de tiles.
- Precios, orden y condiciones de compra de islas.
- Motor, lenguaje y arquitectura técnica.

## 12. Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-19 | Creación del documento inicial con los principios del proyecto. |
| 2026-12-19 | Se incorpora la visión de automatización + tower defense, las islas flotantes, el portal, los mobs, las categorías de objetos, la economía y la expansión. |
| 2026-12-19 | Se aprueban ballestas, trampas y obstáculos como defensas. |
| 2026-12-19 | Se define fantasía medieval con maná, Android, 2.5D cenital, pixel art y tiles de 1 × 1 metro visibles durante la construcción. |
