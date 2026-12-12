# EDU_Tycoon: QA de la dificultad del rival (Edutycoon-IA 2)

**Proyecto de equipo:** [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon) · Kotlin + libGDX (Android)
**Aportación:** individual dentro de un PR de equipo (Javier de Jesus Gamez Rosas, [@Javier-Gamez](https://github.com/Javier-Gamez))
**PR:** [gabrielhuav/EDU_Tycoon#10](https://github.com/gabrielhuav/EDU_Tycoon/pull/10), fusionado el 05/12/2026 (commit de fusión `20d5e43`)
**Video:** [recorrido de EDU Tycoon (1 min)](https://youtu.be/24CzgLC0EOA)

## Español

### Propósito

EDU_Tycoon es un juego para administrar una escuela del IPN y competir contra un instituto rival controlado por IA. El PR #10 agrega
niveles de dificultad del rival (Sin rival, Fácil, Normal y Difícil) y la ventana «Inteligencia del rival», que muestra su estado, su
siguiente decisión y sus últimas acciones. **El código de esa función lo escribió [@jesusGoliat](https://github.com/jesusGoliat).**
Esta carpeta documenta **mi parte: el QA en un celular físico y la declaración de uso de IA** de ese PR.

### Mi aportación

| Elemento | Enlace |
|---|---|
| Pull request | [gabrielhuav/EDU_Tycoon#10](https://github.com/gabrielhuav/EDU_Tycoon/pull/10) (fusionado, aprobado) |
| Rama | `feature/20-rival-difficulty` en el fork de jesusGoliat |
| CP-R12 · guardar, salir y recargar con «Fácil» | [`6fbd50d`](https://github.com/gabrielhuav/EDU_Tycoon/commit/6fbd50d) y, para la repetición en segundo plano, [`3f9e051`](https://github.com/gabrielhuav/EDU_Tycoon/commit/3f9e051) |
| CP-R13 · áreas táctiles, contraste y texto ampliado | [`026740f`](https://github.com/gabrielhuav/EDU_Tycoon/commit/026740f) |
| CP-R14 · actualizar desde la versión base | [`342a6a1`](https://github.com/gabrielhuav/EDU_Tycoon/commit/342a6a1) |
| Declaración de uso de IA | [`b704eb2`](https://github.com/gabrielhuav/EDU_Tycoon/commit/b704eb2) y [`747f58c`](https://github.com/gabrielhuav/EDU_Tycoon/commit/747f58c) (`docs/rival-ia.md`, sección «Uso de asistentes de IA») |
| Capturas del QA | [comentario en el PR](https://github.com/gabrielhuav/EDU_Tycoon/pull/10#issuecomment-7424536122) |
| Ficha de evidencia | `docs/evidencia/edutycoon-ia-2/pruebas-javier.md` en el repositorio del equipo |
| Revisión del PR | «QA Complete» de [@gabrielhuav](https://github.com/gabrielhuav) ([comentario](https://github.com/gabrielhuav/EDU_Tycoon/pull/10#issuecomment-7441340057)) |

Todos mis commits son solo de documentación y evidencia (`docs/evidencia/edutycoon-ia-2/`, `docs/pruebas.md`, `docs/rival-ia.md`). No modifiqué código del juego.

### Tecnología y plataformas

- **Implementado en:** Android, Kotlin y libGDX (dentro del proyecto del equipo).
- **Probado en:** Samsung SM-G998U, Android 14 (API 34), celular físico por USB (sin emulador), el 04/12/2026, con el APK de depuración de `b9263c0`.
- **Video de esta entrega:** grabado el 11/12/2026 en el mismo celular, con la versión instalada en ese momento.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon) y abrirlo en Android Studio (o usar `./gradlew`).
2. Instalar el APK de depuración en un celular Android con `adb install -r`.
3. Menú principal → **Nueva partida** y elegir la dificultad del rival. En el juego: engrane → **Inteligencia del rival**.

No se necesita ninguna clave ni secreto.

### Pruebas y límites

Detalle completo de cada caso, con logs de `adb logcat`, en la ficha de evidencia del repositorio del equipo.

| Caso | Resultado |
|---|---|
| CP-R12 · guardar, salir y recargar con «Fácil» | Pasa. El panel conserva «Fácil», dinero y edificios, también tras 65 s en segundo plano. |
| CP-R13 · áreas táctiles, contraste y texto ampliado | **No pasa.** Los botones «Cancelar» y «Comenzar» miden 41.6 dp (menos de 48 dp) y, con `font_scale` 2.0, el texto del juego no cambia. El contraste sí supera 4.5:1. |
| CP-R14 · actualizar desde la versión base | Pasa. La partida guardada con la versión base se carga con la nueva y el panel funciona. |

Límites: las medidas de CP-R13 se tomaron sobre las capturas y no con una herramienta de accesibilidad; no probé TalkBack. El video es un recorrido corto, no un reemplazo de la evidencia de QA.

### Créditos

- Proyecto y código del PR: [@gabrielhuav](https://github.com/gabrielhuav) y [@jesusGoliat](https://github.com/jesusGoliat). El repositorio es MIT.
- Revisión del PR: [@Alexis177](https://github.com/Alexis177) y [@gabrielhuav](https://github.com/gabrielhuav).

### Uso de IA

Usé **Claude (Anthropic) mediante Claude Code** para compilar y correr las pruebas unitarias, ejecutar CP-R12 a CP-R14 en mi celular
(el agente instaló los APK, operó el juego y tomó capturas y logs con `adb`), redactar la ficha de evidencia y publicar las capturas en el PR.
Para el video de esta entrega también usó `adb`, `scrcpy` y `ffmpeg` para grabar, recortar y subtitular. Preparó además un borrador de revisión
que **no publiqué**. Hecho por mí: el alcance, la revisión de los resultados y la aprobación del texto. La declaración completa del equipo está en
`docs/rival-ia.md` del repositorio del equipo y la documentación para IA en su carpeta
[`README_for_IAs`](https://github.com/gabrielhuav/EDU_Tycoon/tree/main/README_for_IAs).

### Origen

Repositorio: [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon). Mi trabajo está en el PR #10, fusionado con el commit `20d5e43a0cb3d93f1802b815e1704ed576733328`.

## English

**EDU_Tycoon** is a school-management game (Kotlin + libGDX, Android) where you compete against an AI rival. PR #10 added rival difficulty levels
(No rival, Easy, Normal, Hard) and a "Rival intelligence" panel. The feature code is by @jesusGoliat. **My part is the QA on a physical phone and the
AI-use declaration** for that PR: test cases CP-R12 (save, quit and reload with Easy: pass), CP-R13 (touch targets, contrast and large text: **fail**,
the Cancel/Start buttons are 41.6 dp, below 48 dp) and CP-R14 (update from the base version: pass), with `adb logcat` logs and screenshots.
Tested on a Samsung SM-G998U (Android 14, API 34), USB, no emulator. All my commits are documentation and evidence only; I did not change game code.
The [video](https://youtu.be/24CzgLC0EOA) is a one-minute walkthrough recorded on 11/12/2026. AI use: Claude Code ran the build and tests, drove the phone with `adb`,
captured evidence and edited the video; I defined the scope, reviewed the results and approved the text. Details are in the Spanish sections above.

## Evidencias / Evidence

Capturas del recorrido en video (11/12/2026), recortadas del video para que se vea solo la pantalla del juego. Las capturas originales del QA están en el [comentario del PR](https://github.com/gabrielhuav/EDU_Tycoon/pull/10#issuecomment-7424536122).

**Selector de dificultad.** Se puede elegir «Sin rival», «Fácil», «Normal» o «Difícil» antes de empezar.

![Selector de dificultad con Normal elegido](docs/img/01_selector_dificultad.jpg)

**Inteligencia del rival.** Muestra la dificultad, el estado, la próxima decisión y su motivo, el dinero, la cuota y las últimas acciones.

![Panel Inteligencia del rival](docs/img/02_inteligencia_rival.jpg)

**Estadísticas.** Dinero, edificios, alumnos, ingresos por ciclo y comparación de mercado con el rival.

![Ventana de estadísticas](docs/img/03_estadisticas.jpg)

**Guardar partida.** Selección de ranura; en el QA se comprobó que la dificultad se conserva al cargar.

![Selección de ranura para guardar](docs/img/04_guardar_partida.jpg)
