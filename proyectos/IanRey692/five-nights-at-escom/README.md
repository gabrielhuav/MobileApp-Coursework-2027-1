# Five Nights at ESCOM — Team Contributions

[![Español](../../../.github/assets/espanol.svg)](README.es.md)

Team contributions merged into the course repository [`gabrielhuav/Five-Nights-at-ESCOM`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) by **Miguel Ángel Rodríguez Candelario (`TheMike54`)**, **Víctor Moreno López (`VictorMoreno-Code`)**, and **Ian Reyna (`IanRey692`)**.

## Purpose

Extend and modernize the course GameMaker fangame with a technical code/asset audit and three merged feature updates:

| PR | Merged commit (`main`) | Summary | Contributors |
|---|---|---|---|
| [PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5) | Tracked in [`docs/auditoria-pr-5.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/auditoria-pr-5.md) | Technical code and asset audit (37 findings subsequently addressed in the repository) | `TheMike54` |
| [PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (Nov 14, 2026) | **Options panel**: music and sound effects volume persisted in `progreso.ini`, erase progress with confirmation, and Android touch pause button | `TheMike54`, `VictorMoreno-Code`, `IanRey692` |
| [PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (Dec 9, 2026) | **Night 3: the Operator**: new phone-line enemy (`obj_Operadora`, `obj_OperadoraJS`, `obj_Telefono`), Night 1 & 3 opening calls, missed-call screen, low-battery breathing (`obj_Respiracion`), Night 3 flow (`Continue` / `WinManager`), stun scare (`obj_Aturdimiento`) blocking cameras for 3 s, 23 audio files, and 6 sprites | `TheMike54`, `VictorMoreno-Code`, `IanRey692` |
| [PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) | [`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3) (Dec 10, 2026) | **Night Office**: dark office and door redesign, physical laser lever with rays behind the door, desk monitor security terminal, and office light flicker | `TheMike54` |

## Technology and tested platforms

- **Engine**: GameMaker LTS `2026.0.0.16` (Runtime `2026.0.0.23`), GML.
- **Static validation**: `python tools/validate_project.py` (324 validated resource files).
- **Tested platforms**:
  - **PR #6**: Windows VM and physical Android device (Samsung Galaxy S22+, Android 16, `arm64`, documented in [`docs/pruebas-pr-6-2026-11-14.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/pruebas-pr-6-2026-11-14.md)).
  - **PR #12**: Windows VM (12-case manual matrix in [`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md)) and course QA report ([`docs/qa/pr-12-noche3-operadora.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md)).
  - **PR #11**: Windows VM and course QA report ([`docs/qa/pr-11-oficina-noche.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md)).
  - Not tested on iOS or x86 emulators (`arm64` Android build target).

## Build and run

1. Install **GameMaker LTS 2026.0.0.16** (Runtime `2026.0.0.23`).
2. Clone [`gabrielhuav/Five-Nights-at-ESCOM`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) on `main`.
3. Run `python tools/validate_project.py` to verify resource integrity.
4. Open `Five Nights at ESCOM.yyp` and run on **Windows VM** or **Android VM (`arm64`)**.

## Team contributions

- **Miguel Ángel Rodríguez Candelario ([`TheMike54`](https://github.com/TheMike54))**:
  - Code/asset audit ([PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5)); Options panel UI, menu wiring, and Android touch pause ([PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6)); Night 3 art, 23 audio files, asset import, audio script ([`docs/noche3/guion-de-audios.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md)), licenses ([`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md)), and before/after screenshots ([PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12)); full Night Office redesign, laser lever, and monitor terminal ([PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11)).
- **Víctor Moreno López ([`VictorMoreno-Code`](https://github.com/VictorMoreno-Code))**:
  - **PR #6**: music/SFX gain application and sample sound (`obj_Opciones/Other_12.gml`, `Other_13.gml`).
  - **PR #12**: `obj_Operadora` (CAM 13, CAM 11, and office door with 3 alternating poses), `obj_OperadoraJS` and `case 3` in `obj_GOManager`, `obj_Telefono` (Night 1 & 3 opening calls, 60–90 s rings, 5 s answer window, missed-call screen, final auto-answer call), and low-battery breathing (`obj_Respiracion`).
- **Ian Reyna ([`IanRey692`](https://github.com/IanRey692))**:
  - **PR #6** (`4131c6c`, `ffbd91f` → `ae1037c`): loading and saving `global.vol_music` and `global.vol_sfx` in `progreso.ini` (`obj_Opciones/Other_10.gml`, `Other_11.gml`) and erasing saved progress while preserving volume settings (`obj_Opciones/Other_14.gml`).
  - **PR #12** (`a2eb6b3`, `fe8c1cd`, `0945d1d` → `015dedd`): Night 3 game flow in `obj_Continuar` (`min(noche_ganada + 1, 3)`), `rooms/Culturales1/RoomCreationCode.gml`, and `obj_WinManager/Alarm_0.gml`; stun scare controller `obj_Aturdimiento` (edge-aligned `spr_Asomado` for 0.5 s with shake and `snd_Aturdido`, 3 s camera lock via `global.AturdidoCamaras` in `obj_ButtonDown/Gesture_0.gml`, suppressed during pause, blackout, and phone rings); 12-case test matrix in [`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md), including a console warning finding in `obj_Telefono/Step_0.gml` fixed before merge.

## Evidence (in-game screenshots in `gabrielhuav/Five-Nights-at-ESCOM`)

| Feature | Preview |
|---|---|
| **Night 3 — Operator on CAM 13** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/despues-cam13.jpg" width="360" alt="Operator on CAM 13"> |
| **Night 3 — Missed call on desk phone** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/despues-telefono-1-perdida.jpg" width="360" alt="1 missed call on phone screen"> |
| **Night 3 — Stun scare (`obj_Aturdimiento`)** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/nuevo-aturdimiento.jpg" width="360" alt="Operator stun scare"> |
| **Night 3 — Operator Game Over** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/nuevo-game-over.jpg" width="360" alt="Operator Game Over"> |
| **Night Office — Monitor terminal & laser lever** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/oficina-noche/despues-monitor.jpg" width="360" alt="Night office security terminal"> |

Full galleries: [`docs/capturas/noche3/`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/noche3) and [`docs/capturas/oficina-noche/`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/oficina-noche).

## Limitations, credits, and AI disclosure

- **Limitations**: `docs/noche3/pruebas.md` was verified manually on Windows VM (on-device Android testing was not part of that run); Prismoso's original jumpscare video (`vd_PSJS1.mp4`) keeps the daytime office background because the original source video project is unavailable.
- **Credits**: original game by Carlos Adrián Hernández Torres; course fork, Android release, and PR reviews by Gabriel Hurtado Avilés ([`gabrielhuav`](https://github.com/gabrielhuav)). *Five Nights at Freddy's* is a trademark of Scott Cawthon; this is an unofficial, non-profit, educational fangame.
- **Asset provenance & AI disclosure**: voices generated with `edge-tts` and processed with `ffmpeg`; non-voice SFX synthesized with `ffmpeg`; Night 3 and Night Office art generated with Google Flow (Nano Banana Pro); code/docs assisted with AI tools under team review and testing. Full details in [`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md).
