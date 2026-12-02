# 01 – Descripción del proyecto

**Proyecto:** MiniGolf Duel
**Autores:** Alberto Mora Gárate y Pedro de Soto
**Asignatura:** Paradigmas de Programación – 3º IMAT – Curso 2026/2027

---

## 1. Idea general

MiniGolf Duel es un juego de minigolf en 3D para un jugador en el que te enfrentas a un rival controlado por la IA, **BOGEY**, un robot golfista. La partida es un recorrido de **4 hoyos**. Si vamos bien de tiempo añadiremos un quinto hoyo, porque el enunciado nos pide entre 3 y 5.

Hemos elegido el minigolf por tres motivos:
- Las reglas se entienden en dos segundos.
- Es un proyecto que podemos terminar en el tiempo que tenemos.
- Aun así deja mucho margen para trabajar lo que más cuenta en la asignatura: la arquitectura del código, los patrones de diseño y una IA que tome decisiones de verdad.

El enunciado pide que, en un juego, *"la IA debe tomar decisiones para que el jugador pierda"*. En nuestro caso BOGEY no es solo un bot que tira hacia el hoyo. En cada turno:
1. analiza la situación de la partida,
2. calcula una ruta con **A\***,
3. **simula** varios golpes posibles con el motor de físicas,
4. y elige el que más le conviene.

Lo que más le conviene puede ser **meter la bola**, **jugar seguro** o **sabotear al jugador** golpeando su bola.

## 2. Objetivo del juego

Completar el recorrido con **menos golpes totales** que BOGEY.

## 3. Funcionamiento

### 3.1 Flujo de una partida

1. **Menú principal**: Jugar, Dificultad (Fácil / Normal / Difícil), Ranking, Controles y Salir.
2. **Inicio de hoyo**: se instancia el hoyo con sus obstáculos y las dos bolas se colocan en el tee.
3. **Turnos**: en el primer hoyo empieza el jugador. En los siguientes empieza quien ganó el hoyo anterior (el *honor*). A partir del primer golpe juega siempre **la bola que esté más lejos del hoyo**.
4. **Golpe**:
   - Si es el turno del jugador, apunta y golpea.
   - Si es el turno de BOGEY, "piensa" un momento (se ve una animación) y golpea.
   - La cámara sigue a la bola hasta que se para.
5. **Fin de hoyo**: cuando los dos han embocado, o han llegado al máximo de golpes, se muestra la tarjeta con los golpes del hoyo. Después se destruye el hoyo actual y se carga el siguiente.
6. **Fin de partida**: tras el último hoyo se muestra la pantalla de **Victoria**, **Derrota** o **Empate** con los puntos conseguidos. Desde ahí se puede **jugar de nuevo** o **volver al menú**. La puntuación se guarda en el ranking.

### 3.2 Controles

| Acción | Control |
|---|---|
| Apuntar y elegir fuerza | Clic izquierdo sobre la bola y arrastrar hacia atrás (tipo tirachinas) |
| Golpear | Soltar el clic |
| Cancelar el golpe | Clic derecho mientras se arrastra |
| Girar la cámara | Clic derecho + arrastrar |
| Zoom | Rueda del ratón |
| Vista aérea del hoyo | Tab |
| Pausa | Esc |

### 3.3 Reglas

- Cada golpe suma 1 a la tarjeta.
- **Agua o fuera del recorrido**: +1 golpe de penalización y la bola vuelve a la posición desde la que se golpeó. Esto se hace deshaciendo el último `ShotCommand`.
- **Máximo de 7 golpes por hoyo**. Si se llega al séptimo sin embocar, se recoge la bola y se apuntan 8.
- Las bolas **chocan entre sí**. Golpear la bola del rival está permitido y no tiene penalización. En eso se basa la estrategia de sabotaje de la IA.
- Una bola que ya ha entrado en el hoyo desaparece del green y ese golfista deja de jugar ese hoyo.

### 3.4 Condiciones de victoria y derrota

| Resultado | Condición |
|---|---|
| **Victoria** | Golpes totales del jugador < golpes totales de BOGEY |
| **Derrota** (*fail state*) | Golpes totales de BOGEY < golpes totales del jugador |
| **Empate** | Mismos golpes. Desempata quien haya ganado más hoyos. Si sigue igual, es empate |

### 3.5 Sistema de puntuación

Además de la tarjeta de golpes, cada hoyo da puntos para el ranking:

| Resultado en el hoyo | Puntos |
|---|---|
| Hoyo en uno | 300 |
| Birdie o mejor (par − 1) | 200 |
| Par | 100 |
| Bogey (par + 1) | 50 |
| Doble bogey o peor | 10 |
| **Bonus por ganar la partida** | +250 |

El total se multiplica por la dificultad: **×1** en Fácil, **×1,5** en Normal y **×2** en Difícil. El **Top 10** se guarda en un fichero JSON en `Application.persistentDataPath`, así que se conserva entre sesiones.

## 4. Los hoyos

![Bocetos de los hoyos](img/bocetos_hoyos.png)

