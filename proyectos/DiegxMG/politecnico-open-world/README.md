# Politécnico Open World (POW) — Retroalimentación accesible en la selección de ranuras del inventario

**Proyecto original:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform  
**Aportación:** Individual — Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG))  
**Pull Request integrado:** [#175 — feat: add accessible inventory slot selection feedback](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) · fusionado el 05/11/2026 (`cbe0f8a`)  
**Idioma:** Español · [Read in English](README.en.md)

---

## Propósito

En la interfaz del inventario de **Politécnico Open World**, al tocar o navegar por las ranuras desbloqueadas no existía una retroalimentación visual ni semántica clara que indicara cuál ranura estaba seleccionada. Implementé un indicador visual animado, soporte completo para accesibilidad y navegación por teclado, manteniendo intactas las restricciones de objetos de misión.

El código fuente completo vive en el repositorio oficial del curso; esta carpeta documenta mi aportación y resguarda la evidencia en video.

---

## Mi aportación verificable

| Elemento | Detalle / Enlace |
|---|---|
| **Pull Request** | [gabrielhuav/PolitecnicoOpenWorld#175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) (fusionado) |
| **Rama de origen** | `DiegxMG:feature/inventory-slot-selection` |
| **Commit de fusión (SHA)** | `cbe0f8a` (05 de noviembre de 2026) |
| **Commit de QA manual (SHA)** | `caae27c3` |
| **Alcance del cambio** | 7 archivos modificados (`+214` líneas / `-20` líneas) |

### Detalle técnico de los cambios

- **Indicador visual animado:** Las ranuras de inventario desbloqueadas que se seleccionan ahora resaltan con un fondo y borde verde animado. Al seleccionar otra ranura, el indicador se desplaza; al cerrar y volver a abrir el inventario, la selección se limpia automáticamente.
- **Accesibilidad, tacto y teclado (`combinedClickable`):** Se integró soporte para interacción táctil, navegación con teclado y lectores de pantalla mediante `combinedClickable`, añadiendo etiquetas localizadas por ranura y el estado semántico de selección (`selected`).
- **Control de ranuras bloqueadas y descarte:** Las ranuras bloqueadas permanecen deshabilitadas. Mantener presionada (*long-press*) una ranura ocupada la selecciona e invoca el manejador de descarte existente en el `ViewModel`, respetando las restricciones de objetos de misión.
- **Integridad de recursos:** Se actualizaron los cambios con `main` (incluyendo la versión `1.0.0.20` en `303603dc`) y se preservaron sin alteraciones los dos archivos PNG fuente de Granadero.

---

## Tecnología y plataformas

- **Tecnología:** Kotlin Multiplatform (KMP), Jetpack Compose, Android.
- **Pruebas automatizadas y análisis estático:**
  - Compilación de APK debug y **415 pruebas unitarias aprobadas** (`136` en `app` + `279` en `shared`).
  - Verificaciones de calidad aprobadas: **Detekt**, guardia de nombres de pruebas Kotlin/Native y `git diff --check`.
  - **3 pruebas instrumentadas aprobadas** en emulador Pixel 9 / Android 16 / API 36 (el clic semántico mueve la selección, una ranura bloqueada rechaza el toque y la pulsación prolongada selecciona/descarta el elemento exactamente una vez).
- **Prueba manual en dispositivo físico:** Validada por el autor en un **Samsung Galaxy S24+** (Android 16 / API 36.1) en el commit `caae27c3`, comprobando selección, cambio entre ranuras, cierre/reapertura, fuente grande, estabilidad y ausencia de regresiones.

---

## Cómo compilar y ejecutar

1. Clona el repositorio oficial del curso:

   ```bash
   git clone https://github.com/gabrielhuav/PolitecnicoOpenWorld.git
   ```

2. Ábrelo en **Android Studio** y ejecuta la configuración `app` en un dispositivo físico o emulador Android.
3. Abre el inventario dentro del juego, toca o navega entre distintas ranuras desbloqueadas para observar el resaltado verde animado, intenta seleccionar una ranura bloqueada y prueba mantener presionado un objeto descartable.

---

## Créditos

- **Proyecto base y dirección:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)) y colaboradores de POW.
- **Aportación de esta ficha:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG)).

---

## Evidencias en video

Los videos comparativos antes y después de la implementación se encuentran dentro de la subcarpeta `docs/` de esta entrega:

| **Evidencia** | **Archivo** | **Descripción** |
|---|---|---|
| **Antes del cambio** | [`docs/invAntes.mp4`](docs/invAntes.mp4) | Comportamiento previo del inventario sin retroalimentación visual ni estado semántico al seleccionar ranuras. |
| **Después del cambio** | [`docs/invDespues.mp4`](docs/invDespues.mp4) | Inventario con resaltado verde animado al seleccionar ranuras, limpieza al cerrar/reabrir y manejo de ranuras bloqueadas. |