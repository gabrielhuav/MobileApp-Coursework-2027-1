# README for IAS: ghost buildings, construction crews and map view · EduTycoon

## Español

### Identificación y fuentes

- Responsable: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Corte documental: **10 de diciembre de 2026**.
- [Ficha del proyecto](../README.md).
- PR: [JulioCesarCaballero/EDU_Tycoon#23](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/23), fusionado el 4 de diciembre de 2026. Mis commits: `c56dd1a` y `838cc65`.
- Issue cerrado: #22.
- Matriz de QA: `docs/pruebas.md` del repo del equipo.

### Decisiones técnicas

- **Edificios fantasma:** los edificios sin comprar se muestran con transparencia gradual cuando cubren uno ya comprado.
- **Construcción animada:** la obra se arma por bloques, con grúa y trabajadores en 3D. Las mejoras remodelan la zona por zonas.
- **Cuadrillas:** hasta 3 cuadrillas, cola de hasta 5 obras, tiempo de obra según precio y nivel, opción de terminar al instante, reordenar y cancelar. Cancelar devuelve la mitad si la obra está en curso y el total si está en cola.
- **Persistencia:** las obras siguen avanzando con la app en segundo plano o cerrada.
- **Base de datos:** la versión pasa de 4 a 5, con la columna `obrasJson` y una migración. Volver a una versión anterior borra los guardados locales.
- **Riesgo de conflicto:** `GameScreen.kt` cambió mucho y puede chocar con otras ramas abiertas.

### Estado

- Fusionado en `main`. Versión 1.3.1 (versionCode 5).
- Pruebas unitarias nuevas: 41.
- Pruebas manuales en dispositivo físico: 14 de 14 casos aprobados, incluida la actualización desde `main` con partida guardada.

### Uso de IA y verificación

- Herramienta: Claude (Anthropic), usada para escribir el código, las pruebas unitarias, la matriz de QA y la descripción del PR.
- Las pruebas manuales las hizo el autor en su dispositivo físico (Samsung Galaxy A56, SM-A566E, Android 17).
- Verifiqué los datos de este README contra la descripción del PR #23 y el código del repo del equipo.

## English

### Identification and sources

- Author: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Documentation date: **December 10, 2026**.
- [Project record](../README.md).
- PR: [JulioCesarCaballero/EDU_Tycoon#23](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/23), merged on December 4, 2026. My commits: `c56dd1a` and `838cc65`.
- Closed issue: #22.
- QA matrix: `docs/pruebas.md` in the team repository.

### Technical decisions

- **Ghost buildings:** unpurchased buildings are drawn with gradual transparency when they overlap an owned building.
- **Animated construction:** the build goes block by block, with a 3D crane and workers. Upgrades remodel the zone zone by zone.
- **Crews:** up to 3 crews, a queue of up to 5 jobs, build times by price and level, finish now, reorder and cancel. Cancelling refunds half if the job is in progress and the full amount if it is queued.
- **Persistence:** jobs keep progressing while the app is in the background or closed.
- **Database:** the version moves from 4 to 5, with a new `obrasJson` column and a migration. Rolling back to an earlier version deletes local saves.
- **Conflict risk:** `GameScreen.kt` changed a lot and may conflict with other open branches.

### Status

- Merged into `main`. Version 1.3.1 (versionCode 5).
- New unit tests: 41.
- Manual tests on a physical device: 14 of 14 cases passed, including the update from `main` with a saved game.

### AI use and verification

- Tool: Claude (Anthropic), used to write the code, unit tests, QA matrix and PR description.
- Manual tests were performed by the author on a physical device (Samsung Galaxy A56, SM-A566E, Android 17).
- I verified this document's data against the PR #23 description and the team repository code.
