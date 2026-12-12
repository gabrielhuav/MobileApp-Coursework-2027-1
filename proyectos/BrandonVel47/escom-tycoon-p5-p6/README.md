# ESCOM Tycoon: day in progress (P5) and day summary (P6) screens

[Español](#español) · [English](#english)

**Team project:** [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles) · Flutter
**Individual contribution:** Brandon Velázquez Beltrán ([@BrandonVel47](https://github.com/BrandonVel47))
**Pull request:** [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles#18](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles/pull/18), merged 4 Dec 2026. My commit: `80b042a`.

This folder documents my contribution. The source code lives in the team repository and is not duplicated here.

## Español

### Propósito

Implementa las pantallas P5 y P6 del juego ESCOM Tycoon:

- **P5 "Día en curso":** simulación del día y su avance en pantalla.
- **P6 "Resumen del día":** resumen de lo ocurrido al terminar el día.

### Tecnología y plataformas

- **Archivos principales:** `lib/pantallas/p5_dia_en_curso.dart`, `lib/pantallas/p6_resumen_dia.dart`, `lib/modelo/resumen_dia.dart`.
- **Pruebas:** `test/p5_p6_test.dart`.
- **Cambio:** 4 archivos, 769 líneas agregadas y 67 eliminadas.
- **Plataformas probadas:** Android 17 (API 37) en un Samsung Galaxy A56 (SM-A566E), dispositivo físico. Solo probé Android; no probé iOS.

### Cómo compilar y ejecutar

1. Clonar [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles) y entrar a `escom_tycoon/`.
2. Ejecutar `flutter pub get` y luego `flutter run`.
3. P2 a P4 siguen como marcadores, así que el día solo se prueba desde una partida guardada que ya tenga insumos y productos. En la PR se usó un archivo de arranque local, sin commit. Luego: Cargar partida > Abrir puesto.

### Pruebas y límites

- Pruebas en `test/p5_p6_test.dart`, ejecutables con `flutter test`.
- 4 pruebas de widget en `test/p5_p6_test.dart`. La suite completa pasa con 19 pruebas.
- Checks: `dart format` sin cambios y `flutter analyze` sin problemas, con Flutter 3.50.1 y Dart 3.14.0.
- Prueba manual en dispositivo físico: los totales del resumen cuadran (ingreso $1,255 − insumos $624 = utilidad $631; 2 aguas sin vender).
- Límites: P2 a P4 son marcadores, así que no se pueden comprar insumos desde la interfaz.

### Aportación y créditos

Lo que hice: las pantallas P5 y P6 y sus pruebas. Crédito al equipo del repo: María Guadalupe Hernandez Alvirde (repo), Julio César Caballero y Manuel Alejandro Aragón.

### Origen

Repositorio de origen: [hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles). Commit de mi aportación: `80b042a`, fusionado en `ecf2f04`.

### Documentación

[README for IAS](docs/README-for-IAS.md). Uso de IA: el código, las pruebas y la descripción se redactaron con Claude (Anthropic). Las comprobaciones y capturas las corrió el integrante del equipo en su PC y celular.

## English

### Purpose

Implements the P5 "day in progress" and P6 "day summary" screens of ESCOM Tycoon: the day simulation and its on-screen progress, and the end-of-day summary.

### Stack and tested platforms

- **Key files:** `lib/pantallas/p5_dia_en_curso.dart`, `lib/pantallas/p6_resumen_dia.dart`, `lib/modelo/resumen_dia.dart`.
- **Tests:** `test/p5_p6_test.dart`, run with `flutter test`.
- **Tested on:** Android 17 (API 37), Samsung Galaxy A56 (SM-A566E), physical device. Only Android was tested; iOS was not.

### Build and run

1. Clone the repository and enter `escom_tycoon/`.
2. Run `flutter pub get` and then `flutter run`.
3. P2 to P4 are still placeholders, so the day can only be tested from a saved game that already has supplies and products. The PR used a local startup file, not committed. Then: Load game > Open stall.

### Tests and limitations

4 widget tests in `test/p5_p6_test.dart`; the full suite passes with 19 tests. `dart format` and `flutter analyze` are clean. A manual run on a physical device checked the summary totals (income $1,255 − supplies $624 = profit $631). Limits: P2 to P4 are placeholders, so supplies cannot be bought from the UI.

### Contribution and credits

My work: the P5 and P6 screens and their tests. Credit to the repository team: María Guadalupe Hernandez Alvirde (repo), Julio César Caballero and Manuel Alejandro Aragón.

## Evidence / Evidencia

Before and after screenshots, including the pause menu and the case with no stock, are in the PR #18 description: [AplicacionesMoviles#18](https://github.com/hernandezalvirdemariaguadalupe-cyber/AplicacionesMoviles/pull/18).

Video explicativo de mi contribución: [YouTube](https://www.youtube.com/watch?v=mmUcXaHatBA).

Contribution video: [YouTube](https://www.youtube.com/watch?v=mmUcXaHatBA).
