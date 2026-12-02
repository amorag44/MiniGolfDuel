# 02 – Historias de usuario y tareas

**Proyecto:** MiniGolf Duel · **Autores:** Alberto Mora Gárate y Pedro de Soto

Las historias siguen el formato *"Como [rol] quiero [acción] para [beneficio]"* y llevan sus criterios de aceptación. Cada historia se divide en tareas con un responsable y una estimación en horas.

- **Prioridad (MoSCoW)**:
  - **M** (*Must*): imprescindible.
  - **S** (*Should*): importante.
  - **C** (*Could*): si da tiempo.
- **Responsables**: **A** = Alberto, **P** = Pedro, **A+P** = los dos.

---

## Resumen

| ID | Historia | Prioridad | Puntos | Sprint |
|---|---|---|---|---|
| HU-01 | Menú principal | M | 2 | 1 |
| HU-02 | Golpear la bola | M | 5 | 1 |
| HU-03 | Cámara que sigue la bola | M | 3 | 1 |
| HU-04 | Recorrido de varios hoyos | M | 5 | 2 |
| HU-05 | Obstáculos en los hoyos | M | 5 | 2 |
| HU-06 | Penalización por agua / fuera | M | 2 | 2 |
| HU-07 | Rival IA que juega por turnos | M | 8 | 3 |
| HU-08 | Rival IA que intenta hacerme perder | M | 8 | 3 |
| HU-09 | Elegir dificultad | S | 3 | 3 |
| HU-10 | Tarjeta de puntuación | M | 3 | 2 |
| HU-11 | Ranking de mejores puntuaciones | S | 3 | 4 |
| HU-12 | Fin de partida y jugar de nuevo | M | 3 | 2 |
| HU-13 | Pausar la partida | S | 2 | 4 |
| HU-14 | Sonido y feedback visual | S | 3 | 4 |
| HU-15 | Rival con animaciones | C | 3 | 4 |
| HU-16 | Multijugador local | C | 3 | 4 |
| HU-17 | Rival entrenado con ML-Agents | C | 8 | extra |

---

## HU-01 · Menú principal
> **Como** jugador **quiero** un menú principal al abrir el juego **para** empezar una partida, elegir la dificultad, ver el ranking o salir.

**Criterios de aceptación**
- Al arrancar el juego aparece el menú con los botones *Jugar, Dificultad, Ranking, Controles* y *Salir*.
- *Jugar* empieza la partida en el hoyo 1 con la dificultad elegida.
- *Salir* cierra la aplicación (en el editor, para el modo Play).

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-01.1 | Crear la escena del menú y el Canvas con TextMeshPro | P | 2 |
| T-01.2 | `MainMenuView` y `UIManager.ShowScreen()` | P | 2 |
| T-01.3 | `MainMenuState` en la máquina de estados | A | 1 |
| T-01.4 | Pantalla de controles | P | 1 |

## HU-02 · Golpear la bola
> **Como** jugador **quiero** apuntar y elegir la fuerza arrastrando el ratón **para** controlar cada golpe.

**Criterios de aceptación**
- Al pulsar sobre la bola y arrastrar hacia atrás aparece una línea con la dirección y una barra con la fuerza.
- Al soltar, la bola sale en la dirección contraria al arrastre, con una fuerza proporcional (con un máximo).
- Con clic derecho se cancela el golpe.
- No se puede golpear mientras alguna bola se está moviendo ni cuando no es tu turno.
- La bola se considera parada cuando su velocidad baja de un umbral durante 0,5 s.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-02.1 | Prefab de la bola con `Rigidbody`, material físico y `Ball.cs` | A | 2 |
| T-02.2 | `PlayerInputHandler` con el Input System (arrastre) | A | 3 |
| T-02.3 | `AimController` con la línea de previsualización y la barra de fuerza | P | 3 |
| T-02.4 | Struct `Shot`, interfaz `ICommand`, `ShotCommand` y `ShotHistory` | A | 2 |
| T-02.5 | Detección de bola parada y evento `OnBallStopped` | A | 1 |
| T-02.6 | Ajustar la física (rozamiento, rebote) para que se sienta bien | A+P | 3 |

