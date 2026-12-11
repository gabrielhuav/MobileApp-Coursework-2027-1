# Lexi — práctica de vocabulario español-inglés

**Repositorio del proyecto:** [NyaSanchez/lexi-android](https://github.com/NyaSanchez/lexi-android) · Android nativo (Kotlin + Jetpack Compose)
**Aportación:** equipo de 3 personas; yo como colaborador ([@Angelricardotgc](https://github.com/Angelricardotgc) · Angel Ricardo Téllez Girón Castro)
**Publicación:** [Lexi en Google Play](https://play.google.com/store/apps/details?id=io.github.nyasanchez.lexi)

## Español

### Propósito

Lexi es una app nativa para Android que permite practicar vocabulario y escritura en español e inglés. Una definición en un idioma pide la palabra en el otro, con hasta seis intentos y pistas por letra. Al terminar muestra la traducción y una frase de ejemplo, y guarda el progreso en una base de datos local (Room). Mis PR agregaron vocabulario, reanudar la práctica, niveles CEFR y la pantalla de Repaso.

### Mi aportación

Los cuatro PR están **fusionados** en `main`. Cada uno cerró un issue y fue revisado por [@GoldPanter21](https://github.com/GoldPanter21) (QA) y por [@NyaSanchez](https://github.com/NyaSanchez).

| PR | Qué hice | Rama · commit de fusión | Issue |
|---|---|---|---|
| [#2](https://github.com/NyaSanchez/lexi-android/pull/2) `feat: expand vocabulary to 100 words and resume practice where the user left off` | Agregué 70 palabras nuevas (100 en total). Creé `PracticeSessionStore` (SharedPreferences) que guarda por modo la palabra y los intentos, así «Empezar» continúa donde el usuario se quedó. Quité la confirmación de salida salvo que falle el guardado. | `feat/vocabulario-100-y-continuar-practica` · `77902a7` | [#1](https://github.com/NyaSanchez/lexi-android/issues/1) |
| [#9](https://github.com/NyaSanchez/lexi-android/pull/9) `docs: rename user manual to remove the space in the file name` | Renombré `docs/Manual .pdf` a `docs/Manual.pdf`, porque el espacio antes de la extensión rompía comandos y enlaces. | `docs/manual-testers` · `e11abf9` | [#8](https://github.com/NyaSanchez/lexi-android/issues/8) (referenciado) |
| [#13](https://github.com/NyaSanchez/lexi-android/pull/13) `Add level selector with CEFR sublevels and 70% unlock rule` | Agregué los niveles Básico, Intermedio y Avanzado (100 palabras cada uno, 300 en total), divididos en subniveles CEFR (A1/A2, B1/B2, C1/C2). Cada nivel se desbloquea al acertar 70 % del anterior; cada modo lleva su propio progreso. Documenté el cambio en `docs/NIVELES.md`. | `feat/niveles` · `a6666aa` | [#4](https://github.com/NyaSanchez/lexi-android/issues/4) |
| [#18](https://github.com/NyaSanchez/lexi-android/pull/18) `Feat: Review Page` | Creé la pestaña Repaso: lista las palabras falladas (seis intentos agotados) y permite reintentarlas. Al acertar, la palabra sale de Repaso y suma al progreso del nivel. Incluye `ReviewRules` (capa de dominio), una consulta nueva de Room sin migración y `docs/REPASO.md`. 20 archivos, +641 −37. | `feat-Reeview-page` · `55407ef` | [#17](https://github.com/NyaSanchez/lexi-android/issues/17) |

### QA de PR del equipo

También hice QA y aprobé («QA completed ✅») los PR de mis compañeros, todos fusionados:

- [#10](https://github.com/NyaSanchez/lexi-android/pull/10) feat: type answers directly on the board
- [#14](https://github.com/NyaSanchez/lexi-android/pull/14) feat: native interactive onboarding
- [#15](https://github.com/NyaSanchez/lexi-android/pull/15) docs: document delivery 2
- [#19](https://github.com/NyaSanchez/lexi-android/pull/19) docs: audit vocabulary and UI accessibility

### Tecnología y plataformas

- **Implementado en:** Android nativo con Kotlin y Jetpack Compose; Room para el progreso local.
- **Configuración del proyecto:** Android Gradle Plugin 9.3.3, Gradle 9.5.1, Kotlin 2.4.20, Android mínimo 8.0 (API 26), `compileSdk`/`targetSdk` 36.

### Cómo compilar y ejecutar

1. Clonar [NyaSanchez/lexi-android](https://github.com/NyaSanchez/lexi-android) y abrir la carpeta raíz (la que contiene `settings.gradle.kts`) en Android Studio.
2. Tener instalado Android SDK Platform 36 y esperar la sincronización de Gradle.
3. Elegir un emulador o dispositivo con API 26 o superior, seleccionar la configuración `app` y pulsar **Run**.
4. Desde PowerShell: `.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`.

No se incluyen secretos; `local.properties` queda fuera de Git.

### Pruebas y límites

| PR | Pruebas | Resultado |
|---|---|---|
| #2 | `:app:testDebugUnitTest` y pruebas manuales de reanudar práctica con instalación limpia (intento fallido y reapertura, cerrar la app desde recientes, ganar y pasar a la siguiente palabra, cada modo con su posición). QA de @GoldPanter21 en Android 15 y Windows 11. | Aprobado |
| #9 | Revisión del PDF y de que ningún enlace apunte al nombre anterior. | Aprobado |
| #13 | `testDebugUnitTest`, incluida la nueva `LevelRulesTest`; instalado en un dispositivo físico para revisar selector, niveles bloqueados y progreso por modo. QA de @GoldPanter21 en un Oppo A58 físico. | Aprobado |
| #18 | `ReviewRulesTest`, `ProgressDatabaseTest` con casos nuevos y pruebas manuales del flujo fallar-repasar-acertar. QA de @GoldPanter21 en un Honor X6 físico. | Aprobado |

**Límites que dejé documentados en los PR:**

- Faltaba una prueba unitaria para `PracticeSessionStore` (restaurar y recuperar de datos corruptos), y el borrador del texto sin enviar no se guarda.
- La división de palabras por subnivel (`CefrAssignment.kt`) es una propuesta del equipo y falta validarla contra el English Vocabulary Profile.
- El nivel seleccionado no se conserva al reiniciar la app; Inicio arranca en Básico.
- Una victoria en Repaso cuenta para la racha y la meta diaria; queda por decidir si solo debe contar para el nivel.

### Créditos

Repositorio y proyecto base: [@NyaSanchez](https://github.com/NyaSanchez). Revisión QA: [@GoldPanter21](https://github.com/GoldPanter21) y [@NyaSanchez](https://github.com/NyaSanchez).

### Uso de IA

Usé Claude (Anthropic) como asistente para entender el código existente, redactar la documentación y las descripciones de los PR en inglés y guiarme con Git/GitHub. Revisé, probé y entendí cada cambio antes de subirlo.

## English

**Purpose.** Lexi is a native Android app for practicing Spanish and English vocabulary: a definition in one language asks for the word in the other, with six attempts and per-letter hints. Progress is stored locally with Room.

**My contribution.** Four merged pull requests to [NyaSanchez/lexi-android](https://github.com/NyaSanchez/lexi-android), each closing an issue and approved by two reviewers:

- [#2](https://github.com/NyaSanchez/lexi-android/pull/2): vocabulary expanded to 100 words, plus resume-where-you-left-off practice stored per mode.
- [#9](https://github.com/NyaSanchez/lexi-android/pull/9): user-manual file renamed to remove the space.
- [#13](https://github.com/NyaSanchez/lexi-android/pull/13): Basic/Intermediate/Advanced levels (300 words) with CEFR sublevels and a 70 % unlock rule.
- [#18](https://github.com/NyaSanchez/lexi-android/pull/18): Review page to retry failed words (20 files, +641 −37).
- QA reviews of teammates' PRs [#10](https://github.com/NyaSanchez/lexi-android/pull/10), [#14](https://github.com/NyaSanchez/lexi-android/pull/14), [#15](https://github.com/NyaSanchez/lexi-android/pull/15) and [#19](https://github.com/NyaSanchez/lexi-android/pull/19).

**Tech and build.** Kotlin, Jetpack Compose, Room; AGP 9.3.3, Gradle 9.5.1, min API 26. Open the root folder in Android Studio, run the `app` configuration, or use `.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug`.

**Tested platforms.** Unit tests plus manual checks; QA on Android 15 (#2), a physical Oppo A58 (#13) and a physical Honor X6 (#18).

**AI use.** I used Claude (Anthropic) as an assistant to understand the existing code, write documentation and PR descriptions in English, and work with Git/GitHub. I reviewed, tested and understood every change.

**Limits.** No unit test yet for the session store; CEFR word split pending validation; selected level is not persisted across restarts.

## Video de mi aportación / Contribution video

[![Lexi – Mi aportación](https://i.ytimg.com/vi/zM1knQq__Vo/hqdefault.jpg)](https://youtu.be/zM1knQq__Vo)

**Qué se ve:** la app en Google Play; la práctica con 100 palabras que continúa donde me quedé al cerrar y reabrir la app (PR #2); el selector de nivel con subniveles CEFR y la regla del 70 % (PR #13); la pantalla de Repaso (PR #18); y mis PR y revisiones de QA en GitHub.

**What it shows:** my contributions to Lexi: 100-word practice with resume (#2), CEFR level selector with the 70 % unlock rule (#13), the Review page (#18), and my PRs and QA reviews on GitHub.

## Evidencias / Evidence

- [Ficha de Lexi en Google Play](https://play.google.com/store/apps/details?id=io.github.nyasanchez.lexi): la app está publicada.
- [PR #2](https://github.com/NyaSanchez/lexi-android/pull/2): video donde la práctica continúa en la misma palabra después de cerrar la app, y video de QA.
- [PR #13](https://github.com/NyaSanchez/lexi-android/pull/13): capturas del selector de nivel en ambos modos.
- [PR #18](https://github.com/NyaSanchez/lexi-android/pull/18): capturas de la lista de Repaso, del reintento y del estado vacío.

### Capturas / Screenshots

Capturas tomadas en un dispositivo físico, las mismas que publiqué en mis PR.

| | |
|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/dff274fd-b05a-480d-8254-93d04d3e44a0" width="300"><br>**PR #13 · Selector de nivel:** modo definición en español, respuesta en inglés; progreso por subnivel CEFR | <img src="https://github.com/user-attachments/assets/d5894f7f-eaa5-4524-b9b3-f19317829b93" width="300"><br>**PR #13 · Selector de nivel:** modo definición en inglés, respuesta en español, con su propio progreso |
| <img src="https://github.com/user-attachments/assets/cb911269-a90f-4406-aa48-6b6e0597bb0a" width="300"><br>**PR #18 · Repaso:** lista con una palabra fallada pendiente de reintentar | <img src="https://github.com/user-attachments/assets/e5bc2919-bef7-4adf-98a4-8cafdfdc65e6" width="300"><br>**PR #18 · Repaso:** resultado del reintento / estado vacío cuando ya no quedan palabras |
