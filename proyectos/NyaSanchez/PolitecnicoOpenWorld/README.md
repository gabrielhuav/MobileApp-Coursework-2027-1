# Politécnico Open World: galería y coleccionables

**Estudiante:** Sanchez Valadez Zyanya Maxi.  
**Cuenta de entrega:** [NyaSanchez](https://github.com/NyaSanchez).  
**Asignatura:** Desarrollo de Aplicaciones Móviles Nativas, semestre 2027-1.  
**Corte documental:** 10 de diciembre de 2026.

## Español

### Propósito y alcance de la aportación

Politécnico Open World (POW) es un proyecto colaborativo de Gabriel Hurtado Avilés y su comunidad. En esta entrega documento mis aportaciones para consultar el arte existente del juego: una galería multimedia inicial y su evolución hacia una galería de coleccionables con peleadores, mapas, búsqueda y visor ampliable.

Mi contribución se centra en el catálogo, la interfaz, la navegación, la carga de imágenes, las pruebas y la documentación. Los personajes, mapas, ilustraciones, combate, mundo abierto y demás recursos previos mantienen sus autores y créditos. Esta carpeta no duplica el repositorio de POW.

### Origen y revisión entregada

| Dato | Referencia |
| --- | --- |
| Repositorio principal | [Politécnico Open World](https://github.com/gabrielhuav/PolitecnicoOpenWorld) |
| Fork utilizado por el equipo | [POW-Equipo-AAZ](https://github.com/GoldPanter21/POW-Equipo-AAZ) |
| Revisión de referencia de la aportación final | [`6bae567`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc), integración del PR #184 |
| Configuración de esa revisión | `versionName = 1.0.0.24`; `versionCode` toma `APP_VERSION_CODE` o usa 12 si la variable no está definida |
| Código de la configuración | [app/build.gradle.kts](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/app/build.gradle.kts) |
| Proyecto que abre Android Studio | Subcarpeta `PolitecnicoOpenWorld/` del repositorio de origen |

Tomo como referencia la revisión en la que se integró mi aportación, sin presentarla como el estado más reciente de POW. El video que incluyo muestra la versión anterior **1.0.0.21**; distingo sus resultados y fecha en el apartado de Evidencias.

### Implementaciones realizadas

| Entrega | Mi aportación | Evidencia e integración |
| --- | --- | --- |
| Galería multimedia inicial | Agregué el acceso Multimedia desde el menú de Android, con las categorías Personajes, Mapas y Diseños y dos imágenes locales por categoría. Incluí nombres, descripciones, textos bilingües, regreso al menú y conservación de la categoría al recrear la actividad. Implementé carga fuera del hilo principal, reducción de resolución, un mensaje ante recursos ausentes y pruebas del catálogo y de carga de imágenes. | [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171), fusionado el 8 de octubre de 2026; [`e59dc62`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/e59dc62153f37895f69eb091678676561a10df8c). Implementación inicial: [385e966](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/385e966dbc0e4ea3f9397914d8452bd62c74e25c). |
| Unificación con Coleccionables | Sustituí la entrada Multimedia por Coleccionables con dos secciones: Peleadores y Mapas. Agregué búsqueda, visor de imágenes originales, zoom de hasta 12×, desplazamiento limitado, controles de ampliar/reducir/ajustar y navegación por fotogramas. El catálogo final documentado tiene 23 peleadores y 101 entradas de mapas, con 276 rutas de imagen. Conservé el progreso y los desbloqueos e implementé la interfaz compartida con KMP y textos bilingües. | [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184), fusionado el 6 de noviembre de 2026; [`6bae567`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc). Implementación inicial: [3487626](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/3487626614b56a58f21ba59923165c85b0fba201). |

En el PR #184 amplié y sustituí la galería independiente que había implementado en el PR #171. Por ello, el recorrido de la versión final comienza en **Coleccionables** y ya no debe buscar una entrada separada «Multimedia».

### Documentación académica y seguimiento

| Trabajo que realicé | Evidencia |
| --- | --- |
| Documenté el entorno y el recorrido base, y después incorporé correcciones y enlaces de evidencia | Commits [e0eb713](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/e0eb7132d6d403f254cae0be234d292634555127), [c12bf8e](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/c12bf8e6dce1bef0092a09d373751d17d62d5c78) y [54453e3](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/54453e338fdc5cd4733642646cdda1c7a234ff13) sobre `docs/entorno-base.md`. |
| Preparé el plan y registro de QA de la galería | [e446896](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/e44689626dac45dbadbd17f919269bcab2335593): criterios de aceptación, riesgos, casos, resultados y evidencia disponible. El documento conserva comprobaciones pendientes. |
| Agregué la presentación académica y mi evidencia de la primera entrega | [06a78a4](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/06a78a4786f65d7ca1af9161709a36c8cabcb28e) y [a8a869e](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/a8a869ee27e8d47960e8a1dd97c4a01106f6557d), en el fork del equipo. |
| Integré las actualizaciones del repositorio principal | [2804c70](https://github.com/GoldPanter21/POW-Equipo-AAZ/commit/2804c70938c3c910ac99f8a5617d8f3adf059a0c): incorporación de `upstream/main` durante el trabajo de la galería; no constituye una función nueva. |
| Actualicé la documentación técnica | El [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184/files) actualiza el README y los documentos de arquitectura, otras funciones, convenciones y migración KMP dentro de `README for IAS`. |

La galería inicial se relaciona con el [issue #2 del fork del equipo](https://github.com/GoldPanter21/POW-Equipo-AAZ/issues/2). Los PR #171 y #184 fueron revisados por **Angel Orozco**, **Angel Tellez** y **Gabriel Hurtado Avilés**, según los registros de revisión publicados en cada PR.

### Revisiones de otros pull requests

La [consulta de los PR que revisé](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pulls?q=is%3Apr+reviewed-by%3ANyaSanchez) identifica **26 PR** al corte documental. Los registro como participación en revisión. No me atribuyo la implementación de esos cambios ni una prueba física de todas sus funciones.

<details>
<summary>Consultar los 26 PR en cuya revisión participé</summary>

| PR | Cambio revisado, según su título |
| --- | --- |
| [#143](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/143) | feat: integrate La Planchada, ESM and multiplayer input validation |
| [#144](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/144) | refactor(sf): split StreetFighterCpuAi.kt into four files by domain |
| [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146) | feat(sf): add playable stage Planetario IPN |
| [#147](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/147) | include jump states in keepsNaturalHeight to prevent sprite inflation |
| [#148](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/148) | Add Biblioteca Nacional IPN combat stage |
| [#149](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/149) | feat: add per-fighter win/loss records to combat mode |
| [#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151) | feat(sf): add Extraordinary moves (MK-style finishers) and Resit Exam practice mode |
| [#153](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/153) | fix: apply control size settings to combat mode on Android |
| [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154) | feat: play reaction voice when a special attack connects |
| [#155](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/155) | feat(streetfighter): Add in-fight pause button asset and interactive pause overlay |
| [#156](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/156) | fix: fix accessibility text clipping and off-screen content at large font sizes (PowButton, Other modes) |
| [#157](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/157) | feat(sf): complete CET 1 day, night and ominous-night stages |
| [#158](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158) | fix: standardize Alexis Syntaxis sprites, add fighter CI and static CDMX streets |
| [#160](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/160) | fix(combat): intercept system back action to trigger exit confirmation |
| [#161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) | fix: show contextual story control hints and fix release bundle heap |
| [#165](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165) | fix: station search accents and closed-testing release checkout |
| [#168](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/168) | Improve Settings switch interaction and accessibility |
| [#170](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/170) | fix(audio): synchronize round and match effects with SoundPool readiness |
| [#173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) | Feature/llorona victory sound |
| [#174](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/174) | fix: make tutorial controls visible and responsive with vertical scroll and swipe gestures |
| [#175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) | feat: add accessible inventory slot selection feedback |
| [#177](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/177) | Improve settings exit clarity and character selection feedback |
| [#179](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/179) | fix(map): fall back across several Overpass servers so the open world stops hanging at 25% |
| [#181](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/181) | fix: restore features accidentally reverted in #177 and tidy repo root |
| [#183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) | "La Tzitzimime" Final Voice Audios and Phrases |
| [#188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) | fix: stabilize iPhone combat, update Charro voices and add QA gallery |

</details>

### Tecnología y plataformas

| Elemento | Implementación o evidencia |
| --- | --- |
| Galería inicial, PR #171 | Android, Kotlin y Jetpack Compose |
| Galería unificada, PR #184 | Kotlin Multiplatform y Compose Multiplatform; catálogo, pantalla y visor en `shared`, con cargadores de imágenes por plataforma |
| Herramientas de la revisión entregada | Kotlin 2.3.21; Compose Multiplatform 1.11.1; AGP 9.3.0; Gradle 9.5.0 |
| Android declarado | API mínima 24; compileSdk y targetSdk 36 |
| Dispositivo histórico | Xiaomi 22021211RG, Android 14 / API 34, documentado en el QA de la galería inicial; el PR #184 registra prueba manual en Xiaomi |
| iOS | El PR #184 informa compilación de `shared` para iOS Simulator Arm64. En esta ficha no presento una prueba personal de la galería en un iPhone o simulador iOS. |

### Cómo compilar y ejecutar

1. Obtener el repositorio de origen en una carpeta independiente y seleccionar la revisión `6bae56746c9585d266b29dc4fbf5ba8869cc0dcc`.
2. Abrir en Android Studio la subcarpeta `PolitecnicoOpenWorld/`, donde están `settings.gradle.kts`, `app/` y `shared/`.
3. Utilizar JDK 21, Android SDK Platform 36 y Gradle 9.5.0. La [guía de configuración del proyecto](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/SETUP_PC_NUEVA.md) explica los archivos locales requeridos.
4. Permitir que Android Studio cree `local.properties`. Para una compilación local sin clave real de Maps, el ejemplo no secreto de `secrets.properties` es `MAPS_API_KEY=DEFAULT_API_KEY`; no dejar el valor vacío.
5. `google-services.json` es opcional para compilar sin Firebase. El recorrido de la galería utiliza recursos locales y no necesita credenciales de publicación.
6. Sincronizar, elegir el módulo `app` y ejecutar en Android API 24 o superior. En el menú principal abrir **Coleccionables**.

Desde la subcarpeta `PolitecnicoOpenWorld/`, con Gradle 9.5.0 instalado y disponible en `PATH`:

```powershell
gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest
```

La revisión citada no versiona `gradle/wrapper/gradle-wrapper.jar`. Por ese motivo se incluye el comando con Gradle instalado, como en CI. Si se configura el wrapper siguiendo la guía de origen, puede utilizarse `gradlew.bat` para esas mismas tareas. Los archivos de configuración local y los binarios generados permanecen fuera de esta entrega.

**Recorrido de comprobación:** Menú → Coleccionables → Peleadores → buscar y abrir una imagen → ampliar, desplazar y ajustar → cerrar → Mapas → abrir una imagen → volver al menú. En peleadores con fotogramas individuales se comprueba también anterior/siguiente. El idioma alternativo se verifica desde los ajustes del proyecto.

### Pruebas, CI y límites

| Evidencia | Resultado o límite |
| --- | --- |
| [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) y [registro QA](https://github.com/GoldPanter21/POW-Equipo-AAZ/blob/e44689626dac45dbadbd17f919269bcab2335593/docs/docs/pruebas.md) | Contienen evidencia de la galería inicial y navegación. La descripción histórica conserva campos pendientes de trazabilidad y pruebas; no se consideran aprobados por el hecho de que el PR esté fusionado. |
| [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) | Declara APK debug generado, 492 pruebas Kotlin/JVM aprobadas (153 de `app` y 339 de `shared`), compilación del módulo compartido para iOS Simulator Arm64, pruebas de catálogo, zoom, límites de desplazamiento y muestreo de imágenes; Detekt y tres pruebas de proveedores Leaflet aprobadas. Son resultados del PR, no ejecuciones nuevas de este portafolio. |
| [PR Quality Gate](https://github.com/gabrielhuav/PolitecnicoOpenWorld/actions/runs/42313216772) | Ejecución consultada con conclusión `success` sobre `d0e285e5029bb1eb7c0c47f8546edee84940ff22`, revisión final del PR #184 antes de integrarlo. |
| [SF Fighter Assets](https://github.com/gabrielhuav/PolitecnicoOpenWorld/actions/runs/42313216826) | Ejecución consultada con conclusión `success` sobre el mismo commit del PR #184. |
| Evidencia visual de noviembre | Las capturas del 5 de noviembre pertenecen a una compilación previa: el menú muestra `1.0.0.21` y Peleadores muestra 22 resultados. No acreditan por sí solas el catálogo final de 23 peleadores de la integración del 6 de noviembre. |
| Video de la entrega | Incorporé la grabación de **1.0.0.21** del 5 de noviembre de 2026, según los metadatos del archivo: Coleccionables, 22 peleadores, 95 mapas y uso de los visores. El dispositivo, los resultados y las limitaciones están documentados en Evidencias. |

La galería reutiliza recursos ya presentes. Esta aportación no incorpora reproducción de audio/video, subida o descarga de archivos, ni cambios a las reglas del combate. La compilación para iOS no sustituye una prueba de interfaz en ese sistema.

### Créditos, licencia y documentación

- **Mi aportación — Sanchez Valadez Zyanya Maxi:** realicé las implementaciones, la documentación y las revisiones detalladas en esta ficha.
- **Gabriel Hurtado Avilés y la comunidad de POW:** proyecto de origen, mantenimiento y recursos previos.
- **Orozco Aguilar Angel Isai** y **Tellez Giron Angel Ricardo:** colaboración académica y revisiones registradas; sus propias implementaciones permanecen atribuidas en el historial del equipo.
- El repositorio de origen incluye [licencia MIT, copyright 2026 Gabriel Hurtado](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/LICENSE). Las imágenes mostradas son recursos preexistentes del juego y mantienen los créditos y condiciones aplicables en origen; no las presento como arte creado por mí.
- [README for IAS original](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/00_INDEX.md) y [contexto de esta entrega y uso de IA](docs/README-for-IAS.md).


## English

### Purpose and source

Politécnico Open World is a collaborative project by Gabriel Hurtado Avilés and its community. I contributed an interface for browsing existing game artwork, first as an independent gallery and then as a unified Collectibles gallery. I keep the original source in its repository and link my work from this portfolio.

My final contribution reference is [`6bae567`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/tree/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc), the merge of PR #184. It declares version **1.0.0.24**, with `versionCode` taken from `APP_VERSION_CODE` or defaulting to 12. This is the historical integration revision, not a claim about the latest POW build. The submitted recording shows the earlier version **1.0.0.21**, identified separately in the Evidence section.

### My contributions and team credits

In **PR #171**, I added the Android Multimedia gallery with Characters, Maps and Designs, two local images per category, bilingual names and descriptions, navigation and category preservation. I implemented background loading, downsampling, missing-resource handling and tests.

In **PR #184**, I unified the gallery with Collectibles into Fighters and Maps. I added search, an original-image viewer, zoom up to 12×, bounded panning, fit controls and frame navigation. The final documented catalog has 23 fighters, 101 map entries and 276 image paths. I preserved existing progress and unlocks and used KMP for the shared catalog, screen and viewer. Collectibles replaces the separate Multimedia entry.

I also prepared environment and QA records, academic presentation evidence and technical documentation in the team fork, and integrated upstream updates. The tables above link these commits and my participation in **26 other PR reviews**. Review participation does not imply authorship or physical-device testing of every feature.

I credit **Gabriel Hurtado Avilés and the POW community** for the original project and artwork. **Angel Orozco**, **Angel Tellez** and Gabriel reviewed my two PRs. The original repository includes the **MIT license, copyright 2026 Gabriel Hurtado**. Existing images retain their original credits and terms; I did not create that artwork.

### Technology, build and run

The first gallery uses Android, Kotlin and Jetpack Compose. The unified gallery uses Kotlin Multiplatform and Compose Multiplatform, with platform-specific image loaders. The referenced revision uses Kotlin 2.3.21, Compose Multiplatform 1.11.1, AGP 9.3.0 and Gradle 9.5.0. It declares minimum Android API 24 and compileSdk/targetSdk 36.

To reproduce the contribution, obtain the original repository, select the linked commit and open its nested `PolitecnicoOpenWorld/` folder in Android Studio. Use **JDK 21, SDK 36 and Gradle 9.5.0**. Allow Android Studio to create `local.properties`. For a local build without a real Maps key, use `MAPS_API_KEY=DEFAULT_API_KEY` in `secrets.properties`; do not leave it empty. `google-services.json` is optional when building without Firebase. The gallery uses local assets and requires no publishing credentials. Follow the linked source setup guide, sync and run `app` on Android API 24+.

From that nested folder, with Gradle 9.5.0 installed and available in `PATH`:

```powershell
gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest
```

The referenced revision does not track `gradle-wrapper.jar`, so I provide the installed-Gradle command used in CI. A configured wrapper can run the same tasks. I did not rebuild the app for this portfolio. To check the feature, open Collectibles, switch between Fighters and Maps, search, open an image, zoom, pan, fit and close the viewer. Check previous/next on items with individual frames and change the language in settings.

### Testing, limitations and documentation

My historical Android evidence uses a **Xiaomi 22021211RG with Android 14 / API 34**. The initial gallery QA retains pending fields; a merged PR does not establish that every test passed. PR #184 reports a debug APK, **492 passing Kotlin/JVM tests** (153 app and 339 shared), shared-module compilation for iOS Simulator Arm64, passing Detekt and three Leaflet provider tests. The linked **PR Quality Gate** and **SF Fighter Assets** CI runs concluded with `success` on `d0e285e5029bb1eb7c0c47f8546edee84940ff22`.

I distinguish these recorded results from a new test. I do not claim a personal iPhone UI test. The November 5 screenshots show version **1.0.0.21** and **22 fighters**, before the final catalog of 23. My submitted recording also shows version **1.0.0.21**, 22 fighters and 95 maps; its November 5 creation metadata and observed behavior are documented in the Evidence section below. This contribution does not add audio/video playback, file uploads/downloads or combat-rule changes.

I link the original **README for IAS** and my submission context above. I used ChatGPT/Codex to help prepare this portfolio and still need to complete the statement about any assistance used during the original implementations.

## Evidencias / Evidence

### Video de la entrega final / Submission video

**Estado / Status: grabación histórica incorporada, con versión y recorrido identificados / historical recording included, with identified version and walkthrough.**

| Campo | Información documentada |
| --- | --- |
| Enlace al video / Video link | [POW: demostración de Coleccionables / Collectibles demonstration](docs/videos/pow-coleccionables-demo.mp4) |
| Fecha del archivo | El metadato `creation_time` es **2026-11-06T00:48:17.000000Z**, equivalente al **5 de noviembre de 2026, 18:48:17, hora de Ciudad de México**. La grabación muestra las 6:47–6:48 en la barra de estado. Identifico la fecha por los metadatos del archivo; no la presento como una grabación nueva de diciembre. |
| Dispositivo y formato | Grabé el video en mi **Xiaomi 22021211RG con Android 14 / API 34**, en orientación vertical. El archivo tiene **1080 × 2400 px** y una duración de **19.03 s**. Confirmé el modelo y Android; además, el archivo incluye `com.android.version = 14`. |
| Versión y origen | El menú muestra **PRE-ALPHA · v1.0.0.21**. El video no muestra `versionCode`, commit ni el origen de instalación; estos datos **no son verificables en la grabación**. La indicación «Modo local (sin sesión)» describe el modo del juego y no identifica si se instaló desde Google Play o Android Studio. |
| Resultado observado | Abrí Coleccionables, consulté **22 peleadores**, abrí **Alexis Syntaxis** y su hoja de fotogramas, amplié y desplacé la imagen y restablecí el ajuste al **100 %**. Después abrí Mapas, con **95 resultados**, consulté **Biblioteca Nacional IPN · Día**, amplié y ajusté su imagen, y cerré el visor para regresar al catálogo. |

**Recorrido registrado:** entré desde el menú a Coleccionables y abrí la ficha de Alexis Syntaxis. Pulsé «Ver todos los fotogramas», exploré la hoja de sprites con ampliación y desplazamiento y regresé a la ficha. Cambié a Mapas, abrí Biblioteca Nacional IPN · Día y utilicé «Ampliar mapa» para consultar la imagen. El video muestra ampliación, ajuste y cierre de los visores y termina en el catálogo de Mapas.

**Alcance de la evidencia:** esta grabación corresponde a una versión anterior a la integración final del PR #184. Muestra **22 peleadores y 95 mapas**, mientras que el catálogo final documentado contiene **23 peleadores y 101 entradas de mapas**. No atribuyo el video a la revisión `6bae567` ni a su versión **1.0.0.24**. El campo de búsqueda es visible, pero no escribí una consulta en este recorrido. Tampoco se demuestra el límite de zoom de 12×, navegación anterior/siguiente por fotogramas individuales, cambio de idioma, ejecución en iOS o instalación de la app.

**Recorded demonstration:** I used my **Xiaomi 22021211RG with Android 14 / API 34** in portrait orientation. The **1080 × 2400 px** recording lasts **19.03 s**. Its creation metadata is **November 6, 2026, 00:48:17 UTC**, equivalent to **November 5, 2026, 18:48:17 in Mexico City**; the file also identifies Android 14. I include it as historical evidence for this submission.

The menu displays **PRE-ALPHA · v1.0.0.21**. I opened Collectibles, browsed the **22-fighter** catalog, selected **Alexis Syntaxis**, opened the sprite sheet, zoomed and panned, and restored the fit to **100%**. I then switched to Maps, which shows **95 results**, opened **Biblioteca Nacional IPN · Day**, zoomed and fitted its image, and closed the viewer to return to the map catalog.

The clip does not show versionCode, a commit or the installation source. It predates the final PR #184 integration and does not verify the final **23-fighter / 101-map** catalog or version **1.0.0.24** at revision `6bae567`. The visible search field is not used, and this recording does not establish the 12× zoom limit, previous/next navigation through individual frames, language switching, iOS execution or app installation.

### Evidencia histórica del PR #184

Incluyo capturas completas del **5 de noviembre de 2026**. Proceden de los archivos originales asociados al PR; muestran una versión anterior a su integración final.

<img src="docs/img/pow-menu-2026-11-05.png" width="300" alt="Menú de POW con Coleccionables y versión visible 1.0.0.21">

**P-01. Integración en el menú.** La entrada Coleccionables aparece en el menú; no aparece una entrada independiente Multimedia. La versión visible es 1.0.0.21. Original: `Screenshot_20261105_185102.png`.

<img src="docs/img/pow-peleadores-2026-11-05.png" width="300" alt="Coleccionables: pestañas Peleadores y Mapas, buscador y 22 resultados">

**P-02. Catálogo y búsqueda.** Se observan las dos secciones, el buscador y tarjetas de peleadores. El contador muestra 22 resultados de esta compilación previa, no los 23 documentados tras la integración final. Original: `Screenshot_20261105_184901.png`.

<img src="docs/img/pow-visor-2026-11-05.png" width="300" alt="Visor de Yoalli Ehécatl con hoja de sprites y controles Reducir, Ajustar, Ampliar y Cerrar">

**P-03. Visor de imágenes.** Se observa la hoja de sprites y los controles del visor. La captura no demuestra por sí sola el límite máximo del zoom ni su comportamiento táctil. Original: `Screenshot_20261105_184954.png`.

El [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) conserva el [video histórico de la galería](https://github.com/user-attachments/assets/09310923-58ac-4e26-aab9-d14e18ced7da) y las capturas. El [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) conserva los videos e imágenes de la primera galería. Estas evidencias y el video incluido documentan el trabajo histórico; el apartado anterior identifica la versión realmente visible en la grabación.

**English evidence notes:** These full screenshots are from November 5, 2026. P-01 shows Collectibles in the menu and version 1.0.0.21. P-02 shows both catalog sections, search and 22 results from an earlier build. P-03 shows the sprite sheet and viewer controls, without independently demonstrating maximum zoom or touch behavior. The linked historical videos and the submitted recording retain their original version context.
