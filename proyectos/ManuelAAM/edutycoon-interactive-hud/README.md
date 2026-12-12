<div align="center">

# 🪙 EduTycoon — Animación de Monedas Voladoras y Barra HUD Interactiva

**Entrega 3 · Rama `feature/interactive-building-income` · PR #25**

<p>
  <a href="https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25"><img src="https://img.shields.io/badge/Pull_Request-%2325-2ea44f?style=for-the-badge&logo=github" alt="PR #25"></a>
  <a href="https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/24"><img src="https://img.shields.io/badge/Issue-%2324-1f6feb?style=for-the-badge&logo=github" alt="Issue #24"></a>
  <img src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.2.10">
  <img src="https://img.shields.io/badge/libGDX-1.14.0-E74A45?style=for-the-badge" alt="libGDX 1.14.0">
  <img src="https://img.shields.io/badge/CI_Tests-65%2F65_Passing-2ea44f?style=for-the-badge&logo=githubactions&logoColor=white" alt="CI Passing">
</p>

<p>
  <a href="#-español">🇪🇸 Español</a> •
  <a href="#-english">🇺🇸 English</a> •
  <a href="#-evidencias--evidence">📸 Evidencias / Evidence</a> •
  <a href="#-video-demostrativo--video-demo">🎬 Video Demo</a>
</p>

</div>

---

## 🇪🇸 Español

| Sección | Detalle |
| :--- | :--- |
| **Propósito** | Transforma la recolección de ingresos de los edificios en una secuencia visual y táctil completa, y rediseña la barra superior izquierda del HUD en tres píldoras interactivas e informativas (**Dinero**, **Alumnos** y **Reputación**). Al tocar una burbuja de ingresos sobre un edificio, esta se poncha con un aro luminoso y sonido `coin.wav`, muestra `+$X` y se convierte en 6–10 monedas que vuelan en curva Bézier hasta el recuadro de saldo, haciéndolo rebotar e incrementando el monto de forma progresiva y exacta. |
| **Tecnología y plataformas** | Kotlin `2.2.10`, libGDX `1.14.0`, KTX `1.13.1-rc1`, VisUI `1.5.5`, AndroidX Room `2.7.0-alpha13` (sin cambios de esquema).<br>**Implementado y probado en:** Android físico y emulador Android Studio (API 34–36, modo horizontal), además de suite headless JUnit 4 (`./gradlew :core:test`). |
| **Aportación y créditos** | **Autor:** Manuel Alejandro Aragón Martínez ([ManuelAAM](https://github.com/ManuelAAM)) — `CoinCollectionAnimator.kt`, `ProgressiveMoneyCounter`, `CoinHistoryManager.kt`, `TopHudBar.kt`, `HudMetricWindows.kt`, assets `assets/ui/icon_coin.png`, `assets/ui/icon_students.png`, `assets/ui/reputation_bar_*.png` y pruebas unitarias.<br>**Commits:** `cb2a986`, `8ad6cc3` · **PR:** [#25](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25) · **Créditos:** Equipo EduTycoon ESCOM (MIT License). |
| **Origen** | Fork de equipo [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) (basado en [https://github.com/gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)), sobre `main` (`fb0b295`). |
| **Documentación** | [`README_for_IAs`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/README_for_IAs/README.md) · [`docs/entrega-3.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/entrega-3.md) · [`docs/pruebas.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/pruebas.md). Uso de IA declarado como apoyo en refactorización, pruebas unitarias y documentación. |

<details>
<summary><b>🛠️ Cómo compilar, ejecutar y validar pruebas</b></summary>
<br>

1. Clonar `https://github.com/JulioCesarCaballero/EDU_Tycoon.git` en la rama `feature/interactive-building-income` (o `next-gen-campus-rework`).
2. Abrir la carpeta raíz en Android Studio (JDK 17+) y esperar el **Gradle Sync**.
3. Ejecutar la configuración **`android`** o desde terminal:
   ```bash
   ./gradlew :core:test
   ./gradlew assembleDebug
   ```

* **Pruebas y límites:**
  * **Pruebas unitarias (`:core:test`):** `CoinHistoryManagerTest` (3 pruebas) y `HudMetricsHelperTest` (4 pruebas) validan rangos de reputación (`0–30` rojo, `31–60` amarillo, `61–100` verde), el mensaje exacto al final del scroll y la convergencia exacta de `ProgressiveMoneyCounter` incluso ante compras concurrentes.
  * **Limitaciones:** El historial de monedas (`CoinHistoryManager`) vive en memoria por sesión para no alterar las migraciones de Room del equipo.
  * **CI:** Checks de GitHub Actions (`Run Unit Tests & Build Verification`) en verde.

</details>

---

## 🇺🇸 English

- **Purpose.** Implements a multi-stage animated coin collection sequence (`CoinCollectionAnimator`, `ProgressiveMoneyCounter`) and redesigns the top-left HUD bar (`TopHudBar`, `HudMetricWindows`) into three individually clickable metric pills:
  - **Money:** Animated balance + `CoinHistoryManager` ledger + earning guide + exact bottom-scroll message (*"Si quieres más monedas, contacta al administrador, o, a HerMosso."*).
  - **Students:** Enrollment formula (`baseAlumnos × level`), `$100` per-student income, and live per-building breakdown.
  - **Reputation:** Reactive rounded progress bar (`0–30%` Red, `31–60%` Yellow, `61–100%` Green) with formula and strategic advantages modal.
- **Stack & Tested Platforms.** Kotlin `2.2.10`, libGDX `1.14.0`, KTX, VisUI, AndroidX Room; verified on physical Android device (API 36) and headless JUnit 4 CI (`./gradlew :core:test`, `./gradlew assembleDebug`).
- **Origin & Contributions.** Based on [https://github.com/gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon) via team fork [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon). Authored by **ManuelAAM** in [PR #25](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/25) (Issue [#24](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/24), commits `cb2a986`, `8ad6cc3`).

---

## 📸 Evidencias / Evidence

<div align="center">
  <img src="docs/img/01_monedas_volando_hud.jpg" width="720" alt="Flying coins into bouncing HUD" /><br>
  <sub><b>Recolección animada:</b> Al tocar la burbuja de Café Nvl 2, aparecen monedas girando en curva Bézier hacia la píldora de dinero superior izquierda, haciéndola rebotar mientras suma progresivamente.</sub>
</div>

<br>

<table>
  <tr>
    <th align="center">💰 Modal de Dinero (Scroll + Mensaje Final)</th>
    <th align="center">🎓 Modal de Alumnos</th>
    <th align="center">⭐ Modal de Reputación (0–30 / 31–60 / 61–100)</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/img/02_modal_dinero.jpg" width="250" alt="Money modal" /></td>
    <td align="center"><img src="docs/img/03_modal_alumnos.jpg" width="250" alt="Students modal" /></td>
    <td align="center"><img src="docs/img/04_modal_reputacion.jpg" width="250" alt="Reputation modal" /></td>
  </tr>
</table>

---

## 🎬 Video Demostrativo / Video Demo

<div align="center">
  <a href="https://youtu.be/EXZPWsRJTgE">
    <img src="https://i.ytimg.com/vi/EXZPWsRJTgE/hqdefault.jpg" width="380" alt="Demo YouTube: Menú interactivo y monedas voladoras">
  </a>
  <br>
  <a href="https://youtu.be/EXZPWsRJTgE">
    <img src="https://img.shields.io/badge/▶_Ver_Demo_en_YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white" alt="Ver en YouTube">
  </a>
</div>
