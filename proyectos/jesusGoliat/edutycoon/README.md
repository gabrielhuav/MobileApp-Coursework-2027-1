# EduTycoon — Campus en ruta

**Jesús Ángel González Arellano ([@jesusGoliat](https://github.com/jesusGoliat)) · DAMN 2027-1 · IPN ESCOM · Group 7CV4**

## English

**Purpose.** EduTycoon is an isometric Android tycoon game set at the Instituto Politécnico Nacional. The player buys and upgrades campus buildings to attract students and earn income while an optional AI-controlled rival institute competes for the same student market. The submitted version includes the rival difficulty selector, the rival intelligence panel and a deterministic end-of-game rule.

**Technology and tested platforms.** Kotlin 2.2 · libGDX 1.14 · KTX · VisUI · gdx-ai · Room/SQLite · Gradle 9.5 / AGP 9.3.1 / JDK 21 · Android minSdk 21, targetSdk 36. Tested on physical devices only: Xiaomi 25062PC34G (Android 16, API 36) and Samsung SM-G998U (Android 14, API 34). No emulator.

**Build and run.**

```bash
git clone https://github.com/jesusGoliat/EDU_Tycoon.git
cd EDU_Tycoon
git checkout feature/20-rival-difficulty   # submitted tip: 747f58c
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
./gradlew :core:test
./gradlew :android:assembleDebug
./gradlew :android:installDebug
```

**Tests and limitations.**

- `:core:test` passes **139 JVM tests**: the 97 existing tests plus 42 new tests for the rival profiles, the v2 save format, the intelligence panel and the balance simulator.
- Instrumented Room and migration tests were run on a physical device (5/5 in the first rival delivery).
- The rival is local and deterministic: no network, API keys or external services.
- Known limitations: libGDX ignores the Android system font scale (pre-existing), and on the Samsung device one control measured 41.6 dp, below the 48 dp target. Easy/Hard balance values are starting points validated with a seeded simulator.

**My contribution.**

- Purchase rule that blocks purchases and upgrades above the available balance, with unit tests and the team's GitHub Actions CI ([PR #2](https://github.com/jesusGoliat/EDU_Tycoon/pull/2)).
- Entrega 1 documentation: idea, screen design, architecture, clean-clone setup and test matrix ([PR #6](https://github.com/jesusGoliat/EDU_Tycoon/pull/6), [PR #8](https://github.com/jesusGoliat/EDU_Tycoon/pull/8)).
- AI-controlled rival institute: student market-share model, gdx-ai state machine, HUD, Room migration and tests ([upstream PR #8](https://github.com/gabrielhuav/EDU_Tycoon/pull/8)).
- Rival difficulty levels, intelligence panel, backward-compatible save format v2 and balance simulation ([upstream PR #10](https://github.com/gabrielhuav/EDU_Tycoon/pull/10)).
- Physical-device QA, test plan and technical documentation.

**Credits.** Team project; the complete contributor history is in the [contributors graph](https://github.com/gabrielhuav/EDU_Tycoon/graphs/contributors). The original game is by Emmanuel Juárez Palma under the [MIT license](https://github.com/jesusGoliat/EDU_Tycoon/blob/main/LICENSE). Course integration by M. en C. Gabriel Hurtado Avilés. Javier Gamez ([@Javier-Gamez](https://github.com/Javier-Gamez)) contributed device QA for CP-R12 to CP-R14, technical review and the AI-use declaration for Edutycoon-IA 2.

**Origin.** Fork of [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon). Submitted commit: [`747f58c`](https://github.com/jesusGoliat/EDU_Tycoon/commit/747f58ccb2c0cce182eb8fdbb6abf3faa1efd782) on `feature/20-rival-difficulty`; integrated upstream through PRs #8 and #10.

**Documentation and AI use.** `README_for_IAs/` (environment, build and Play release), `docs/rival-ia.md` (rival design and AI-use declaration) and `docs/pruebas.md` (test matrix and results). The use of Claude (Anthropic) through Claude Code is declared in `docs/rival-ia.md`; scope, device validation and final review were done by the team.

## Resumen en español

EduTycoon es un juego tycoon isométrico para Android, hecho en Kotlin y libGDX. El jugador compra y mejora edificios del campus para atraer alumnos, mientras un Instituto Rival controlado por IA compite por el mismo mercado. En esta entrega implementé la regla de compra con pruebas y CI, la documentación de la Entrega 1, el rival con IA (modelo de mercado, máquina de estados con gdx-ai, HUD, migración de Room y pruebas), los niveles de dificultad con panel de inteligencia del rival, el formato de guardado v2 y el simulador de balance. También realicé la QA en dispositivos físicos y la documentación técnica. Es un proyecto de equipo; los créditos completos están en el repositorio. El código está bajo licencia MIT.

## Evidencias / Evidence

| <img src="docs/img/edutycoon-victoria.png" width="400"><br>Victory dialog after dominating the student market | <img src="docs/img/edutycoon-estadisticas.png" width="400"><br>Stats window showing the player/rival market share |
|---|---|
| <img src="docs/img/edutycoon-panel-rival.png" width="400"><br>Rival intelligence panel: difficulty, next decision, money and last actions | <img src="docs/img/edutycoon-rival-hud.png" width="400"><br>HUD with market share and a rival purchase notification |
| <img src="docs/img/edutycoon-propiedad-rival.png" width="400"><br>Rival-owned building window: no buy button for the player | |

**Video demo:** [Edutycon_Avances](https://youtu.be/m8nJje0Y58o)
