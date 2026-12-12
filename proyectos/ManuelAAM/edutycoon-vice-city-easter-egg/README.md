<div align="center">

# 🌴 EduTycoon — Tema Easter Egg Vice City / GTA VI

**Entrega 3 · Rama `feature/vice-city-easter-egg-theme` · PR #27**

<p>
  <a href="https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27"><img src="https://img.shields.io/badge/Pull_Request-%2327-7B208F?style=for-the-badge&logo=github" alt="PR #27"></a>
  <a href="https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/26"><img src="https://img.shields.io/badge/Issue-%2326-C9349B?style=for-the-badge&logo=github" alt="Issue #26"></a>
  <img src="https://img.shields.io/badge/Theme-Vice_City_Easter_Egg-9B30FF?style=for-the-badge" alt="Vice City Theme">
  <img src="https://img.shields.io/badge/Currency-BuckMe-F36A78?style=for-the-badge" alt="BuckMe">
  <img src="https://img.shields.io/badge/Kotlin-2.2.10-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin 2.2.10">
</p>

<p>
  <a href="#-español">🇪🇸 Español</a> •
  <a href="#-paleta-vice-city--vice-city-palette">🎨 Paleta Vice City</a> •
  <a href="#-english">🇺🇸 English</a> •
  <a href="#-evidencias--evidence">📸 Evidencias</a> •
  <a href="#-video-demostrativo--video-demo">🎬 Video Demo</a>
</p>

</div>

---

## 🇪🇸 Español

| Sección | Detalle |
| :--- | :--- |
| **Propósito** | Añade un tema visual secreto estilo **Vice City / Miami (GTA VI)** sin selector manual en ajustes. Se activa automáticamente al crear una nueva partida (o cargar un guardado) con el nombre **`Jason Duval`** o **`Lucia Caminos`** (insensible a mayúsculas, minúsculas, acentos y espacios extra). Distribuye la paleta Miami en menús, diálogos, ventanas modales y HUD; sustituye el ícono de dinero del HUD, las monedas voladoras y las burbujas sobre edificios por **BuckMe**, cambia el ícono de alumnos al degradado temático y mantiene intacta la barra de reputación. |
| **Tecnología y plataformas** | Kotlin `2.2.10`, libGDX `1.14.0`, Scene2D / VisUI, AndroidX Room (persistencia transparente mediante `GameState.nombreJugador` sin migraciones). Probado en dispositivo físico Android (API 36) y JUnit 4 headless. |
| **Aportación y créditos** | **Autor:** Manuel Alejandro Aragón Martínez ([ManuelAAM](https://github.com/ManuelAAM)) — `ThemeManager.kt`, `ViceThemeUi.kt`, integración en pantallas y ventanas, assets `icon_buckme.png`, `icon_students_vice.png`, `bg_vice_gradient.jpg` y `ThemeManagerTest.kt`.<br>**Commits:** `f68d596`, `be79325`, `12b249b` · **PR:** [#27](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27). |
| **Origen** | Fork de equipo [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) (basado en [https://github.com/gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)). |
| **Documentación** | [`README_for_IAs`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/README_for_IAs/README.md) · [`docs/entrega-3.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/entrega-3.md). Uso de IA declarado como apoyo en diseño de paleta, pruebas y documentación. |

### 🎨 Paleta Vice City / Vice City Palette

<p align="center">
  <img src="https://img.shields.io/badge/Ocean_Black-%230D0221-0D0221?style=flat-square" alt="#0D0221">
  <img src="https://img.shields.io/badge/Deep_Violet-%233B146B-3B146B?style=flat-square" alt="#3B146B">
  <img src="https://img.shields.io/badge/Neon_Purple-%237B208F-7B208F?style=flat-square" alt="#7B208F">
  <img src="https://img.shields.io/badge/Magenta-%23C9349B-C9349B?style=flat-square" alt="#C9349B">
  <img src="https://img.shields.io/badge/Coral_Pink-%23F36A78-F36A78?style=flat-square" alt="#F36A78">
  <img src="https://img.shields.io/badge/Miami_Peach-%23FF9B55-FF9B55?style=flat-square" alt="#FF9B55">
  <img src="https://img.shields.io/badge/Warm_Yellow-%23FFB458-FFB458?style=flat-square" alt="#FFB458">
  <img src="https://img.shields.io/badge/Vice_Blue-%2300D2FF-00D2FF?style=flat-square" alt="#00D2FF">
</p>

<details>
<summary><b>🛠️ Cómo compilar, activar el Easter Egg y validar pruebas</b></summary>
<br>

1. Clonar `https://github.com/JulioCesarCaballero/EDU_Tycoon.git` en `feature/vice-city-easter-egg-theme` (o `next-gen-campus-rework`).
2. Abrir en Android Studio y ejecutar **`android`**, o validar por CLI:
   ```bash
   ./gradlew :core:test
   ./gradlew assembleDebug
   ```
3. Iniciar **Nueva Partida** e ingresar `Lucía Caminos` o `jason duval` para activar el tema al instante.

* **Pruebas y límites:**
  * **Pruebas unitarias (`:core:test`):** `ThemeManagerTest` (4 pruebas) verifica normalización Unicode NFD, detección de ambos nombres, rechazo de otros nombres y restauración en `GameState.reset()`.
  * **CI:** Checks de GitHub Actions en verde.

</details>

---

## 🇺🇸 English

- **Purpose.** Implements a hidden **Vice City / GTA VI** color theme with **zero manual settings toggle**, automatically triggered when entering **`Jason Duval`** or **`Lucia Caminos`** (case-, accent-, and whitespace-insensitive via `ThemeManager`). Applies the Miami sunset palette across menus, dialogs, modals, and HUD; swaps the HUD money icon, flying coins, and building revenue bubbles to **BuckMe**, updates the students icon to the themed gradient PNG, and preserves the reactive Reputation progress bar.
- **Origin, Stack & Contributions.** Based on [https://github.com/gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon) via team fork [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon). Kotlin + libGDX + Scene2D/VisUI; verified with `ThemeManagerTest` (4 tests) and `assembleDebug` in [PR #27](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27) (Issue [#26](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/26), commits `f68d596`, `be79325`, `12b249b`).

---

## 📸 Evidencias / Evidence

<table>
  <tr>
    <th align="center">🟣 Burbujas Flotantes BuckMe y HUD Temático</th>
    <th align="center">💜 Recolección de BuckMe Voladoras</th>
  </tr>
  <tr>
    <td align="center"><img src="docs/img/01_vice_city_buckme_burbujas.jpg" width="400" alt="Vice City BuckMe bubbles" /></td>
    <td align="center"><img src="docs/img/02_vice_city_recoleccion_buckme.jpg" width="400" alt="Vice City BuckMe collection" /></td>
  </tr>
</table>

---

## 🎬 Video Demostrativo / Video Demo

<div align="center">
  <a href="https://youtu.be/izY2RKLvMDo">
    <img src="https://i.ytimg.com/vi/izY2RKLvMDo/hqdefault.jpg" width="380" alt="Demo YouTube: Easter Egg Vice City">
  </a>
  <br>
  <a href="https://youtu.be/izY2RKLvMDo">
    <img src="https://img.shields.io/badge/▶_Ver_Demo_Vice_City_en_YouTube-7B208F?style=for-the-badge&logo=youtube&logoColor=white" alt="Ver en YouTube">
  </a>
</div>
