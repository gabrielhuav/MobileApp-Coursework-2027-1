# EsaulTellez · Portafolio del semestre

**Desarrollo de Aplicaciones Móviles Nativas · ESCOM, IPN · 2027-1**

Este semestre trabajé en dos formas de diseñar un combate. En **Freedom Knight** modifiqué qué ocurre cuando cae el caballero y cómo cambia el encuentro al subir la dificultad. En **Dojo Jan-Ken-Pon** desarrollé un duelo para Android donde ganar en piedra, papel o tijera te da apenas una fracción de segundo para alcanzar el martillo.

## Freedom Knight

**Proyecto de equipo · Godot 4.6.3 · GDScript**

### Qué implementé

- **Vidas y reaparición.** En mi primera entrega implementé la pérdida de vidas del caballero. Si todavía le queda una, el juego anuncia cuántas conserva y lo devuelve a la arena. Al agotar la última, muestra los enemigos derrotados y vuelve al menú. Corregí además que el aviso de derrota desapareciera al reaparecer.
- **Puntuación de Arcade.** Añadí al HUD el puntaje de la partida y el récord de Arcade en solitario. Al guardar y cargar se recuperan el puntaje y la dificultad. Una partida antigua sin ese dato arranca en cero. El récord se conserva entre sesiones y queda aislado de LAN y Boss Rush.
- **Enemigos veteranos.** En difícil, el primer lancero avisa con un gesto antes de cargar. También trabajé en el flanqueo y los combos del caballero enemigo, la doble descarga del arquero y los ataques de furia de los jefes. Conservé el selector fácil, medio y difícil para que estos cambios se activen al elegir el reto veterano.

**Qué se verificó.** Documenté en macOS la pérdida de vidas, la reaparición y el fin de partida. El equipo integró la puntuación y la IA en el PR #9. Esa revisión registró 127 comprobaciones locales y pasó la validación de Godot en CI. Para reproducir la apertura de la segunda captura, entra en **Arcade → Solitario → Difícil → Aceptar**.

### Capturas

La primera fila muestra la revisión integrada, ejecutada en macOS. La segunda conserva dos estados de mi primera entrega del sistema de vidas.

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

**Video en YouTube · Freedom Knight** — Pendiente de publicación. <!-- Sustituir “Pendiente de publicación” por el enlace al video de Freedom Knight. -->

## Dojo Jan-Ken-Pon

**Proyecto individual · Android · Kotlin y Jetpack Compose**

### Qué desarrollé

- **Reglas y ritmo.** Dividí la ronda en dos decisiones. Primero eliges piedra, papel o tijera. Después, quien gana busca el martillo y quien pierde intenta cubrirse con el casco. Ajusté el tiempo de reacción de seis rivales. Charanko deja más margen para aprender y Bang obliga a reaccionar enseguida.
- **Tres formas de jugar.** Implementé duelos contra la CPU, un modo para dos personas en el mismo teléfono y partidas por Wi-Fi local. En el modo compartido giré la mitad superior de la pantalla 180° para que cada persona juegue desde su lado de la mesa. En LAN, un teléfono crea la sala y el otro puede encontrarla o introducir su código.
- **Interfaz de combate.** Dibujé el tatami en primera persona con Compose Canvas y animé las manos y los golpes. Di a la elección del gesto y a la del objeto sus propios tiempos. En la captura contra Bang, por ejemplo, papel ya venció a piedra y quedan 195 ms para tocar el martillo.

**Qué se verificó.** La versión de depuración compiló y pasaron las 14 pruebas unitarias del motor de duelo y de la selección de objetos. Las capturas corresponden a un Pixel 9 Pro XL. La prueba entre dos teléfonos por Wi-Fi queda pendiente en esta entrega.

### Capturas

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

**Video en YouTube · Dojo Jan-Ken-Pon** — Pendiente de publicación. <!-- Sustituir “Pendiente de publicación” por el enlace al video de Dojo Jan-Ken-Pon. -->