## HU-03 · Cámara que sigue la bola
> **Como** jugador **quiero** que la cámara siga la bola y poder girarla **para** ver bien el hoyo antes de golpear.

**Criterios de aceptación**
- Mientras la bola se mueve, la cámara la sigue suavemente.
- Con clic derecho se orbita alrededor de la bola y con la rueda se hace zoom.
- Con *Tab* se ve todo el hoyo desde arriba.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-03.1 | `CameraController` con Cinemachine (cámara de seguimiento + cámara aérea) | P | 3 |
| T-03.2 | Órbita y zoom con el ratón | P | 2 |

## HU-04 · Recorrido de varios hoyos
> **Como** jugador **quiero** jugar un recorrido de 4 hoyos diferentes **para** que la partida tenga variedad y algo de duración.

**Criterios de aceptación**
- La partida tiene 4 hoyos (el 5º es opcional) y cada uno tiene su par.
- Al acabar un hoyo se destruye y se carga el siguiente sin cambiar de escena.
- El HUD muestra el número de hoyo, el par y los golpes de cada uno.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-04.1 | ScriptableObject `HoleData` y crear los 4 assets | A | 1 |
| T-04.2 | `Hole` y `Cup` (trigger del hoyo) | A | 2 |
| T-04.3 | `HoleFactory` y `CourseManager` (cargar y descargar hoyos) | A | 3 |
| T-04.4 | Modelar los 4 hoyos con ProBuilder (terreno, paredes, tee) | P | 8 |
| T-04.5 | `HoleSetupState` y `HoleCompletedState` | A | 2 |

## HU-05 · Obstáculos en los hoyos
> **Como** jugador **quiero** encontrar obstáculos distintos en cada hoyo **para** que haya que pensar cada golpe.

**Criterios de aceptación**
- Existen al menos 6 tipos: molino, pared móvil, arena, agua, acelerador y rebotador.
- Cada obstáculo afecta a la bola de forma distinta.
- Los obstáculos se crean desde los datos del hoyo y se destruyen al terminarlo.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-05.1 | Clase abstracta `Obstacle` con el método plantilla `OnBallContact()` | A | 2 |
| T-05.2 | `Windmill` y `MovingWall` (obstáculos animados) | P | 3 |
| T-05.3 | `SandTrap`, `BoostPad` y `Bumper` | P | 3 |
| T-05.4 | `ObstacleFactory` a partir de `ObstacleSpawnData` | A | 2 |
| T-05.5 | Colocar los obstáculos en los 4 hoyos y probarlos | A+P | 3 |

## HU-06 · Penalización por agua o fuera del recorrido
> **Como** jugador **quiero** que caer al agua o salirse tenga penalización **para** que arriesgar tenga consecuencias.

**Criterios de aceptación**
- Si la bola cae al agua o sale del recorrido, se suma 1 golpe y vuelve a la posición desde la que se golpeó.
- Aparece un aviso en pantalla.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-06.1 | `WaterHazard` y trigger de fuera del recorrido | P | 1 |
| T-06.2 | `ShotCommand.Undo()` y evento `OnPenalty` | A | 1 |
| T-06.3 | Mensaje de penalización en el HUD | P | 1 |

## HU-07 · Rival IA que juega por turnos
> **Como** jugador **quiero** competir contra un rival controlado por el ordenador que juegue en el mismo hoyo que yo **para** tener a alguien a quien ganar.

