# README for IAS: P5 day in progress and P6 day summary · ESCOM Tycoon

## Español

### Identificación y fuentes

- Responsable: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Corte documental: **10 de diciembre de 2026**.
- [Ficha del proyecto](../README.md).
- PR: [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles#18](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles/pull/18), fusionado el 4 de diciembre de 2026. Mi commit: `80b042a`, fusionado en `ecf2f04`.
- Issue cerrado: #16.

### Decisiones técnicas

- **Reloj del día:** de 7:00 a 15:00, con receso a las 11:00 como hora pico y botón para adelantar el tiempo.
- **Pausa:** el botón de menú y el botón atrás de Android pausan el reloj. La app en segundo plano también lo detiene.
- **Guardado:** al terminar el día se guarda la partida. Si falla, aparece un diálogo para reintentar antes del resumen.
- **Resumen:** ventas, sobrante e ingreso por producto, utilidad o pérdida, clientes sin atender y cambio de reputación.
- **Alcance:** no se modificaron `widgets/`, `logica/` ni `estado/`, que son código compartido del equipo.

### Estado

- Fusionado en `main`.
- Pruebas: 4 pruebas de widget en `test/p5_p6_test.dart`. La suite completa pasa con 19 pruebas.
- `dart format` sin cambios y `flutter analyze` sin problemas. Flutter 3.50.1, Dart 3.14.0.
- Prueba manual en dispositivo físico (Samsung Galaxy A56, SM-A566E, Android 17, app 1.0.0+1). Los totales cuadran: ingreso $1,255 − insumos $624 = utilidad $631.
- Pendiente: P2 a P4 siguen como marcadores, así que no se pueden comprar insumos desde la interfaz. La prueba usó una partida guardada con archivo de arranque local, que no se subió al repo.

### Uso de IA y verificación

- Herramienta: Claude (Anthropic), usada para escribir el código, las pruebas y la descripción del PR.
- Las comprobaciones y capturas las hizo el autor en su PC y su celular.
- Verifiqué los datos de este documento contra la descripción del PR #18 y el código del repo del equipo.

## English

### Identification and sources

- Author: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Documentation date: **December 10, 2026**.
- [Project record](../README.md).
- PR: [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles#18](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles/pull/18), merged on December 4, 2026. My commit: `80b042a`, merged in `ecf2f04`.
- Closed issue: #16.

### Technical decisions

- **Day clock:** runs from 7:00 to 15:00, with a break at 11:00 as the peak hour and a fast-forward button.
- **Pause:** the menu button and Android's back button pause the clock. The app going to the background also stops it.
- **Saving:** the game is saved at the end of the day. If saving fails, a retry dialog appears before the summary.
- **Summary:** sold, leftover and income per product, profit or loss, unserved clients and reputation change.
- **Scope:** `widgets/`, `logica/` and `estado/`, the team's shared code, were not modified.

### Status

- Merged into `main`.
- Tests: 4 widget tests in `test/p5_p6_test.dart`. The full suite passes with 19 tests.
- `dart format` is clean and `flutter analyze` reports no issues. Flutter 3.50.1, Dart 3.14.0.
- Manual run on a physical device (Samsung Galaxy A56, SM-A566E, Android 17, app 1.0.0+1). Totals check out: income $1,255 − supplies $624 = profit $631.
- Open item: P2 to P4 are still placeholders, so supplies cannot be bought from the UI. The test used a saved game through a local startup file that is not in the repository.

### AI use and verification

- Tool: Claude (Anthropic), used to write the code, tests and PR description.
- Checks and screenshots were done by the author on his PC and phone.
- I verified this document's data against the PR #18 description and the team repository code.
