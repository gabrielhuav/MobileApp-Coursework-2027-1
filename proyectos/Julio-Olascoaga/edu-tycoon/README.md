# EduTycoon (IPN Tycoon) · Decoraciones del campus IPN

**Proyecto de equipo sobre un juego existente:** [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon) · fork del equipo [MiguelCruz10/EDU_Tycoon](https://github.com/MiguelCruz10/EDU_Tycoon) · Kotlin + libGDX · Android
**Entregado:** Entrega 1 en el fork (commit [`278b6e4`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/278b6e44cc809a2750f6250a23b44844be8e83f7)) y Entrega 2 fusionada en el repositorio del curso como [PR #11](https://github.com/gabrielhuav/EDU_Tycoon/pull/11) (commit [`ba2728e`](https://github.com/gabrielhuav/EDU_Tycoon/commit/ba2728e9277e85770aa9e994106cba54d9d95f7d), 5 de diciembre de 2026)
**Submitted by:** Reyes Olascoaga Julio César ([@Julio-Olascoaga](https://github.com/Julio-Olascoaga)) · DAMN 2027-1 · IPN ESCOM · Group 7CV4

EduTycoon ya existía antes del semestre. El equipo no lo creó: le hizo dos aportaciones. El código vive en sus propios repositorios; esta carpeta documenta las aportaciones, lo que hizo cada integrante y la evidencia.

| Entrega | Qué se entregó | Estado |
|---|---|---|
| Entrega 1 | Regla de saldo no negativo en los eventos de gasto, con aviso en el HUD | Fusionada en el fork del equipo ([`278b6e4`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/278b6e44cc809a2750f6250a23b44844be8e83f7), cierra el issue #1). No se abrió PR al repositorio del curso. |
| Entrega 2 | Decoraciones opcionales del campus IPN, bonos de popularidad, huelgas estudiantiles y el asesor Ing. Cárdenas | [PR #11](https://github.com/gabrielhuav/EDU_Tycoon/pull/11) fusionado en `gabrielhuav/EDU_Tycoon` |

## Español

### Propósito

EduTycoon es un juego de gestión escolar isométrico para Android. El jugador administra planteles del IPN, compra y mejora edificios y equilibra dinero, alumnos y reputación.

- **Entrega 1.** Los eventos de gasto aleatorios podían dejar el dinero en negativo. Ahora el saldo nunca baja de cero, el HUD avisa cuando no alcanza y el botón de compra muestra "¡Saldo insuficiente!".
- **Entrega 2.** Ocho **decoraciones opcionales del campus IPN** (de \$500,000 a \$30,000,000) que suben la popularidad (+5 % a +16 % cada una, hasta +75 %), la inscripción, el ingreso por ciclo y el bienestar estudiantil. Con 2 o más planteles y pocas decoraciones el ánimo baja (`Satisfecho` → `Inconforme` → `¡Riesgo de paro!`) y hay más paros y protestas; con suficientes decoraciones llega a `Entusiasta` y se desbloquea el *Festival de Identidad Politécnica*. El **Ing. Lázaro Cárdenas** aparece como asesor, señala una zona libre del mapa y explica la mecánica.

### Tecnología y plataformas

- **Implementado con:** Kotlin 2.2, libGDX 1.14, libKTX, Room/SQLite y JUnit. `targetSdk 36` (Android 16); `minSdk 21` en la rama entregada, que la versión 1.4 del repositorio del curso subió a 24.
- **Probado en:** un celular Android físico y un emulador (AVD) en horizontal. El video de la Entrega 2 se grabó en un celular Android con la versión de Google Play del juego (EDU Tycoon de gabrielhuav, versión 1.4).
- No se probó en iOS.

### Cómo compilar y ejecutar

```bash
git clone https://github.com/MiguelCruz10/EDU_Tycoon.git
cd EDU_Tycoon
git checkout feature/decoraciones-politecnicas
./gradlew :core:test                    # pruebas unitarias
./gradlew :android:installDebug         # instala en un dispositivo o emulador conectado
./gradlew :android:connectedAndroidTest # prueba de migración de Room 6 -> 7
```

Se abre en Android Studio con JDK 17. No se necesitan claves ni configuración secreta. También se puede usar `main` de [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon), donde ya está fusionada la Entrega 2.

Para ver la Entrega 2 en el juego: comprar un segundo plantel, esperar al Ing. Cárdenas, abrir el catálogo con **DECORAR**, comprar el *Establo de Burritos Blancos* y revisar la popularidad y el bienestar en el menú de pausa.

### Pruebas y límites

- **Entrega 1:** pruebas de casos límite en `GameStateTest` y evidencia de QA con saldo en cero y compra bloqueada.
- **Entrega 2:** 10 pruebas unitarias nuevas (`DecoracionPopularidadTest` y `HuelgaDecoracionesTest`, commit [`c6d4837`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/c6d4837d42540a8e636af84acfa96a2cf5776694)) y una prueba instrumentada de la migración de Room v6 → v7 ([`68360ff`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/68360ff)). En la revisión del PR #11, el profesor integró `main` en la rama ([`bf5fbbc`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/bf5fbbc543b15fe95395b86d5eddd391a7f4c150)) antes de fusionar.
- **Límite:** las decoraciones solo se colocan en las zonas fijas definidas en `Mapa_General.tmx`.

### Aportación y créditos

Las dos entregas fueron trabajo de equipo. Resumen por integrante, según el historial de commits (la lista completa está en la sección en inglés):

| Integrante | Entrega 1 | Entrega 2 |
|---|---|---|
| Cruz Villa Miguel Ángel ([@MiguelCruz10](https://github.com/MiguelCruz10)) | Regla de saldo no negativo, pruebas, documentación y su evidencia de ejecución | Modelo y catálogo de decoraciones, multiplicador de popularidad e índice de bienestar, bono en inscripción e ingreso, zonas del mapa TMX, asesor Cárdenas e integración en `GameScreen`; abrió el PR #11 |
| Martínez Martínez Carlos Daniel ([@Carlos-Daniel-MM](https://github.com/Carlos-Daniel-MM)) | Su evidencia de ejecución | Sprites isométricos de las 8 decoraciones, diálogo de compra por zona, catálogo adaptable a 800 × 480 y métricas de bienestar en el menú de pausa |
| Hernández Alonso Diego Raymundo ([@DiegoRHA030427](https://github.com/DiegoRHA030427)) | Su evidencia de ejecución, captura del juego y evidencia de QA (saldo en cero y compra bloqueada) | Paros y asambleas cuando faltan decoraciones; persistencia en Room v7 con migración 6 → 7 y su prueba |
| Reyes Olascoaga Julio César ([@Julio-Olascoaga](https://github.com/Julio-Olascoaga)) | Su evidencia de ejecución con un evento de gasto que deja los fondos en cero ([`cf1021e`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/cf1021e87397b497f4714e0d8c225ec4f0e9fc03)) | Especificación de decoraciones y bienestar estudiantil ([`81b332e`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/81b332e4c2f2d38500eafb5d1907feb62add33e4)) y 10 pruebas unitarias del catálogo, el evento de Cárdenas y las huelgas ([`c6d4837`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/c6d4837d42540a8e636af84acfa96a2cf5776694)) |

**Créditos y licencia:** el juego original es de Emmanuel Juárez Palma, bajo licencia [MIT](https://github.com/gabrielhuav/EDU_Tycoon/blob/main/LICENSE). La integración en el curso y las versiones publicadas son de M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).

### Origen

- Repositorio del curso: [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon). La Entrega 2 entró en `main` como [`ba2728e`](https://github.com/gabrielhuav/EDU_Tycoon/commit/ba2728e9277e85770aa9e994106cba54d9d95f7d).
- Fork del equipo: [MiguelCruz10/EDU_Tycoon](https://github.com/MiguelCruz10/EDU_Tycoon). Entrega 1 en `main` ([`278b6e4`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/278b6e44cc809a2750f6250a23b44844be8e83f7)); Entrega 2 en `feature/decoraciones-politecnicas` ([`bf5fbbc`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/bf5fbbc543b15fe95395b86d5eddd391a7f4c150)).

### Documentación

- [`README_for_IAs`](https://github.com/gabrielhuav/EDU_Tycoon/tree/main/README_for_IAs) del repositorio del curso.
- Especificación de la Entrega 2: [`docs/decoraciones-ipn.md`](https://github.com/gabrielhuav/EDU_Tycoon/blob/main/docs/decoraciones-ipn.md).

## English

**EduTycoon** is an existing isometric school-management game for Android (Kotlin and libGDX). Our 4-person team did not create it; we delivered two features to it during the semester.

- **Delivery 1 · Non-negative balance rule** (team fork, commit [`278b6e4`](https://github.com/MiguelCruz10/EDU_Tycoon/commit/278b6e44cc809a2750f6250a23b44844be8e83f7), no course PR). Random expense events can no longer push the money below zero. `GameState` caps the balance at zero, `EventEngine` uses the rule for expense events, `GameScreen` shows HUD feedback and the purchase button shows "¡Saldo insuficiente!", and `GameStateTest` covers the boundary cases.
- **Delivery 2 · IPN campus decorations** ([PR #11](https://github.com/gabrielhuav/EDU_Tycoon/pull/11), merged into `gabrielhuav/EDU_Tycoon` as [`ba2728e`](https://github.com/gabrielhuav/EDU_Tycoon/commit/ba2728e9277e85770aa9e994106cba54d9d95f7d)). Eight optional decorations raise popularity, enrollment, income per cycle and student welfare. A large campus with few decorations risks strikes and protests; enough decorations unlock the *Festival de Identidad Politécnica*. Ing. Lázaro Cárdenas acts as an advisor and explains the mechanic.
- **Stack and platforms:** Kotlin 2.2, libGDX 1.14, libKTX, Room/SQLite, JUnit; target SDK 36. Tested on a physical Android phone and an emulator; the Delivery 2 video was recorded on an Android phone with the Google Play build (version 1.4). Not tested on iOS.
- **Build and run:** see the commands above (branch `feature/decoraciones-politecnicas` of the team fork, or `main` of the course repository).
- **Tests:** 10 new unit tests for Delivery 2 (`DecoracionPopularidadTest`, `HuelgaDecoracionesTest`) and an instrumented Room 6 → 7 migration test. **Limitation:** decorations can only be placed in the fixed zones of `Mapa_General.tmx`.
- **Credits:** original game by Emmanuel Juárez Palma (MIT). Course integration and releases by Gabriel Hurtado Avilés.

| Decoration | Cost | Popularity | Welfare |
|---|---:|---:|---:|
| Establo de Burritos Blancos | \$500,000 | +5 % | +14 |
| Plaza de Banderas Politécnicas | \$1,200,000 | +6 % | +15 |
| Jardín y Mesas El Queso | \$2,500,000 | +7 % | +16 |
| Parque de Calistenia IPN | \$4,800,000 | +8 % | +18 |
| Estacionamiento y Ciclopuerto | \$8,500,000 | +9 % | +20 |
| Fuente del Engrane Politécnico | \$14,000,000 | +11 % | +22 |
| Campo de Fútbol Burros Blancos | \$21,000,000 | +13 % | +25 |
| Estatua de Lázaro Cárdenas | \$30,000,000 | +16 % | +30 |

### Team contributions (commits)

All commits by the team members, by delivery and author (team fork [MiguelCruz10/EDU_Tycoon](https://github.com/MiguelCruz10/EDU_Tycoon)).

#### Delivery 1 · Non-negative balance rule

| Author | Commit | Change |
|---|---|---|
| Miguel Ángel Cruz Villa | [d06186a](https://github.com/MiguelCruz10/EDU_Tycoon/commit/d06186a) | Non-negative balance control in events and HUD feedback (closes #1) |
| Miguel Ángel Cruz Villa | [bf537a0](https://github.com/MiguelCruz10/EDU_Tycoon/commit/bf537a0) | README run steps from a clean clone |
| Miguel Ángel Cruz Villa | [3b31b70](https://github.com/MiguelCruz10/EDU_Tycoon/commit/3b31b70) | README update |
| Miguel Ángel Cruz Villa | [1a2e23a](https://github.com/MiguelCruz10/EDU_Tycoon/commit/1a2e23a) | Test matrix and licensing attribution |
| Miguel Ángel Cruz Villa | [0709370](https://github.com/MiguelCruz10/EDU_Tycoon/commit/0709370) | Issue and pull request links in README |
| Miguel Ángel Cruz Villa | [b7d02d2](https://github.com/MiguelCruz10/EDU_Tycoon/commit/b7d02d2) | Run evidence (Miguel) |
| Miguel Ángel Cruz Villa | [278b6e4](https://github.com/MiguelCruz10/EDU_Tycoon/commit/278b6e4) | Non-negative balance rule merged into the fork (#2) |
| Carlos Daniel Martínez Martínez | [36a74bd](https://github.com/MiguelCruz10/EDU_Tycoon/commit/36a74bd) | Run evidence (Carlos) |
| Diego Raymundo Hernández Alonso | [edffdd2](https://github.com/MiguelCruz10/EDU_Tycoon/commit/edffdd2) | Run evidence (Diego) |
| Diego Raymundo Hernández Alonso | [6348a64](https://github.com/MiguelCruz10/EDU_Tycoon/commit/6348a64) | In-game screenshot |
| Diego Raymundo Hernández Alonso | [04baea6](https://github.com/MiguelCruz10/EDU_Tycoon/commit/04baea6) | QA evidence for zero balance and blocked purchase |
| Julio César Reyes Olascoaga | [cf1021e](https://github.com/MiguelCruz10/EDU_Tycoon/commit/cf1021e) | Run evidence (Julio), including an expense event that leaves the funds at zero |

#### Delivery 2 · IPN campus decorations ([PR #11](https://github.com/gabrielhuav/EDU_Tycoon/pull/11))

| Author | Commit | Change |
|---|---|---|
| Miguel Ángel Cruz Villa | [c398fd9](https://github.com/MiguelCruz10/EDU_Tycoon/commit/c398fd9) | `Decoracion.kt`: decoration model and progressive catalog |
| Miguel Ángel Cruz Villa | [e2a9694](https://github.com/MiguelCruz10/EDU_Tycoon/commit/e2a9694) | `CampusPopularidadManager`: popularity multiplier and student welfare index |
| Miguel Ángel Cruz Villa | [ea259af](https://github.com/MiguelCruz10/EDU_Tycoon/commit/ea259af) | `MercadoAlumnos`, `StatsEscuela`: bonus applied to enrollment and revenue |
| Miguel Ángel Cruz Villa | [7325997](https://github.com/MiguelCruz10/EDU_Tycoon/commit/7325997) | `Mapa_General.tmx`: non-overlapping hitboxes and isometric anchors |
| Miguel Ángel Cruz Villa | [acd1b70](https://github.com/MiguelCruz10/EDU_Tycoon/commit/acd1b70) | `CardenasDecoracionAdvisor`: guided event that introduces decorations |
| Miguel Ángel Cruz Villa | [74d377a](https://github.com/MiguelCruz10/EDU_Tycoon/commit/74d377a) | `GameScreen`: decoration rendering, HUD controls and Cárdenas event |
| Miguel Ángel Cruz Villa | [27dbdf6](https://github.com/MiguelCruz10/EDU_Tycoon/commit/27dbdf6) | Remove duplicated `Licencias.md` |
| Carlos Daniel Martínez Martínez | [c35b3a2](https://github.com/MiguelCruz10/EDU_Tycoon/commit/c35b3a2) | Isometric sprites: Burros Blancos stable and IPN flags |
| Carlos Daniel Martínez Martínez | [5051e2e](https://github.com/MiguelCruz10/EDU_Tycoon/commit/5051e2e) | Isometric sprites: courtyard garden and calisthenics park |
| Carlos Daniel Martínez Martínez | [a1822d7](https://github.com/MiguelCruz10/EDU_Tycoon/commit/a1822d7) | Sprites: parking lot, gear fountain, soccer stadium and Cárdenas monument |
| Carlos Daniel Martínez Martínez | [32c1b93](https://github.com/MiguelCruz10/EDU_Tycoon/commit/32c1b93) | Map zone inspection and decoration purchase dialog |
| Carlos Daniel Martínez Martínez | [e45d2cd](https://github.com/MiguelCruz10/EDU_Tycoon/commit/e45d2cd) | Responsive 800x480 decoration catalog with zone locator |
| Carlos Daniel Martínez Martínez | [de1fc2b](https://github.com/MiguelCruz10/EDU_Tycoon/commit/de1fc2b) | Decorations shortcut and welfare metrics in the pause menu |
| Diego Raymundo Hernández Alonso | [6674b07](https://github.com/MiguelCruz10/EDU_Tycoon/commit/6674b07) | Student strikes and assemblies when the campus lacks decorations |
| Diego Raymundo Hernández Alonso | [7593589](https://github.com/MiguelCruz10/EDU_Tycoon/commit/7593589) | Room v7: decorations in `EscuelaEntity` |
| Diego Raymundo Hernández Alonso | [3b9f984](https://github.com/MiguelCruz10/EDU_Tycoon/commit/3b9f984) | Room v7: `AppDatabase` and `MIGRATION_6_7` |
| Diego Raymundo Hernández Alonso | [68360ff](https://github.com/MiguelCruz10/EDU_Tycoon/commit/68360ff) | Room v7: migration test |
| Julio César Reyes Olascoaga | [81b332e](https://github.com/MiguelCruz10/EDU_Tycoon/commit/81b332e) | Specification for decorations and student welfare (`docs/decoraciones-ipn.md`) |
| Julio César Reyes Olascoaga | [c6d4837](https://github.com/MiguelCruz10/EDU_Tycoon/commit/c6d4837) | 10 unit tests: progressive catalog, Cárdenas event and strikes |

## Evidencias / Evidence

**Entrega 1 / Delivery 1.** El juego corre en Android después del cambio (captura de Miguel). / The game runs on Android after the change.

<img src="docs/img/01_entrega1_ejecucion.png" width="480" alt="EduTycoon running on Android, Delivery 1">

**Entrega 1 / Delivery 1.** La compra se bloquea y el saldo no baja de cero cuando no alcanza el dinero (QA de Diego). / The purchase is blocked and the balance stays at zero or above.

<img src="docs/img/02_entrega1_saldo_insuficiente.png" width="480" alt="Insufficient balance warning in the building window">

**Entrega 1 / Delivery 1.** Un evento de gasto (*Fuga de agua*, -\$25.0K) deja los fondos en cero en lugar de negativos (ejecución de Julio). / An expense event leaves the funds at zero instead of negative.

<img src="docs/img/03_entrega1_evento_fondos_cero.png" width="480" alt="Water leak expense event with FONDOS EN CERO message">

**Entrega 2 / Delivery 2 · Video.** Grabación en un celular Android con la versión de Google Play: la ficha de EDU Tycoon, las decoraciones en el campus, el catálogo **DECORAR** y el asesor Ing. Cárdenas. / Screen recording on an Android phone with the Google Play build: the EDU Tycoon store listing, decorations on the campus, the DECORAR catalog and the Ing. Cárdenas advisor.

https://github.com/user-attachments/assets/c22e2dc0-0a20-489c-9561-c6d17210cd0b
