# Agenda IA

## Español

**Propósito.** Agenda IA convierte instrucciones de texto o voz en acciones de Android. El agente propone un plan para gestionar eventos, alarmas, recordatorios y notas. La app pide confirmación antes de ejecutar cambios y guarda el historial en el dispositivo.

**Tecnología y plataforma.** Android nativo con Kotlin y Jetpack Compose, Room, WorkManager y CalendarContract. El agente usa el modelo `gpt-4o-mini` con *function calling*. La documentación de la entrega del equipo reporta pruebas en Android físico. La compilación de depuración incluye un modo simulado que permite reproducir el flujo sin clave de API.

**Mi aportación.** Implementé el borrado de eventos desde la pantalla Calendario y la herramienta `eliminar_evento` del agente. Ambos flujos piden confirmación. El agente muestra el título y el ID del evento, y el diálogo advierte que borrar un evento recurrente elimina toda la serie. Añadí soporte al modo simulado, pruebas unitarias y el caso de verificación CP28. [Commit `807708e`](https://github.com/jesusGoliat/Agenda_AI/commit/807708e5875f3f11179e988e5d38d2c293fc16a1) · [PR #6](https://github.com/jesusGoliat/Agenda_AI/pull/6).

**Cómo verificarlo.** Usa Android Studio con SDK 35 y JDK 21. Clona [Agenda_AI](https://github.com/jesusGoliat/Agenda_AI) y selecciona [`e6df3a6`](https://github.com/jesusGoliat/Agenda_AI/commit/e6df3a6a90ed4f2bab378ea5826fb14a349b3993). Configura el SDK en `local.properties` y copia `.env.example` a `.env` con `LLM_MOCK=true`. Ejecuta `./gradlew testDebugUnitTest` y luego `./gradlew installDebug` con un celular conectado. En Windows, usa `.\gradlew.bat`. Habilita Calendario y Confirmaciones, concede permisos de lectura y escritura y sigue CP28 con eventos de prueba. Comprueba que cancelar conserva el evento y que confirmar elimina el evento seleccionado. [Plan de pruebas y CP28](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/docs/pruebas.md#cp28--borrar-evento-con-el-agente-y-desde-la-pantalla).

**Créditos e IA.** Proyecto de Jesús Ángel González Arellano, Javier de Jesús Gamez Rosas, Luis Ángel Agustín Fuentes y David Alexis Hernández González. Jesús creó el repositorio y desarrolló la base de la aplicación y del agente. El proyecto usa OpenAI en ejecución y declara apoyo de Claude (Anthropic) en el desarrollo. Codex asistió en la redacción de esta ficha. [README original del equipo](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/README.md).

**Límites.** El borrado de eventos depende de los permisos de Android y de que se pueda editar el calendario. Los eventos recurrentes se eliminan como serie. El modo simulado interpreta un conjunto acotado de instrucciones. [Verificación y lecciones](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/docs/verificacion-lecciones.md).

## English

**Purpose and platform.** Agenda IA is a native Android organizer built with Kotlin, Jetpack Compose, Room, WorkManager and CalendarContract. It turns text or voice instructions into a proposed plan for calendar events, alarms, reminders and notes. It confirms changes before execution and saves a local history. The team reports physical Android testing. Mock mode can reproduce the workflow without an API key.

**My contribution.** I implemented event deletion in the Calendar screen and the agent’s `eliminar_evento` tool. Both paths request confirmation. The agent identifies the event by title and ID, and the flow warns that deleting a recurring event deletes its series. I updated mock mode, added unit-test cases, and documented manual check CP28. [Implementation commit](https://github.com/jesusGoliat/Agenda_AI/commit/807708e5875f3f11179e988e5d38d2c293fc16a1) · [Merged PR #6](https://github.com/jesusGoliat/Agenda_AI/pull/6).

**How to verify.** Check out [`e6df3a6`](https://github.com/jesusGoliat/Agenda_AI/commit/e6df3a6a90ed4f2bab378ea5826fb14a349b3993). Set up Android SDK 35 and JDK 21, copy `.env.example` to `.env`, and leave `LLM_MOCK=true`. Run `./gradlew testDebugUnitTest` and `./gradlew installDebug` (use `.\gradlew.bat` on Windows). On the phone, enable Calendar and Confirmations, grant calendar permissions, and follow [CP28](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/docs/pruebas.md#cp28--borrar-evento-con-el-agente-y-desde-la-pantalla) with disposable events. Cancellation should keep the event, and confirmation should delete the selected event.

**Credits and AI use.** Jesús Ángel González Arellano created the repository and led development. The team also includes Javier de Jesús Gamez Rosas, Luis Ángel Agustín Fuentes and David Alexis Hernández González. The app uses OpenAI at runtime, and the source README discloses Claude as a development aid. Codex assisted with this portfolio entry. [Team documentation](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/README.md).

**Limitations.** Deletion depends on Android permissions and calendar write access. Deleting a recurring event removes its series. Mock mode recognizes a limited set of prompts. [Verification and lessons](https://github.com/jesusGoliat/Agenda_AI/blob/e6df3a6a90ed4f2bab378ea5826fb14a349b3993/docs/verificacion-lecciones.md).

## Evidencias / Evidence

- [AI_Agenda · Video del equipo / Team demo](https://www.youtube.com/watch?v=wlpjtbnskVs)
- [Verificación del borrado · código y pruebas / Event deletion source and tests](https://github.com/jesusGoliat/Agenda_AI/pull/6/files)

Las capturas del plan, historial y recordatorio son evidencia compartida por Jesús en su ficha del proyecto. / Jesús provided the team screenshots of the plan, history, and reminder in his portfolio entry. [Entrega de Jesús · PR #16](https://github.com/gabrielhuav/MobileApp-Coursework-2027-1/pull/16).

| Plan del agente / Agent plan | Historial / History | Recordatorio / Reminder |
| --- | --- | --- |
| <img src="docs/img/agenda-plan.png" width="230" alt="Plan del agente con tres acciones"> | <img src="docs/img/agenda-historial.png" width="230" alt="Historial del agente"> | <img src="docs/img/agenda-recordatorio.png" width="230" alt="Propuesta de recordatorio"> |
