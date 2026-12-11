# Five Nights at ESCOM — Noche 2 e Intruso, el profesor malvado

**Proyecto de equipo:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) · GameMaker (GML) con exportación a Android
**Fork del equipo:** [xime-ngrn/Five-Nights-at-ESCOM-Forked](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked)
**Aportación:** en equipo (Entrega 1, característica "Add Night 2").
**PR:** [gabrielhuav/Five-Nights-at-ESCOM#4 — Feature/night 2 and Intruso added](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4) · fusionado el 29/10/2026
**Commit entregado:** [`f62f9f0`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/f62f9f07aaaa22956b6339e7b3842b9de023ef30)

## Español

### Propósito

El juego base solo tenía la Noche 1 y el botón **Continuar** siempre regresaba a ella. Con esta característica el jugador pasa a una **Noche 2** más difícil, donde además de Prismoso aparece un enemigo nuevo: **Intruso, el profesor malvado**, que recorre las cámaras y avanza si el jugador no lo vigila. Si llega a la Cámara 8 sin que nadie lo vea, aparece su screamer y se pierde la partida.

### Ximena Moreno Noguerón

| Elemento | Enlace |
|---|---|
| Issue | [xime-ngrn/Five-Nights-at-ESCOM-Forked#1 — Add Night 2](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/issues/1) |
| Rama | `feature/night-2` |
| SHA base | `7ab6b0399ff609349ae73159be7901c03eb799ae` |
| Mis commits | [`34bdd72`](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/commit/34bdd7219f9c8eff3af19e04a89aab769f13274e) y [`5e6b0da`](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/commit/5e6b0da88b00fc3ac17c51f4f65eb56e834a2919) |
| PR en el fork del equipo | [xime-ngrn/Five-Nights-at-ESCOM-Forked#2](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/pull/2) |
| PR al repositorio del curso | [gabrielhuav/Five-Nights-at-ESCOM#4](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4), aprobado por el profesor ("QA Complete") y fusionado en `f62f9f0` |
| Mi reporte de QA | [Comentario "QA: Night 2"](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/pull/2#issuecomment-6068929878) |

**Trabajo realizado:**

- **Sala de la Noche 2** (`34bdd72`, `rooms/N2/N2.yy`). Se creó la sala `N2` con el sistema de la oficina de la Noche 1: fondo de la oficina, las 19 cámaras, batería, reloj y temporizador de la noche, minimapa, interfaz y Prismoso con todas sus apariciones. La sala pasó de 2 a 54 instancias y la Noche 2 quedó ejecutable de principio a fin, con Prismoso e Intruso activos al mismo tiempo.
- **Intruso retrocede si lo vigilas** (`34bdd72`, `objects/obj_Intruso/Alarm_0.gml`). Cada 10 segundos Intruso revisa si el jugador tiene abierta su cámara exacta. Si lo están viendo, retrocede una cámara (nunca baja de la Cámara 1). Si no, avanza una. Si ya está en la Cámara 8 y nadie lo ve, se dispara su screamer.
- **Flujo entre noches** (`34bdd72`, `objects/obj_WinManager/Alarm_0.gml`). Al ganar la Noche 1 el juego regresa al menú principal para que el jugador use **Continuar**. Los créditos solo se muestran al terminar la última noche disponible.
- **Compilación para Android** (`34bdd72`, `options/android/options_android.yy`). Se cambió el SDK mínimo de 16 a 21, necesario para compilar y ejecutar en un teléfono físico.
- **Screamer propio de Intruso** (`5e6b0da`). Se creó `obj_IntrusoJS`: la imagen del profesor malvado crece hacia la pantalla con un temblor aleatorio y suena su grito (`snd_IntrusoJS`). Después aparece la pantalla "INTRUSO TE HA ATRAPADO" (`spr_IntrusoGO`). Se actualizó el `case 2` de `obj_GOManager` (Create, Alarm 0 y Alarm 1) para que Intruso deje de reutilizar el video de Prismoso. El susto dura 2.5 segundos.
- **QA y revisión.** Se testearon la característica en un Samsung Galaxy A15 (4 de 4 casos aprobados) y se aprobó el PR del equipo con todas las modificaciones de dicho PR.

### Tecnología y plataformas

- **Motor:** GameMaker, con código GML (bloques Drag and Drop y código). El proyecto declara la versión del IDE `2026.0.0.16`.
- **Android:** solo arm64, SDK mínimo 21, SDK objetivo y de compilación 35, Gradle 8.9 y Android Gradle Plugin 8.7.0.
- **Probado en:** Samsung Galaxy A15 (SM-A155M), destino Android VM, GameMaker IDE `2026.0.0.16` / Runtime `2026.0.0.23`, sobre el commit `34bdd72`.
- **Computadora de compilación:** Huawei Matebook 14.
- **No probado:** emuladores (el proyecto solo genera arm64), iOS ni otras plataformas.

### Cómo compilar y ejecutar

1. Instalar GameMaker `2026.0.0.16` (Runtime `2026.0.0.23`) e iniciar sesión.
2. Clonar el repositorio y cambiar al commit entregado:

   ```bash
   git clone https://github.com/gabrielhuav/Five-Nights-at-ESCOM.git
   cd Five-Nights-at-ESCOM
   git checkout f62f9f07aaaa22956b6339e7b3842b9de023ef30
   ```

3. Abrir `Five Nights at ESCOM.yyp`. Si GameMaker ofrece convertir el proyecto, cancelar: significa que la versión instalada es distinta.
4. En *Preferences → Platform Settings → Android*, configurar el SDK, el NDK y el JDK, y presionar **Check Android SDK**.
5. Conectar un teléfono arm64 con la depuración USB activada, elegir el destino **Android** y **VM**, y presionar **Run**.
6. Recorrido para probar la Noche 2:
   1. **Nuevo Juego** → sobrevivir la Noche 1 hasta las 6 AM. El juego regresa al menú.
   2. **Continuar** → entra directo a la Noche 2.
   3. Abrir el panel de cámaras. Intruso empieza en la Cámara 1.
   4. Mantener abierta su cámara cuando se cumplan los 10 segundos: retrocede una cámara.
   5. Cerrar el panel o mirar otra cámara: avanza. Al llegar a la Cámara 8 sin vigilancia aparecen su screamer y la pantalla "INTRUSO TE HA ATRAPADO".

> La rama `main` actual incluye cambios posteriores de otros equipos (por ejemplo, la Noche 3 y la oficina nocturna). Por eso se indica el commit `f62f9f0`.

### Pruebas y límites

Reporte original: [QA: Night 2](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/pull/2#issuecomment-6068929878). Matriz completa del equipo: [`PRUEBAS.md` en `f62f9f0`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/f62f9f07aaaa22956b6339e7b3842b9de023ef30/docs/evidencias/entrega1/PRUEBAS.md).

| # | Caso | Esperado | Resultado |
|---|---|---|---|
| 1 | Ganar la Noche 1 | Tras las 6 AM el juego vuelve al menú; ya no aparecen los créditos | Aprobado |
| 2 | Tocar **Continuar** después de ganar la Noche 1 | Carga directamente la Noche 2 | Aprobado |
| 3 | Intruso solo aparece en la Noche 2 | Intruso está solo en la sala `N2` y nunca aparece en la Noche 1 | Aprobado |
| 4 | Vigilar a Intruso en su cámara | En la siguiente revisión de 10 s retrocede una cámara y nunca baja de la Cámara 1 | Aprobado |

### Créditos

- **Juego original:** Carlos Adrián Hernández Torres ([CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM)).
- **Fork del curso, migración a GameMaker 2026, publicación en Android y revisión del PR #4:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).
- **Equipo de la Noche 2:**
  - José Abel Reyes Castellanos ([@AbelHunt3r](https://github.com/AbelHunt3r)): `obj_Intruso`, su sprite de cámara, la mecánica de vigilancia, el `case 2` inicial en `obj_GOManager`, la matriz de pruebas y el CI.
  - Jonathan Chávez Romero ([@jony-cr26](https://github.com/jony-cr26)): guardado del avance, botón **Continuar** hacia la Noche 2 y apertura del PR #4.
  - Ximena Moreno Noguerón ([@xime-ngrn](https://github.com/xime-ngrn)): sala `N2`, retroceso de Intruso, flujo entre noches, screamer de Intruso y QA en dispositivo.
- *Five Nights at Freddy's* es marca de Scott Cawthon. Este es un fangame no oficial, sin fines de lucro y con fines educativos.

**Recursos nuevos agregados:**

| Recurso | Ruta en el proyecto | Autor u origen | Licencia | Uso de IA |
|---|---|---|---|---|
| Imagen del screamer (profesor malvado) | `sprites/spr_IntrusoJS/` | Profesor Gabriel Hurtado | - | Modificación de la imágen con Gemini Nano Banana 2 |
| Pantalla "INTRUSO TE HA ATRAPADO" | `sprites/spr_IntrusoGO/` | Imagen de Prismoso después de su Screamer | - | Modificación de la imágen con Gemini Nano Banana 2 |
| Grito del screamer | `sounds/snd_IntrusoJS/` | Página de Freesound | [Freesound.org](https://freesound.org/people/miksmusic/sounds/497707/) | - |

### Origen

- Cadena de repositorios: [proyecto original](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM) → [fork del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) → [fork del equipo](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked).
- Commit base: `7ab6b03`. Commit entregado: `f62f9f0`.
- El proyecto base no tiene licencia; se usa solo con fines académicos dentro de GitHub. Detalle en [`LICENCIAS.md`](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/blob/main/docs/LICENCIAS.md).

### Documentación y uso de IA

- Contexto del repositorio para asistentes de IA: [`AGENTS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/AGENTS.md), mantenido por el profesor.
- Ficha de la idea: [`IDEA.md` en `f62f9f0`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/f62f9f07aaaa22956b6339e7b3842b9de023ef30/docs/evidencias/entrega1/IDEA.md).
- **Uso de IA:** Claude (Anthropic) para revisar el código base, solucionar conflictos entre ramas, redactar la documentación de la Entrega 1. Los cambios en GameMaker y las pruebas en el teléfono fueron manuales.

## English

**Purpose.** The base game only had Night 1, and *Continuar* always sent the player back to it. This feature adds a harder **Night 2** where, besides Prismoso, a new enemy appears: **Intruso, the evil professor**. Intruso moves through the cameras and advances whenever the player is not watching him. If he reaches Camera 8 unwatched, his jumpscare plays and the game is lost. The code lives in the team repository; this folder documents my contribution.

**My contribution.** Team feature tracked by [issue #1](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/issues/1) and merged through [gabrielhuav/Five-Nights-at-ESCOM#4](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/4) (squash commit `f62f9f0`). My commits:

- **Night 2 room** ([`34bdd72`](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/commit/34bdd7219f9c8eff3af19e04a89aab769f13274e)): brought Night 1's full office system into room `N2` (office background, 19 cameras, battery, clock and night timer, minimap, UI and Prismoso with all his appearances). The room went from 2 to 54 instances, so Night 2 is playable from start to finish with Prismoso and Intruso active at the same time.
- **Pushback mechanic** (`34bdd72`, `obj_Intruso/Alarm_0.gml`): every 10 seconds, if the player is watching Intruso's exact camera he moves back one camera (never below Camera 1); otherwise he moves forward, and reaching Camera 8 unwatched triggers the jumpscare.
- **Night flow** (`34bdd72`, `obj_WinManager/Alarm_0.gml`): winning Night 1 now returns to the main menu so the player can press *Continuar*. Credits appear only after the last available night.
- **Android build** (`34bdd72`): raised the minimum SDK from 16 to 21 so the game builds and runs on a physical device.
- **Dedicated jumpscare** ([`5e6b0da`](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/commit/5e6b0da88b00fc3ac17c51f4f65eb56e834a2919)): a new `obj_IntrusoJS` zooms the evil professor toward the screen with a random shake and plays `snd_IntrusoJS`, followed by a Game Over screen ("INTRUSO TE HA ATRAPADO"). Case 2 of `obj_GOManager` no longer reuses Prismoso's video, and the scare now lasts 2.5 seconds.
- **QA and review:** tested on a Samsung Galaxy A15 (4/4 scenarios passed, [QA report](https://github.com/xime-ngrn/Five-Nights-at-ESCOM-Forked/pull/2#issuecomment-6068929878)) and approved the team PR.

**Stack and tested platforms.** GameMaker (GML), IDE `2026.0.0.16` / Runtime `2026.0.0.23`, Android arm64 (min SDK 21, target SDK 35). Tested on a Samsung Galaxy A15 (SM-A155M) with the Android VM target, on commit `34bdd72`. Not tested on emulators (the project only builds arm64), iOS or other platforms.

**Build and run.** Install GameMaker `2026.0.0.16`, clone [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM), check out `f62f9f0` and open `Five Nights at ESCOM.yyp` (cancel if GameMaker offers to convert it). Set up the Android SDK, NDK and JDK in *Preferences → Platform Settings → Android*, connect an arm64 phone with USB debugging, choose **Android / VM** and press **Run**. Survive Night 1, press *Continuar* to enter Night 2, then open the cameras: keep Intruso's camera open at a 10-second check and he moves back; ignore him and he advances until Camera 8 triggers his jumpscare.

**Tests and limitations.** All four of my device scenarios passed (see the table above and the team's [`PRUEBAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/f62f9f07aaaa22956b6339e7b3842b9de023ef30/docs/evidencias/entrega1/PRUEBAS.md)). The device QA ran on `34bdd72`, before the dedicated jumpscare (`5e6b0da`) was added. [PENDING: state whether the jumpscare was tested afterwards.] Only one physical phone was used, and the repository CI does not build the game, so all tests were manual. When the PR was merged, four cases in the team matrix were still pending (LIM-02, REG-03, NAV-04 and A11Y-05).

**Credits.** Original game by Carlos Adrián Hernández Torres. Course fork, GameMaker 2026 migration, Android release and PR review by @gabrielhuav. Night 2 team: José Abel Reyes Castellanos (@AbelHunt3r) for `obj_Intruso`, his camera sprite, the camera-watch mechanic, the initial jumpscare wiring, the test matrix and CI; Jonathan Chávez Romero (@jony-cr26) for saving and *Continuar*; and me for the items above. *Five Nights at Freddy's* is a trademark of Scott Cawthon; this is an unofficial, non-profit, educational fangame.

**AI use.** Used Claude (Anthropic) to review the base code, draft the Entrega 1 documents. GameMaker changes and ran the device tests myself.

## Evidencias / Evidence

| Archivo | Qué se comprueba / What it shows |
|---|---|
| ![Fin de la Noche 1](docs/01-noche1-final.gif) | **ES:** La Noche 1 termina a las 6 AM y el juego vuelve al menú, sin créditos (caso 1). **EN:** Night 1 ends at 6 AM and the game returns to the menu, without credits (scenario 1). |
| ![Inicio de la Noche 2](docs/02-noche2-inicio.gif) | **ES:** Inicio de la Noche 2 en la oficina, con reloj, láser y batería. **EN:** Beggining of Night 2 in the office, with clock, laser and battery. |
| ![Cómo jugar contra Intruso](docs/03-intruso-en-camaras.gif) | **ES:** Intruso en el panel de cámaras, con el minimapa y la cámara activa. **EN:** Intruso in the camera panel, with the minimap and the active camera. |
| ![Screamer de Intruso](docs/04-intruso-screamer.gif) | **ES:** Screamer del profesor malvado. **EN:** The evil professor's jumpscare. |
| ![Game Over de Intruso](docs/05-intruso-game-over.png) | **ES:** Pantalla "INTRUSO TE HA ATRAPADO". **EN:** The "INTRUSO TE HA ATRAPADO" Game Over screen. |

Grabaciones tomadas en Samsung Galaxy A15 el 10/12/2026. / Recordings taken on Samsung Galaxy A15 on 2026-12-10.