# 04 – Arquitectura y patrones de diseño

**Proyecto:** MiniGolf Duel · **Autores:** Alberto Mora Gárate y Pedro de Soto

Los diagramas están en [`uml/MiniGolfDuel_UML.drawio`](uml/MiniGolfDuel_UML.drawio), que se abre con [draw.io](https://app.diagrams.net/). El fichero tiene 4 páginas:
1. Diagrama de clases
2. Diagrama de estados del loop de juego
3. Diagrama de actividad de la IA
4. Bocetos de los hoyos

---

## 1. Diagrama de clases

![Diagrama de clases](uml/01_diagrama_clases.png)

### 1.1 Organización en módulos

Hemos separado el código en **6 paquetes**. Cada uno tiene una responsabilidad clara y, en el proyecto de Unity, tendrá su propia carpeta y su propio *namespace* (`MiniGolfDuel.Core`, `MiniGolfDuel.AI`, etc.):

| Paquete | Responsabilidad | Clases principales |
|---|---|---|
| **Core** | Controlar el flujo de la partida (loop de juego) y los turnos | `GameManager`, `GameStateMachine`, `GameState` y sus subclases, `TurnManager`, `GameEvents` |
| **Recorrido y Obstáculos** | Crear, guardar y destruir los hoyos y sus obstáculos | `CourseManager`, `HoleData`, `HoleFactory`, `Hole`, `Cup`, `ObstacleFactory`, `Obstacle` y sus subclases |
| **Jugadores y Tiro** | Representar a los golfistas, sus bolas y los golpes | `Golfer`, `HumanGolfer`, `AIGolfer`, `Ball`, `Shot`, `ShotCommand`, `ShotHistory`, `PlayerInputHandler`, `AimController` |
| **IA del rival** | Decidir el golpe de BOGEY | `AIBrain`, `IAIStrategy` y sus 3 estrategias, `NavGrid`, `Node`, `AStarPathfinder`, `ShotSimulator`, `ShotEvaluator`, `DifficultyProfile` |
| **Puntuación** | Tarjetas, puntos y ranking persistente | `ScoreManager`, `ScoreCard`, `PointsCalculator`, `MatchResult`, `IHighScoreRepository`, `JsonHighScoreRepository` |
| **UI / Presentación** | Lo que ve y oye el jugador | `UIManager`, `UIView` y sus subclases, `AudioManager`, `CameraController` |

### 1.2 Por qué esta arquitectura

1. **La lógica no depende de la presentación.**
   - Core, Recorrido, Jugadores e IA no saben que existe la UI. Cuando pasa algo (un golpe, una bola que entra, el fin del hoyo), lanzan un evento en `GameEvents`.
   - `UIManager`, `AudioManager` y `ScoreManager` se suscriben a esos eventos.
   - Así podemos cambiar la interfaz entera, o probar la lógica sin ella, sin tocar el resto. Además, cada uno de los dos puede trabajar en una parte sin pisar al otro.
2. **El flujo del juego está en un único sitio.**
   - Todo el loop (menú, hoyo, turnos, fin de partida y jugar de nuevo) es una máquina de estados explícita.
   - Así evitamos el típico `Update()` lleno de `if (isPlayerTurn && !ballMoving && !paused ...)`.
   - Reiniciar es simplemente volver al estado `HoleSetupState` con todo limpio, así que el *play again* funciona bien.
3. **El humano y la IA son intercambiables.**
   - Los dos son un `Golfer` y golpean con el mismo `ShotCommand`. El `TurnManager` solo llama a `BeginTurn()` sin saber quién está detrás.
   - Esto garantiza que la IA no hace trampas y nos permite añadir otro jugador humano (multijugador local) o un agente de ML-Agents sin cambiar el resto.
4. **Los datos van separados del código.**
   - Los hoyos (`HoleData`) y las dificultades (`DifficultyProfile`) son **ScriptableObjects**.
   - Diseñar un hoyo nuevo o ajustar la IA se hace desde el editor sin recompilar.
5. **MonoBehaviour solo donde hace falta.**
   - Son `MonoBehaviour` las clases que necesitan estar en la escena: `GameManager`, `Ball`, `Hole`, `Obstacle`, las vistas...
   - Son clases C# normales las que solo tienen lógica: estados, `TurnManager`, `ScoreCard`, `AStarPathfinder`, estrategias, comandos...
   - Las segundas se pueden probar con tests unitarios (Unity Test Framework) y no dependen del ciclo de vida de Unity.

### 1.3 Relaciones importantes

- `GameManager` **compone** la máquina de estados, el `TurnManager`, el `CourseManager` y el `ScoreManager`: los crea y viven lo mismo que él.
- `Hole` **compone** su `Cup`, su `NavGrid` y sus `Obstacle`. Cuando se destruye el hoyo, se destruye todo lo suyo. Así se cumple que *los componentes se crean en cada partida y se destruyen al acabarla*.
- `AIBrain` **agrega** varias `IAIStrategy` y **usa** el pathfinder, el simulador y el evaluador. No sabe qué estrategia concreta va a usar hasta calcular las utilidades.
- `ScoreManager`, `UIManager` y `AudioManager` **dependen** de `GameEvents` («subscribe»), pero nadie depende de ellos.

---

## 2. Patrones de diseño

### 2.1 Singleton — `GameManager`, `AudioManager`

- **Problema:** muchas partes del juego necesitan acceder al gestor de la partida o al de audio, y tiene que haber **uno solo**. Si hubiera dos `GameManager` (por ejemplo, al volver al menú) habría dos máquinas de estados funcionando a la vez.
- **Solución:** una instancia estática `Instance`. En `Awake()` se destruye cualquier duplicado y se marca con `DontDestroyOnLoad`.
- **Por qué solo ahí:** sabemos que el Singleton es fácil de abusar. Por eso lo limitamos a estos dos gestores globales y el resto de dependencias se pasan por referencia o por eventos.

```csharp
public class GameManager : MonoBehaviour {
    public static GameManager Instance { get; private set; }
    private void Awake() {
        if (Instance != null && Instance != this) { Destroy(gameObject); return; }
        Instance = this;
        DontDestroyOnLoad(gameObject);
    }
}
```

### 2.2 State — `GameStateMachine`, `IGameState`, `GameState` y sus 8 estados

![Diagrama de estados](uml/02_diagrama_estados.png)

- **Problema:** el juego pasa por muchas fases (menú, preparar hoyo, turno del jugador, turno de la IA, bola rodando, fin de hoyo, pausa y fin de partida). En cada fase cambia lo que se puede hacer: por ejemplo, no se puede golpear mientras la bola rueda.
- **Solución:**
  - Cada fase es una clase con `Enter()`, `Tick()` y `Exit()`.
  - `GameStateMachine` guarda el estado actual. Al cambiar de estado llama a `Exit()` del viejo y a `Enter()` del nuevo.
  - `PauseState` guarda el estado anterior para volver a él con `RevertToPrevious()`.
- **Ventajas:**
  - Cada estado tiene su propio código.
  - Añadir un estado (por ejemplo, una cinemática al empezar un hoyo) no toca los demás.
  - El loop cerrado del enunciado queda reflejado tal cual en el diagrama.

### 2.3 Observer — `GameEvents`

- **Problema:** cuando la bola entra en el hoyo tienen que pasar muchas cosas: sumar a la tarjeta, sonar el efecto, actualizar el HUD, comprobar si se acaba el hoyo... Si `Cup` llamara a todos esos sistemas, quedaría acoplada a media aplicación.
- **Solución:**
  - Una clase estática con eventos C# (`Action<...>`). Quien genera el suceso lo publica (`GameEvents.RaiseBallHoled(golfer)`) y los interesados se suscriben en `OnEnable()` y se desuscriben en `OnDisable()`.
  - Eventos previstos: `OnTurnChanged`, `OnShotTaken`, `OnBallStopped`, `OnBallHoled`, `OnPenalty`, `OnHoleCompleted` y `OnMatchEnded`.
- **Ventajas:** bajo acoplamiento. La UI, el audio y la puntuación se pueden añadir o quitar sin tocar la lógica del juego.

### 2.4 Strategy — `IAIStrategy`: `AttackHoleStrategy`, `SafePlayStrategy`, `SabotageStrategy`

![Actividad de la IA](uml/03_diagrama_actividad_IA.png)

- **Problema:** la IA tiene varias formas de jugar un golpe y debe poder cambiar de una a otra en cada turno según la partida.
- **Solución:**
  - Cada forma de jugar es una clase que implementa `IAIStrategy` con dos métodos:
    - `EvaluateUtility(ctx)`: cuánto conviene esa estrategia ahora mismo.
    - `GenerateCandidates(ctx, n)`: qué golpes probar.
  - `AIBrain` evalúa todas las estrategias, se queda con la de mayor utilidad y después simula y puntúa sus candidatos.
- **Ventajas:**
  - Añadir una estrategia nueva (por ejemplo, "bloquear la línea del jugador dejando la bola delante del hoyo") es solo crear una clase.
  - `AIBrain` no tiene un `switch` enorme.
  - Combinado con la utilidad, se obtiene una IA que reacciona al marcador.

### 2.5 Factory — `HoleFactory`, `ObstacleFactory`

- **Problema:**
  - Cada hoyo tiene obstáculos distintos, que se definen como datos (`ObstacleSpawnData` dentro de `HoleData`).
  - Alguien tiene que traducir esos datos a objetos de la escena y registrarlos en el `Hole`.
  - Además, tienen que crearse y destruirse en cada partida.
- **Solución:**
  - `ObstacleFactory.Create(data, parent)` elige el prefab según el `ObstacleType`, lo instancia y lo configura.
  - `HoleFactory.CreateHole(data)` monta el hoyo completo: terreno, obstáculos, `NavGrid` y tee.
  - El resto del código no hace ningún `Instantiate` directamente.
- **Ventajas:** la creación está centralizada, así que añadir un tipo de obstáculo solo afecta a la factoría y al enum. También es más fácil asegurarse de que `Hole.Cleanup()` destruye todo lo que se creó.

### 2.6 Command — `ICommand`, `ShotCommand`, `ShotHistory`

- **Problema:**
  - Hay que poder deshacer un golpe cuando la bola cae al agua (vuelve a su posición anterior).
  - Queremos que el humano y la IA golpeen exactamente de la misma forma.
- **Solución:**
  - Cada golpe es un objeto `ShotCommand` que guarda la bola, el `Shot` y la posición previa.
  - `Execute()` aplica la fuerza y `Undo()` devuelve la bola a la posición previa.
  - `ShotHistory` guarda la pila de comandos del hoyo.
- **Ventajas:**
  - La penalización del agua es simplemente `history.UndoLast()` más un golpe extra.
  - Tener el historial nos permitiría hacer una repetición del hoyo como ampliación.
  - La IA y el humano comparten el mismo camino de ejecución.

### 2.7 Template Method — `Obstacle`

- **Problema:** todos los obstáculos siguen los mismos pasos al tocar la bola (comprobar si están activos y si les afecta, aplicar su efecto y reproducir su sonido o partículas). Solo cambia el efecto.
- **Solución:** la clase abstracta `Obstacle` define el algoritmo en `OnBallContact()` y deja como abstracto el paso que cambia:

```csharp
public abstract class Obstacle : MonoBehaviour {
    protected bool isActive = true;

    public void OnBallContact(Ball ball) {          // método plantilla
        if (!isActive || !CanAffect(ball)) return;
        ApplyEffect(ball);                          // paso que redefine cada subclase
        PlayFeedback();
    }
    protected virtual bool CanAffect(Ball ball) => true;
    protected abstract void ApplyEffect(Ball ball);
    protected virtual void PlayFeedback() { }
    public virtual void ResetObstacle() { }
}
```

`Windmill`, `MovingWall`, `SandTrap`, `WaterHazard`, `BoostPad` y `Bumper` solo implementan `ApplyEffect()` y, si lo necesitan, `Update()` para su movimiento.

La misma idea se aplica a `Golfer`: `TakeShot()` es común y cada subclase decide en `BeginTurn()` cómo obtiene el golpe (ratón o `AIBrain`). Igual con `UIView`: `Show()` y `Hide()` son comunes y cada vista los puede extender.

### 2.8 Repository — `IHighScoreRepository`, `JsonHighScoreRepository`

- **Problema:** el ranking tiene que guardarse en disco, pero no queremos que `ScoreManager` dependa del formato ni de dónde se guarda.
- **Solución:** una interfaz con `Save()` y `LoadTop()`, implementada con JSON en `persistentDataPath`.
- **Ventajas:** podríamos cambiar a `PlayerPrefs` o a un fichero binario sin tocar el resto. En los tests se puede usar un repositorio en memoria.

### 2.9 Resumen de patrones

| Patrón | Tipo | Clases | Para qué |
|---|---|---|---|
| Singleton | Creacional | `GameManager`, `AudioManager` | Un único gestor global |
| Factory | Creacional | `HoleFactory`, `ObstacleFactory` | Crear hoyos y obstáculos a partir de datos en cada partida |
| State | Comportamiento | `GameStateMachine`, `GameState` y sus 8 estados | Loop de juego cerrado |
| Observer | Comportamiento | `GameEvents` y sus suscriptores | Desacoplar lógica de UI, audio y puntuación |
| Strategy | Comportamiento | `IAIStrategy` y sus 3 estrategias | Decisiones de la IA intercambiables |
| Command | Comportamiento | `ShotCommand`, `ShotHistory` | Golpes como objetos con Undo |
| Template Method | Comportamiento | `Obstacle`, `Golfer`, `UIView` | Algoritmo común con pasos redefinibles |
| Repository | Arquitectura | `IHighScoreRepository` | Aislar la persistencia |

---

## 3. La IA en detalle

### 3.1 NavGrid y A\*
- Al cargar un hoyo, `NavGrid.Build()` recorre su área con celdas de 0,25 m.
- Con `Physics.CheckBox` marca como no transitables las celdas que tienen paredes, agua u obstáculos (por capas, `LayerMask`).
- `AStarPathfinder.FindPath()` aplica **A\*** con 8 vecinos y heurística de distancia euclídea. Devuelve la lista de puntos desde la bola de la IA hasta el hoyo.
- La IA no sigue la ruta celda a celda. La usa para encontrar el **punto más lejano de la ruta que se ve en línea recta** desde la bola (con un `SphereCast`). Ese es el objetivo de `SafePlayStrategy`.

### 3.2 Simulación de golpes
- `ShotSimulator` crea al inicio una **escena de física separada** (`LocalPhysicsMode.Physics3D`) con una copia simplificada de los colliders del hoyo y una "bola fantasma".
- Para cada golpe candidato:
  1. coloca la bola fantasma,
  2. le aplica la fuerza,
  3. llama a `physicsScene.Simulate()` paso a paso hasta que se para,
  4. devuelve un `SimulationResult`: dónde acaba, si emboca, si cae al agua y si ha movido la bola del jugador.

### 3.3 Evaluación y decisión
- `ShotEvaluator` puntúa cada resultado: `score = −w1·distanciaAlHoyo + w2·embocada − w3·agua + w4·desplazamientoRival`. El término `w4` solo cuenta con la estrategia de sabotaje.
- Al mejor golpe se le añade un error aleatorio según el `DifficultyProfile`, para que la IA sea humana y se le pueda ganar.

---

## 4. Estructura prevista de carpetas en Unity

```
Assets/
├── _Project/
│   ├── Scripts/
│   │   ├── Core/          (GameManager, estados, TurnManager, GameEvents)
│   │   ├── Course/        (CourseManager, Hole, Cup, factorías)
│   │   │   └── Obstacles/ (Obstacle y sus subclases)
│   │   ├── Golfers/       (Golfer, Ball, Shot, comandos, input)
│   │   ├── AI/            (AIBrain, estrategias, NavGrid, A*, simulador)
│   │   ├── Scoring/       (ScoreManager, ScoreCard, ranking)
│   │   └── UI/            (UIManager, vistas, audio, cámara)
│   ├── ScriptableObjects/
│   │   ├── Holes/         (Hole01..Hole04.asset)
│   │   └── Difficulty/    (Easy, Normal, Hard.asset)
│   ├── Prefabs/
│   ├── Scenes/            (MainMenu.unity, Game.unity)
│   ├── Materials/  Audio/  Models/  Animations/
└── Tests/                 (tests de EditMode: A*, ScoreCard, PointsCalculator)
```
