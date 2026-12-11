# Defensa ESCOM

**Team project:** [Julio-Olascoaga/defensa-escom](https://github.com/Julio-Olascoaga/defensa-escom) · Godot Engine 4 (GDScript) · Android and PC
**Delivered version:** v1.6 (Block 12), `main` at commit [`23bdcb5`](https://github.com/Julio-Olascoaga/defensa-escom/commit/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f). The latest tag is [`v1.4`](https://github.com/Julio-Olascoaga/defensa-escom/releases/tag/v1.4), the build uploaded to Google Play closed testing.
**Submitted by:** Reyes Olascoaga Julio César ([@Julio-Olascoaga](https://github.com/Julio-Olascoaga)) · DAMN 2027-1 · IPN ESCOM · Group 7CV4

The game code lives in its own repository. This folder documents the project, what each team member built and the evidence, and links the source commits.

## Español

### Propósito

Defensa ESCOM es un juego de defensa de carriles para Android con humor escolar de la ESCOM (IPN). El jugador coloca defensores (Café, Laptop, Firewall, USB, Calculadora científica, Router lento y Ctrl+Z) en un tablero de 5 × 9 para detener a los "arquetipos de profesor" antes de que lleguen a la escuela. La versión entregada (v1.6) tiene una campaña de 8 semestres con 2 mundos jugables y 12 niveles: ESCOM y la Biblioteca Central. Incluye al Director como narrador con tutorial guiado, un mapa de la carrera con calificaciones de 6 a 10, Extraordinarios, personajes animados por partes con daño en 3 etapas, música y efectos originales, guardado con migración de versiones anteriores y dos jefes: *El examen final* y *La Profesora del Proyecto Final*.

### Tecnología y plataformas

- **Implementado con:** Godot Engine 4.4 o posterior (versión estándar, no .NET), GDScript y el renderizador Compatibility. Los niveles, mundos, cartas, enemigos y diálogos son Custom Resources (`.tres`), por lo que se agrega contenido sin tocar scripts.
- **Probado en:** Godot 4.7 en PC (escritorio) con las pruebas automáticas del proyecto, y el AAB release v1.4 (min SDK 24, target SDK 36, arm64-v8a y armeabi-v7a) subido a la prueba cerrada de Google Play.
- No se probó en iOS.

### Cómo compilar y ejecutar

1. Clonar [Julio-Olascoaga/defensa-escom](https://github.com/Julio-Olascoaga/defensa-escom) y, si se quiere la versión exacta, `git checkout 23bdcb5`.
2. Abrir Godot 4.4+, elegir **Import** y seleccionar `project.godot`.
3. Presionar **F5**. El juego inicia en la pantalla de Inicio → *Jugar* → mapa de la carrera → nivel.
4. Android: *Proyecto → Exportar → Android* con las plantillas de exportación, OpenJDK 17 y el Android SDK configurados. El preset y el keystore no se versionan.
5. Para revisar todos los niveles sin jugar la campaña: en una build debug, tocar 5 veces el logo de Inicio y activar *Desbloquear todos los niveles* (no guarda nada mientras está activo).

### Pruebas y límites

- **Pruebas automáticas (v1.6):** 630/630 comprobaciones de regresión de los bloques 1 a 11, 88/88 del bloque 12 y 49/49 de un recorrido scripted de los 12 niveles desde Inicio, con los menús y oleadas reales. Detalle en [`docs/tech-note-v1.6.md`](https://github.com/Julio-Olascoaga/defensa-escom/blob/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f/docs/tech-note-v1.6.md).
- **Balance:** revisado con un bot rápido y uno lento en los 12 niveles (resultados en la nota técnica).
- **Límites:** el arte de los 8 personajes nuevos de v1.6, las decoraciones y las miniaturas del mapa son provisionales; la prueba de 50 fps en un celular con los personajes animados está pendiente; los mundos 3 a 8 aparecen como *Próximamente*. La versión publicada en Google Play es la v1.4, no la v1.6.

### Aportación y créditos

Proyecto de equipo de 4 integrantes. El repositorio es de Julio-Olascoaga y cada bloque llegó a `main` por commit o PR. La tabla resume quién hizo cada bloque según el [historial de commits](https://github.com/Julio-Olascoaga/defensa-escom/commits/main).

| Bloque | Versión | Contenido | Integrante | Commit / PR |
|---|---|---|---|---|
| 1 | v0.1 | Base del proyecto: tablero de 5 × 9, toques por celda, menú de pausa | Reyes Olascoaga Julio César | [`76f1448`](https://github.com/Julio-Olascoaga/defensa-escom/commit/76f1448) |
| 2 | v0.2 | Defensores (Café, Laptop, Firewall), orbes de energía y economía | Hernández Alonso Diego Raymundo | [PR #2](https://github.com/Julio-Olascoaga/defensa-escom/pull/2) |
| 3 | v0.3 | Enemigos, combate, oleada de prueba y panel de derrota | Reyes Olascoaga Julio César | [PR #3](https://github.com/Julio-Olascoaga/defensa-escom/pull/3) |
| 4 | v0.4 | Niveles definidos por datos y flujo del Mundo 1 | Martínez Martínez Carlos Daniel | [PR #4](https://github.com/Julio-Olascoaga/defensa-escom/pull/4) |
| 5 | v0.5 | Guardado de progreso, pantalla de carga y estados de error | Cruz Villa Miguel Ángel | [PR #5](https://github.com/Julio-Olascoaga/defensa-escom/pull/5) |
| 5 | v0.5.1 | Correcciones de la revisión del bloque 5 | Hernández Alonso Diego Raymundo | [PR #6](https://github.com/Julio-Olascoaga/defensa-escom/pull/6) |
| 6 | v1.0 | Jefe final, arte final y pulido | Hernández Alonso Diego Raymundo | [PR #7](https://github.com/Julio-Olascoaga/defensa-escom/pull/7) |
| 7 | v1.1 | Cimientos 2.0: datos de campaña, guardado v2, transiciones, buses de audio y comportamiento en Android | Hernández Alonso Diego Raymundo | [PR #8](https://github.com/Julio-Olascoaga/defensa-escom/pull/8) |
| 8 | v1.2 | Mapa de la carrera, selección de nivel, calificaciones, Extraordinarios y Ajustes | Reyes Olascoaga Julio César | [PR #9](https://github.com/Julio-Olascoaga/defensa-escom/pull/9) |
| 9 | v1.3 | El Director, tutorial guiado y Expediente | Cruz Villa Miguel Ángel | [PR #10](https://github.com/Julio-Olascoaga/defensa-escom/pull/10) |
| 10 | v1.4 | Animación por partes y daño en 3 etapas | Martínez Martínez Carlos Daniel | [PR #11](https://github.com/Julio-Olascoaga/defensa-escom/pull/11) |
| 11 | v1.5 | Escenarios del IPN y audio | Hernández Alonso Diego Raymundo | [PR #12](https://github.com/Julio-Olascoaga/defensa-escom/pull/12) |
| 12 | v1.6 | Mundo 1 con 6 niveles, Mundo 2, 4 cartas, 3 enemigos y jefe del Mundo 2 | Reyes Olascoaga Julio César | [PR #13](https://github.com/Julio-Olascoaga/defensa-escom/pull/13) |
| — | — | Desbloqueo de niveles en el panel de depuración | Reyes Olascoaga Julio César | [PR #15](https://github.com/Julio-Olascoaga/defensa-escom/pull/15) |

Integrantes y cuentas de GitHub: Cruz Villa Miguel Ángel ([@MiguelCruz10](https://github.com/MiguelCruz10)), Hernández Alonso Diego Raymundo ([@DiegoRHA030427](https://github.com/DiegoRHA030427)), Martínez Martínez Carlos Daniel ([@Carlos-Daniel-MM](https://github.com/Carlos-Daniel-MM)) y Reyes Olascoaga Julio César ([@Julio-Olascoaga](https://github.com/Julio-Olascoaga)), dueño del repositorio, quien también fusionó los PR #2 y #3.

**Licencias de recursos:** la fuente Nunito usa la SIL Open Font License (`art/fonts/OFL.txt`). La música y los efectos los generó el equipo con código (`tools/audio_src/make_audio.py`). El repositorio no tiene un archivo de licencia del código.

### Origen

[Julio-Olascoaga/defensa-escom](https://github.com/Julio-Olascoaga/defensa-escom), `main` en [`23bdcb5`](https://github.com/Julio-Olascoaga/defensa-escom/commit/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f) (v1.6 más el interruptor de depuración). Última etiqueta: `v1.4`.

### Documentación

- [README del juego](https://github.com/Julio-Olascoaga/defensa-escom/blob/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f/README.md): arquitectura, cómo agregar niveles, mundos, cartas y enemigos sin scripts.
- Notas técnicas y flujo de Git por bloque en [`docs/`](https://github.com/Julio-Olascoaga/defensa-escom/tree/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f/docs).

## English

**Defensa ESCOM** is a lane defense game for Android and PC with ESCOM (IPN) school humor, built by a 4-person team with Godot 4 and GDScript. The player places defenders on a 5 × 9 board to stop cartoon teacher archetypes. Version 1.6 has a career of 8 semesters with 2 playable worlds and 12 levels, a narrator with a guided tutorial, grades from 6 to 10, cut-out animated characters with 3-stage damage, original music and effects, a versioned save file with migrations, and two bosses. Levels, worlds, cards, enemies and dialogues are data resources, so content grows without new scripts.

- **Stack and platforms:** Godot 4.4+ (tested on 4.7, desktop), Compatibility renderer, Android AAB v1.4 in Google Play closed testing (min SDK 24, target SDK 36). Not tested on iOS.
- **Build and run:** clone the source repository, import `project.godot` in Godot 4.4+ and press F5. Android export needs the export templates, OpenJDK 17 and the Android SDK; the preset and keystore are not in the repository.
- **Tests:** 630/630 regression checks, 88/88 Block 12 checks and a 49/49 scripted playthrough of the 12 levels ([tech note v1.6](https://github.com/Julio-Olascoaga/defensa-escom/blob/23bdcb5c8fa83fb9fec58a7bb18bb32a98dd4e6f/docs/tech-note-v1.6.md)).
- **Limitations:** placeholder art for the 8 new characters, decorations and map thumbnails; the 50 fps phone test with animated characters is pending; worlds 3 to 8 are "coming soon"; Google Play has v1.4, not v1.6.
- **Contributions by member** (from the commit history; links in the table above):
  - **Reyes Olascoaga Julio César** (repository owner): Block 1 foundations (v0.1), Block 3 enemies and combat (v0.3), Block 8 career map, level select and grades (v1.2), Block 12 World 2 with new cards, enemies and boss (v1.6), and the debug level unlock.
  - **Hernández Alonso Diego Raymundo:** Block 2 defenders and energy (v0.2), Block 5 review fixes (v0.5.1), Block 6 final boss, art and polish (v1.0), Block 7 foundations 2.0 (v1.1) and Block 11 IPN locations and audio (v1.5).
  - **Martínez Martínez Carlos Daniel:** Block 4 data-driven levels (v0.4) and Block 10 cut-out animation and progressive damage (v1.4).
  - **Cruz Villa Miguel Ángel:** Block 5 save system and error states (v0.5) and Block 9 the Director, guided tutorial and Expediente (v1.3).
- **Credits:** Nunito font under the SIL OFL; music and sound made by the team with code.

## Evidencias / Evidence

All screenshots are full 1280 × 720 captures of the game running in Godot, taken from the source repository's `docs/img/`.

![Home screen](docs/img/v1.1-home.png)
Inicio con *Continuar* en el nivel guardado (v1.1). / Home screen resuming the saved level.

![Career map](docs/img/v1.2-map.png)
Mapa de la carrera con semestres disponibles, bloqueados y *Próximamente* (v1.2, antes de abrir el Mundo 2). / Career map built from `campaign.tres`.

![The Director](docs/img/v1.3-world-intro.png)
The Director welcomes the player to the semester with a dialogue box. / Narrator dialogue.

![Guided tutorial](docs/img/v1.3-tutorial-lane.png)
Guided tutorial in *Primer día*: arrow and speech bubble. / Tutorial step.

![Combat with animated puppets](docs/img/v1.4-combat.png)
Combat with cut-out animated defenders and enemies. / Core gameplay.

![Victory with grade](docs/img/v1.2-victory.png)
Victory panel with the 6–10 grade stamp. / Grading system.

![World 1 at night](docs/img/v1.5-escom-night.png)
ESCOM background at night for the boss level. / IPN location and time of day.

![World 2 level select](docs/img/v1.6-level-select-w2.png)
World 2 (Biblioteca Central) level select with 6 levels. / Delivered v1.6 content.

![New enemies](docs/img/v1.6-enemies.png)
La Bibliografía, El Proyecto en Equipo and El Retardo in combat. / New enemy abilities.

![New cards](docs/img/v1.6-cards.png)
USB, Calculadora y Router en combate con la barra de 6 cartas. / New defenders and the 6-card bar.

![World 2 boss](docs/img/v1.6-boss-phase2.png)
La Profesora del Proyecto Final in phase 2. / Boss of World 2.

![Expediente](docs/img/v1.3-expediente-cards.png)
Expediente with the cards met so far. / In-game encyclopedia.
