# El Paso Final

![Menú principal de El Paso Final](docs/img/01_menu_principal.jpg)

**Equipo:** [@TheMike54](https://github.com/TheMike54) · [@VictorMoreno-Code](https://github.com/VictorMoreno-Code) · [@IanRey692](https://github.com/IanRey692)
**Tecnología:** Godot 4.7.2 (GDScript) · Android `arm64`
**Google Play:** [El Paso Final (Beta)](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal)
**Origen:** [TheMike54/el-paso-final](https://github.com/TheMike54/el-paso-final), rama `main`, commit [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3) (30 nov 2026)
**Documentación de IA:** [README for IAS](docs/README-for-IAS.md)

## Español

### El juego

*El Paso Final* es un metroidvania 2D para Android hecho por nuestro equipo desde cero. Un alumno de ESCOM se queda dormido ensayando su presentación de Trabajo Terminal y despierta debajo de la escuela: para titularse tiene que subir, zona por zona, hasta su salón y vencer a los tres sinodales que le cierran el paso.

Lo que se puede jugar en la versión entregada:

- **Dos zonas:** La Celda, la zona inicial, con arte, sonido y cinemáticas propias, y Las Raíces, una zona completa en dos mitades con sus enemigos (Cucaracha, Hongo Escupidor y Polilla), una banca para descansar, un NPC (el Eterno) que entrega mapas y la habilidad de impulso (dash).
- **Combate y movimiento:** ataque con katana, curación, daño con invulnerabilidad, salto en pared y habilidades que abren nuevas rutas.
- **Progreso:** espacios de guardado, mapa interactivo, tienda, estaciones de viaje rápido, amuletos, útiles y una mochila con preguntas.
- **Controles:** botones táctiles que el jugador puede acomodar con un editor, y soporte para control físico (probado con un control Xbox).
- **Calidad:** validador del proyecto, guiones de prueba automatizados y CI en GitHub Actions; ajustes para que corra en teléfonos de gama baja.

![Las Raíces en un teléfono Android](docs/img/02_las_raices_gameplay.jpg)

Las Raíces con los controles táctiles en pantalla (Curar, Atacar, Saltar, Pausa y Mapa).

### Descárgalo en Google Play

El juego está publicado como **beta abierta** en Google Play: cualquiera puede instalarlo desde el enlace y las actualizaciones llegan como versiones beta.

<a href="https://play.google.com/store/apps/details?id=com.themike54.elpasofinal"><img src="docs/img/03_google_play_beta.jpg" width="320" alt="Ficha de El Paso Final (Beta) en Google Play"></a>

**[Instalar El Paso Final desde Google Play](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal)** (paquete `com.themike54.elpasofinal`, apto para mayores de 10 años).

### Tecnología y plataformas

- Motor: Godot `4.7.2.stable` (edición estándar, GDScript). Desarrollo en Windows 11; destino Android `arm64`.
- **Probado en dispositivos:**
  - Tablet Samsung Galaxy Tab S9 FE (Android 16), táctil y con control Xbox Wireless por Bluetooth: pruebas manuales del núcleo del juego, [issue #3](https://github.com/TheMike54/el-paso-final/issues/3) (@VictorMoreno-Code). Encontró un error real (al saltar en la puerta el jugador se salía de la sala), corregido en el siguiente APK.
  - Teléfono con control: [issue #4](https://github.com/TheMike54/el-paso-final/issues/4) (@IanRey692).
  - El registro de pruebas del equipo está en [`ESTADO.md`](https://github.com/TheMike54/el-paso-final/blob/main/ESTADO.md) y [`docs/pruebas.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/pruebas.md).
- No se probó en iOS.

### Cómo compilar y ejecutar

Requisitos: Godot 4.7.2 estable (Windows, edición estándar) y Git. No se necesita ninguna clave.

```powershell
git clone https://github.com/TheMike54/el-paso-final.git
cd el-paso-final
git checkout f0b5de3
setx GODOT_PATH "C:\ruta\a\Godot_v4.7.2-stable_win64_console.exe"   # abrir una terminal nueva
& $env:GODOT_PATH --headless --path . --import
.\herramientas\verificar-entorno.ps1     # debe terminar con ENTORNO OK
.\herramientas\validar.ps1               # debe imprimir fallos=0
& $env:GODOT_PATH --path . --editor
```

Para jugarlo sin compilar, instálalo desde [Google Play](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal).

### Qué hizo cada integrante

Todos los PR están integrados en `main` del repositorio de origen.

#### @TheMike54

Base del proyecto, núcleo del juego, La Celda, menús y publicación.

| Aportación | PR |
|---|---|
| Configuración inicial: validador, hooks de git y automatización de GitHub | [#1](https://github.com/TheMike54/el-paso-final/pull/1) |
| Núcleo del juego: movimiento, combate, salas, espacios de guardado, mapa, menús, diálogos, entrada táctil y con control, y herramientas de prueba | [#5](https://github.com/TheMike54/el-paso-final/pull/5) |
| Enemigos móviles, tienda, pago en estaciones, viaje rápido, menú de pausa y menús de gis | [#6](https://github.com/TheMike54/el-paso-final/pull/6) |
| Zona La Celda con su arte, sonido y cinemáticas; sistemas de enemigos, amuletos y jefes | [#11](https://github.com/TheMike54/el-paso-final/pull/11) |
| Flujo de publicación manual a Google Play y CI reforzada | [#30](https://github.com/TheMike54/el-paso-final/pull/30) |
| Páginas del menú con flechas laterales, panel de detalle compartido y mochila de útiles | [#37](https://github.com/TheMike54/el-paso-final/pull/37) |
| Mesa y sillas de la banca de Las Raíces y limpieza de código muerto tras una auditoría | [#39](https://github.com/TheMike54/el-paso-final/pull/39) |
| Correcciones del sprint 4: menús, curación, sonido y precalentamiento de partículas | [#64](https://github.com/TheMike54/el-paso-final/pull/64) |
| El Eterno de `raices_3` también entrega el mapa de La Celda | [#66](https://github.com/TheMike54/el-paso-final/pull/66) |
| Respuestas largas de la caja de preguntas y sliders del editor táctil | [#76](https://github.com/TheMike54/el-paso-final/pull/76) |

También documentó el estado y las decisiones del proyecto ([#43](https://github.com/TheMike54/el-paso-final/pull/43), [#59](https://github.com/TheMike54/el-paso-final/pull/59), [#65](https://github.com/TheMike54/el-paso-final/pull/65)) y publica el juego en Google Play.

#### @VictorMoreno-Code

Contenido de la segunda mitad de Las Raíces, arte, música y pruebas en tablet.

| Aportación | PR |
|---|---|
| Siete íconos de amuletos | [#32](https://github.com/TheMike54/el-paso-final/pull/32) |
| Doce preguntas de la mochila | [#33](https://github.com/TheMike54/el-paso-final/pull/33) |
| Enemigo Hongo Escupidor y sala de entrada de la segunda mitad de Las Raíces | [#35](https://github.com/TheMike54/el-paso-final/pull/35) |
| Sala del impulso (dash), su habilidad y la pantalla de cierre | [#36](https://github.com/TheMike54/el-paso-final/pull/36) |
| Resto de la segunda mitad de Las Raíces | [#38](https://github.com/TheMike54/el-paso-final/pull/38) |
| Kit de capas de fondo de Las Raíces | [#68](https://github.com/TheMike54/el-paso-final/pull/68) |
| Música de la pantalla de cierre | [#69](https://github.com/TheMike54/el-paso-final/pull/69) |

También corrió las pruebas manuales en tablet con control ([issue #3](https://github.com/TheMike54/el-paso-final/issues/3)) y reportó los issues [#70](https://github.com/TheMike54/el-paso-final/issues/70) a [#73](https://github.com/TheMike54/el-paso-final/issues/73).

#### @IanRey692

Primera mitad de Las Raíces, Cucaracha, arte de enemigos y música de la zona.

| Aportación | PR |
|---|---|
| Base de la zona Las Raíces y su primera sala | [#31](https://github.com/TheMike54/el-paso-final/pull/31) |
| Enemigo Cucaracha con sala de prueba, guion y documentación | [#34](https://github.com/TheMike54/el-paso-final/pull/34) |
| Primera mitad de Las Raíces, con el enemigo Polilla | [#41](https://github.com/TheMike54/el-paso-final/pull/41) |
| Saliente oculta con el amuleto Patas de Cucaracha en `raices_4` | [#42](https://github.com/TheMike54/el-paso-final/pull/42) |
| Tema musical de Las Raíces | [#74](https://github.com/TheMike54/el-paso-final/pull/74) |
| Arte de los enemigos y piezas jugables de Las Raíces | [#75](https://github.com/TheMike54/el-paso-final/pull/75) |

También corrió las pruebas manuales en teléfono con control ([issue #4](https://github.com/TheMike54/el-paso-final/issues/4)).

### Créditos y licencias

El código es MIT; el arte, la música y los textos son del equipo con todos los derechos reservados. Fuente Cabin Sketch bajo SIL OFL 1.1. El uso de IA y la procedencia de cada recurso están en [`docs/uso-de-ia.md`](https://github.com/TheMike54/el-paso-final/blob/main/docs/uso-de-ia.md). No se copia código del juego a este repositorio: la ficha enlaza el repositorio de origen, el commit entregado y cada PR.

## English

**El Paso Final** is an original 2D metroidvania for Android built by our team in Godot 4.7.2 (GDScript). An ESCOM student falls asleep rehearsing his thesis presentation and wakes up beneath the school; to graduate he must climb back to his classroom and beat three thesis-committee bosses.

- **Play it:** open beta on [Google Play](https://play.google.com/store/apps/details?id=com.themike54.elpasofinal) — anyone can install it from the link.
- **What is playable:** two zones (La Celda and the full Las Raíces zone with the Cockroach, Spitting Mushroom and Moth enemies, a bench, the Eterno NPC and the dash ability), katana combat, healing, wall jump, save slots, map, shop, fast travel, charms and tools, customizable touch controls and gamepad support.
- **Source:** [TheMike54/el-paso-final](https://github.com/TheMike54/el-paso-final), `main` at [`f0b5de3`](https://github.com/TheMike54/el-paso-final/commit/f0b5de3). No game source is copied here.
- **Run:** install Godot 4.7.2 stable, clone the repo, run the import, `verificar-entorno.ps1` and `validar.ps1` (commands above).
- **Testing:** validator, scripted tests and CI in the source repo; manual tests on a Galaxy Tab S9 FE with an Xbox controller ([#3](https://github.com/TheMike54/el-paso-final/issues/3)) and on a phone with a controller ([#4](https://github.com/TheMike54/el-paso-final/issues/4)). Not tested on iOS.
- **Who did what:**
  - **@TheMike54:** project setup, validator and CI, game core, enemies/shop/fast travel, La Celda, menus, fixes and Google Play publishing (#1, #5, #6, #11, #30, #37, #39, #64, #66, #76).
  - **@VictorMoreno-Code:** charm icons, backpack questions, Spitting Mushroom, dash room and closing screen, second half of Las Raíces, background layers and closing music (#32, #33, #35, #36, #38, #68, #69); tablet QA.
  - **@IanRey692:** Las Raíces base and first half (with the Moth), Cockroach enemy, hidden ledge, Las Raíces music and enemy art (#31, #34, #41, #42, #74, #75); phone QA.
- **Credits and licenses:** code is MIT; art, music and story text belong to the team (all rights reserved); Cabin Sketch font under SIL OFL 1.1. AI use is disclosed in the [README for IAS](docs/README-for-IAS.md).

## Evidencias / Evidence

Las dos capturas de arriba son del juego en Android (menú principal y Las Raíces). Abajo, recursos de las aportaciones de @VictorMoreno-Code tomados del repositorio en el commit entregado:

![Siete íconos de amuletos](docs/img/04_amuletos_7_iconos.png)

Los siete íconos de amuletos del PR #32 (Camión-kun, Compilación incremental, Compilación rápida, Corriendo a clase, Pase preferente, Poder de la amistad y Tinta extra), sobre fondo gris neutro.

![Sprites del Hongo Escupidor](docs/img/05_hongo_escupidor_sprites.png)

Sprites del Hongo Escupidor (PR #35): cerrado, aviso y abierto (las dos últimas con dos poses) y la espora que dispara (derecha).

![Capa lejana de Las Raíces](docs/img/06_capa_lejana_raices.png)

Capa de fondo lejana de Las Raíces, parte del kit de capas del PR #68.
