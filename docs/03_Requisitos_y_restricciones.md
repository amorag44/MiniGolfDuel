# 03 – Requisitos y restricciones

**Proyecto:** MiniGolf Duel · **Autores:** Alberto Mora Gárate y Pedro de Soto

Hemos sacado los requisitos de las historias de usuario ([02](02_Historias_de_usuario_y_tareas.md)) y de los enunciados de la asignatura. Al final hay una tabla que relaciona cada requisito del enunciado con la parte del juego que lo cumple.

---

## 1. Requisitos funcionales

| ID | Requisito | HU |
|---|---|---|
| RF-01 | El juego debe tener un menú principal con las opciones Jugar, Dificultad, Ranking, Controles y Salir. | HU-01 |
| RF-02 | El jugador debe poder apuntar y elegir la fuerza del golpe arrastrando el ratón desde la bola. | HU-02 |
| RF-03 | El juego no debe permitir golpear mientras haya una bola en movimiento o cuando no sea el turno del jugador. | HU-02 |
| RF-04 | La cámara debe seguir la bola en movimiento y permitir orbitar, hacer zoom y ver el hoyo desde arriba. | HU-03 |
| RF-05 | La partida debe constar de un recorrido de entre 3 y 5 hoyos (4 en la versión base), cada uno con su par. | HU-04 |
| RF-06 | Los hoyos y sus obstáculos deben crearse al empezar cada hoyo y destruirse al terminarlo. | HU-04, HU-05 |
| RF-07 | Debe haber al menos 6 tipos de obstáculo con comportamientos distintos (molino, pared móvil, arena, agua, acelerador y rebotador). | HU-05 |
| RF-08 | Si la bola cae al agua o sale del recorrido, se debe sumar 1 golpe y devolver la bola a su posición anterior. | HU-06 |
| RF-09 | Debe haber un máximo de 7 golpes por hoyo. Al alcanzarlo se apuntan 8 y el golfista termina el hoyo. | HU-04 |
| RF-10 | Jugador y rival deben jugar en el mismo hoyo a la vez. En cada momento juega la bola más alejada del hoyo. | HU-07 |
| RF-11 | Las bolas deben colisionar entre sí. | HU-07, HU-08 |
| RF-12 | El rival IA debe calcular una ruta hasta el hoyo con A\* sobre una rejilla del hoyo. | HU-07 |
| RF-13 | El rival IA debe evaluar golpes candidatos simulándolos con el motor de físicas antes de elegir uno. | HU-07 |
| RF-14 | El rival IA debe elegir en cada turno entre las estrategias atacar, jugar seguro y sabotear según una función de utilidad que depende del estado de la partida. | HU-08 |
| RF-15 | El jugador debe poder elegir entre 3 niveles de dificultad que modifiquen el comportamiento de la IA. | HU-09 |
| RF-16 | El juego debe llevar una tarjeta de golpes por hoyo y por golfista visible durante la partida. | HU-10 |
| RF-17 | El juego debe calcular una puntuación en puntos según el resultado de cada hoyo, la victoria y la dificultad. | HU-10 |
| RF-18 | Las 10 mejores puntuaciones deben guardarse en disco y mostrarse en el ranking. | HU-11 |
| RF-19 | Al acabar el recorrido se debe mostrar la pantalla de Victoria, Derrota o Empate según los golpes totales. | HU-12 |
| RF-20 | Desde la pantalla final se debe poder jugar de nuevo (reinicio completo) o volver al menú. | HU-12 |
| RF-21 | El jugador debe poder pausar la partida con *Esc* y continuar, reiniciar o abandonar. | HU-13 |
| RF-22 | El juego debe reproducir sonidos al golpear, rebotar, caer al agua y embocar. | HU-14 |
| RF-23 | *(Opcional)* Modo de 2 jugadores locales contra la IA. | HU-16 |
| RF-24 | *(Opcional)* Rival alternativo entrenado con ML-Agents. | HU-17 |

## 2. Requisitos no funcionales

