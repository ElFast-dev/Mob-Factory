# Documento de visión del juego

> Estado: visión inicial definida; algunos sistemas requieren decisiones adicionales.
> Última actualización: 19 de diciembre de 2026.

## 1. Identidad

- **Nombre de trabajo:** Mob Factory.
- **Concepto:** juego personal que combina automatización de fábricas y tower defense.
- **Ambientación:** fantasía medieval con magia y maná.
- **Fantasía principal:** construir y automatizar una red de islas flotantes, defender sus portales de oleadas de criaturas y aprovechar los recursos y almas que dejan para producir artículos.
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
- Cada isla mide **16 × 16 tiles** (16 × 16 metros), de acuerdo con la cuadrícula base de 1 × 1 metro.
- Las plataformas tienen un espacio intencionalmente reducido: deben permitir ubicar el spawn, el portal y espacio limitado para un pequeño laberinto defensivo o una línea básica de ensambladores. La distribución exige optimizar cada tile.
- La expansión no utiliza un único mapa gigante y continuo: las islas desbloqueables se conectan mediante puentes y permiten separar las zonas de combate y de producción.
- La primera isla contiene un **portal** y un **punto de aparición de mobs**, colocados en esquinas distintas: uno en una esquina superior y el otro en una esquina inferior.
- El primer enemigo del juego será un **Slime pequeño**, con **35 puntos de vida** y una velocidad de desplazamiento de **1 tile cada 2 segundos**.
- El Slime se mueve siguiendo la cuadrícula, avanzando de un tile a otro sin desplazarse en diagonal.
- El Slime elegirá y seguirá el **camino más corto disponible hacia el portal**, calculado sobre la cuadrícula y sin movimientos diagonales.
- Si un muro u otro obstáculo bloquea su ruta, el Slime buscará automáticamente el camino alternativo más corto disponible para continuar hacia el portal.
- Los mobs aparecen en su punto de spawn e intentan llegar al portal.
- Las islas que todavía no se han comprado permanecen ocultas.
- Al comprar una isla, esta aparece y queda conectada mediante un puente con las islas vecinas.
- Cada isla puede tener un tipo de mob propio. Puede haber islas de slimes y otras islas con criaturas diferentes; también se contempla que más de una isla comparta el mismo tipo de mob.

## 4. Bucle principal de juego

1. Los mobs aparecen en el spawn de una isla y avanzan hacia el portal. El Slime pequeño inicial se desplaza a razón de **1 tile cada 2 segundos**, siguiendo la cuadrícula de tile en tile y sin movimientos diagonales. Elige y sigue el camino más corto disponible; si un obstáculo lo bloquea, busca la ruta alternativa más corta.
2. El jugador coloca **ballestas, trampas y obstáculos** para defender la isla y evitar que los mobs alcancen el portal.
3. El combate de las armas es automático: detectan mobs dentro de su rango de visión y disparan sin que el jugador tenga que apuntar manualmente. Siguen atacando mientras el mob permanezca dentro de su visión y dejan de hacerlo cuando sale de ella o es eliminado.
4. Cuando un mob es eliminado, suelta un tipo de ítem. Además, su alma puede ser absorbida por un generador de maná si la eliminación ocurre dentro de su área de efecto.
5. El jugador utiliza cintas transportadoras para llevar los ítems hasta el portal.
6. Cuando un objeto llega al portal, su comportamiento depende de su categoría:
   - Los objetos **no vendibles** se envían al inventario.
   - Los objetos **vendibles** se venden automáticamente y generan dinero.
7. Los generadores convierten las almas absorbidas en maná. El maná se distribuye como una red de energía mediante postes y puede almacenarse en baterías.
8. Las máquinas consumen maná para funcionar y fabricar objetos.
9. El dinero obtenido permite comprar nuevas islas, ampliar la red y acceder a otros tipos de mobs y recursos.

El portal tiene dos funciones distintas: es el destino que los mobs intentan alcanzar y también el punto de entrega de los objetos transportados.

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
- Muros y otros obstáculos.
- Ballestas, trampas y otros elementos de defensa.
- Postes, generadores y baterías de maná.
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

## 7. Maná y red de energía

El maná funciona como la electricidad en la vida real: es la energía que alimenta las máquinas y otros dispositivos de la isla.

### Generación mediante almas

- Los mobs eliminados pueden dejar un alma además del ítem que sueltan.
- El **generador de maná** tiene un área de efecto.
- Si un mob es eliminado dentro del área del generador, este absorbe su alma y la convierte en maná.
- El generador produce maná a partir de las almas absorbidas.
- El radio exacto del área de efecto, la cantidad de maná por alma y el tratamiento de varias almas quedan pendientes de balance.

### Distribución y almacenamiento

