# Agenda IA — Asistente de agenda con agente de IA

**Jesús Ángel González Arellano ([@jesusGoliat](https://github.com/jesusGoliat)) · DAMN 2027-1 · IPN ESCOM · Group 7CV4**

## English

**Purpose.** Agenda IA turns one sentence or voice instruction into actions on the phone: it creates calendar events, sets alarms, schedules reminders and saves or edits notes. An OpenAI `gpt-4o-mini` agent uses function calling to plan the steps; the app shows the full plan and requests a single confirmation before executing. Every step is stored in a local history.

**Technology and tested platforms.** Native Android (Kotlin 2.0.21) · Room · WorkManager · CalendarContract · AlarmClock · SpeechRecognizer and TextToSpeech · DataStore · Ktor Client · OpenAI Chat Completions API (`gpt-4o-mini`). compileSdk/targetSdk 35, minSdk 26, JDK 21, Gradle 8.9 / AGP 8.7.2. Tested on a physical Android phone; no emulator. A simulated mode (`LLM_MOCK=true`, the default) runs offline with no API calls or cost.

**Build and run.**

```bash
git clone https://github.com/jesusGoliat/Agenda_AI.git
cd Agenda_AI
git checkout e6df3a6
echo "sdk.dir=$HOME/Android/Sdk" > local.properties
cp .env.example .env        # mock mode by default; no key required
./gradlew testDebugUnitTest # zero API calls
./gradlew installDebug
```

To use the real model, set `OPENAI_API_KEY` and `LLM_MOCK=false` in `.env`. The file is ignored by Git and no credentials are committed.

**Tests and limitations.**

- **56 JVM tests** cover the agent loop, the OpenAI client, cost accounting and the budget cap. Additional unit tests cover Room, permissions, alarms, reminders and calendar tools; 2 instrumented tests cover Room.
- All automated tests use fake LLM responses: no network and no cost.
- Limitations: `AlarmClock` sets one time of day, so alarms 2–7 days ahead become weekly alarms and alarms beyond 7 days are rejected; voice input requires Google's recognition service; mock mode uses simple rules; the API key is compiled into the debug APK, so the APK is not published or shared.

**My contribution.**

I created the repository and implemented most of the app:

- Project scaffold, Room database, notes and agent history ([PR #1](https://github.com/jesusGoliat/Agenda_AI/pull/1)).
- Two-layer permissions, settings, alarms, reminders and voice ([PR #2](https://github.com/jesusGoliat/Agenda_AI/pull/2)).
- Calendar tools and calendar screen using CalendarContract ([PR #3](https://github.com/jesusGoliat/Agenda_AI/pull/3)).
- OpenAI agent with function calling, one-confirmation flow, simulated mode, spending cap and visible cost ([PR #4](https://github.com/jesusGoliat/Agenda_AI/pull/4)).
- 56 agent and cost tests, test plan, cost notes, final README and verification guide ([PR #5](https://github.com/jesusGoliat/Agenda_AI/pull/5)).

Team members contributed reviews, independent device testing, their own evidence and their conclusions.

**Credits.** Team: Javier de Jesus Gamez Rosas ([@Javier-Gamez](https://github.com/Javier-Gamez)), David Alexis Hernandez Gonzalez ([@Alexis177](https://github.com/Alexis177)) and Luis Angel Agustin Fuentes ([@luisAgt](https://github.com/luisAgt)). Third-party components keep their own licenses (Android SDK, Ktor, OpenAI API); the repository does not declare a separate license file.

**Origin.** [jesusGoliat/Agenda_AI](https://github.com/jesusGoliat/Agenda_AI) at commit [`e6df3a6`](https://github.com/jesusGoliat/Agenda_AI/commit/e6df3a6a90ed4f2bab378ea5826fb14a349b3993) (`main`).

**Documentation and AI use.** `README.md` (setup, limitations and cost), `docs/pruebas.md` (test plan), `docs/costos-openai.md` (cost controls) and `docs/verificacion-lecciones.md`. The README declares the use of Claude (Anthropic) as an implementation aid; each team member reviewed and tested what they published.

## Resumen en español

Agenda IA convierte una frase o una instrucción de voz en acciones reales del teléfono: crea eventos, pone alarmas, programa recordatorios y guarda o edita notas. Un agente de OpenAI con *function calling* planea los pasos y la app pide una sola confirmación antes de ejecutar; todo queda en un historial local. Fui dueño del repositorio e implementé la arquitectura, Room, notas, permisos, ajustes, alarmas, recordatorios, voz, calendario, el agente con control de costos, las pruebas y la documentación. Es un proyecto de equipo; los créditos completos están en el repositorio.

## Evidencias / Evidence

| <img src="docs/img/agenda-plan.png" width="300"><br>Agent plan with the three proposed actions and a single confirmation | <img src="docs/img/agenda-historial.png" width="300"><br>Local history of completed and cancelled agent runs |
|---|---|
| <img src="docs/img/agenda-recordatorio.png" width="300"><br>Reminder plan created from a voice/text instruction | |

**Video demo:** [AI_Agenda](https://www.youtube.com/watch?v=wlpjtbnskVs)
