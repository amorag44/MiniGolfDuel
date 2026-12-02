# ⛳ MiniGolf Duel

**Proyecto final – Paradigmas de Programación (3º IMAT, ICAI – Universidad Pontificia Comillas)**
Curso 2026/2027 · Game_or_Sim Jam 26/27

## Integrantes

| Nombre completo | Usuario GitHub |
|---|---|
| Alberto Mora Gárate | [@amorag44](https://github.com/amorag44) |
| Pedro de Soto | [@psoto212](https://github.com/psoto212) |

---

## ¿Qué es MiniGolf Duel?

MiniGolf Duel es un juego de minigolf en 3D hecho con **Unity 6.6 (6000.6.8f1)** en el que el jugador se enfrenta a **BOGEY**, un rival controlado por IA, en un recorrido de **4 hoyos** (podríamos llegar a 5 si nos da tiempo).

Los dos golfistas juegan **por turnos y a la vez en el mismo hoyo**: las dos bolas están en el green al mismo tiempo y chocan entre ellas. Al acabar el recorrido gana quien haya necesitado **menos golpes en total**.

La IA no se limita a intentar meter la bola. En cada turno analiza la partida y decide qué le conviene más para que el jugador pierda:
- **atacar el hoyo**,
- **jugar a lo seguro** esquivando el agua y los obstáculos,
- o **sabotear**: golpear la bola del jugador para alejarla del hoyo cuando este va ganando.

### Objetivo del juego
Terminar los 4 hoyos con menos golpes que BOGEY.

### Mecánicas principales
- **Golpe tipo tirachinas**: se pulsa sobre la bola y se arrastra hacia atrás. La dirección y la longitud del arrastre marcan la dirección y la fuerza. Una línea muestra hacia dónde va a salir la bola.
- **Turnos**: juega siempre el golfista cuya bola esté más lejos del hoyo, como en el golf de verdad. Las bolas colisionan entre sí.
- **Obstáculos**: molino giratorio, paredes móviles, arena (frena la bola), agua (+1 golpe y la bola vuelve a donde estaba), aceleradores y rebotadores. Se crean al empezar cada hoyo y se destruyen al terminarlo.
- **Puntuación**: tarjeta de golpes por hoyo respecto al par, puntos según el resultado de cada hoyo y un ranking guardado en disco.
- **Dificultad**: Fácil, Normal o Difícil. Cambia la precisión de la IA, cuántos tiros "piensa" y si se atreve a sabotear.

### Condiciones de victoria y derrota
- ✅ **Victoria**: al acabar el último hoyo el jugador tiene menos golpes totales que BOGEY.
- ❌ **Derrota**: BOGEY termina el recorrido con menos golpes.
- ➖ **Empate**: si los golpes son iguales, gana quien haya ganado más hoyos. Si aun así siguen empatados, la partida acaba en empate (sin bonus de victoria).
- En un hoyo hay un máximo de **7 golpes**. Si se llega a 7 sin embocar, se recoge la bola y se apuntan 8.

En las tres pantallas finales se puede **jugar de nuevo** (la partida se reinicia por completo) o **volver al menú principal**.

---

## Documentación (primera entrega)

| Documento | Contenido |
|---|---|
| [01 – Descripción del proyecto](docs/01_Descripcion_del_proyecto.md) | Objetivo, funcionamiento, hoyos, controles, IA y esquema general |
| [02 – Historias de usuario y tareas](docs/02_Historias_de_usuario_y_tareas.md) | Historias de usuario, su desglose en tareas y la planificación |
| [03 – Requisitos y restricciones](docs/03_Requisitos_y_restricciones.md) | Requisitos funcionales, no funcionales y restricciones |
| [04 – Arquitectura y patrones de diseño](docs/04_Arquitectura_y_patrones.md) | Explicación del UML y justificación de los patrones de diseño |
| [Diagramas UML (draw.io)](docs/uml/MiniGolfDuel_UML.drawio) | Fichero editable con las 4 páginas de diagramas |
| [Memoria en PDF](docs/Memoria_Primera_Entrega_MiniGolfDuel.pdf) | Todo lo anterior en un único documento |

### Diagrama de clases
![Diagrama de clases](docs/uml/01_diagrama_clases.png)

### Diagrama de estados (loop de juego)
![Diagrama de estados](docs/uml/02_diagrama_estados.png)

### Toma de decisiones de la IA
![Actividad IA](docs/uml/03_diagrama_actividad_IA.png)

---

## Tecnologías
- Unity 6000.6.8f1 (Unity 6.6) con C#
- Input System, TextMeshPro y Cinemachine para la cámara
- draw.io para los diagramas UML
- Git y GitHub para el control de versiones

## Estructura del repositorio
```
MiniGolfDuel/
├── README.md
├── .gitignore              # .gitignore estándar de Unity
├── docs/                   # documentación de la 1ª entrega
│   ├── uml/                # diagramas (.drawio + .png)
│   └── img/
└── (proyecto de Unity: Assets/, Packages/, ProjectSettings/ ... se añade en la 2ª parte)
```

## Estado del proyecto
- [x] Primera entrega: diseño de arquitectura, historias de usuario y requisitos (diciembre 2026)
- [ ] Segunda entrega: juego jugable + build para PC/Mac (enero 2027)