- La distribución utiliza un **sistema combinado**: los postes de maná deben formar una red conectada y, además, cada poste proporciona un área de cobertura desde la que puede suministrar energía a máquinas y dispositivos cercanos.
- Los postes conectados transmiten el maná desde los generadores y las baterías hacia el resto de la red.
- Para recibir energía, una máquina debe estar dentro del área de cobertura de un poste conectado a la red.
- Las **baterías de maná** almacenan energía para utilizarla después y se integran en la red para cargar o suministrar maná.
- Las máquinas y otros dispositivos que necesiten energía deben recibir maná para funcionar.
- El alcance de conexión entre postes, el radio de cobertura de cada poste, la capacidad de baterías, las pérdidas y las reglas de prioridad todavía están pendientes.

### Consumo

- Las máquinas de fabricación utilizan maná como energía.
- El consumo por segundo o por ciclo, y el comportamiento de una máquina sin suministro, todavía están por definir.

## 8. Defensa y combate automático

### Reglas aprobadas

- Las defensas aprobadas son **ballestas, trampas y obstáculos**.
- El combate de las armas es automático; el jugador construye y posiciona las defensas, pero no necesita apuntar manualmente a cada mob.
- Las armas tienen un rango o área de visión.
- Cuando un mob entra en la visión de un arma, esta comienza a disparar automáticamente.
- El arma continúa atacando mientras el objetivo permanezca dentro de su visión; deja de disparar si el mob sale de ella o es eliminado.
- Cada ballesta tiene una **orientación fija que se elige al colocarla**.
- Una vez colocada, la ballesta no gira, no cambia automáticamente de dirección ni busca otros tiles: mantiene su orientación y corredor de visión hasta que el jugador la mueva o la vuelva a colocar.
- La ballesta vigila un **corredor de visión recto de exactamente un tile de ancho** hacia delante, en la dirección elegida, con un **alcance máximo de 7 tiles**.
- Cuando un mob entra en ese corredor y está dentro del alcance, la ballesta lo detecta y dispara automáticamente.
- La ballesta continúa atacando mientras el mob permanezca dentro del corredor y del alcance; deja de disparar cuando el mob sale de la zona de visión o es eliminado.
- Si hay varios mobs dentro del corredor y alcance, la ballesta selecciona como objetivo al **mob más cercano a la propia ballesta**.
- Cada disparo de la ballesta causa **7 puntos de daño**.
- La ballesta realiza **un disparo cada 3 segundos**.

### Pendiente de diseño

- Comportamiento de los proyectiles.
- Cómo funcionan las trampas, cuándo se activan y si se consumen o recargan.
- Reglas de colocación de obstáculos y su efecto sobre el recorrido de los mobs.
- Si otras armas futuras tendrán patrones de visión diferentes.
- Reglas de ocupación de tiles, rotación, validación y vista previa de construcción.

## 9. Construcción por tiles y presentación

- Todo el mundo utiliza una cuadrícula uniforme de celdas base de **1 × 1 metro**.
- La mayoría de los elementos básicos ocupan exactamente **una celda (1 × 1)**. Ejemplos: cintas transportadoras, muros y ballestas.
- Algunas estructuras grandes utilizan un sistema **multibloque**: su tamaño se define en unidades de cuadrícula y ocupan varias celdas contiguas. Ejemplos de dimensiones posibles: **2 × 2**, **3 × 3** y **2 × 4** celdas.
- Las fábricas complejas, los puentes y ciertos generadores son ejemplos de estructuras que pueden tener tamaños multibloque definidos.
- El tamaño de cada estructura será explícito para que el sistema de construcción pueda reservar y validar todas las celdas que ocupa. Las dimensiones finales de cada edificio se definirán en su diseño correspondiente.
- **Flujo de construcción táctil aprobado:**
  1. El jugador selecciona una construcción desde un menú.
  2. Aparece sobre la isla una vista previa translúcida de la construcción.
  3. Al tocar la ubicación deseada, la construcción se ajusta automáticamente a la cuadrícula.
  4. El juego valida que todas las celdas que ocupará estén disponibles y que haya espacio suficiente.
  5. Si la ubicación no es válida, la construcción no se puede colocar.
  6. En estructuras multibloque, la vista previa muestra todas las celdas que ocupará la estructura.
- La cuadrícula no debe estar visible permanentemente durante el juego normal. Se muestra como ayuda visual durante la construcción o colocación.
- El juego está pensado para Android, con presentación 2.5D, vista cenital y pixel art.
- La orientación y rotación de estructuras multibloque, además de reglas específicas de colocación, todavía están por diseñar.

## 10. Enfoque del primer prototipo

Recomendación: empezar con **una única isla de slime** y validar los sistemas esenciales en iteraciones pequeñas. El enemigo inicial será un **Slime pequeño**; su vida, velocidad y reglas de navegación ya están definidas.

