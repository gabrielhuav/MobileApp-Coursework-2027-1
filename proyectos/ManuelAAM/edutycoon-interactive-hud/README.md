# EduTycoon — Animación de Monedas Voladoras y Barra HUD Interactiva (`PR #25`)

> 🔗 **Pull Request:** [JulioCesarCaballero/EDU_Tycoon#25](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25) · **Issue:** [#24](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/24) · **Rama:** `feature/interactive-building-income`

---

## Español

- **Propósito.** Transforma la recolección de ingresos de los edificios en una secuencia visual y táctil completa, y rediseña la barra superior izquierda del HUD en tres píldoras interactivas e informativas (**Dinero**, **Alumnos** y **Reputación**). Al tocar una burbuja de ingresos sobre un edificio, esta se poncha con un aro luminoso y sonido `coin.wav`, muestra `+$X` y se convierte en 6–10 monedas que vuelan en curva Bézier hasta el recuadro de saldo, haciéndolo rebotar e incrementando el monto de forma progresiva y exacta.
- **Tecnología y plataformas.** Kotlin `2.2.10`, libGDX `1.14.0`, KTX `1.13.1-rc1`, VisUI `1.5.5`, AndroidX Room `2.7.0-alpha13` (sin cambios de esquema).
  - **Implementado y probado en:** Android físico y emulador Android Studio (API 34–36, modo horizontal), además de suite headless JUnit 4 (`./gradlew :core:test`).
- **Cómo compilar y ejecutar.**
  1. Clonar `https://github.com/JulioCesarCaballero/EDU_Tycoon.git` en la rama `feature/interactive-building-income` (o `next-gen-campus-rework`).
  2. Abrir la carpeta raíz en Android Studio (JDK 17+) y esperar el **Gradle Sync**.
  3. Ejecutar la configuración **`android`** o desde terminal:
     ```bash
     ./gradlew :core:test
     ./gradlew assembleDebug
     ```
- **Pruebas y límites.**
  - **Pruebas unitarias (`:core:test`):** `CoinHistoryManagerTest` (3 pruebas) y `HudMetricsHelperTest` (4 pruebas) validan rangos de reputación (`0–30` rojo, `31–60` amarillo, `61–100` verde), el mensaje exacto al final del scroll y la convergencia exacta de `ProgressiveMoneyCounter` incluso ante compras concurrentes.
  - **Limitaciones:** El historial de monedas (`CoinHistoryManager`) vive en memoria por sesión para no alterar las migraciones de Room del equipo.
  - **CI:** Checks de GitHub Actions (`Run Unit Tests & Build Verification`) en verde.
- **Aportación y créditos.**
  - **Autor:** Manuel Alejandro Aragón Martínez ([ManuelAAM](https://github.com/ManuelAAM)) — `CoinCollectionAnimator.kt`, `ProgressiveMoneyCounter`, `CoinHistoryManager.kt`, `TopHudBar.kt`, `HudMetricWindows.kt`, assets `assets/ui/icon_coin.png`, `assets/ui/icon_students.png`, `assets/ui/reputation_bar_*.png` y pruebas unitarias.
  - **Commits:** `cb2a986`, `8ad6cc3` · **PR:** [#25](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25).
  - **Créditos y licencias:** Equipo EduTycoon ESCOM (MIT License).
- **Origen.** Fork de equipo [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) (basado en [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)), sobre `main` (`fb0b295`).
- **Documentación.** [`README_for_IAs`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/README_for_IAs/README.md) · [`docs/entrega-3.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/entrega-3.md) · [`docs/pruebas.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/pruebas.md). Uso de IA declarado como apoyo en refactorización, pruebas unitarias y documentación.

---

## English

- **Purpose.** Implements a multi-stage animated coin collection sequence (`CoinCollectionAnimator`, `ProgressiveMoneyCounter`) and redesigns the top-left HUD bar (`TopHudBar`, `HudMetricWindows`) into three individually clickable metric pills:
  - **Money:** Animated balance + `CoinHistoryManager` ledger + earning guide + exact bottom-scroll message (*"Si quieres más monedas, contacta al administrador, o, a HerMosso."*).
  - **Students:** Enrollment formula (`baseAlumnos × level`), `$100` per-student income, and live per-building breakdown.
  - **Reputation:** Reactive rounded progress bar (`0–30%` Red, `31–60%` Yellow, `61–100%` Green) with formula and strategic advantages modal.
- **Stack & Tested Platforms.** Kotlin `2.2.10`, libGDX `1.14.0`, KTX, VisUI, AndroidX Room; verified on physical Android device (API 36) and headless JUnit 4 CI (`./gradlew :core:test`, `./gradlew assembleDebug`).
- **Contributions & Links.** Authored by **ManuelAAM** in [PR #25](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25) (Issue [#24](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/24), commits `cb2a986`, `8ad6cc3`).

---

## Evidencias / Evidence

<p align="center">
  <img src="docs/img/01_monedas_volando_hud.jpg" width="680" alt="Flying coins into bouncing HUD" /><br>
  <sub><b>Recolección animada:</b> Al tocar la burbuja de Café Nvl 2, aparecen monedas girando en curva Bézier hacia la píldora de dinero superior izquierda, haciéndola rebotar mientras suma progresivamente.</sub>
</p>

| Modal de Dinero (Scroll + Mensaje Final) | Modal de Alumnos | Modal de Reputación (0–30 / 31–60 / 61–100) |
| :---: | :---: | :---: |
| <img src="docs/img/02_modal_dinero.jpg" width="240" alt="Money modal" /> | <img src="docs/img/03_modal_alumnos.jpg" width="240" alt="Students modal" /> | <img src="docs/img/04_modal_reputacion.jpg" width="240" alt="Reputation modal" /> |

* **Video demostrativo en YouTube:** [▶ Ver demo del menú interactivo, monedas voladoras y rework](https://youtu.be/EXZPWsRJTgE)
