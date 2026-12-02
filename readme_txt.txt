================================================================================
PROYECTO: BATTLE ROYALE WEBGL — ARQUITECTURA MVC ORIENTADA A OBJETOS
================================================================================

1. ENLACES DEL REPOSITORIO Y PROYECTO DESPLEGADO
--------------------------------------------------------------------------------
- Repositorio en GitHub:        https://github.com/aguilam732-create/Trabajo-Fundamentos-.git
- URL Web del Repositorio:      https://github.com/aguilam732-create/Trabajo-Fundamentos-
- URL Proyecto Desplegado:      https://aguilam732-create.github.io/Trabajo-Fundamentos-/

Nota de ejecución local: Dado que el proyecto utiliza Módulos ES6 nativos
(import / export) con clases separadas por archivo, para ejecutarlo localmente
debe abrirse mediante un servidor HTTP local (por ejemplo, la extensión
"Live Server" en Visual Studio Code o ejecutando `python -m http.server 8000`
en la carpeta raíz).

2. ESTRUCTURA DEL PROYECTO Y ARQUITECTURA MVC (CLASES SEPARADAS POR ARCHIVO)
--------------------------------------------------------------------------------
El proyecto está estructurado bajo el patrón arquitectónico Modelo - Vista -
Controlador (MVC), separando cada clase e interfaz en su propio archivo:

- CAPA MODELO (src/model/):
  Contiene el estado puro de la partida, físicas de colisión vectorial,
  generación procedural de la isla e inteligencia artificial, sin acoplamiento
  con el DOM ni con WebGL.
  * 10 Clases Principales (en diagramas/diagrama_clases.svg):
    1. GameModel.js       (Estado central, tormenta y ciclo de simulación)
    2. Character.js       (Jugador y 99 bots autónomos con inventario)
    3. Vehicle.js         (Autos deportivos y motos con física de derrape y combustible)
    4. Projectile.js      (Balística con sub-stepping y detección de impactos)
    5. House.js           (Edificaciones modulares con muros destructibles y puertas)
    6. Structure.js       (Construcciones tácticas: paredes, rampas y conos)
    7. Tree.js            (Vegetación adaptada por bioma con transparencia dinámica)
    8. Rock.js            (Formaciones rocosas destructibles para minar piedra)
    9. Chest.js           (Cofres de botín interactivos)
    10. Loot.js           (Objetos, armas, munición, materiales y consumibles en suelo)
  * Clases Auxiliares del Modelo:
    - AmmoBox.js          (Cajas de munición interactivas)
    - PhysicsEngine.js    (Resolución vectorial de colisiones con deslizamiento)
    - SpatialHashGrid.js  (Índice espacial O(1) para optimizar consultas)
    - IslandGeography.js  (Generación trigonométrica de costa, 6 biomas y red vial)

- CAPA VISTA (src/view/, index.html, styles.css):
  * WebGLWorldRenderer.js: Renderiza el mundo mediante la API WebGL (GPU)
    utilizando Shaders GLSL personalizados (Vertex Shader y Fragment Shader)
    para post-procesado atmosférico y efectos visuales de tormenta.
  * MinimapRenderer.js:   Renderiza el minimapa satelital dinámico con zoom.
  * WardrobeRenderer.js:  Renderiza la vista previa animada en el vestuario.
  * HUDView.js:           Actualiza reactivamente barras de vida, escudo,
                          inventario, velocímetro y pantallas de inicio/fin.
  * SpriteCache.js:       Caché de texturas pre-renderizadas en memoria.

- CAPA CONTROLADOR (src/controller/):
  * 5 Controladores vinculados a los 5 Casos de Uso (diagramas/diagrama_casos_uso.svg):
    1. LobbyController.js       (CU1: Configurar Perfil, Vestuario y Controles)
    2. ExplorationController.js (CU2: Explorar Isla y Recolectar Recursos)
    3. CombatController.js      (CU3: Combatir y Construir Coberturas)
    4. VehicleController.js     (CU4: Conducir Vehículos)
    5. MatchController.js       (CU5: Sobrevivir a la Tormenta y Ganar Partida)
  * Controladores de Infraestructura:
    - InputController.js        (Gestión de eventos de teclado, ratón y keybinds)
    - GameEngine.js             (Bucle principal requestAnimationFrame y Delta Time)

3. CLASES ABSTRACTAS IMPLEMENTADAS (src/abstracts/)
--------------------------------------------------------------------------------
En JavaScript ES6 la abstracción se valida en tiempo de ejecución verificando
`new.target` en el constructor (impidiendo instanciar la clase base) y exigiendo
la sobrescritura de sus métodos abstractos:

1. AbstractEntity (src/abstracts/AbstractEntity.js):
   Clase raíz de toda entidad espacial del mundo (`x`, `y`, `radius`, `hp`).
   Obliga a implementar `draw(ctx, model)` y define el método plantilla
   `takeDamage()`. Subclases: Tree, Rock, Structure, House, AbstractActor,
   AbstractInteractable.

2. AbstractActor (src/abstracts/AbstractActor.js — extiende AbstractEntity):
   Clase abstracta para entidades dinámicas con velocidad e inercia (`vx`, `vy`,
   `angle`). Obliga a sobrescribir `update(dt, model)` y `resolveCollisions(model)`.
   Subclases: Character, Vehicle.

3. AbstractInteractable (src/abstracts/AbstractInteractable.js — extiende AbstractEntity):
   Clase abstracta para objetos interactivos mediante la tecla [E]. Obliga a
   sobrescribir `getInteractionPrompt(keyLabel)` e `interact(actor, model)`.
   Subclases: Chest, AmmoBox, Loot.

4. AbstractAIStrategy (src/abstracts/AbstractAIStrategy.js):
   Clase abstracta que define el contrato de comportamiento táctico de los
   99 bots (`visionRange`, `buildProb`, `thinkInterval`) y obliga a sobrescribir
   `execute(bot, dt, model)`. Subclases: EasyAIStrategy, NormalAIStrategy,
   HardAIStrategy.

4. INTERFACES IMPLEMENTADAS (src/interfaces/)
--------------------------------------------------------------------------------
Contratos explícitos verificados mediante `assertImplements(instance, Interface)`
al momento de instanciar objetos en `EntityFactory`:

1. IRenderable (src/interfaces/IRenderable.js):
   Exige el método `draw(ctx, model)` para todo objeto dibujable en escena.
2. IDamageable (src/interfaces/IDamageable.js):
   Exige el método `takeDamage(amount, attacker, isCrit, model)` para entidades
   destructibles o vulnerables.
3. IInteractable (src/interfaces/IInteractable.js):
   Exige los métodos `getInteractionPrompt(keyLabel)` e `interact(actor, model)`
   para elementos con los que el jugador puede interactuar.
4. IUpdatable (src/interfaces/IUpdatable.js):
   Exige el método `update(dt, model)` para actores con simulación física por cuadro.

5. PATRONES DE DISEÑO EMPLEADOS (src/patterns/)
--------------------------------------------------------------------------------
1. Singleton (Creacional):
   Implementado en `GameEngine`, `EventBus`, `StatsRepository` y `SpriteCache`
   mediante `.getInstance()` para garantizar una única instancia global en memoria.

2. Observer / Pub-Sub (De Comportamiento):
   Implementado en `EventBus` (`on()`, `emit()`) para desacoplar el Modelo de
   la Vista mediante eventos (`DAMAGE_POPUP`, `INVENTORY_UPDATED`,
   `VEHICLE_ENTERED`, `PLAYER_VICTORY`, `PLAYER_ELIMINATED`).

3. Factory Method (Creacional):
   Implementado en `EntityFactory` para centralizar y estandarizar la creación
   polimórfica de jugadores, bots, armas, vehículos, estructuras y botín,
   validando automáticamente el cumplimiento de interfaces.

4. Strategy (De Comportamiento):
   Implementado mediante `AbstractAIStrategy` y las estrategias concretas
   `EasyAIStrategy`, `NormalAIStrategy` y `HardAIStrategy` para intercambiar
   dinámicamente la inteligencia artificial de los bots según la dificultad.

5. Flyweight (Estructural):
   Implementado en `SpriteCache` para pre-renderizar y compartir texturas de
   copas de árboles por bioma, rocas facetadas, halos de luz y conos de faros
   entre miles de instancias sin penalizar el rendimiento de la GPU.

6. Object Pool (Creacional / Optimización):
   Implementado en `ParticlePool` para reciclar un arreglo preasignado de 260
   partículas mediante `reset()`, evitando pausas del Garbage Collector durante
   los combates.

7. Template Method (De Comportamiento):
   Implementado en `AbstractEntity.takeDamage()`, fijando el algoritmo estándar
   de reducción de salud, emisión de indicadores de daño y comprobación de
   destrucción, delegando el paso final al método hook `onDestroy(model)` en
   cada subclase concreta.
================================================================================