El primer prototipo debería permitir:
1. Ver aparecer un Slime pequeño en el spawn, comprobar que se desplaza de tile en tile, sin diagonales y a razón de 1 tile cada 2 segundos por el camino más corto disponible hacia el portal; colocar un muro u obstáculo que bloquee la ruta y verificar que busca la ruta alternativa más corta.
2. Colocar una ballesta en la cuadrícula y comprobar su combate automático: detectar mobs en un corredor de un tile de ancho y hasta 7 tiles hacia delante, disparar en línea recta causando 7 puntos de daño cada 3 segundos y dejar de atacar cuando el mob sale del rango o es eliminado. Verificar que el Slime pequeño de 35 puntos de vida cae tras 5 impactos.
3. Comprobar que una trampa y un obstáculo interactúan con los mobs según sus reglas, una vez diseñadas.
4. Verificar que el portal pierde vida si el slime consigue entrar y que llegar a cero causa la derrota.
5. Eliminar un slime dentro del área de efecto de un generador y comprobar que este absorbe su alma y genera maná.
6. Distribuir ese maná mediante un poste y almacenarlo en una batería.
7. Usar el maná para alimentar una máquina sencilla.
8. Recoger el objeto que deja el slime y transportarlo con una cinta hasta el portal.
9. Comprobar que el objeto no vendible entra al inventario.

En una iteración posterior se añadirá un producto vendible y se comprobará que el portal lo vende automáticamente. La compra y aparición de nuevas islas se deja para después de validar el ciclo básico.

No se desarrollarán todavía muchas islas, numerosas recetas, progresión extensa ni contenido decorativo.

## 11. Decisiones aprobadas y pendientes

### Aprobadas

- Juego personal, sin objetivos comerciales.
- Automatización + tower defense.
- Ambientación de fantasía medieval con magia y maná.
- Plataforma Android.
- Presentación 2.5D, vista cenital y pixel art.
- Cuadrícula uniforme de celdas base de 1 × 1 metro, visible al construir o colocar elementos.
- La mayoría de los elementos básicos ocupan una celda; ciertas estructuras grandes usan tamaños multibloque definidos en unidades de cuadrícula, por ejemplo 2 × 2, 3 × 3 o 2 × 4 celdas.
- El jugador selecciona una construcción desde un menú y obtiene una vista previa translúcida sobre la isla. Al tocar el lugar deseado, la pieza se ajusta automáticamente a la cuadrícula.
- El sistema valida el espacio y todas las celdas que ocupará la construcción. Si la ubicación no es válida o no hay espacio suficiente, no permite colocarla.
- La vista previa de una estructura multibloque muestra claramente todas las celdas que ocupará.
- Mundo compuesto por islas flotantes.
- La isla inicial tiene un spawn de mobs y un portal en esquinas distintas.
- Los mobs intentan llegar al portal; cada entrada daña su vida y llegar a cero derrota al jugador.
- Al morir, cada mob suelta un tipo de ítem.
- Las cintas transportadoras pueden llevar ítems hasta el portal.
- El portal envía objetos no vendibles al inventario y vende automáticamente los vendibles.
- Los objetos no vendibles pueden fabricarse manualmente o con automatización en la isla.
- Los objetos vendibles solo se fabrican en la isla, no manualmente.
- El maná es la energía del juego, equivalente a la electricidad en la vida real.
- Un generador absorbe las almas de mobs eliminados dentro de su área de efecto y las convierte en maná.
- Los postes forman una red conectada y cada uno tiene un área de cobertura para suministrar maná a máquinas cercanas.
- Una máquina debe estar dentro del área de cobertura de un poste conectado a la red para recibir energía.
- Las baterías almacenan maná y se integran en la red para cargar o suministrar energía.
- Las máquinas consumen maná para funcionar.
- El combate de las armas es automático y depende de sus rangos de visión.
- Cada ballesta tiene orientación fija elegida al colocarla y un corredor de visión recto de exactamente un tile de ancho hacia delante, con un alcance máximo de 7 tiles. No gira ni busca otros tiles: mantiene la orientación hasta que el jugador la mueva. Detecta y ataca automáticamente a mobs dentro del corredor y alcance; si hay varios, prioriza al más cercano a la ballesta.
- Las defensas elegidas son ballestas, trampas y obstáculos.
- El dinero de las ventas sirve para comprar islas.
- Las islas no compradas permanecen ocultas; al comprarlas aparecen y se conectan mediante puentes.
- Las islas pueden tener diferentes tipos de mobs o compartirlos.
- El primer enemigo del juego será un Slime pequeño, con 35 puntos de vida y una velocidad de desplazamiento de 1 tile cada 2 segundos.
- Se mueve de tile en tile siguiendo la cuadrícula y no puede desplazarse en diagonal.
- Elige y sigue el camino más corto disponible hacia el portal; si un muro u otro obstáculo bloquea la ruta, busca automáticamente el camino alternativo más corto.
- Cada isla tiene dimensiones de 16 × 16 tiles (16 × 16 metros); su espacio reducido obliga a optimizar la distribución de defensas y producción. Las islas conectadas por puentes permiten organizar zonas de combate y de producción separadas.

