# Freedom Knight y Dojo Jan-Ken-Pon

Desarrollo de Aplicaciones Móviles Nativas · ESCOM, IPN · 2027-1 · EsaulTellez

## Freedom Knight

Juego de combate en 2D desarrollado en equipo con Godot 4.6.3 y GDScript. Las contribuciones de EsaulTellez abarcan el sistema de vidas del primer prototipo y los cambios de Arcade integrados en el PR #9.

- **Vidas.** Cuando el caballero cae, la pantalla indica cuántas vidas quedan. Al reaparecer, el aviso desaparece y se reanuda el combate. Al perder la última vida, el juego muestra el total de enemigos derrotados y vuelve al menú.
- **Puntuación.** El marcador de Arcade en solitario muestra el puntaje actual y el récord. El récord se conserva entre sesiones. Al cargar una partida se recuperan el puntaje y la dificultad guardados. Las partidas antiguas sin puntaje comienzan en cero.
- **Dificultad difícil.** El primer encuentro es contra un lancero veterano que levanta el arma antes de cargar. El caballero enemigo puede flanquear y encadenar golpes, y el arquero dispara una doble descarga que anticipa el movimiento del jugador.

**Ejecución.** Abrir `freedom-knight/project.godot` en Godot 4.6.3, pulsar **F5** y seleccionar **Arcade → Solitario → Difícil → Aceptar**. El puntaje y el récord aparecen a la izquierda, debajo de las estadísticas de combate.

[Video de Freedom Knight en dificultad difícil](https://youtu.be/xX0PI1EOpMM)

<table>
<tr>
  <td align="center"><img src="freedom-knight/docs/img/selector.jpg" width="380" alt="Difícil seleccionado antes de entrar a la arena"><br><b>Elección de dificultad</b></td>
  <td align="center"><img src="freedom-knight/docs/img/arcade-dificil.png" width="380" alt="El lancero se acerca por la izquierda. El puntaje y el récord aparecen bajo las estadísticas"><br><b>El lancero y el marcador</b></td>
</tr>
<tr>
  <td align="center"><img src="freedom-knight/docs/img/reaparicion.jpg" width="380" alt="El aviso de reaparición indica que quedan dos vidas"><br><b>Reaparición con dos vidas</b></td>
  <td align="center"><img src="freedom-knight/docs/img/game-over.jpg" width="380" alt="La pantalla de fin de partida muestra los enemigos derrotados"><br><b>Última vida y fin de partida</b></td>
</tr>
</table>

La primera fila muestra Arcade en macOS. Las imágenes de reaparición y fin de partida corresponden al prototipo inicial de vidas.

## Dojo Jan-Ken-Pon

Juego de reflejos para Android desarrollado por EsaulTellez con Kotlin y Jetpack Compose. Cada ronda empieza con piedra, papel o tijera. Quien gana la tirada debe tocar el martillo antes de que el rival alcance el casco.

- **Contra la CPU.** Los seis rivales tienen tiempos de reacción distintos. Bang responde más rápido y Charanko deja más tiempo para practicar el cambio de la mano al objeto.
- **Dos jugadores en un teléfono.** La mitad superior de la pantalla gira 180° para que cada jugador pueda elegir su mano y alcanzar su objeto desde su lado de la mesa.
- **Dos teléfonos por Wi-Fi.** Un teléfono crea la sala. El segundo se une desde la misma red local mediante detección automática o con el código de seis letras.

El tatami, las manos y los golpes se dibujan con Compose Canvas. La elección del gesto y la reacción con el martillo o el casco tienen tiempos separados. En la captura contra Bang quedan 195 ms para tomar el martillo después de ganar con papel.

**Compilación y pruebas.** El proyecto requiere JDK 17 y Android SDK 36. El comando `./gradlew testDebugUnitTest assembleDebug` compila el APK de depuración y ejecuta las pruebas. Las 14 pruebas unitarias pasaron en la versión entregada. Las capturas se tomaron en un Pixel 9 Pro XL.

[Video de Dojo Jan-Ken-Pon](https://youtube.com/shorts/aIKvy5dolZA)

<table>
<tr>
  <td align="center"><img src="dojo-jan-ken-pon/docs/img/inicio.webp" width="235" alt="Menú del dojo con Saitama y Bang seleccionados"><br><b>Entrada al dojo</b></td>
  <td align="center"><img src="dojo-jan-ken-pon/docs/img/peleadores.webp" width="235" alt="Selector de seis peleadores con sus tiempos de reacción"><br><b>Elección del rival</b></td>
</tr>
<tr>
  <td align="center"><img src="dojo-jan-ken-pon/docs/img/reaccion.webp" width="235" alt="Papel vence a piedra y quedan 195 milisegundos para tomar el martillo"><br><b>195 ms para alcanzar el martillo</b></td>
  <td align="center"><img src="dojo-jan-ken-pon/docs/img/frente-a-frente.webp" width="235" alt="Dos mitades del tatami orientadas hacia lados opuestos del teléfono"><br><b>Dos jugadores, un teléfono</b></td>
</tr>
</table>
