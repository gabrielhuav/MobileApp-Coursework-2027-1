# MobileApp-Coursework-2027-1

<a href="https://github.com/gabrielhuav"><img src="https://avatars.githubusercontent.com/u/71236850?v=4&amp;s=160" width="84" height="84" alt="GitHub profile photo of Gabriel Hurtado Avilés"></a>

**Course directed by [M. en C. Gabriel Hurtado Avilés](https://github.com/gabrielhuav)** · IPN · ESCOM

[![Español](.github/assets/espanol.svg)](README.es.md)

Course materials and student portfolio for **Native Mobile Application Development (DAMN)**, semester **2027-1**.

[Download course materials · Units I–V](material/README.md) or read the [course context](README/README.md). The student project portfolio and submissions remain separate.

[Activity 5 · Mac prompt for documenting the App Store release (Spanish)](README/ACTIVIDAD_05_MAC_APP_STORE.md).

[Activity 6 — Final project submission by fork](ACTIVITY_06.md) is for group **7CV4**. It is separate from Activity 5 (App Store) and Practice 10.

## Submit your projects

1. **Fork** this repository with your GitHub account and create a branch such as `entrega/your-username`.
2. Add your semester projects under `proyectos/your-username/project-name/`. Use the [project README template](plantillas/README_PROYECTO.md). Cite the original repository and commit if applicable, and preserve credits and license terms for team projects.
3. Open a pull request from your fork to `main` in this repository. **Write the title and description in English.** Include what you submitted, how to run or test it, and where to find the evidence. The [Spanish guide](.github/PULL_REQUEST_GUIDE.es.md) explains the fields without changing the submission language.
4. Submit the **pull request URL** in Classroom. Do not attach an archive or a Word/PDF report.

## Semester portfolio

**5 portfolios · 11 projects.** Expand a submission to see its projects. Each project page is in [proyectos](proyectos/), with one folder per GitHub account.

<details>
<summary><b>Chieloni</b> · Freedom Knight · Ritmo Descontrolado</summary>
<br>

| Project | What is submitted | Page |
|---|---|---|
| Freedom Knight | Story Mode prototype in Godot 4 · [PR #11](https://github.com/gabrielhuav/Freedom-Knight/pull/11) | [Open](proyectos/Chieloni/FreedomKnight/README.md) |
| Ritmo Descontrolado | Original 2D rhythm game in Godot 4; source code not yet published | [Open](proyectos/Chieloni/RitmoDescontrolado/README.md) |

<a href="https://youtu.be/Wf9zA7XW_Wg"><img src="https://i.ytimg.com/vi/Wf9zA7XW_Wg/mqdefault.jpg" width="200" loading="lazy" alt="Freedom Knight video"></a>
<a href="https://youtu.be/FkVBnXNqU3s"><img src="https://i.ytimg.com/vi/FkVBnXNqU3s/mqdefault.jpg" width="200" loading="lazy" alt="Ritmo Descontrolado video"></a>

</details>

<details>
<summary><b>DiegxMG</b> (Diego Mendieta González) · Gatos vs. Fantasmas · Freedom Knight · POW</summary>
<br>

**Author:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG) / D1EGX 10) · **Group:** 7CV4 (IPN · ESCOM)  
**General Semester Repository:** [DiegxMG/7CV4Moviles-MendietaGonzalezDiego](https://github.com/DiegxMG/7CV4Moviles-MendietaGonzalezDiego)

> Original 2D arcade / bullet-heaven mobile game built from scratch in Godot Engine 4 for Android (with closed testing on Google Play Console), alongside merged upstream gameplay, multiplayer synchronization, and UI accessibility contributions to *Freedom Knight* and *Politécnico Open World*.

### Portfolio Overview

| Project | Stack | Key Contributions & Upstream PRs | Docs |
|---|---|---|---|
| **Gatos vs. Fantasmas** | Godot 4 · GDScript · Android | Original 2D arcade / bullet-heaven game; source code, bilingual docs & screenshots included | [EN](proyectos/DiegxMG/gatos-vs-fantasmas/README.en.md) · [ES](proyectos/DiegxMG/gatos-vs-fantasmas/README.md) |
| **Freedom Knight** | Godot 4.6.3 · GDScript · ENet | Double-tap sprint (1.5x), blue speed potion (2.2x) with host-authoritative ENet sync, Shadow Guardian & inventory integration · [PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2) · [PR #3](https://github.com/gabrielhuav/Freedom-Knight/pull/3) | [EN](proyectos/DiegxMG/freedom-knight/README.en.md) · [ES](proyectos/DiegxMG/freedom-knight/README.md) |
| **Politécnico Open World** | Kotlin Multiplatform · Compose · Android | Animated green inventory slot selection indicator, combinedClickable keyboard/screen-reader accessibility & locked-slot handling · [PR #175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) | [EN](proyectos/DiegxMG/politecnico-open-world/README.en.md) · [ES](proyectos/DiegxMG/politecnico-open-world/README.md) |

---

### 1. Gatos vs. Fantasmas (Original Android Game)

- **Purpose & Mechanics:** 2D *Arcade / Bullet Heaven* mobile game (com.d1egx.gatosvsfantasmas) where a claw-attacking cat protagonist survives escalating waves across a day/night cycle against four color-coded ghost difficulty tiers (**Green**, **Yellow**, **Blue**, **Red**), collecting **XP orbs** and **healing mice** via touch controls and a real-time HUD.
- **Platforms & Testing:** Verified on Windows (Godot 4 editor) and physical Android devices through Google Play Console closed testing.
- **Build & Run:** Import proyectos/DiegxMG/gatos-vs-fantasmas/project.godot in Godot Engine 4 and press F5.
- **Credits:** Game design, GDScript programming, UI/HUD, and Play Console release by **Diego Mendieta González** ([@DiegxMG](https://github.com/DiegxMG)); protagonist cat and daytime ghost sprite animations by **Sofía Ortega** ([@sofiaortegar01](https://github.com/sofiaortegar01)).

<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/10-12-26.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: gameplay 1">
<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/12-10-26.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: gameplay 2">
<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/26-12-10.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: gameplay 3">

---

### 2. Freedom Knight (Upstream Gameplay & Multiplayer Sync)

- **Double-Tap Sprint ([PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2), commit 88288ba):** Implemented a 300 ms input re-engagement window in caballero.gd (1.5x speed multiplier) that cancels on release, attack, or defense; integrated with Shadow Guardian fixes, 12-slot equipment inventory, and Godot 4.6.3 CI (54 local behavioral checks passed; traced from fork [DiegxMG/Freedom-Knight](https://github.com/DiegxMG/Freedom-Knight) Issue #5 / PR #6).
- **Blue Speed Potion & ENet Sync ([PR #3](https://github.com/gabrielhuav/Freedom-Knight/pull/3), commit 67fd75):** Added collectible blue speed potion (2.2x speed priority over sprint) with host-authoritative validation, persistent NetworkManager RPCs, player-owned pause-aware timers, and duplicate prevention (17 single-player and two-process ENet checks + Ubuntu 24.04 CI passed; traced from fork Issue #7 / PR #8).

| Video Evidence | File | Description |
|---|---|---|
| **Base Speed (Before)** | [VelocidadAntes.mp4](proyectos/DiegxMG/freedom-knight/docs/VelocidadAntes.mp4) | Character movement speed prior to activating sprint or speed potion. |
| **Double-Tap Sprint (After)** | [VelocidadDespues.mp4](proyectos/DiegxMG/freedom-knight/docs/VelocidadDespues.mp4) | Dynamic 1.5x movement boost triggered via double-tap input (PR #2). |
| **Blue Speed Potion** | [pocionVelocidad.mp4](proyectos/DiegxMG/freedom-knight/docs/pocionVelocidad.mp4) | Potion spawning, pickup in the environment, and 2.2x speed boost (PR #3). |

---

### 3. Politécnico Open World / POW (Accessible Inventory UI)

- **Contribution ([PR #175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175), commit cbe0f8a):** Added animated green background/border selection feedback for unlocked inventory slots (clearing automatically on close/reopen), touch/keyboard/screen-reader support via combinedClickable with localized labels and semantic selected state, and locked-slot/mission-item discard preservation (+214 / -20 lines across 7 files).
- **Validation:** Passed 415 unit tests (136 app + 279 shared), Detekt static checks, 3 instrumented tests on Pixel 9 (Android 16 / API 36), and manual QA on a physical **Samsung Galaxy S24+** (Android 16 / API 36.1, commit caae27c3).

| Video Evidence | File | Description |
|---|---|---|
| **Inventory Before** | [invAntes.mp4](proyectos/DiegxMG/politecnico-open-world/docs/invAntes.mp4) | Baseline inventory behavior without visual highlight or semantic selection feedback. |
| **Inventory After** | [invDespues.mp4](proyectos/DiegxMG/politecnico-open-world/docs/invDespues.mp4) | Animated green slot highlight, reset on close/reopen, and disabled locked slots. |

</details>

<details>
<summary><b>Gera120312</b> · Freedom Knight · POW · Torre Pixel</summary>
<br>

| Project | What is submitted | Page |
|---|---|---|
| Freedom Knight | Story Mode, Shadow Guardian boss and inventory (Godot 4.6.3) · [PR #6](https://github.com/gabrielhuav/Freedom-Knight/pull/6) · [PR #10](https://github.com/gabrielhuav/Freedom-Knight/pull/10) | [Open](proyectos/Gera120312/freedom-knight/README.md) |
| Politécnico Open World | HUD attack-hint fix (Android/KMP) · [PR #161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) | [Open](proyectos/Gera120312/politecnico-open-world/README.md) |
| Torre Pixel | Individual Flutter and Flame game, source code included | [Open](proyectos/Gera120312/torre-pixel/README.md) |

<img src="proyectos/Gera120312/freedom-knight/docs/img/historia_08_guardian_sombras.jpg" width="200" loading="lazy" alt="Freedom Knight: Shadow Guardian">
<img src="proyectos/Gera120312/politecnico-open-world/docs/img/03_despues_espanol.jpg" width="200" loading="lazy" alt="POW: corrected HUD hint">
<img src="proyectos/Gera120312/torre-pixel/docs/img/01_menu.jpg" width="200" loading="lazy" alt="Torre Pixel: main menu">

</details>

<details>
<summary><b>JulioCesarCaballero</b> · EduTycoon</summary>
<br>

| Project | What is submitted | Page |
|---|---|---|
| EduTycoon | Day/night cycle, decision events, purchase rule, autosave and CI (Kotlin and libGDX); 37 unit tests · [integrated PR #13](https://github.com/gabrielhuav/EDU_Tycoon/pull/13) | [Open](proyectos/JulioCesarCaballero/README.md) |

</details>

<details>
<summary><b>LEXI: Práctica Dual</b> · NyaSanchez · Angelricardotgc · GoldPanter21 · Lexi · POW</summary>
<br>

Team portfolio for **Lexi**, a native Android Spanish–English vocabulary game (Kotlin + Jetpack Compose, Room) in a Google Play closed test, plus each member's contributions to **Politécnico Open World**.

| Member | Project | What is submitted | Page |
|---|---|---|---|
| **NyaSanchez** | Lexi | Initial development: repository, Android project, navigation, first 30 bilingual entries, game engine, practice and result screens, Room persistence · direct board input [PR #10](https://github.com/NyaSanchez/lexi-android/pull/10) · Delivery 2 record [PR #15](https://github.com/NyaSanchez/lexi-android/pull/15) · vocabulary and accessibility audit [PR #19](https://github.com/NyaSanchez/lexi-android/pull/19) | [Open](proyectos/NyaSanchez/lexi-android/README.md) |
| | Politécnico Open World | Multimedia gallery (Android) [PR #171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) · unified Collectibles gallery with search and zoom viewer (KMP) [PR #184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) · 26 PR reviews | [Open](proyectos/NyaSanchez/PolitecnicoOpenWorld/README.md) |
| **Angelricardotgc** | Lexi | Vocabulary expanded to 100 words with practice resume [PR #2](https://github.com/NyaSanchez/lexi-android/pull/2) · CEFR level selector with 70 % unlock rule [PR #13](https://github.com/NyaSanchez/lexi-android/pull/13) · Review screen [PR #18](https://github.com/NyaSanchez/lexi-android/pull/18) · tester manual [PR #9](https://github.com/NyaSanchez/lexi-android/pull/9) | [Open](proyectos/Angelricardotgc/lexi-android/README.md) |
| | Politécnico Open World | Llorona victory sound [PR #173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) · Charro Negro voices [PR #188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) · QA reviews | [Open](proyectos/Angelricardotgc/politecnico-open-world/README.md) |
| **GoldPanter21** | Lexi | Daily goal and streak · onboarding tutorial [PR #14](https://github.com/NyaSanchez/lexi-android/pull/14) · selector-handle fix in [PR #10](https://github.com/NyaSanchez/lexi-android/pull/10) · contributors screen · privacy policy · Google Play closed-test releases 0.1.0 and 0.2.0 · QA reviews | [Open](proyectos/GoldPanter21/lexi/README.md) |
| | Politécnico Open World | Robot Estudiantx voices and subtitles [PR #169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169) · La Tzitzimime voices and subtitles [PR #183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) | [Open](proyectos/GoldPanter21/politecnico-open-world/README.md) |

Videos: [Lexi (Angelricardotgc)](https://youtu.be/zM1knQq__Vo) · [POW (Angelricardotgc)](https://youtu.be/FmPemoPHijw) · Lexi and POW demos in each member's `docs/` folder.

</details>

## Course repositories and student portfolios

| Course or resource | Public repositories |
|---|---|
| Native Mobile Application Development (IPN · ESCOM) | [2026-1 portfolio](https://github.com/gabrielhuav/MobileApp-Coursework-2026-1) |
| Databases (IPN · ESCOM) | [2026-1](https://github.com/gabrielhuav/DB-Coursework-2026-1), [2026-2](https://github.com/gabrielhuav/DB-Coursework-2026-2), and [2027-1](https://github.com/gabrielhuav/DB-Coursework-2027-1) |
| Computational Theory (IPN · ESCOM) | [2027-1 portfolio](https://github.com/gabrielhuav/TC-Coursework-2027-1-) |

These links are references. Activity 6 is for **your DAMN 2027-1 projects**.