| Hoyo | Nombre | Par | Descripción |
|---|---|---|---|
| 1 | El Calentamiento | 2 | Recto, con dos rebotadores. Sirve de tutorial para aprender el golpe. |
| 2 | El Molino | 3 | Un molino gira y tapa la entrada a la segunda mitad del hoyo; hay que acertar con el momento. Detrás hay una trampa de arena. |
| 3 | La Laguna | 3 | Hoyo en L con una laguna en la esquina. Se puede ir por el camino largo y seguro o arriesgar por un puente estrecho sobre el agua. |
| 4 | La Fortaleza | 4 | Paredes fijas que crean dos caminos, dos paredes móviles delante del hoyo, un acelerador y una zona de agua. |
| (5) | *Opcional* | – | Si nos da tiempo: un hoyo con rampas y varios niveles de altura. |

Cada hoyo se define con un **ScriptableObject** (`HoleData`) que guarda su par, el máximo de golpes, el prefab del terreno y la lista de obstáculos. Así, añadir un hoyo nuevo no requiere tocar código.

## 5. La IA del rival (BOGEY)

La IA es el punto fuerte del proyecto. Cuando le toca, BOGEY:

1. **Percibe** el estado de la partida. Construye un `AIContext` con:
   - la posición de su bola y la del jugador,
   - la posición del hoyo,
   - la diferencia de golpes,
   - los hoyos que quedan.
2. **Calcula una ruta** desde su bola hasta el hoyo con el algoritmo **A\***. La búsqueda se hace sobre una rejilla (`NavGrid`) que se genera al cargar cada hoyo, marcando como no transitables las celdas con paredes, agua u obstáculos.
3. **Elige una estrategia** (patrón Strategy). Calcula la *utilidad* de cada una y se queda con la mayor:
   - **AttackHole**: tirar directamente al hoyo. Es buena opción si hay línea directa y está cerca. Gana peso si BOGEY va perdiendo.
   - **SafePlay**: apuntar al siguiente punto visible de la ruta A\* para evitar el agua o el molino.
   - **Sabotage**: golpear la bola del jugador para alejarla del hoyo. Solo merece la pena si la bola del jugador está muy cerca del hoyo, hay tiro limpio hacia ella y el jugador va ganando o empatado.
4. **Genera N tiros candidatos** alrededor del objetivo de esa estrategia, variando un poco el ángulo y la fuerza.
5. **Simula cada candidato** en una escena de física paralela (`PhysicsScene`) sin que se vea en pantalla, y obtiene dónde acabaría la bola.
6. **Puntúa** cada resultado con una función de evaluación:
   - penaliza la distancia al hoyo y caer al agua,
   - premia embocar,
   - premia alejar la bola del jugador si está saboteando.
7. **Aplica un "error humano"** según la dificultad, para que no sea perfecta.
8. Golpea mediante un `ShotCommand`, igual que el jugador.

La IA **no hace trampas**: usa la misma física y las mismas reglas que el jugador. Lo único que cambia con la dificultad es lo bien que "piensa" y lo preciso que es su golpe:

| Dificultad | Tiros candidatos | Error de ángulo | Error de fuerza | Sabotaje |
|---|---|---|---|---|
| Fácil | 8 | ±6° | ±15 % | No |
| Normal | 20 | ±3° | ±8 % | A veces |
| Difícil | 40 | ±1° | ±3 % | Sí |

**Bonus (opcional):** si nos da tiempo, intentaremos entrenar con **ML-Agents** un agente que haga de rival como otra implementación del "cerebro" de BOGEY. Así podríamos compararlo con la IA programada.

## 6. Esquema general

El juego se organiza en seis módulos. Están detallados en [04 – Arquitectura y patrones](04_Arquitectura_y_patrones.md).

```
              ┌──────────────────────────┐
              │   GameManager (Singleton)│
              │   + GameStateMachine     │──────► UI / Audio / Cámara
              └─────────────┬────────────┘           ▲
                            │                         │ (eventos: Observer)
     ┌──────────────┬───────┴───────┬──────────────┐  │
     ▼              ▼               ▼              ▼  │
 Recorrido      Jugadores       Puntuación     GameEvents
 (hoyos,        (Golfer,        (ScoreCard,
 obstáculos,     Ball,           ranking JSON)
 factorías)      ShotCommand)
                    │
                    ▼
               IA del rival
               (AIBrain, A*, simulador, estrategias)
```

- **Core**: controla el loop de juego con una máquina de estados (menú → hoyo → turnos → fin de hoyo → fin de partida → jugar de nuevo).
- **Recorrido y obstáculos**: crea y destruye los hoyos y sus obstáculos en cada partida.
- **Jugadores y tiro**: el golfista humano y el de la IA comparten la misma clase base y el mismo sistema de golpe.
- **IA del rival**: decide el golpe de BOGEY.
- **Puntuación**: tarjeta, puntos y ranking persistente.
- **UI / Presentación**: menús, HUD, sonidos y cámara. Solo escuchan eventos, así que no dependen de la lógica.

## 7. Elementos deseables que queremos incluir

| Elemento del enunciado | Cómo lo cubrimos |
|---|---|
| Componentes que se crean en cada partida y se destruyen al terminar | Hoyos, obstáculos y bolas se instancian mediante factorías al empezar cada hoyo y se destruyen al acabarlo o al reiniciar la partida |
| Personajes con animaciones | BOGEY tiene un modelo low-poly (asset gratuito) con animaciones de espera, "pensando", golpe y celebración. Además, molinos y paredes están animados |
| Multijugador local | Modo opcional *2 jugadores vs IA* en el mismo ordenador, por turnos (*hot-seat*). Lo dejamos como ampliación porque el enunciado no aconseja el multijugador |