**Criterios de aceptación**
- Las dos bolas están en el hoyo a la vez y juega la que está más lejos del hoyo.
- La IA llega al hoyo de forma razonable en todos los hoyos (sin quedarse atascada).
- Antes de golpear, la IA espera un tiempo de "pensar" para que el jugador vea lo que pasa.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-07.1 | `TurnManager` (orden de turnos, honor y bola más lejana) | A | 2 |
| T-07.2 | Clase abstracta `Golfer`, `HumanGolfer` y `AIGolfer` | A | 2 |
| T-07.3 | `NavGrid` y `Node` (rejilla generada con `Physics.CheckBox`) | P | 3 |
| T-07.4 | `AStarPathfinder` | P | 4 |
| T-07.5 | `ShotSimulator` con una `PhysicsScene` paralela | A | 5 |
| T-07.6 | `ShotEvaluator` y `AIBrain.DecideShot()` | A | 3 |
| T-07.7 | `PlayerTurnState`, `AITurnState` y `BallRollingState` | A | 2 |
| T-07.8 | Pintar la ruta A\* con Gizmos para depurar | P | 1 |

## HU-08 · Rival IA que intenta hacerme perder
> **Como** jugador **quiero** que el rival tome decisiones según cómo va la partida, e incluso me moleste, **para** que ganarle sea un reto.

**Criterios de aceptación**
- La IA tiene tres estrategias (atacar, jugar seguro y sabotear) y en cada turno elige la de mayor utilidad.
- Si la IA va perdiendo, se vuelve más agresiva.
- Si mi bola está muy cerca del hoyo y voy ganando, la IA puede intentar golpearla para alejarla.
- La IA evita el agua cuando el tiro directo es arriesgado.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-08.1 | Interfaz `IAIStrategy` y `AttackHoleStrategy` | A | 2 |
| T-08.2 | `SafePlayStrategy` (apuntar a puntos de la ruta A\*) | P | 3 |
| T-08.3 | `SabotageStrategy` (calcular el tiro contra la bola rival) | A | 3 |
| T-08.4 | Funciones de utilidad y elección de estrategia | A+P | 3 |
| T-08.5 | Pruebas de partidas completas contra la IA y ajuste de pesos | A+P | 4 |

## HU-09 · Elegir dificultad
> **Como** jugador **quiero** elegir la dificultad del rival **para** adaptar el reto a mi nivel.

**Criterios de aceptación**
- Hay 3 niveles (Fácil, Normal y Difícil) que cambian la precisión, los tiros candidatos y si la IA sabotea.
- La dificultad elegida afecta al multiplicador de puntos.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-09.1 | ScriptableObject `DifficultyProfile` y sus 3 assets | A | 1 |
| T-09.2 | `ApplyHumanError()` en `AIBrain` | A | 1 |
| T-09.3 | Selector de dificultad en el menú y `MatchSettings` | P | 1 |

## HU-10 · Tarjeta de puntuación
> **Como** jugador **quiero** ver los golpes que llevamos en cada hoyo **para** saber cómo va la partida.

**Criterios de aceptación**
- El HUD muestra en todo momento los golpes del hoyo actual y el total de los dos.
- Al terminar cada hoyo se ve la tarjeta completa (golpes por hoyo, par y diferencia respecto al par).

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-10.1 | `ScoreCard` y `ScoreManager` (suscritos a `GameEvents`) | A | 2 |
| T-10.2 | `PointsCalculator` | A | 1 |
| T-10.3 | `HUDView` y `ScoreboardView` | P | 3 |

## HU-11 · Ranking de mejores puntuaciones
> **Como** jugador **quiero** que se guarden mis mejores puntuaciones **para** intentar superarlas.

**Criterios de aceptación**
- Al acabar una partida se pide un nombre y se guarda la puntuación si entra en el Top 10.
- El ranking se mantiene aunque se cierre el juego.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-11.1 | Interfaz `IHighScoreRepository` y `JsonHighScoreRepository` | A | 2 |
| T-11.2 | `RankingView` | P | 2 |

## HU-12 · Fin de partida y jugar de nuevo
> **Como** jugador **quiero** ver si he ganado o perdido al acabar y poder volver a jugar **para** echar otra partida sin reiniciar el juego.

