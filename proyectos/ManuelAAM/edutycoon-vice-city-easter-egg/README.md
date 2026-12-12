# EduTycoon — Tema Easter Egg Vice City / GTA VI (`PR #27`)

> 🔗 **Pull Request:** [JulioCesarCaballero/EDU_Tycoon#27](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27) · **Issue:** [#26](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/26) · **Rama:** `feature/vice-city-easter-egg-theme`

---

## Español

- **Propósito.** Añade un tema visual secreto estilo **Vice City / Miami (GTA VI)** sin selector manual en ajustes. Se activa automáticamente al crear una nueva partida (o cargar un guardado) con el nombre **`Jason Duval`** o **`Lucia Caminos`** (insensible a mayúsculas, minúsculas, acentos y espacios extra). Distribuye la paleta Miami (`#0D0221`, `#3B146B`, `#7B208F`, `#C9349B`, `#F36A78`, `#F87572`, `#FF9B55`, `#FFB458`, `#00D2FF`) en menús, diálogos, ventanas modales y HUD; sustituye el ícono de dinero del HUD, las monedas voladoras y las burbujas sobre edificios por **BuckMe**, cambia el ícono de alumnos al degradado temático y mantiene intacta la barra de reputación.
- **Tecnología y plataformas.** Kotlin `2.2.10`, libGDX `1.14.0`, Scene2D / VisUI, AndroidX Room (persistencia transparente mediante `GameState.nombreJugador` sin migraciones). Probado en dispositivo físico Android (API 36) y JUnit 4 headless.
- **Cómo compilar y ejecutar.**
  1. Clonar `https://github.com/JulioCesarCaballero/EDU_Tycoon.git` en `feature/vice-city-easter-egg-theme` (o `next-gen-campus-rework`).
  2. Abrir en Android Studio y ejecutar **`android`**, o validar por CLI:
     ```bash
     ./gradlew :core:test
     ./gradlew assembleDebug
     ```
  3. Iniciar **Nueva Partida** e ingresar `Lucía Caminos` o `jason duval` para activar el tema al instante.
- **Pruebas y límites.**
  - **Pruebas unitarias (`:core:test`):** `ThemeManagerTest` (4 pruebas) verifica normalización Unicode NFD, detección de ambos nombres, rechazo de otros nombres y restauración en `GameState.reset()`.
  - **CI:** Checks de GitHub Actions en verde.
- **Aportación y créditos.**
  - **Autor:** Manuel Alejandro Aragón Martínez ([ManuelAAM](https://github.com/ManuelAAM)) — `ThemeManager.kt`, `ViceThemeUi.kt`, integración en pantallas y ventanas, assets `icon_buckme.png`, `icon_students_vice.png`, `bg_vice_gradient.jpg` y `ThemeManagerTest.kt`.
  - **Commits:** `f68d596`, `be79325`, `12b249b` · **PR:** [#27](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27).
- **Origen.** Fork de equipo [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) (basado en [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)).
- **Documentación.** [`README_for_IAs`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/README_for_IAs/README.md) · [`docs/entrega-3.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/entrega-3.md). Uso de IA declarado como apoyo en diseño de paleta, pruebas y documentación.

---

## English

- **Purpose.** Implements a hidden **Vice City / GTA VI** color theme with **zero manual settings toggle**, automatically triggered when entering **`Jason Duval`** or **`Lucia Caminos`** (case-, accent-, and whitespace-insensitive via `ThemeManager`). Applies the Miami sunset palette across menus, dialogs, modals, and HUD; swaps the HUD money icon, flying coins, and building revenue bubbles to **BuckMe**, updates the students icon to the themed gradient PNG, and preserves the reactive Reputation progress bar.
- **Stack & Contributions.** Kotlin + libGDX + Scene2D/VisUI; verified with `ThemeManagerTest` (4 tests) and `assembleDebug` in [PR #27](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/27) (Issue [#26](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/26), commits `f68d596`, `be79325`, `12b249b`).

---

## Evidencias / Evidence

| Burbujas Flotantes BuckMe y HUD Temático | Recolección de BuckMe Voladoras |
| :---: | :---: |
| <img src="docs/img/01_vice_city_buckme_burbujas.jpg" width="380" alt="Vice City BuckMe bubbles" /> | <img src="docs/img/02_vice_city_recoleccion_buckme.jpg" width="380" alt="Vice City BuckMe collection" /> |

* **Video demostrativo en YouTube:** [▶ Ver demo del Easter Egg Vice City (Lucía Caminos)](https://youtu.be/izY2RKLvMDo)
