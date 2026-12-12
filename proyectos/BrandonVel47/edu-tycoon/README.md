# EduTycoon: ghost buildings, animated construction crews and map view

[Español](#español) · [English](#english)

**Team project:** [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) · Kotlin · libGDX · Android
**Individual contribution:** Brandon Velázquez Beltrán ([@BrandonVel47](https://github.com/BrandonVel47))
**Pull request:** [JulioCesarCaballero/EDU_Tycoon#23](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/23), merged 4 Dec 2026. My commits: `c56dd1a` (ghost buildings, animated construction, map view) and `838cc65` (construction crews, build timers and queue).

This folder documents my contribution. The source code lives in the team repository and is not duplicated here.

## Español

### Propósito

Mejora la construcción de edificios en el juego:

- **Edificios fantasma:** los edificios sin comprar se muestran en estilo fantasma.
- **Construcción animada:** al comprar un edificio se arma por bloques, con grúa y trabajadores en 3D, y una sola barra de progreso con texto. Las mejoras usan una versión más corta.
- **Cuadrillas de construcción:** cada obra toma tiempo según el edificio y su nivel, con cola de obras, en estilo parecido a Clash of Clans.
- **Vista completa del mapa:** el zoom puede alejarse hasta ver el terreno completo.

### Tecnología y plataformas

- **Archivos principales:** `engine/Cuadrillas.kt`, `engine/ObraEnCurso.kt`, `engine/PlanosDeObra.kt`, `engine/FantasmasEncimados.kt`, `engine/VistaMapa.kt`, `ObraRenderer.kt`, `VentanasDeObra.kt`, `MapaLejano.kt`, y la persistencia en `android/database/`.
- **Pruebas unitarias:** `CuadrillasTest.kt`, `ConstruccionTest.kt`, `FantasmasEncimadosTest.kt`, `MejorasTest.kt`, `VistaMapaTest.kt`.
- **Versión:** 1.3.1 (versionCode 5), build debug. 41 pruebas unitarias nuevas y una matriz de 14 casos de QA en `docs/pruebas.md`.
- **Plataformas probadas:** Android 17 (API 37) en un Samsung Galaxy A56 (SM-A566E), dispositivo físico, incluida la actualización desde `main`. Ver `docs/pruebas.md` del repo del equipo.

### Cómo compilar y ejecutar

1. Clonar [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) y abrirlo en Android Studio.
2. Ejecutar el módulo `android` en un emulador o dispositivo.
3. Comprar un edificio para ver la construcción animada y la cola de cuadrillas.

### Pruebas y límites

- Pruebas unitarias en el módulo `core`, listadas arriba.
- Matriz de pruebas actualizada en `docs/pruebas.md` del repo del equipo.
- Pruebas manuales en dispositivo físico: 14 de 14 casos aprobados (compra, construcción, cuadrillas, cancelación, app en segundo plano o cerrada, accesibilidad y actualización desde `main` con partida guardada).
- Riesgos: la base de datos pasa de la versión 4 a la 5 con migración. Regresar a una versión anterior borra los guardados locales. `GameScreen.kt` cambió mucho y puede tener conflictos con otras ramas.

### Aportación y créditos

Lo que hice:

- Edificios fantasma y construcción animada, con su render en 3D.
- Cuadrillas, tiempos de obra y cola de obras, con persistencia.
- Vista completa del mapa.
- Pruebas unitarias de estos sistemas.

Créditos: el juego original es de Emmanuel Juarez Palma (licencia MIT). Equipo: Julio César Caballero, Manuel Alejandro Aragón y María Guadalupe Hernandez Alvirde. Profesor: M. en C. Gabriel Hurtado Avila.

### Origen

Juego original: [EmmanuelJuarez14/EDU_Tycoon](https://github.com/EmmanuelJuarez14/EDU_Tycoon). Repo del equipo: [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon), PR #23. Integración del curso: [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon).

### Documentación

[README for IAS](docs/README-for-IAS.md). Uso de IA: se usó Claude (Anthropic) para escribir el código, las pruebas unitarias, la matriz de QA y la descripción del PR. Las pruebas manuales las hizo el autor en el dispositivo físico.

## English

### Purpose

Improves building construction in the game: ghost previews for unpurchased buildings, animated construction (blocks, crane and workers in 3D with one progress bar), construction crews with build times by building and level, a build queue, and a full map view.

### Stack and tested platforms

- **Key files:** `engine/Cuadrillas.kt`, `engine/ObraEnCurso.kt`, `engine/PlanosDeObra.kt`, `engine/FantasmasEncimados.kt`, `engine/VistaMapa.kt`, `ObraRenderer.kt`, `VentanasDeObra.kt`, `MapaLejano.kt`, and persistence in `android/database/`.
- **Unit tests:** `CuadrillasTest.kt`, `ConstruccionTest.kt`, `FantasmasEncimadosTest.kt`, `MejorasTest.kt`, `VistaMapaTest.kt`.
- **Tested on:** Android 17 (API 37), Samsung Galaxy A56 (SM-A566E), physical device, including updating from `main`.

### Build and run

1. Clone [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) and open it in Android Studio.
2. Run the `android` module on an emulator or device.
3. Buy a building to see the animated construction and the crew queue.

### Tests and limitations

Unit tests in the `core` module (listed above: 41 new tests) and the test matrix in `docs/pruebas.md`. Manual QA on a physical device: 14 of 14 cases passed (purchase, construction, crews, cancel, app in background or closed, accessibility, and update from `main` with a saved game). Risks: the database moves from version 4 to 5 with a migration, and rolling back deletes local saves.

### Contribution and credits

My work: ghost buildings and animated construction with 3D rendering, crews, build times and queue with persistence, the full map view, and unit tests. Original game by Emmanuel Juarez Palma (MIT). Team: Julio César Caballero, Manuel Alejandro Aragón and María Guadalupe Hernandez Alvirde. Professor: M. en C. Gabriel Hurtado Avila.

## Evidence / Evidencia

Capturas y videos antes y después (mapa completo, compra, mejora, fantasmas y panel de cuadrillas) están en la descripción del PR #23: [JulioCesarCaballero/EDU_Tycoon#23](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/23). La matriz completa de 14 casos está en `docs/pruebas.md` del repo del equipo.

Video explicativo de mi contribución (3 min 43 s): [YouTube](https://www.youtube.com/watch?v=ciAIxBPqX8M).

Screenshots and before/after videos of my contribution are in the description of PR #23 above. The full 14-case QA matrix is in `docs/pruebas.md` of the team repository. Contribution video (3 min 43 s): [YouTube](https://www.youtube.com/watch?v=ciAIxBPqX8M).