### Pendientes

- Valores de vida del portal y daño de los mobs.
- Cantidades y reglas exactas de drops.
- Balance del generador: área, maná por alma y producción.
- Red de maná: alcance de conexión entre postes, radio de cobertura, almacenamiento de baterías, pérdidas y reglas de distribución.
- Consumo de maná de máquinas y comportamiento sin energía.
- Comportamiento de los proyectiles de las ballestas.
- Funcionamiento y balance de trampas y obstáculos.
- Controles táctiles generales e interfaz para Android, más allá del flujo de construcción ya aprobado.
- Máquinas, recetas y cadenas de producción.
- Inventario y reglas de transferencia de objetos.
- Dimensiones específicas de cada estructura multibloque, orientación, rotación y reglas de colocación/validación de celdas.
- Precios, orden y condiciones de compra de islas.
- Motor, lenguaje y arquitectura técnica.

## 12. Registro de cambios

| Fecha | Cambio |
|---|---|
| 2026-12-19 | Creación del documento inicial con los principios del proyecto. |
| 2026-12-19 | Se incorpora la visión de automatización + tower defense, las islas flotantes, el portal, los mobs, las categorías de objetos, la economía y la expansión. |
| 2026-12-19 | Se aprueban ballestas, trampas y obstáculos como defensas. |
| 2026-12-19 | Se define fantasía medieval con maná, Android, 2.5D cenital, pixel art y tiles de 1 × 1 metro visibles durante la construcción. |
| 2026-12-19 | Se define el maná como red de energía: almas de mobs eliminados convertidas por generadores dentro de su área de efecto, distribución con postes y almacenamiento con baterías. |
| 2026-12-19 | Se aprueba el combate automático por rangos de visión; las ballestas disparan en línea recta y mantienen el ataque mientras el mob siga a la vista. |
| 2026-12-19 | Se aprueba la distribución de maná combinada: postes conectados entre sí y con un radio de cobertura para alimentar máquinas cercanas. |
| 2026-12-19 | Se define la construcción sobre una cuadrícula uniforme de 1 × 1 metro: elementos básicos de una celda y estructuras grandes con tamaños multibloque definidos en unidades de cuadrícula. |
| 2026-12-19 | Se aprueba el flujo táctil de construcción: selección desde menú, vista previa translúcida, ajuste automático a la cuadrícula, validación de espacio y visualización de todas las celdas multibloque. |
| 2026-12-19 | Se define la ballesta con orientación elegida al colocarla y un corredor de visión recto hacia delante; dispara automáticamente mientras el mob esté dentro de su alcance y visión. |
| 2026-12-19 | Se aprueba que la ballesta priorice al mob más cercano y mantenga su orientación fija hasta que el jugador la mueva. |
| 2026-12-19 | Se aprueba la distribución combinada del maná: postes conectados entre sí, con áreas de cobertura para alimentar máquinas cercanas; las baterías se integran en la red. |
| 2026-12-19 | Se aprueba que el corredor de visión de cada ballesta tenga exactamente un tile de ancho; solo detecta mobs dentro de esa línea. |
| 2026-12-19 | Se define que cada isla mida 16 × 16 tiles (16 × 16 metros), con espacio intencionalmente limitado y expansión mediante puentes para separar zonas de combate y producción. |
| 2026-12-19 | Se aprueba un alcance máximo de 7 tiles hacia delante para cada ballesta. |
| 2026-12-19 | Se define que el primer enemigo será un Slime pequeño; su vida queda pendiente y servirá como referencia para balancear el daño de las ballestas. |
| 2026-12-19 | Se aprueban 35 puntos de vida para el Slime pequeño inicial y 7 puntos de daño por disparo para la ballesta, con un disparo cada 3 segundos; el Slime requiere 5 impactos para ser eliminado. |
| 2026-12-19 | Se aprueba que el Slime pequeño inicial se desplace a una velocidad de 1 tile cada 2 segundos; queda pendiente definir cómo elige y sigue su ruta y cómo reacciona ante obstáculos. |
| 2026-12-19 | Se aprueba que el Slime pequeño busque automáticamente un camino alternativo hacia el portal cuando un muro bloquee su ruta. |
| 2026-12-19 | Se aprueba que el Slime se desplace siguiendo la cuadrícula, de tile en tile y sin movimientos diagonales. |
| 2026-12-19 | Se aprueba que el Slime elija y siga el camino más corto disponible hacia el portal, evitando obstáculos y recalculando la ruta alternativa más corta cuando el recorrido quede bloqueado. |
