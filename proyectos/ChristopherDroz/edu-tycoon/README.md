# EDU Tycoon

## Español

- **Propósito.** Juego tycoon isométrico para Android donde administras y haces crecer un campus del IPN con 3 espacios de autoguardado. La versión entregada previene la pérdida accidental de progreso al exigir una **confirmación modal** antes de eliminar una partida guardada y corrige el texto `"Slot N vacío"`.
- **Tecnología y plataformas.**
  - **Implementado:** Kotlin 2.2, libGDX 1.14, KTX, VisUI, gdx-ai y Room (esquema v9) para Android (API 24–36).
  - **Realmente probado:** Compilado y probado en hardware físico **Samsung Galaxy S25+ (`SM-S936B`)** desde Android Studio (Windows, JDK 21).
- **Cómo compilar y ejecutar.**
  1. Clonar el repositorio y abrir la raíz `EDU_Tycoon/` en Android Studio (JDK 17+ y Android SDK 36; Android Studio genera `local.properties` localmente sin subirlo a Git).
  2. Ejecutar la configuración `android` en un teléfono físico o emulador, o correr las pruebas y la compilación debug:
     ```text
     gradle :core:test :android:assembleDebug
     ```
- **Pruebas y límites.**
  - **Pruebas automatizadas locales:** `267/268` pruebas aprobadas (`1` prueba preexistente ignorada en `ConstruccionTest`), incluyendo **5 pruebas unitarias nuevas** en `SaveSlotDeleteRulesTest` que validan nombres de escuela vacíos/nulos, armado del mensaje de confirmación, saneamiento de ciclos negativos y etiqueta de slot vacío.
  - **Pruebas manuales en dispositivo físico:** Apertura de diálogo al tocar `ELIMINAR`, cancelación preservando el slot intacto, confirmación eliminando el slot y mostrando `Slot 1 vacío`, y navegación con `← VOLVER`. Matriz completa en [docs/pruebas.md](docs/pruebas.md).
  - **Checks de CI:** Workflow `android-ci.yml` en [Checks del PR #24](https://github.com/gabrielhuav/EDU_Tycoon/pull/24/checks).
  - **Limitaciones:** El cambio se limita a la confirmación en UI y reglas puras de texto en `:core`; no modifica el esquema Room ni las pruebas instrumentadas de base de datos.
- **Aportación y créditos.**
  - **Mi aportación:** Diálogo modal `ConfirmarEliminarSlotWindow.kt` (estilizado con `AtardecerThemeUi`), clase de reglas puras `SaveSlotDeleteRules.kt`, integración y mejora de altura táctil (`38f`) del botón `ELIMINAR` en `PartidasGuardadas.kt`, y 5 pruebas JUnit 4 en `SaveSlotDeleteRulesTest.kt`.
  - **Enlaces:** [PR #24](https://github.com/gabrielhuav/EDU_Tycoon/pull/24) · [Commit `3cc0f07`](https://github.com/gabrielhuav/EDU_Tycoon/pull/24/commits/3cc0f07c581843d5e047b42b7abf1a4c43d6bcba) · [Issue de seguimiento](https://github.com/ChristopherDroz/EDU_Tycoon/issues/1).
  - **Créditos:** Proyecto iniciado por Emmanuel Juárez Palma (`EmmanuelJuarez14`), mantenido por Gabriel Hurtado (`gabrielhuav`) y contribuidores de ESCOM-IPN bajo licencia MIT. No se agregaron imágenes ni assets nuevos al repositorio del juego.
- **Origen.** Repositorio upstream [`gabrielhuav/EDU_Tycoon`](https://github.com/gabrielhuav/EDU_Tycoon), rama `main`, commit base `a7a0a52e7223430bf05384aa848ce15720ce9a2a`.
- **Documentación.** Guía para desarrolladores e IAs en [`README_for_IAs`](https://github.com/gabrielhuav/EDU_Tycoon/tree/main/README_for_IAs). Se usó asistencia de IA para analizar las pantallas libGDX/VisUI, redactar pruebas unitarias y estructurar la documentación; toda la compilación, ejecución de pruebas y validación en teléfono real fueron realizadas personalmente.

## English

EDU Tycoon is an isometric Android tycoon game built with Kotlin, libGDX, VisUI, gdx-ai, and Room (API 24–36). This contribution prevents accidental save-data loss by adding a modal confirmation dialog (`ConfirmarEliminarSlotWindow.kt`) before deleting a saved slot in `PartidasGuardadas.kt`, extracting text formatting into pure testable helpers (`SaveSlotDeleteRules.kt`), fixing the missing accent in `"Slot N vacío"`, increasing the delete button height (`30f` to `38f`), and adding 5 JUnit 4 tests (`SaveSlotDeleteRulesTest.kt`).

Verified locally via `gradle :core:test :android:assembleDebug` (`267/268` passed, 1 pre-existing ignored test in `ConstruccionTest`, including 5 new tests) and manually tested on a physical Android device (`Samsung SM-S936B`). Credits go to `EmmanuelJuarez14`, `gabrielhuav`, and ESCOM-IPN contributors under the MIT license.

## Evidencias / Evidence

- **Antes:** pantalla de partidas guardadas sin diálogo de confirmación y etiqueta `"Slot N vacio"`.
  <p><a href="docs/img/01-antes-slots.png"><img src="docs/img/01-antes-slots.png" width="720" alt="Partidas guardadas antes del cambio" loading="lazy"></a></p>
- **Después (confirmación):** diálogo modal *Eliminar partida* con botones *Cancelar* y *Eliminar*.
  <p><a href="docs/img/02-despues-dialogo.png"><img src="docs/img/02-despues-dialogo.png" width="720" alt="Diálogo de confirmación al eliminar slot" loading="lazy"></a></p>
- **Después (borrado confirmado):** slot vaciado con la etiqueta corregida `"Slot 1 vacío"`.
  <p><a href="docs/img/03-despues-slot-vacio.png"><img src="docs/img/03-despues-slot-vacio.png" width="720" alt="Slot eliminado mostrando Slot 1 vacío" loading="lazy"></a></p>
- **Pruebas unitarias y compilación local:** `267 tests passed, 1 ignored` en `:core:test :android:assembleDebug`.
  <p><a href="docs/img/04-tests-gradle.png"><img src="docs/img/04-tests-gradle.png" width="720" alt="Resultado de pruebas unitarias de EDU Tycoon" loading="lazy"></a></p>
- **Checks del PR #24:** estado de `android-ci.yml` en GitHub Actions.
  <p><a href="docs/img/05-checks-pr.png"><img src="docs/img/05-checks-pr.png" width="720" alt="Checks de GitHub Actions en PR #24" loading="lazy"></a></p>