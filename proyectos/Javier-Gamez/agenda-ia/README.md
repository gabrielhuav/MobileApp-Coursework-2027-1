# Agenda IA: editar y borrar notas, y recordatorios pendientes

**Proyecto de equipo:** [jesusGoliat/Agenda_AI](https://github.com/jesusGoliat/Agenda_AI) · Android nativo, Kotlin y Jetpack Compose
**Aportación:** individual dentro de un proyecto de equipo (Javier de Jesus Gamez Rosas, [@Javier-Gamez](https://github.com/Javier-Gamez))
**PR:** [jesusGoliat/Agenda_AI#7](https://github.com/jesusGoliat/Agenda_AI/pull/7) y [#8](https://github.com/jesusGoliat/Agenda_AI/pull/8), fusionados el 04/12/2026
**Video:** [recorrido de Agenda IA (1 min)](https://youtu.be/D8VQOgi1uKE)

## Español

### Propósito

Agenda IA recibe una sola frase, por ejemplo «Agenda el examen de cálculo el viernes a las 10, ponme una alarma una hora antes y anota que debo repasar integrales».
Un agente con OpenAI `gpt-4o-mini` (*function calling*) la divide en llamadas a herramientas de Kotlin que actúan en el teléfono, muestra el plan y pide **una sola confirmación**.
La base del proyecto (agente, calendario, alarmas, notas, voz, historial) la escribió [@jesusGoliat](https://github.com/jesusGoliat).
Esta carpeta documenta **mis dos mejoras** y mi revisión de una mejora de un compañero.

### Mi aportación

| Elemento | Enlace |
|---|---|
| **Mejora 2.** Editar y borrar notas con el agente | [PR #7](https://github.com/jesusGoliat/Agenda_AI/pull/7), rama `feature/editar-notas`, SHA final `6fcb76a` |
| **Mejora 3.** Ver y cancelar recordatorios pendientes | [PR #8](https://github.com/jesusGoliat/Agenda_AI/pull/8), rama `feature/recordatorios-pendientes`, SHA final `059d43a` |
| Revisión de la mejora de [@Alexis177](https://github.com/Alexis177) (borrar eventos) | [PR #6](https://github.com/jesusGoliat/Agenda_AI/pull/6): [aprobación](https://github.com/jesusGoliat/Agenda_AI/pull/6#pullrequestreview-6195190582) y [revisión con pasos y evidencia](https://github.com/jesusGoliat/Agenda_AI/pull/6#pullrequestreview-6195716004) |
| Revisión de mis PR por [@luisAgt](https://github.com/luisAgt) | [PR #7](https://github.com/jesusGoliat/Agenda_AI/pull/7#pullrequestreview-6197222519) y [PR #8](https://github.com/jesusGoliat/Agenda_AI/pull/8#pullrequestreview-6197356578) |
| Casos de prueba que escribí | CP29 y CP30 en [`docs/pruebas.md`](https://github.com/jesusGoliat/Agenda_AI/blob/main/docs/pruebas.md) |

Commits míos, en orden:

| Mejora | Commit | Qué hace |
|---|---|---|
| 2 | [`fc46eb2`](https://github.com/jesusGoliat/Agenda_AI/commit/fc46eb2) | Agrega las herramientas `actualizar_nota` y `eliminar_nota` al agente |
| 2 | [`1c560f7`](https://github.com/jesusGoliat/Agenda_AI/commit/1c560f7) | El modo simulado reconoce editar y borrar notas |
| 2 | [`6fcb76a`](https://github.com/jesusGoliat/Agenda_AI/commit/6fcb76a) | Documentación de las herramientas de notas y caso CP29 |
| 3 | [`9591f24`](https://github.com/jesusGoliat/Agenda_AI/commit/9591f24) | Agrega `listar_recordatorios` y `cancelar_recordatorio` al agente |
| 3 | [`551c6ce`](https://github.com/jesusGoliat/Agenda_AI/commit/551c6ce) | Hoja «Recordatorios pendientes» en Inicio, con botón Cancelar por fila |
| 3 | [`1696cf1`](https://github.com/jesusGoliat/Agenda_AI/commit/1696cf1) | El modo simulado reconoce consultar y cancelar recordatorios |
| 3 | [`059d43a`](https://github.com/jesusGoliat/Agenda_AI/commit/059d43a) | Documentación de las herramientas de recordatorios y caso CP30 |

Comportamiento de mis herramientas: `actualizar_nota` y `eliminar_nota` identifican la nota por ID, muestran título y cambios en el plan y solo actúan al confirmar
(editar un campo conserva los demás). `cancelar_recordatorio` también pide confirmación; `listar_recordatorios` solo consulta y no la pide.
Incluyen pruebas unitarias JVM sin red, con un programador de recordatorios falso.

### Tecnología y plataformas

- **Implementado en:** Android nativo, Kotlin, Jetpack Compose, Room, WorkManager, Ktor (cliente OpenAI).
- **Compilación:** JDK 21, Gradle 8.9, AGP 8.7.2, Kotlin 2.0.21, compileSdk 35, minSdk 26 (versiones fijadas por el proyecto).
- **Probado en:** Samsung SM-G998U, Android 14 (API 34), celular físico por USB, el 11/12/2026, sobre `main` en `e6df3a6` (contiene mis dos mejoras), **en modo simulado** (sin OpenAI, sin costo).
  `./gradlew testDebugUnitTest assembleDebug` terminó sin errores en ese commit.
- **No probé** el modelo real de OpenAI en esta entrega; la prueba de humo con OpenAI real la hizo el dueño del repositorio.

### Cómo compilar y ejecutar

1. Clonar [jesusGoliat/Agenda_AI](https://github.com/jesusGoliat/Agenda_AI) y copiar `.env.example` a `.env`. Con `LLM_MOCK=true` y sin clave, la app usa el modo simulado y no gasta nada.
2. Crear `local.properties` con la ruta del SDK de Android (`sdk.dir=...`). Con el teléfono por USB: `./gradlew testDebugUnitTest installDebug`.
3. Abrir la app → **Agente** y escribir, por ejemplo: «edita la nota de integrales: repasar por partes», «recuerdame entregar la tarea manana a las 9», «que recordatorios tengo» y «cancela el recordatorio entregar la tarea».
   También: **Inicio → Recordatorios pendientes**.

No pongas claves en el repositorio: `.env` está en `.gitignore`. Esta entrega no incluye `.env` ni claves.

### Pruebas y límites

| Caso | Resultado en el video (modo simulado) |
|---|---|
| Editar una nota con el agente | El agente la busca, propone el cambio y, al confirmar, la nota se actualiza. |
| Borrar una nota con el agente | Avisa que no se puede deshacer; al confirmar, se elimina. |
| Crear y listar un recordatorio | Se programa y aparece en «Recordatorios pendientes» y con «que recordatorios tengo». |
| Cancelar un recordatorio | Pide confirmación y queda cancelado. |

Límites: el modo simulado reconoce frases fijas por palabras clave, así que el título del recordatorio salió como «Entregar la tarea manana». Con el Calendario apagado el agente solo recibe 8 de las 11 herramientas.
La alarma que crea el ejemplo de tres tareas es semanal (Android no permite alarmas con fecha fija) y hay que borrarla a mano en el Reloj.
El QA formal de todo el proyecto (CP01–CP30) es del compañero asignado, [@luisAgt](https://github.com/luisAgt); aquí solo documento mis casos CP29 y CP30.

### Créditos

- Proyecto base: [@jesusGoliat](https://github.com/jesusGoliat). Borrado de eventos: [@Alexis177](https://github.com/Alexis177). QA y fusión de mis PR: [@luisAgt](https://github.com/luisAgt).
- El repositorio original no declara una licencia; no copio su código aquí, solo lo enlazo.

### Uso de IA

Según el README del proyecto, el código y la documentación se generaron con asistencia de Claude (Anthropic). En mis dos mejoras la asistencia fue de **Claude (Anthropic) mediante Claude Code**.
Para el video de esta entrega, el agente instaló la app, operó el teléfono con `adb`, grabó la pantalla y la editó con `ffmpeg`. Hecho por mí: el alcance, la revisión de los resultados y la aprobación de este texto.
El proyecto no tiene un `README for IAS` propio; el uso de IA está declarado en la sección «Uso de IA» de su [README](https://github.com/jesusGoliat/Agenda_AI#uso-de-ia).

### Origen

Repositorio: [jesusGoliat/Agenda_AI](https://github.com/jesusGoliat/Agenda_AI). Mis dos PR están fusionados en `main` (commit `e6df3a6`).

## English

**Agenda IA** is a native Android app (Kotlin, Jetpack Compose) where an OpenAI `gpt-4o-mini` agent turns one sentence into phone actions (calendar, alarms, notes, reminders) and asks for a single confirmation.
The base project is by @jesusGoliat. **My contribution is two improvements**: (2) edit and delete notes with the agent (`actualizar_nota`, `eliminar_nota`, PR #7) and (3) list and cancel pending reminders
(`listar_recordatorios`, `cancelar_recordatorio` and a "Pending reminders" sheet on Home, PR #8), both merged on 04/12/2026, plus my review of a teammate's PR #6. Cases CP29 and CP30 are in `docs/pruebas.md`.
Verified on 11/12/2026 on a Samsung SM-G998U (Android 14, API 34) over USB, on `main` at `e6df3a6`, **in simulated mode** (no OpenAI calls, no cost); unit tests and the debug build passed.
The [video](https://youtu.be/D8VQOgi1uKE) is a one-minute walkthrough. AI use: Claude Code (Anthropic) assisted with the code, and with the phone control and video editing for this delivery; I set the scope, reviewed the results and approved the text.

## Evidencias / Evidence

Capturas del recorrido del 11/12/2026, recortadas para quitar la barra de estado y evitar datos personales.

**Plan con tres acciones.** El agente propone crear un evento, poner una alarma y guardar una nota, y pide una sola confirmación.

![Plan de tres acciones con el botón Confirmar todo](docs/img/01_plan_tres_acciones.jpg)

**Resultado.** Tras confirmar, el agente informa de lo que hizo.

![Resultado de las tres acciones](docs/img/02_resultado_confirmado.jpg)

**Editar una nota (mejora 2).** El agente busca la nota por ID y propone el cambio de contenido antes de modificarla.

![Plan para editar una nota](docs/img/03_editar_nota_plan.jpg)

**Recordatorios pendientes (mejora 3).** Hoja en Inicio con el recordatorio programado y un botón Cancelar.

![Hoja de recordatorios pendientes en Inicio](docs/img/04_recordatorios_pendientes.jpg)

**Cancelar un recordatorio (mejora 3).** El agente lista los pendientes y propone cancelar uno, con confirmación.

![Plan para cancelar un recordatorio](docs/img/05_cancelar_recordatorio_plan.jpg)

**Historial.** Cada instrucción y sus pasos quedan registrados.

![Historial del agente](docs/img/06_historial.jpg)
