# El Paso Final

[![Español](../../../.github/assets/espanol.svg)](README.es.md)

Original 2D metroidvania for Android developed in **Godot 4.7.2** for **Native Mobile Application Development (DAMN · 7CV4 · ESCOM-IPN)**.

## Purpose

An ESCOM student falls asleep while rehearsing his thesis presentation (*Trabajo Terminal*) and wakes up beneath the school. To graduate, he must climb zone by zone back to his classroom and defeat the three thesis committee bosses (*sinodales*) blocking his way.

## Technology and tested platforms

- **Engine**: Godot `4.7.2.stable.official.ed1daf0bf` (standard edition, GDScript).
- **Target**: Android (`arm64`) and Windows 11 for development.
- **Automation & CI**: headless project validator (`herramientas/validar.ps1`), automated gameplay test scripts (`herramientas/correr-guiones.ps1`), GitHub Actions CI, and `adb` helpers for APK installation, screen capture, and FPS measurement.
- **Tested devices**: Windows 11 (editor & headless test suite) and physical Android phones (Samsung Galaxy S20, S21, and S50); initial Closed Alpha published on Google Play (`1e2c94c`, Nov 2, 2026). Not tested on iOS.

## What was built

- **Playable core**: movement, katana combat & parry, healing, damage/invulnerability, save slots, connected rooms, interactive map, dialogue box, shop, fast-travel stations, customizable on-screen touch controls (with touch layout editor), and physical gamepad support.
- **Complete zones & content**:
  - **La Celda**: opening zone with custom art, sound effects, and cinematics.
  - **Las Raíces**: full zone (first and second halves, dash ability room, hidden ledge in `raices_4`, bench, NPC *El Eterno* granting both La Celda and Las Raíces maps, 12 backpack questions, 7 charm icons, background layer kit, enemies **Cucaracha**, **Hongo Escupidor**, and **Polilla** with art and playable pieces, Las Raíces music theme, and closing screen with music).
- **Menus, privacy & low-end optimization**: chalkboard-style pause menus (Charms, Inventory/Backpack, Tools, Map), in-app privacy policy accessible from Credits, shader warm-up for low-end Android devices, and dialogue wrapping / touch slider fixes.

## Build and run

1. Download **Godot 4.7.2 stable** (Windows standard edition) and set the `GODOT_PATH` environment variable to `Godot_v4.7.2-stable_win64_console.exe`.
2. Clone the repository and import assets:
   ```powershell
   git clone https://github.com/TheMike54/el-paso-final.git
   cd el-paso-final
   & $env:GODOT_PATH --headless --path . --import
   ```
3. Verify the environment and run the static validator (`fallos=0`):
   ```powershell
   .\herramientas\verificar-entorno.ps1
   .\herramientas\validar.ps1
   ```
4. Open the project in the editor (`& $env:GODOT_PATH --path . --editor`) or export/install the Android `arm64` APK via `adb`.

## Tests, evidence, and limitations

- **Automated validation**: `herramientas/validar.ps1` and the automated headless script suite (`herramientas/correr-guiones.ps1`), plus CI workflows in `.github/workflows/`.
- **Manual on-device tests**: tracked in [`ESTADO.md`](https://github.com/TheMike54/el-paso-final/blob/main/ESTADO.md) and [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/pruebas.md) (including on-device enemy tests on Galaxy S20/S21 recorded in PRs `#34` and `#35`).
- **Known limitations**: not tested on iOS; two automated scripts (`habilidad_caida_en_picada_desde_suelo` and `sala_puerta_b_pared`) showed intermittent failures documented in `ESTADO.md`; the automated Google Play `Release` workflow awaits `play` environment activation.

## Team contributions and credits

Source repository: [`TheMike54/el-paso-final`](https://github.com/TheMike54/el-paso-final) (`main` at [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3), Nov 30, 2026).

- **Miguel Ángel Rodríguez Candelario ([`TheMike54`](https://github.com/TheMike54))**:
  - Initial setup, validator, git hooks, and CI/release workflows (`2a73fbc`, `edfd322` `#1`, `f49a295` `#30`).
  - Core gameplay systems, combat, physics, save slots, map, shop, fast travel, touch/gamepad input, and test tooling (`1ddd8a0` `#5`, `ea7bfd6` `#6`).
  - Complete **La Celda** zone, enemy/charm/boss systems, and privacy policy (`182e1cb` `#11`, `d2ff8c9`, `1e2c94c`).
  - Chalk pause menu pages (`cc4b163` `#37`), audit cleanup (`1395f39` `#39`), and Sprint 4 fixes for menus, healing, sound, shader warm-up, Eterno maps, dialogue wrapping, and touch editor sliders (`2a466b0` `#64`, `380562c` `#66`, `f0b5de3` `#76`).
- **Víctor Moreno López ([`VictorMoreno-Code`](https://github.com/VictorMoreno-Code))**:
  - Seven charm icons (`b6b14f6` `#32`) and 12 backpack questions (`911323c` `#33`).
  - **Hongo Escupidor** (Spitting Mushroom) enemy and Las Raíces second-half entry room (`c52c165` `#35`).
  - Dash room, dash ability pickup, and closing screen (`959f317` `#36`).
  - Rest of Las Raíces second half (`cef2943` `#38`).
  - Las Raíces background layer kit (`4f61a46` `#68`) and closing screen music (`c3e61ce` `#69`).
- **Ian Reyna ([`IanRey692`](https://github.com/IanRey692))**:
  - **Las Raíces** zone foundation and first room (`ec3642f` `#31`).
  - **Cucaracha** (Cockroach) enemy with test room, automated script, and documentation (`03b930d` `#34`).
  - First half of **Las Raíces** (`36ed07d` `#41`) and hidden ledge with Cockroach Legs charm in `raices_4` (`677a829` `#42`).
  - Las Raíces music theme (`a7e7973` `#74`) and art for Las Raíces enemies and playable pieces (`42f9df0` `#75`).

## Licenses and AI disclosure

- **Code**: MIT License ([`LICENSE`](https://github.com/TheMike54/el-paso-final/blob/main/LICENSE)).
- **Art, music, and story text**: all rights reserved by the team. Third-party font *Cabin Sketch* under SIL Open Font License 1.1 (`nucleo/fuentes/ofl.txt`).
- **AI tools**: code/docs assisted with Claude Code, Claude, and Codex (reviewed, tested, and committed by the team); images generated with Google Flow (Nano Banana Pro) and Gemini; video with Veo 3.1 + local Real-ESRGAN upscaling; voices with `edge-tts`; music with Google Flow Music (Lyria 3.5); SFX synthesized with Python/numpy scripts. Full provenance in [`docs/uso-de-ia.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/uso-de-ia.md).
