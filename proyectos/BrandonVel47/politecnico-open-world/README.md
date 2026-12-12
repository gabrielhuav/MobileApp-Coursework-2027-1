# Politécnico Open World: Extraordinary finishers and Resit Exam practice mode

[Español](#español) · [English](#english)

**Team project:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Kotlin Multiplatform / Compose
**Individual contribution:** Brandon Velázquez Beltrán ([@BrandonVel47](https://github.com/BrandonVel47))
**Pull request:** [gabrielhuav/PolitecnicoOpenWorld#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151), merged. Author commit `eb65aeaa`, 8 Oct 2026.

This folder documents my contribution. The source code lives in the team repository and is not duplicated here.

## Español

### Propósito

Agrega al juego de combate de POW dos cosas:

- **Remates "Extraordinarios"** estilo Mortal Kombat para algunos personajes, con su lógica de activación y su overlay de presentación.
- **Modo "Examen Extraordinario"**: práctica con rival y escenario al azar, sin límite de tiempo, con una marca de distancia en jerga roja/verde.

### Tecnología y plataformas

- **Implementado en:** código común de KMP (`shared/src/commonMain`), con controladores para Android y para la versión offline.
- **Archivos principales:** `SfFinisher.kt`, `StreetFighterRemate.kt`, `StreetFighterExtraordinario.kt`, `SfExtraordinarioOverlay.kt`, `SfJerga.kt`, `SfSceneRenderer.kt`, `SfFinisherTest.kt`.
- **Cambio:** 18 archivos, 1,833 líneas agregadas y 15 eliminadas.
- **Plataformas probadas:** Android 16 (API 36) en un Samsung Galaxy A56 (SM-A566E), dispositivo físico, idioma español. Entorno: Windows 11, Android Studio Quail 3 2026.1.3, compileSdk 36, minSdk 24. Build debug de la rama, versión 1.0.0.18.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) y abrirlo en Android Studio.
2. Ejecutar la configuración `app` en un emulador o dispositivo Android.
3. Entrar al modo de combate de Street Fighter. Para ver los remates, usar un personaje que los tenga. Para el modo práctica, abrir el menú y elegir "Examen Extraordinario".

### Pruebas y límites

- Pruebas unitarias en `SfFinisherTest.kt`: 19 de 19 aprobadas.
- Pruebas manuales: 7 de 8 casos aprobados (combate normal, modo práctica, condición alterna, regresión del fin de ronda, navegación y accesibilidad con texto grande). Compatibilidad con otro dispositivo o idioma no se ejecutó.
- Hallazgos: H-1 (el Charro Negro se hundía al inicio de su remate) y H-3 (el botón OCULTAR se cortaba con texto grande) están corregidos. H-2 (con el texto del sistema al máximo no se llega a "Otros modos") es preexistente y está fuera del alcance de este PR.
- Límites conocidos: solo sin conexión; los remates en línea están excluidos a propósito. TalkBack no se probó. Los textos dibujados en la escena no cambian con el tamaño de fuente del sistema. El patrón de la jerga se basa en una foto de referencia de internet y podría reemplazarse por arte original.

### Aportación y créditos

Lo que hice:

- Diseño y lógica de los remates Extraordinarios.
- Modo "Examen Extraordinario" y su overlay.
- Jerga roja/verde como marcador de distancia.
- Pruebas unitarias de los remates.

Crédito al equipo y al profesor, [@gabrielhuav](https://github.com/gabrielhuav), por el proyecto base.

### Origen

Repositorio de origen: [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld). Commit de mi aportación: `eb65aeaa`.

### Documentación

[README for IAS](docs/README-for-IAS.md). Uso de IA: Claude (Anthropic) como asistente de código y documentación. Verifiqué los datos de este README contra el PR #151 y el repositorio de QA. Las pruebas y capturas son del autor en su dispositivo.

[README for IAS](docs/README-for-IAS.md). AI use: Claude (Anthropic) as a code and documentation assistant. I verified this README's data against PR #151 and the QA repository. Tests and screenshots were done by the author on his device.

## English

### Purpose

Adds two features to the POW fighting game:

- **"Extraordinary" finishers** in Mortal Kombat style for some characters, with their activation logic and presentation overlay.
- **"Resit Exam" practice mode**: random opponent and stage, no time limit, with a red/green distance marker.

### Stack and tested platforms

- **Implemented in:** KMP common code (`shared/src/commonMain`), with Android and offline controllers.
- **Key files:** `SfFinisher.kt`, `StreetFighterRemate.kt`, `StreetFighterExtraordinario.kt`, `SfExtraordinarioOverlay.kt`, `SfJerga.kt`, `SfSceneRenderer.kt`, `SfFinisherTest.kt`.
- **Change size:** 18 files, +1,833 / −15 lines.
- **Tested on:** Android 16 (API 36), Samsung Galaxy A56 (SM-A566E), physical device, Spanish language. Environment: Windows 11, Android Studio Quail 3 2026.1.3, compileSdk 36, minSdk 24. Debug build, app version 1.0.0.18.

### Build and run

1. Clone [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) and open it in Android Studio.
2. Run the `app` configuration on an emulator or Android device.
3. Enter the Street Fighter combat mode. Use a character that has finishers to see them. For practice mode, open the menu and choose "Examen Extraordinario".

### Tests and limitations

- Unit tests for the finishers in `SfFinisherTest.kt`.
- Unit tests in `SfFinisherTest.kt`: 19 of 19 passed.
- Manual tests: 7 of 8 cases passed (normal fight, practice mode, alternate condition, end-of-round regression, navigation, large-font accessibility). Compatibility with another device or language was not run.
- Findings: H-1 (Charro Negro sank at the start of his finisher) and H-3 (OCULTAR button cut with large font) are fixed. H-2 (the "Other modes" menu cannot be reached with the system font at maximum) is pre-existing and out of scope.
- Known limits: offline only; online finishers are excluded on purpose. TalkBack was not tested. Text drawn in the scene does not follow the system font size. The jerga pattern is based on an internet reference photo and could be replaced with original art.

### Contribution and credits

My work: design and logic of the Extraordinary finishers, the Resit Exam practice mode and its overlay, the red/green distance marker, and unit tests. Credit to the team and to the course instructor, [@gabrielhuav](https://github.com/gabrielhuav), for the base project.

## Evidence / Evidencia

Screenshots in `docs/img/`:

![CP-02: EXAMEN EXTRAORDINARIO button in the modes menu](docs/img/cp02-boton-menu.jpeg)
![CP-02: selector with the 3 fighters that have an Extraordinary](docs/img/cp02-selector.jpeg)
![CP-06: 19 unit tests passed](docs/img/cp06-tests-19-passed.png)
![CP-07: STEPS panel before the fix (OCULTAR cut off)](docs/img/cp07-pasos-antes.jpeg)
![CP-07: STEPS panel after the fix (OCULTAR complete)](docs/img/cp07-pasos-despues.jpeg)

Videos (too large for this repo, linked):
- Video 1 (CP-01, CP-04): Charro Negro's PACTO COBRADO in a normal fight, and the end of round 1.
- Video 2 (CP-02, CP-05): La Tzitzimime's NOCHE SIN SOL in practice mode, and exit to the selector.
- Video 3 (CP-03): La Llorona's failed attempt and EL RÍO TE LLEVA.

Full QA plan and evidence: [BrandonVel47/Examen1-POW-QA](https://github.com/BrandonVel47/Examen1-POW-QA) ([docs/pruebas.md](https://github.com/BrandonVel47/Examen1-POW-QA/blob/main/docs/pruebas.md), [evidencias](https://github.com/BrandonVel47/Examen1-POW-QA/tree/main/evidencias)). PR description: [gabrielhuav/PolitecnicoOpenWorld#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151).
