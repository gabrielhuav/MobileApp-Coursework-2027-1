# Freedom Knight · Vidas, puntuación e IA de Arcade

## Español

Freedom Knight es un juego de acción 2D del equipo, desarrollado en Godot y GDScript para escritorio y Android. La primera entrega de EsaulTellez cubre el sistema de vidas. La segunda corresponde al modo Arcade.

**Vidas y reaparición.** El prototipo descuenta una vida al caer el caballero, muestra el aviso de reaparición y lo retira al reanudar el combate. La última derrota activa la pantalla de *Game Over*. La matriz de pruebas documenta estos estados en macOS. [Implementación de vidas](https://github.com/EsaulTellez/Freedom-Knight/commit/b1b114ce678cb02a7f518eac0b63cb49b44c8800) · [Corrección de reaparición](https://github.com/EsaulTellez/Freedom-Knight/commit/4d02a556e5b44ad1a7b7ed41ebed50925b0a37e1) · [Matriz de pruebas](https://github.com/EsaulTellez/Freedom-Knight/blob/067813a3c57e3bb68a2de5f29cf87ebc85cbeae7/docs/pruebas.md)

**Arcade integrado en el proyecto del equipo.** El marcador muestra el puntaje en vivo y conserva el récord entre sesiones. Al cargar una partida se recuperan el puntaje y la dificultad. El récord pertenece al Arcade en solitario. En difícil, la partida abre con un lancero veterano que anuncia su carga. Otros enemigos y jefes ganan ataques como la doble descarga del arquero y la embestida del dragón. La revisión conserva las tres dificultades y los cambios de vidas e inventario del equipo. [Código de la revisión entregada](https://github.com/EsaulTellez/Freedom-Knight/tree/f98c434a06a96847e8a21cf74a2133d819122a89) · [PR #9 integrado](https://github.com/gabrielhuav/Freedom-Knight/pull/9)

### Cómo probarlo

1. Clona la revisión del PR y abre el proyecto en Godot **4.6.3**.

   ```sh
   git clone https://github.com/EsaulTellez/Freedom-Knight.git
   cd Freedom-Knight
   git checkout f98c434a06a96847e8a21cf74a2133d819122a89
   godot --editor --path freedom-knight
   ```

   También puedes importar `freedom-knight/project.godot` desde el gestor de proyectos.
2. Pulsa **F5** y entra en **Arcade → Solitario → Difícil → Aceptar**. El lancero abre el combate. El puntaje y el récord aparecen a la izquierda, debajo de las estadísticas.
3. Derrota a un enemigo, guarda desde el menú de pausa y carga la partida. Comprueba que el puntaje vuelve al valor guardado. Para reproducir las capturas históricas de vidas y fin de partida, usa la [revisión de la primera entrega](https://github.com/EsaulTellez/Freedom-Knight/tree/067813a3c57e3bb68a2de5f29cf87ebc85cbeae7).

**Verificación.** Las dos primeras capturas se tomaron al ejecutar el selector y la apertura de Arcade difícil en macOS con Godot 4.6.3. El PR documenta 127 comprobaciones locales y un flujo de CI aprobado para importación, scripts, escenas y arranque del menú. Las pruebas en un teléfono Android y una sesión LAN entre dos dispositivos quedaron pendientes en el PR. [Resultados y alcance](https://github.com/gabrielhuav/Freedom-Knight/pull/9) · [Ejecución de CI](https://github.com/gabrielhuav/Freedom-Knight/actions/runs/47755473036)

**Créditos.** El juego base, las escenas y los recursos son trabajo del proyecto compartido. La licencia MIT del repositorio acredita a Ricardo Carmona Martínez. [Repositorio del equipo](https://github.com/gabrielhuav/Freedom-Knight) · [Licencia](LICENSE) · [Procedencia de recursos documentada en el fork](https://github.com/EsaulTellez/Freedom-Knight/blob/067813a3c57e3bb68a2de5f29cf87ebc85cbeae7/docs/licencias.md)

## English

The first prototype handles lives, respawn and game over. The team’s merged PR #9 adds live scoring, a persistent solo Arcade record and veteran enemy behavior on Hard. The game uses Godot 4.6.3 and GDScript. Open the pinned project above, press **F5**, start solo Arcade on Hard and look for the opening lancer and the score on the left. To check persistence, defeat an enemy, save and reload. The selector and opening encounter were captured on macOS. The PR records 127 local checks and a passing CI run. Android and two-device LAN validation remained open.

[Video de Freedom Knight en dificultad difícil](https://youtu.be/xX0PI1EOpMM)

## Capturas / Screenshots

**Selector.** Difícil está seleccionado antes de iniciar Arcade en solitario.

![Selector de dificultad con Difícil resaltado](docs/img/selector.jpg)

**Inicio de Arcade difícil.** El lancero entra por la izquierda. El marcador debajo de las estadísticas muestra el puntaje y el récord desde el inicio de la partida.

![Lancero frente al caballero, con puntaje y récord visibles](docs/img/arcade-dificil.png)

**Primera entrega, reaparición.** Después de caer, el juego muestra que quedan dos vidas y anuncia el regreso del caballero.

![Mensaje de reaparición con dos vidas restantes](docs/img/reaparicion.jpg)

**Primera entrega, fin de partida.** Al agotarse las vidas, la pantalla muestra los enemigos derrotados y anuncia la vuelta al menú.

![Game Over sin vidas restantes y con el total de enemigos derrotados](docs/img/game-over.jpg)
