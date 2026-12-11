# Lexi: Práctica Dual

**Estudiante:** Sanchez Valadez Zyanya Maxi.  
**Cuenta de entrega:** [NyaSanchez](https://github.com/NyaSanchez).  
**Asignatura:** Desarrollo de Aplicaciones Móviles Nativas, semestre 2027-1.  
**Corte documental:** 10 de diciembre de 2026.

## Español

### Propósito y alcance

Lexi es una aplicación nativa de Android para practicar vocabulario y escritura en español e inglés. Una definición en español solicita una palabra en inglés y una definición en inglés solicita una palabra en español. Cada partida admite hasta seis intentos válidos y muestra pistas por letra: posición correcta, presencia en otra posición o ausencia. La aplicación incluye ejemplos bilingües, progreso local, niveles y repaso de palabras.

En esta ficha presento mis aportaciones al proyecto de equipo y las relaciono con los commits, PR y evidencias del semestre. Conservo el código en su repositorio de origen; en esta entrega incluyo la documentación y la evidencia de mi trabajo.

### Origen y revisión entregada

| Dato | Referencia |
| --- | --- |
| Repositorio de origen | [Lexi Android](https://github.com/NyaSanchez/lexi-android) |
| Código de referencia de esta entrega | [`62a895a`](https://github.com/NyaSanchez/lexi-android/commit/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7) |
| Versión declarada por ese código | `versionName = 0.2.1`, `versionCode = 3` |
| Configuración verificable | [app/build.gradle.kts](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/app/build.gradle.kts) |
| Gestión del proyecto | [Tablero Scrum](https://github.com/users/NyaSanchez/projects/2) |
| Publicaciones documentadas durante el semestre | 0.1.0 y 0.2.0, en prueba cerrada; véase el [expediente de la Entrega 2](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/entrega-2.md) |

La versión 0.2.1 corresponde a la configuración del código citado. Esta ficha no acredita por sí sola su publicación en Google Play. Las evidencias históricas de 0.2.0 y la auditoría del 16 de noviembre se identifican por separado de la nueva grabación final.

### Aportaciones individuales: desarrollo inicial

Registré los siguientes avances en commits individuales. En el apartado de créditos reconozco las ampliaciones posteriores del catálogo y las funciones que desarrollaron mis compañeros.

| Aportación | Trabajo que realicé | Evidencia |
| --- | --- | --- |
| Creación del repositorio | Creé la estructura inicial del repositorio y registré el primer commit del proyecto. | [`4a29623`](https://github.com/NyaSanchez/lexi-android/commit/4a29623311a39c5d80d5376cd1da31f63c32ef8d) |
| Alcance y planificación | Documenté los requisitos de Lexi, las reglas de práctica y el plan de desarrollo por commits. | [`8f5b717`](https://github.com/NyaSanchez/lexi-android/commit/8f5b7175fb6e793089e539018dd2b5d2f4cdf9ee) |
| Proyecto Android | Configuré el proyecto con Kotlin, Jetpack Compose y Gradle, y agregué la pantalla de presentación. | [`11cbd2f`](https://github.com/NyaSanchez/lexi-android/commit/11cbd2fcafde6eeaf23171ec226eb5b73cd1ca84) |
| Inicio y navegación | Implementé Inicio, la selección de los dos modos, la navegación principal y los temas claro y oscuro. | [`7c9d426`](https://github.com/NyaSanchez/lexi-android/commit/7c9d426e71d9cca065071b8d6e8d4ab201b39637) |
| Vocabulario inicial | Agregué los primeros 30 pares de palabras con definiciones y ejemplos bilingües, el repositorio local y sus pruebas. | [`f0935e9`](https://github.com/NyaSanchez/lexi-android/commit/f0935e9198f9f1f4958f9cba7f0484edad0c1ac8) |
| Motor de partida | Implementé la validación de respuestas, el límite de seis intentos y la evaluación de letras repetidas y posiciones. | [`296e51a`](https://github.com/NyaSanchez/lexi-android/commit/296e51aa5aa3bc7ca1699e05478a4f5819956582) |
| Pantalla de práctica | Conecté la definición, el teclado, el tablero, las pistas, los estados de acierto y derrota, y la conservación del estado al girar. | [`d8cf126`](https://github.com/NyaSanchez/lexi-android/commit/d8cf126bdfd37eeca1a92ab06e0850bcb895cda6) |
| Resultado y aprendizaje | Agregué la solución, la traducción, los ejemplos bilingües, la consulta de intentos y el paso a la siguiente palabra. | [`e24e142`](https://github.com/NyaSanchez/lexi-android/commit/e24e142efa41451269ee222f90bfd2484a6762c2) |
| Persistencia y progreso | Implementé el guardado con Room, el historial, los contadores, la prevención de registros duplicados y el reintento de guardado. | [`727afe3`](https://github.com/NyaSanchez/lexi-android/commit/727afe312eb90105f6b8ccd2bacd50b50ea1fb34) |
| Incorporación del equipo | Preparé la guía de instalación, arquitectura, pendientes, pruebas y trabajo con ramas, commits y revisión. | [`43ee82e`](https://github.com/NyaSanchez/lexi-android/commit/43ee82e988aab7120f987964c4f0ea8622330928) |

También registré el planteamiento visual inicial de Lexi en el fork académico del equipo: [propuesta y maquetas, commit 303359f](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/303359ff62cf3488a14fc16f95f6926eb51eb23b). Ese registro corresponde a la propuesta de Lexi y no a una función implementada en POW.

### Aportaciones individuales: pull requests integrados

| PR | Mi aportación | Integración |
| --- | --- | --- |
| [#10: entrada directa en el tablero](https://github.com/NyaSanchez/lexi-android/pull/10) | Sustituí la barra «Tu respuesta» por escritura en las casillas. Agregué edición de letras, conservación del borrador, manejo de tildes, pistas sobre la fila enviada y pruebas de entrada. Mi commit de implementación: [cd10747](https://github.com/NyaSanchez/lexi-android/commit/cd10747d7b13a33fb69b4864de8200619609a354). | 7 de noviembre de 2026; [`ae2d839`](https://github.com/NyaSanchez/lexi-android/commit/ae2d83910f1c04990774bd6d8684a977184b3dca) |
| [#15: expediente de la Entrega 2](https://github.com/NyaSanchez/lexi-android/pull/15) | Documenté el sprint, las contribuciones, los PR, los issues, las publicaciones, la matriz QA, los videos y las capturas. Agregué instrucciones para testers e identifiqué la evidencia pendiente. | 8 de noviembre de 2026, hora de Ciudad de México; [`c22e405`](https://github.com/NyaSanchez/lexi-android/commit/c22e405b93d9219b90e7d2f0a466aafbfa534620) |
| [#19: auditoría de vocabulario y accesibilidad](https://github.com/NyaSanchez/lexi-android/pull/19) | Documenté la revisión de 300 entradas, 41 recomendaciones editoriales sobre 33 entradas, 22 mediciones de contraste y las pruebas y hallazgos de TalkBack. Realicé una auditoría documental; este PR no modificó el código de la app. | 16 de noviembre de 2026; [`df15023`](https://github.com/NyaSanchez/lexi-android/commit/df150237fd775156d509ca414b530d21249f2d18) |

En el PR #10 participaron otros integrantes durante la revisión. La corrección de los tiradores del selector, [bbc5672](https://github.com/NyaSanchez/lexi-android/commit/bbc567212351c9e00df28745e88dea527223d7a1), pertenece a **Angel Orozco**. Reporté el problema en el [issue #11](https://github.com/NyaSanchez/lexi-android/issues/11). La autoría del PR no implica autoría individual de todas las modificaciones añadidas después por el equipo.

Los PR #10, #15 y #19 cuentan con aprobaciones de **Angel Tellez** y **Angel Orozco**, visibles en sus conversaciones. El PR #19 atendió y cerró el [issue #5](https://github.com/NyaSanchez/lexi-android/issues/5); sus hallazgos no se presentan como defectos corregidos.

### Revisión del trabajo del equipo

Participé en la revisión y QA de los siguientes cinco PR. Las implementaciones corresponden a sus respectivos autores.

| PR | Cambio revisado | Registro |
| --- | --- | --- |
| [PR #2](https://github.com/NyaSanchez/lexi-android/pull/2) | Ampliación a 100 palabras y continuación de la práctica | [Mi aprobación](https://github.com/NyaSanchez/lexi-android/pull/2#pullrequestreview-5729622025) |
| [PR #9](https://github.com/NyaSanchez/lexi-android/pull/9) | Documentación del manual para testers | [Mi aprobación](https://github.com/NyaSanchez/lexi-android/pull/9#pullrequestreview-5760130121) |
| [PR #13](https://github.com/NyaSanchez/lexi-android/pull/13) | Niveles y desbloqueo al 70 % | [Mi aprobación](https://github.com/NyaSanchez/lexi-android/pull/13#pullrequestreview-5815135642) |
| [PR #14](https://github.com/NyaSanchez/lexi-android/pull/14) | Tutorial de bienvenida | [Mi aprobación](https://github.com/NyaSanchez/lexi-android/pull/14#pullrequestreview-5815134010) |
| [PR #18](https://github.com/NyaSanchez/lexi-android/pull/18) | Pantalla y flujo de Repaso | [Mi aprobación](https://github.com/NyaSanchez/lexi-android/pull/18#pullrequestreview-5904630561) |

### Tecnología y plataformas

| Elemento | Implementación o prueba documentada |
| --- | --- |
| Aplicación | Android nativo, Kotlin y Jetpack Compose; Material 3 y Navigation Compose |
| Datos | Room/SQLite y catálogo local bilingüe |
| Herramientas del código de referencia | AGP 9.3.3; Gradle Wrapper 9.5.1; Kotlin 2.4.20; Compose BOM 2026.06.01 |
| Compatibilidad declarada | Android 8.0 / API 26 o superior; compileSdk y targetSdk 36 |
| Dispositivo probado durante el semestre | Xiaomi 22021211RG, Android 14 / API 34 |
| Auditoría de accesibilidad | TalkBack 17.1, Android `UKQ1.231207.002`, pruebas del 16 de noviembre de 2026 |
| Otras plataformas | No se entrega ni se acredita una implementación iOS, web o escritorio |

### Cómo compilar y ejecutar

1. Obtener el repositorio de origen en una carpeta independiente y seleccionar la revisión `62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7` para reproducir esta entrega.
2. Abrir la raíz de Lexi en Android Studio, donde se encuentra `settings.gradle.kts`.
3. Instalar Android SDK Platform 36 y configurar un JDK compatible con Gradle 9.5.1. La auditoría histórica utilizó el JDK 25 incluido en Android Studio.
4. Sincronizar Gradle; la primera ejecución necesita Internet para descargar dependencias. Android Studio genera la ruta local del SDK en `local.properties`.
5. Seleccionar un dispositivo o emulador Android API 26 o superior, elegir el módulo `app` y pulsar **Run**.

Desde PowerShell en la raíz del código de origen:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
```

Para pruebas instrumentadas, con un dispositivo de desarrollo disponible:

```powershell
.\gradlew.bat :app:connectedDebugAndroidTest
```

Incluyo estos comandos como instrucciones reproducibles; no los ejecuté nuevamente al preparar este portafolio. La ejecución de desarrollo y la instalación de Google Play se identifican por separado. Los testers autorizados pueden utilizar el [enlace de incorporación](https://play.google.com/apps/testing/io.github.nyasanchez.lexi) y la [ficha en Google Play](https://play.google.com/store/apps/details?id=io.github.nyasanchez.lexi).

### Pruebas y límites

| Evidencia | Resultado y alcance |
| --- | --- |
| [Matriz QA de la Entrega 2](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/pruebas.md) | Registré partidas, entrada inválida, edición del tablero, tutorial, niveles y reapertura. Cada caso conserva sus resultados y límites de evidencia. |
| [Validación técnica de la auditoría](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/auditoria-5/validacion-automatica.md) | Sobre `55407ef`: 70 pruebas unitarias aprobadas, APK de desarrollo y APK instrumentado compilados; Lint con 2 errores y 10 advertencias. Las pruebas instrumentadas se compilaron, pero no se ejecutaron. |
| [Informe de auditoría](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md) | Reporté estos fallos de TalkBack: el foco llega a controles detrás del tutorial y la fila se selecciona como un conjunto, sin permitir editar cada casilla. Las pruebas manuales satisfactorias se limitan al dispositivo y recorridos descritos. |
| CI de los PR personales | Al consultar los commits finales de #10, #15 y #19 el 9 de diciembre de 2026 se encontraron cero check runs. Las pruebas locales no se presentan como CI aprobado. [Acciones del repositorio](https://github.com/NyaSanchez/lexi-android/actions). |
| Nueva demostración final | Incorporé dos videos del 10 de diciembre de 2026: HOUSE en 4 intentos y PEZ en 1, resultados guardados y consulta de Repaso y Progreso. La versión instalada y el origen de instalación no se muestran; el alcance está documentado en Evidencias. |

### Aportación del equipo y créditos

- **Mi aportación — Sanchez Valadez Zyanya Maxi:** realicé el desarrollo inicial, el motor, la práctica, los resultados, la persistencia, la entrada directa en casillas, la documentación, el QA, la auditoría y las revisiones descritos en esta ficha.
- **Tellez Giron Angel Ricardo:** ampliaciones del vocabulario, continuación de práctica, niveles y Repaso, entre otras contribuciones identificadas en el historial.
- **Orozco Aguilar Angel Isai:** tutorial, corrección del selector y preparación/publicación de versiones, entre otras contribuciones identificadas en el historial.

No se identificó un archivo de licencia del proyecto en la revisión de origen. Esta entrega conserva los créditos y enlaza el código; no asigna una licencia nueva al trabajo del equipo. Las dependencias mantienen sus propias condiciones de uso.

### Documentación y uso de IA

- [README for IAS: contexto de la entrega y uso de IA](docs/README-for-IAS.md).
- [Guía de incorporación al equipo](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/GUIA_EQUIPO.md).
- [Expediente de la Entrega 2](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/entrega-2.md) y [auditoría](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md).

Utilicé ChatGPT/Codex como apoyo en la implementación incremental, la preparación de pruebas y la documentación. Ejecuté las comprobaciones manuales reportadas en mi Xiaomi y realicé mis operaciones de GitHub. Las aportaciones y los resultados de esta ficha se respaldan con el historial, los PR, las revisiones y la evidencia existente.


## English

### Purpose and source

Lexi is our native Android vocabulary app. It asks users to answer Spanish definitions in English and English definitions in Spanish, with six valid attempts, per-letter feedback, bilingual examples and local progress. In this portfolio, I document my own work and credit my teammates' contributions.

The submitted source reference is [`62a895a`](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7), declaring version **0.2.1 (3)**. I keep the source in the original repository and distinguish its configuration from the historical closed-testing releases, 0.1.0 and 0.2.0. This portfolio does not establish that 0.2.1 was published on Google Play.

### My contributions and team credits

I created the initial repository and development plan, set up the Android project and implemented navigation, the first 30 bilingual entries, the game engine, practice and result screens, and Room persistence. I also prepared the team onboarding guide and recorded the original visual proposal. The initial-development table above links each contribution to its commit.

In **PR #10**, I implemented direct board input, letter editing, draft preservation, accent handling and input tests. I reported the selection-handle problem in **issue #11**, and **Angel Orozco** implemented its fix. In **PR #15**, I prepared the Delivery 2 documentation, QA matrix and evidence. In **PR #19**, I documented the vocabulary and accessibility audit: 300 entries, 41 editorial recommendations affecting 33 entries, 22 contrast measurements and TalkBack findings. That PR closed **issue #5** as an audit; it did not implement fixes. I also reviewed five team PRs, linked above with my approval records.

I credit **Angel Tellez** for the later vocabulary expansions, practice continuation, levels and Review, and **Angel Orozco** for the tutorial, selector fix and release preparation/publication. Both reviewed my three PRs. No project license file was identified in the referenced Lexi revision; I preserve the team's credits and the dependencies' terms.

### Technology, build and run

I used Kotlin, Jetpack Compose, Material 3, Navigation Compose and Room. The referenced source uses AGP 9.3.3, Gradle Wrapper 9.5.1, Kotlin 2.4.20 and Compose BOM 2026.06.01. It declares Android API 26 or later, with compileSdk and targetSdk 36.

To reproduce this revision, obtain the original repository, select the linked commit and open its root in Android Studio. Install SDK 36, configure a JDK compatible with Gradle 9.5.1, sync Gradle, and run `app` on Android API 26+. Android Studio creates the local SDK configuration. The historical audit used its bundled JDK 25. From PowerShell at the repository root:

```powershell
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest
.\gradlew.bat :app:lintDebug
```

Instrumented tests require a development device and use `.\gradlew.bat :app:connectedDebugAndroidTest`. I did not rerun these commands for this portfolio. The testing opt-in and Google Play links appear in the Spanish build section; access is restricted to authorized testers.

### Testing, limitations and documentation

I performed the reported manual checks on a Xiaomi 22021211RG with Android 14 / API 34. The November 16 audit used TalkBack 17.1 and Android build `UKQ1.231207.002`. Its 70 passing unit tests, two Lint errors and ten warnings apply to audited revision `55407ef`. Instrumentation compiled but was not executed. The recorded TalkBack findings include focus reaching controls behind the tutorial and the whole row being selected without individual cell editing.

The December 9 inspection found no CI check runs for my three PR heads. I distinguish local tests, historical results and the two final demonstration videos linked below. I do not claim an iOS, web or desktop implementation. The linked QA matrix, audit and team guide preserve the evidence and limitations.

I used ChatGPT/Codex to support incremental implementation, test preparation and documentation. I performed the reported manual checks and handled my GitHub operations. I describe this workflow in the linked **README for IAS**.

## Evidencias / Evidence

### Videos de la entrega final / Final demonstration videos

**Estado / Status: dos grabaciones incorporadas, con resultados observados documentados / two recordings included, with documented observed results.**

| Campo | Información documentada |
| --- | --- |
| Enlaces a los videos / Video links | [Lexi: video 1 / demonstration 1](docs/videos/lexi-demo_1.mp4) · [Lexi: video 2 / demonstration 2](docs/videos/lexi-demo_2.mp4) |
| Fecha de ejecución | **10 de diciembre de 2026.** En el historial del segundo video aparecen HOUSE a las **6:18 p. m.** y PEZ a las **6:23 p. m.**, con esa fecha. Esos registros corresponden a las partidas mostradas en los dos videos. |
| Dispositivo y formato | Grabé ambos videos en mi **Xiaomi 22021211RG con Android 14 / API 34**, en orientación vertical. Los archivos tienen una resolución de **576 × 1280 px** y duran **55.84 s** y **30.08 s**, respectivamente. El dispositivo y Android fueron confirmados por mí; la resolución y duración proceden de los archivos. |
| Versión y origen | Las grabaciones no muestran `versionName`, `versionCode`, commit ni el origen de instalación. Por ello, esos datos **no son verificables en los videos**. El código de referencia de esta ficha declara **0.2.1 (3)**, pero no atribuyo automáticamente esa versión a la instalación grabada ni afirmo que proceda de Google Play o Android Studio. |
| Resultado observado | Completé **HOUSE en 4 intentos** y **PEZ en 1 intento**. En ambas partidas se muestra «Resultado guardado», la traducción y los ejemplos bilingües. Después consulté Repaso y Progreso; este último muestra **14 partidas terminadas, 13 aciertos, 1 sin acierto y 12 palabras distintas acertadas**. |

**Recorridos registrados:**

- **Video 1:** tras cerrar el tutorial, consulté Inicio y Progreso. Seleccioné «Definición en español» y el nivel Básico. Escribí directamente en las casillas y envié **HAUSE**, **HOYSA** y **HOUES** antes de acertar **HOUSE**. Se observan pistas verdes para posición correcta, rojas para letras sin coincidencia y amarillas para letras presentes en otra posición. El resultado indica cuatro intentos y muestra «This is my house.» / «Esta es mi casa.». Regresé a Inicio y seleccioné «English definition».
- **Video 2:** con «English definition», respondí **PEZ** a la definición de un animal acuático y acerté en el primer intento. El resultado muestra «El pez nada en el lago.» / «The fish swims in the lake.». Abrí Repaso, donde aparece una palabra pendiente, y consulté Progreso. El historial incluye las partidas de PEZ y HOUSE del 10 de diciembre y partidas anteriores del 16 de noviembre. También se muestra la pantalla del equipo y el regreso a Inicio.

**Alcance de la evidencia:** los videos acreditan los recorridos y resultados descritos. No muestran una instalación o actualización, el envío de una respuesta de longitud incorrecta, el agotamiento de seis intentos, el giro del teléfono ni el cierre y reapertura de la app. La presencia de partidas anteriores en el historial no sustituye una prueba de reinicio o actualización. Las pruebas históricas enlazadas en esta ficha mantienen su propio alcance.

**Recorded demonstrations:** I recorded both videos on my **Xiaomi 22021211RG, Android 14 / API 34**, in portrait orientation. The files are **576 × 1280 px**, lasting **55.84 s** and **30.08 s**. The second video's history dates the demonstrated HOUSE and PEZ results to **December 10, 2026, at 6:18 p.m. and 6:23 p.m.** I confirmed the device; the duration and resolution come from the files.

In the first video, I closed the tutorial, checked Home and Progress, selected the Spanish-definition mode, and submitted **HAUSE**, **HOYSA**, **HOUES** and finally **HOUSE**. The board displays green, red and yellow feedback, and the result shows a win in **four attempts**, a saved result and bilingual examples. In the second video, I selected the English-definition mode and solved **PEZ in one attempt**, then opened Review and Progress. The counters show **14 completed games, 13 wins, 1 loss and 12 distinct words**, and both demonstrated games appear in the history. I also opened the team screen and returned Home.

The recordings do not display the installed app's version, versionCode, commit or installation source. The referenced source declares **0.2.1 (3)**, but this does not identify the recorded build. The clips do not establish installation/update behavior, invalid-length handling, six-attempt loss, rotation or persistence after closing and reopening the app.

### Capturas y videos históricos

Las siguientes capturas corresponden a evidencia de la Entrega 2 (0.2.0), no a una grabación nueva de 0.2.1.

<img src="docs/img/lexi-entrada-tablero-v2.png" width="300" alt="Lexi: letras APP escritas en la fila activa y teclado visible">

**L-01. Entrada en el tablero.** Fotograma completo del segundo 7 de [QA-02, partida en 0.2.0](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2/Evidencias%20QA/qa-02-partida-v2.mp4). Permite observar la escritura directa de letras en las casillas; este fotograma no demuestra por sí solo una partida terminada.

<img src="docs/img/lexi-niveles-v2.jpeg" width="300" alt="Lexi: modo English definition, nivel Básico y niveles posteriores bloqueados">

**L-02. Contexto de la aplicación integrada.** Captura completa de QA-07, archivo original `qa-08-niveles-v2.jpeg`: muestra selección de modo y estado de niveles. El sistema de niveles corresponde al trabajo de Angel Tellez; incluyo esta captura como evidencia de su integración y de mi participación en QA.

El [inventario original de evidencia](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/entrega-2) conserva los videos y capturas del semestre. El [video de la auditoría de TalkBack](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/evidencia/auditoria-5/tutorial-talkback-original.mp4) corresponde a un hallazgo, no a una demostración de accesibilidad corregida.

**English evidence notes:** L-01 is a full frame at second 7 of the historical 0.2.0 QA video. It shows APP typed in the active row, rather than a completed game. L-02 shows mode selection and level status; Angel Tellez implemented levels, and I participated in QA. The linked TalkBack video records an audit finding, not a verified fix. These historical images do not establish a new test of 0.2.1.