**Criterios de aceptación**
- Tras el último hoyo aparece la pantalla de *Victoria*, *Derrota* o *Empate* con el resumen y los puntos.
- *Jugar de nuevo* reinicia toda la partida: tarjetas a cero, hoyo 1, IA y obstáculos recreados.
- *Menú principal* vuelve al menú.
- Después de varias partidas seguidas no quedan objetos de partidas anteriores en la jerarquía.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-12.1 | `GameOverState` y `MatchResult` | A | 2 |
| T-12.2 | `GameOverView` | P | 2 |
| T-12.3 | `GameManager.RestartMatch()` y limpieza completa | A | 2 |
| T-12.4 | Probar 5 partidas seguidas comprobando que no queda basura en la escena | A+P | 1 |

## HU-13 · Pausar la partida
> **Como** jugador **quiero** pausar con *Esc* **para** poder parar en cualquier momento.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-13.1 | `PauseState` (guarda el estado anterior y para el `timeScale`) | A | 1 |
| T-13.2 | `PauseMenuView` (Continuar, Reiniciar y Abandonar) | P | 1 |

## HU-14 · Sonido y feedback visual
> **Como** jugador **quiero** oír el golpe, los rebotes y la bola entrando en el hoyo **para** que el juego sea más agradable.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-14.1 | `AudioManager` (Singleton suscrito a eventos) | P | 2 |
| T-14.2 | Buscar sonidos gratuitos (golpe, rebote, agua, hoyo y música) | P | 1 |
| T-14.3 | Partículas al embocar y al caer al agua | P | 2 |

## HU-15 · Rival con animaciones *(Could)*
> **Como** jugador **quiero** ver a BOGEY moverse y reaccionar **para** que el rival tenga personalidad.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-15.1 | Buscar el modelo y las animaciones (Mixamo o un asset gratuito) | P | 1 |
| T-15.2 | Animator con los estados Idle, Pensando, Golpe y Celebración | P | 3 |

## HU-16 · Multijugador local *(Could)*
> **Como** jugador **quiero** jugar con un amigo en el mismo ordenador contra BOGEY **para** jugar en compañía.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-16.1 | `GameMode.DosJugadoresVsIA` y crear dos `HumanGolfer` | A | 2 |
| T-16.2 | Adaptar la tarjeta y el HUD a 3 golfistas | P | 2 |

## HU-17 · Rival entrenado con ML-Agents *(Could, bonus)*
> **Como** desarrolladores **queremos** probar un rival entrenado con ML-Agents **para** compararlo con la IA programada.

| Tarea | Descripción | Resp. | Horas |
|---|---|---|---|
| T-17.1 | Agente con observaciones (bolas, hoyo, ruta) y acción (ángulo, fuerza) | A+P | 6 |
| T-17.2 | Entrenamiento y fichero `.yaml` de configuración | A+P | 6 |

---

## Planificación

Tenemos desde la primera entrega (diciembre de 2026) hasta la segunda (10 de enero de 2027). Lo dividimos en 4 sprints de unos 9–10 días:

| Sprint | Fechas | Objetivo | Historias |
|---|---|---|---|
| 1 | 4 – 13 dic | Base jugable: golpear la bola en un hoyo con cámara y menú. Máquina de estados y eventos | HU-01, HU-02, HU-03 |
| 2 | 14 – 23 dic | Recorrido completo: 4 hoyos, obstáculos, penalizaciones, puntuación y loop cerrado (fin de partida y jugar de nuevo) | HU-04, HU-05, HU-06, HU-10, HU-12 |
| 3 | 24 dic – 3 ene | IA del rival: A\*, simulador, estrategias y dificultad | HU-07, HU-08, HU-09 |
| 4 | 4 – 10 ene | Ranking, pausa, sonido, animaciones, pruebas, build para PC/Mac y entrega | HU-11, HU-13, HU-14, HU-15, (HU-16) |

**Reparto general:**
- **Alberto** se encarga sobre todo de la lógica: core, estados, golpe, puntuación y la parte de decisión de la IA.
- **Pedro** se encarga sobre todo del contenido y la presentación: hoyos, obstáculos animados, UI, cámara, sonido, y de A\* y el NavGrid.
- La integración, las pruebas y el ajuste de la IA los hacemos juntos.

Trabajaremos con ramas por funcionalidad (`feature/...`) y *pull requests* a `main` en GitHub.