| ID | Requisito |
|---|---|
| RNF-01 | **Rendimiento**: el juego debe ir a 60 FPS en un portátil normal. La IA debe decidir su golpe en menos de 1 segundo; la espera de "pensar" es aparte y es solo estética. |
| RNF-02 | **Robustez**: el juego no puede tener *crashes*. Tras jugar de nuevo varias veces no debe quedar ningún objeto de partidas anteriores en la escena. |
| RNF-03 | **Portabilidad**: el proyecto debe poder compilarse y jugarse en Windows y en macOS. |
| RNF-04 | **Mantenibilidad**: el código debe seguir la programación orientada a objetos, con responsabilidades separadas por módulos y patrones de diseño documentados en el UML. |
| RNF-05 | **Extensibilidad**: añadir un hoyo nuevo debe hacerse creando un `HoleData` sin tocar código. Añadir un obstáculo nuevo debe requerir solo una subclase de `Obstacle`. Añadir una estrategia de IA debe requerir solo una clase que implemente `IAIStrategy`. |
| RNF-06 | **Usabilidad**: los controles se tienen que poder aprender en el primer hoyo. Siempre debe verse de quién es el turno y cuántos golpes lleva cada uno. |
| RNF-07 | **Juego justo**: la IA usa la misma física y las mismas reglas que el jugador y no puede mover su bola ni la del jugador directamente. |
| RNF-08 | **Persistencia**: el ranking se guarda en JSON en `Application.persistentDataPath` y un fichero corrupto o inexistente no debe romper el juego. |

## 3. Restricciones

| ID | Restricción |
|---|---|
| R-01 | Motor: **Unity 6000.6.8f1** (Unity 6.6) y lenguaje **C#**. |
| R-02 | El desarrollo es **por parejas** (Alberto Mora Gárate y Pedro de Soto). |
| R-03 | Hay que usar **un repositorio de GitHub** para la documentación y todo el desarrollo. |
| R-04 | El juego debe incluir una **IA programada que tome decisiones para que el jugador pierda**. |
| R-05 | Debe tener un **loop de juego cerrado**: play, win state, fail state y play again, reiniciándose correctamente. |
| R-06 | Fechas: 1ª entrega (diseño) en diciembre de 2026; 2ª entrega (juego) el **10/01/2027**. |
| R-07 | 2ª entrega: build para PC o Mac y proyecto de Unity **sin** las carpetas `Library`, `Temp`, `UserSettings`, `Logs` y `Obj`. Si hay agente ML, también su proyecto de entrenamiento y su `.yaml`. |
| R-08 | Los assets externos (modelos, sonidos y texturas) tienen que ser gratuitos y de uso libre. |
| R-09 | El multijugador en red queda fuera del alcance porque el enunciado no lo aconseja. Como mucho haremos multijugador local. |
| R-10 | Tiempo limitado (unas 5 semanas con exámenes y Navidad de por medio), así que priorizamos según MoSCoW. |

## 4. Relación con los requisitos del enunciado

| Requisito del enunciado | Cómo lo cumple MiniGolf Duel | Requisitos |
|---|---|---|
| Menú principal | `MainMenuState` + `MainMenuView` | RF-01 |
| Loop cerrado (play, win, fail, play again) | Máquina de estados: `HoleSetup → turnos → HoleCompleted → GameOver → RestartMatch()` | RF-19, RF-20, R-05 |
| Sistema de puntuaciones | `ScoreCard`, `PointsCalculator` y ranking en JSON | RF-16, RF-17, RF-18 |
| Oponente con IA programada que intenta que el jugador pierda | `AIBrain` con A\*, simulación física y estrategias (incluido el sabotaje) | RF-12 – RF-15 |
| *(Deseable)* Componentes creados y destruidos en cada partida | `HoleFactory` y `ObstacleFactory`; `Hole.Cleanup()` | RF-06 |
| *(Deseable)* Personajes con animaciones | BOGEY animado y obstáculos animados | HU-15 |
| *(Deseable)* Multijugador local | Modo 2 jugadores vs IA (opcional) | RF-23 |
| UML con patrones de diseño | Ver [04 – Arquitectura y patrones](04_Arquitectura_y_patrones.md) | RNF-04 |
| *(Bonus)* ML-Agents | Rival alternativo entrenado (opcional) | RF-24 |
