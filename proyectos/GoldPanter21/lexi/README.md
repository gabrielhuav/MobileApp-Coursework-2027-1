# Lexi: Práctica Dual — racha, tutorial, colaboradores y publicación

**Proyecto de equipo:** [NyaSanchez/lexi-android](https://github.com/NyaSanchez/lexi-android) · Android nativo (Kotlin + Jetpack Compose)
**Equipo:** Zyanya Maxi Sánchez Valadez ([@NyaSanchez](https://github.com/NyaSanchez)), Angel Ricardo Téllez Girón Castro ([@Angelricardotgc](https://github.com/Angelricardotgc)) y Angel Isai Orozco Aguilar ([@GoldPanter21](https://github.com/GoldPanter21), autor de esta ficha)
**Commit de la entrega:** [`62a895a`](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7) · versión `0.2.1` (`versionCode 3`)
**Distribución:** prueba cerrada en Google Play, paquete `io.github.nyasanchez.lexi`

## Español

### Propósito

Lexi es un juego tipo Wordle para practicar vocabulario en español e inglés. Una definición en un idioma pide la palabra en el otro. Hay seis intentos con pistas por letra, niveles de dificultad (A1–C2), una zona de repaso con las palabras falladas y el progreso guardado en Room. El código vive en el repositorio del equipo; esta carpeta documenta mi aportación.

### Mi aportación

| Aportación | Evidencia | Qué hice |
|---|---|---|
| **Racha y meta diaria** | [`11f5416`](https://github.com/NyaSanchez/lexi-android/commit/11f54168e74904bd989f32905c81f0de5606db23), documentación en [`492d94b`](https://github.com/NyaSanchez/lexi-android/commit/492d94b4a14ac757aec8000804afeffd853a62ef) | Calculo la racha a partir de las fechas con partidas ganadas (`observeWinningDates` en `ProgressDao`, `StreakState` en `ProgressViewModel`). Ignoro las fechas futuras para evitar trampas al cambiar el reloj, y la racha se reinicia si pasa más de un día sin ganar. Inicio muestra si la meta del día está cumplida o si la racha está en riesgo. |
| **Tutorial interactivo (onboarding)** | [Issue #12](https://github.com/NyaSanchez/lexi-android/issues/12), [PR #14](https://github.com/NyaSanchez/lexi-android/pull/14) · commit [`7532bd4`](https://github.com/NyaSanchez/lexi-android/commit/7532bd4641aeae7f99ddb5c53287c19fa9d9dfb5) | `TutorialCarousel.kt`: un carrusel de 6 páginas con `HorizontalPager`, hecho solo con Composables (sin imágenes estáticas), que aparece cuando la racha es 0. Resolví los conflictos con la pantalla de niveles en `HomeScreen.kt`. |
| **Corrección del selector de texto** | [PR #10](https://github.com/NyaSanchez/lexi-android/pull/10), [issue #11](https://github.com/NyaSanchez/lexi-android/issues/11) · commit [`bbc5672`](https://github.com/NyaSanchez/lexi-android/commit/bbc567212351c9e00df28745e88dea527223d7a1) | Quité los tiradores del selector que aparecían sobre las casillas del tablero. |
| **Pantalla de colaboradores** | [`46a71f3`](https://github.com/NyaSanchez/lexi-android/commit/46a71f333736bffdda3411aa89d39cfd46dddec6) | `ContributorsScreen.kt` con una tarjeta por integrante, destino nuevo en la navegación y README actualizado. |
| **Política de privacidad** | [`bd6bdf7`](https://github.com/NyaSanchez/lexi-android/commit/bd6bdf78f8879cc2372568957ef6503365371524), [`1029833`](https://github.com/NyaSanchez/lexi-android/commit/10298330601d2de70af44371b4b3ec0031514db0) | `docs/privacidad.html`, requisito para publicar en Google Play. |
| **Publicación y actualización en Google Play** | [Issue #6](https://github.com/NyaSanchez/lexi-android/issues/6), [issue #7](https://github.com/NyaSanchez/lexi-android/issues/7), [`c5a7241`](https://github.com/NyaSanchez/lexi-android/commit/c5a7241099df9761bcd2808f6ea4a982ffe5a8aa) | Me encargué del lanzamiento 0.1.0 (1) y de la actualización 0.2.0 (2) en prueba cerrada, y subí la versión a 0.2.1 (3). |
| **Revisión y QA** | [Revisión del PR #10](https://github.com/NyaSanchez/lexi-android/pull/10#pullrequestreview-5815640228), [revisión del PR #13](https://github.com/NyaSanchez/lexi-android/pull/13#pullrequestreview-5815148985) | Hice QA manual en un Oppo A58 con APK debug antes de aprobar. |

El reparto de responsabilidades está registrado en el [expediente de la Entrega 2](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/entrega-2.md).

### Tecnología y plataformas

- **Implementado con:** Android Studio, Kotlin 2.4.20, Jetpack Compose (BOM 2026.06.01), Navigation Compose, Room 2.8.5 con KSP. `minSdk 26`, `compileSdk`/`targetSdk 36`.
- **Probado en:** Oppo A58 con Android 15, con APK debug local (mis revisiones de QA y el video de racha y colaboradores). La matriz de QA del equipo usó un Xiaomi POCO con Android 14 (API 34) instalado desde Google Play.

### Cómo compilar y ejecutar

1. Clonar [NyaSanchez/lexi-android](https://github.com/NyaSanchez/lexi-android) y hacer checkout de `62a895a`.
2. Abrir el proyecto en Android Studio y sincronizar Gradle (usa el wrapper incluido).
3. Ejecutar la configuración `app` en un dispositivo o emulador con Android 8.0 (API 26) o superior.
4. Pruebas unitarias: `./gradlew test`. Pruebas instrumentadas (con dispositivo conectado): `./gradlew connectedAndroidTest`.

Para instalarla desde Google Play hace falta una cuenta autorizada en la prueba cerrada ([instrucciones para testers](https://github.com/NyaSanchez/lexi-android#prueba-cerrada-en-google-play)).

### Pruebas y límites

| Caso | Resultado |
|---|---|
| Con racha 0 aparece el tutorial y se recorren sus páginas | Aprobado · [QA-06 del equipo](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-06-tutorial-v2.mp4) |
| Ganar la primera partida del día marca la meta como cumplida y la racha sube una vez | Aprobado · video de racha |
| Si pasa un día sin ganar, Inicio muestra «¡Racha en riesgo!»; si pasan dos, la racha vuelve a 0 | No verificado en dispositivo: requiere esperar días reales, porque la lógica descarta fechas futuras |
| La pantalla de colaboradores abre desde la navegación | Aprobado · video de racha y colaboradores |
| Edición de letras sin tiradores superpuestos (corrección del selector) | Aprobado · [QA-05 del equipo](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-05-selector-ingles-v2.mp4.mp4) |
| La actualización desde Google Play conserva el progreso | Documentado en la [matriz de QA del equipo](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/pruebas.md) |

Límites conocidos:

- La racha es local: se puede alterar cambiando la fecha del dispositivo hacia atrás o borrando los datos. El commit lo reconoce («aún sea posible hacer trampa»).
- El texto «¡Racha en riesgo!» está fijo en español en el código, no en `strings.xml`.
- El repositorio no tiene CI ni registros de checks en los PR (consta en el expediente de la Entrega 2), y tampoco declara una licencia.
- La versión 0.2.1 (código 3) está en el repositorio; la última publicación documentada en Play es la 0.2.0 (código 2).

### Créditos

- Concepto, proyecto inicial, motor de partida, entrada en casillas y documentación base: Zyanya Sánchez.
- Vocabulario de 300 palabras, niveles CEFR, Repaso y manual para testers: Angel Ricardo Téllez.
- El repositorio no declara licencia; el código pertenece al equipo.

### Uso de IA

Usé Gemini como apoyo en el desarrollo y la depuración de mis funciones (racha y meta diaria, tutorial, corrección del selector y colaboradores). Yo revisé el código sugerido, lo integré con el resto de la app, resolví los conflictos con `HomeScreen.kt` y probé cada función en el dispositivo antes de abrir o aprobar los PR. Usé Claude para organizar esta ficha a partir del historial de commits y del expediente de la Entrega 2.

## English

**Purpose.** Lexi is a Wordle-style bilingual vocabulary game for Android (Kotlin, Jetpack Compose, Room): a definition in one language asks for the word in the other, with six tries, per-letter hints, CEFR levels, a review zone and saved progress. It is distributed through a Google Play closed test.

**My contribution.** I built the daily goal and streak logic (computed from winning dates, ignoring future dates, reset after a missed day), the 6-page Compose onboarding carousel shown at streak 0 ([PR #14](https://github.com/NyaSanchez/lexi-android/pull/14)), the fix for the floating text-selection handles on the board ([PR #10](https://github.com/NyaSanchez/lexi-android/pull/10)), the contributors screen and the privacy policy. I also managed the closed-test release (0.1.0) and update (0.2.0) on Google Play, bumped the version to 0.2.1, and did manual QA reviews on PRs #10 and #13 using an Oppo A58.

**Build and run.** Clone the team repository at `62a895a`, open it in Android Studio and run the `app` configuration on API 26+. Run `./gradlew test` for unit tests.

**Limitations.** The streak is stored locally and can be tampered with by changing the device date or clearing data; the "streak at risk" label is hard-coded in Spanish; the repository has no CI and no license.

**Tested platforms.** Oppo A58 (Android 15) with a local debug APK (my QA reviews and the streak/contributors video); the team QA matrix used a Xiaomi POCO with Android 14 from Google Play.

**Credits.** Team project by Zyanya Sánchez, Angel Ricardo Téllez and Angel Isai Orozco.

**AI use.** I used Gemini to help develop and debug my features (streak and daily goal, tutorial, selector fix and contributors). I reviewed the suggested code, integrated it with the rest of the app, resolved the `HomeScreen.kt` conflicts and tested each feature on the device before opening or approving PRs. Claude helped organize this README from the commit history and the Delivery 2 record.

## Evidencias / Evidence

**Video nuevo / New video** (racha, meta diaria y colaboradores · streak, daily goal and contributors): [`docs/img/Lexi_video.mp4`](docs/img/Lexi_video.mp4)

Evidencia ya publicada en el repositorio del equipo / Evidence already in the team repository:

- Tutorial (QA-06): [video](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-06-tutorial-v2.mp4) · [captura de QA del PR #14](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/pr-03-tutorial-qa.png) · [revisión y merge del PR #14](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/pr-03-revision-merge.png)
- Corrección del selector (QA-05): [video en inglés](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-05-selector-ingles-v2.mp4.mp4) · [captura de mi QA en el Oppo A58](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/pr-01-selector-corregido.png)
- Publicación en Google Play: [historial de v1 y v2 en Play Console](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/play-historial-v1-v2.jpeg) · [estado de v2](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/play-actualizacion-v2.jpeg)

| | |
|:---:|:---:|
| <img src="docs/img/01_tutorial.jpeg" width="300"><br>Tutorial con racha 0 | <img src="docs/img/02_meta_cumplida.jpeg" width="300"><br>Inicio con la meta del día cumplida y la racha |
| <img src="docs/img/03_colaboradores.jpeg" width="300"><br>Pantalla de colaboradores | <img src="docs/img/04_play_prueba_cerrada.jpg" width="300"><br>Play Console: versiones de la prueba cerrada |
