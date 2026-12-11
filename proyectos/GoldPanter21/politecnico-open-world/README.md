# Politécnico Open World (POW) — Voces de Robot Estudiantx y La Tzitzimime

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Aportación:** individual (Angel Isai Orozco Aguilar, [@GoldPanter21](https://github.com/GoldPanter21))
**PR:** [#169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169) y [#183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183), ambos integrados en `main`

## Español

### Propósito

En el modo de pelea de POW (Street Fighter), cada luchador tiene voces para el ataque especial, el ataque, el daño y la victoria, con subtítulos en español e inglés. Sustituí las voces y las frases de dos luchadores:

- **Robot Estudiantx** ([PR #169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169)): los audios originales eran largos y algunos subtítulos estaban vacíos o solo tenían ruido (`Eeeeee…`). Los reemplacé por clips más cortos y frases con sentido.
- **La Tzitzimime** ([PR #183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183)): las voces de ataque, daño, poder y victoria eran gritos genéricos (`¡Aggggh!`). Las reemplacé por voces y frases que encajan con el personaje mexica.

Los cambios son solo de recursos (audio y JSON). No modifican la interfaz, las mecánicas de daño ni la lógica del juego. El código está en el repositorio del equipo; esta carpeta documenta mi aportación.

### Mi aportación

| PR | Commit en `main` | Fecha | Archivos |
|---|---|---|---|
| [#169 — feat: update Robot Estudiantx audios](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169) | [`fa20939`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/fa209398e95d05df6912f22c36667e020ea2a9b3) | 08/10/2026 | `special_robot.m4a`, `special_robot_attack.m4a`, `special_robot_hurt.m4a`, `voice_phrases.json` |
| [#183 — Final Voice Audios and Phrases](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) | [`16e77eb`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/16e77eb6dda351f11722b7c85d76702ea55c2f7c) | 06/11/2026 | `special_la_tzitzimime_attack/hurt/power/win.m4a`, `voice_phrases.json` |

Ruta de los recursos: `PolitecnicoOpenWorld/app/src/main/assets/STREETFIGHTER/` (`SOUNDS/` y `DATA/voice_phrases.json`).

**Frases antes → después**

| Luchador · evento | Antes | Después (ES / EN) |
|---|---|---|
| Robot Estudiantx · especial | Sistema activado, objetivo localizado. | Calculando Impacto. / Calculating Impact. |
| Robot Estudiantx · ataque | *(sin subtítulo)* | *(audio nuevo; sigue sin subtítulo)* |
| Robot Estudiantx · daño | *(vacío; borrador `Eeeeeeeeee`)* | Procesando Dolor / Processing Pain |
| La Tzitzimime · ataque | ¡Jjjjjrrr…Jjjjjrrr…Jjjj | \*Huesos Crujiendo\* / \*Cracking Bones\* |
| La Tzitzimime · daño | ¡Aggggh! | ¡Malcriados! / Brats |
| La Tzitzimime · poder | ¡Ahhh-aggh! | \*Sonido del Silbato de la muerte Azteca\* / \*Aztec death whistle sound\* |
| La Tzitzimime · victoria | ¡Auhhhhh-aggggh! | ¡Que Caiga el Quinto Sol! / Let the Fifth Sun fall |

Los clips nuevos del robot pesan entre un 50 % y un 75 % menos que los originales (por ejemplo, `special_robot.m4a` bajó de 50.9 KB a 11.9 KB).

### Tecnología y plataformas

- **Implementado en:** recursos Android (`assets/`) del módulo `app` del proyecto KMP; audio en formato `.m4a` (AAC).
- **Probado en:** OPPO con Android 15, APK debug.
- **Entorno:** Windows con Android Studio; ElevenLabs para generar las voces y Audacity para ecualizarlas y recortarlas.

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) (commit [`16e77eb`](https://github.com/gabrielhuav/PolitecnicoOpenWorld/commit/16e77eb6dda351f11722b7c85d76702ea55c2f7c) o posterior) y abrir la carpeta `PolitecnicoOpenWorld/` en Android Studio.
2. Ejecutar la configuración `app` en un emulador o dispositivo Android.
3. Entrar al modo de pelea y elegir a **Robot Estudiantx** o a **La Tzitzimime** (como jugador o como rival).
4. Lanzar el ataque especial, recibir daño y ganar el combate para escuchar cada voz y ver su subtítulo.

### Pruebas y límites

| Caso | Resultado |
|---|---|
| El ataque especial, el ataque y el daño de Robot Estudiantx reproducen los audios nuevos con su subtítulo | Aprobado |
| El ataque, el daño, el poder y la victoria de La Tzitzimime reproducen los audios nuevos con su subtítulo | Aprobado |
| Los subtítulos cambian al inglés con el idioma del dispositivo | Aprobado |
| El combate no presenta regresiones (sin cortes, sin errores al cargar el audio) | Aprobado |

Límites:

- El PR #169 también borró una línea de `gradle/gradle-daemon-jvm.properties`. Ese cambio no tiene relación con el audio.
- Verificación de integración del PR #183: los cuatro M4A se decodificaron completos con `afconvert`, `voice_phrases.json` se leyó sin errores, el APK debug compiló y pasaron las 492 pruebas JVM (153 app + 339 shared) sin fallos.

### Créditos

- Proyecto original: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de POW (licencia MIT).
- El PR #183 incluye como coautor a Gabriel Hurtado, que integró el cambio.
- **Origen de los audios:** voces generadas con [ElevenLabs](https://elevenlabs.io) (plan gratuito) y ecualizadas y recortadas por mí con [Audacity](https://www.audacityteam.org) (GPL). Las frases de los subtítulos son mías.

### Uso de IA

Generé las voces con la herramienta gratuita de IA ElevenLabs y las ajusté con ecualizadores (Audacity). Yo escribí las frases, elegí y recorté los clips, actualicé `voice_phrases.json` y probé el resultado en el teléfono. Usé Claude para organizar esta ficha a partir del historial de commits.

## English

**Purpose.** In POW's fighting mode, each fighter has special-attack, attack, hurt and win voices with Spanish/English subtitles. I replaced the voice clips and phrases of two fighters: **Robot Estudiantx** ([PR #169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169)), whose original clips were long and had empty or noise-only subtitles, and **La Tzitzimime** ([PR #183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183)), whose generic screams became lines that fit the Aztec character ("Let the Fifth Sun fall").

**Scope.** Asset-only changes (`.m4a` audio and `voice_phrases.json` under `app/src/main/assets/STREETFIGHTER/`). No UI, damage mechanics or game logic were modified. The new robot clips are 50–75 % smaller than the originals.

**Build and run.** Open the team repository at commit `16e77eb` or later in Android Studio, run the `app` configuration, enter fighting mode, pick Robot Estudiantx or La Tzitzimime, and trigger the special attack, take damage and win a round to hear each voice and check its subtitle.

**Tested platforms.** OPPO (Android 15), debug APK.

**Limitations.** PR #169 also removed one unrelated line from `gradle/gradle-daemon-jvm.properties`.

Integration checks reported in PR #183: all four M4A files decoded with `afconvert`, `voice_phrases.json` parsed, the debug APK built and all 492 JVM tests passed.

**Credits.** Original project by @gabrielhuav and the POW team (MIT). Voices generated with [ElevenLabs](https://elevenlabs.io) (free plan) and equalized and trimmed by me in Audacity. The subtitle lines are my own.

**AI use.** I generated the voices with ElevenLabs. I wrote the phrases, edited the clips, updated `voice_phrases.json` and tested them on the device. Claude helped organize this README from the commit history.

## Evidencias / Evidence

Videos de la ejecución en un OPPO con Android 15, tomados de los PR / Gameplay videos on an OPPO (Android 15), from the PRs:

**Robot Estudiantx ([PR #169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169))**

- Antes · golpe normal / Before · normal hit: https://github.com/user-attachments/assets/e2d8af3d-84d5-4965-98e8-4eaed19f1307
- Antes · ataque especial / Before · special attack: https://github.com/user-attachments/assets/a6afb633-b97c-431d-a3d2-12eb6e4a9566
- Después · golpe normal y especial / After · normal and special hit: https://github.com/user-attachments/assets/68a67f0a-7cf8-4c62-9e61-efb7979c0188
- Después · daño recibido / After · damage taken: https://github.com/user-attachments/assets/9fb6ed58-9a72-4057-8bcd-976cb988f75d

**La Tzitzimime ([PR #183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183))**

- Ataque / Attack: https://github.com/user-attachments/assets/f94ee209-e2b6-424c-ae4a-182c14bb3cf4
- Daño / Hurt: https://github.com/user-attachments/assets/32be2047-782e-43b8-91f0-bf29fbd81e1e
- Poder / Power: https://github.com/user-attachments/assets/a69051da-d55f-459e-b8e6-66d8ff9d2e2b
- Victoria / Win: https://github.com/user-attachments/assets/cfb4b05c-558f-4666-9f8a-df5ab368ec4c

### Capturas / Screenshots

| | |
|:---:|:---:|
| <img src="docs/img/01_robot_especial.jpeg" width="400"><br>Robot Estudiantx: especial con «Calculando Impacto» | <img src="docs/img/02_robot_dano.jpeg" width="400"><br>Robot Estudiantx: daño con «Procesando Dolor» |
| <img src="docs/img/03_tzitzimime_dano.jpeg" width="400"><br>La Tzitzimime: daño con «¡Malcriados!» | <img src="docs/img/04_tzitzimime_victoria.jpeg" width="400"><br>La Tzitzimime: victoria con «¡Que Caiga el Quinto Sol!» |
