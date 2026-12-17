# Politécnico Open World (POW)

## Español

- **Propósito.** Juego de exploración 2D y combate ambientado en sedes del IPN y la CDMX. La versión entregada resuelve un problema real de usabilidad en la galería de **Coleccionables**: la búsqueda literal fallaba al escribir términos sin acentos (por ejemplo `mictlan` o `policia` devolvían 0 resultados) y no existía un botón para limpiar el texto de un toque.
- **Tecnología y plataformas.**
  - **Implementado:** Kotlin Multiplatform (KMP) con Compose Multiplatform en el módulo compartido `:shared` (aplicable a Android e iOS) y cliente Android en `:app`.
  - **Realmente probado:** Compilado y verificado en hardware físico **Samsung Galaxy S25+ (`SM-S936B`)** desde Android Studio (Windows, JDK 21, Gradle 9.5.0, AGP 9.3). No se compiló en iOS por no disponer de macOS/Xcode.
- **Cómo compilar y ejecutar.**
  1. Clonar el repositorio y abrir la subcarpeta `PolitecnicoOpenWorld/` en Android Studio con JDK 21.
  2. Crear `PolitecnicoOpenWorld/secrets.properties` con el marcador de ejemplo `MAPS_API_KEY=DEFAULT_API_KEY` (no subir secretos ni `google-services.json`; Firebase se deshabilita automáticamente en debug).
  3. Ejecutar la configuración `app` en un dispositivo Android físico o emulador, o correr desde Gradle:
     ```text
     gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest
     ```
- **Pruebas y límites.**
  - **Pruebas automatizadas locales:** `718/718` pruebas aprobadas (`BUILD SUCCESSFUL`), incluyendo **7 pruebas unitarias nuevas** en `GallerySearchRulesTest` (acentos en ambos sentidos, `ñ`/diéresis, marcas Unicode combinables, espacios extra, búsquedas vacías y sin coincidencias).
  - **Pruebas manuales en dispositivo físico:** Búsqueda en Mapas (`mictlan`, `zocalo`), Peleadores (`policia`), consulta sin coincidencias, limpieza con botón `X`, navegación y accesibilidad. Matriz completa en [docs/pruebas.md](docs/pruebas.md).
  - **Checks de CI:** El PR cuenta con 2 workflows en espera de aprobación del mantenedor (`unit-tests` y `detekt`), comportamiento esperado en el primer PR desde un fork: [Checks del PR #213](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/213/checks).
  - **Limitaciones:** No se ejecutó compilación nativa de iOS; la lógica se escribió en Kotlin puro compatible con Kotlin/Native (sin `java.text.Normalizer`).
- **Aportación y créditos.**
  - **Mi aportación:** Normalización KMP (`GallerySearchRules.kt`), integración en `CollectiblesGallery.kt` con botón accesible `Icons.Default.Close` y cadenas localizadas (`gallery_search_clear` en español e inglés), más 7 pruebas unitarias (`GallerySearchRulesTest.kt`).
  - **Enlaces:** [PR #213](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/213) · [Commit `1c92b09`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/213/commits/1c92b0976900abe70bb7f50c80f548c43b9333bf) · [Issue de seguimiento](https://github.com/ChristopherDroz/PolitecnicoOpenWorld/issues/1).
  - **Créditos:** Proyecto mantenido por Gabriel Hurtado (`gabrielhuav`) y contribuidores de ESCOM-IPN; se respetan las licencias y recursos originales del repositorio sin añadir assets externos.
- **Origen.** Repositorio upstream [`gabrielhuav/PolitecnicoOpenWorld`](https://github.com/gabrielhuav/PolitecnicoOpenWorld), rama `main`, commit base `91db59e4`.
- **Documentación.** Guía técnica del repositorio en [`README for IAS`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/tree/main/PolitecnicoOpenWorld/README%20for%20IAS). Se utilizó asistencia de IA para analizar el código base, diseñar pruebas KMP compatibles con Kotlin/Native y redactar la documentación; todo el código, compilación y pruebas en dispositivo físico fueron ejecutados y verificados personalmente.

## English

Politécnico Open World (POW) is a Kotlin Multiplatform (KMP) and Compose Multiplatform 2D exploration and combat app set across IPN and Mexico City. This contribution improves the Collectibles search bar inside `:shared` by adding accent-, `ñ`-, case-, and whitespace-insensitive matching (`GallerySearchRules.kt`), a localized accessible clear button (`gallery_search_clear` in ES/EN), and 7 unit tests (`GallerySearchRulesTest.kt`).

The change was built and verified locally with `gradle :app:assembleDebug :app:testDebugUnitTest :shared:testAndroidHostTest` (`718/718` unit tests passing) and tested on a physical Android device (`Samsung SM-S936B`). iOS builds were not tested due to lack of macOS hardware, though pure KMP code was used to stay Kotlin/Native-safe. GitHub Actions checks on [PR #213](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/213) are pending maintainer approval for a first-time fork PR. Credits belong to `gabrielhuav` and ESCOM-IPN contributors.

## Evidencias / Evidence

- **Antes (Mapas):** búsqueda `mictlan` sin acento arrojando 0 resultados.
  <p><a href="docs/img/01-antes-mictlan.png"><img src="docs/img/01-antes-mictlan.png" width="320" alt="Búsqueda mictlan sin resultados antes del cambio" loading="lazy"></a></p>
- **Después (Mapas):** búsqueda `mictlan` mostrando los 3 resultados de *Mictlán* y el botón `X` dorado para limpiar.
  <p><a href="docs/img/02-despues-mictlan.png"><img src="docs/img/02-despues-mictlan.png" width="320" alt="Búsqueda mictlan con 3 resultados y botón limpiar" loading="lazy"></a></p>
- **Después (botón limpiar):** al tocar la `X` se vacía el campo y se restauran los 101 resultados de Mapas.
  <p><a href="docs/img/03-despues-boton-limpiar.png"><img src="docs/img/03-despues-boton-limpiar.png" width="320" alt="Búsqueda limpia restaurando los 101 mapas" loading="lazy"></a></p>
- **Pruebas unitarias y compilación local:** `718 tests passed` y `BUILD SUCCESSFUL`.
  <p><a href="docs/img/04-tests-gradle.png"><img src="docs/img/04-tests-gradle.png" width="720" alt="Resultado de Gradle con 718 pruebas aprobadas" loading="lazy"></a></p>
- **Checks del PR #213:** estado de los workflows en GitHub Actions.
  <p><a href="docs/img/05-checks-pr.png"><img src="docs/img/05-checks-pr.png" width="720" alt="Checks de GitHub Actions en PR #213" loading="lazy"></a></p>