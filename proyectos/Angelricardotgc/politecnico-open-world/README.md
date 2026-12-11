# Politécnico Open World (POW) — audio de La Llorona y del Charro Negro, y QA

**Proyecto de equipo:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform
**Equipo de trabajo:** Equipo AAZ · fork del equipo [GoldPanter21/POW-Equipo-AAZ](https://github.com/GoldPanter21/POW-Equipo-AAZ)
**Aportación:** [@Angelricardotgc](https://github.com/Angelricardotgc) · Angel Ricardo Téllez Girón Castro

## Español

### Propósito

Politécnico Open World es un juego de peleas y mundo abierto ambientado en el IPN. Mis aportaciones fueron de audio y de aseguramiento de calidad: corregí el audio de victoria de La Llorona, actualicé las voces del Charro Negro y revisé (QA) PR de compañeros. El código vive en el repositorio del equipo; esta carpeta documenta lo que hice yo.

### Mi aportación

| Elemento | Qué hice | Estado |
|---|---|---|
| [PR #173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) `Feature/llorona victory sound` | Corregí el audio al ganar con La Llorona, que coincidía por error con el clip de su ataque especial, y agregué un sonido de victoria propio. Documenté la validación en `docs/pruebas.md` con casos C01 a C06 y videos de evidencia antes y después. Rama `feature/llorona-victory-sound` del fork del equipo; cierra el issue [POW-Equipo-AAZ#1](https://github.com/GoldPanter21/POW-Equipo-AAZ/issues/1). | Fusionado |
| [PR #188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) `fix: stabilize iPhone combat, update Charro voices and add QA gallery` | **Solo mi parte:** actualicé las voces del Charro Negro (daño, especial y la voz de victoria que faltaba) con el procesado de timbre de lobo adulto. Rama `feat/charro-negro-audios` de mi fork; cierra el issue [#186](https://github.com/gabrielhuav/PolitecnicoOpenWorld/issues/186). Las correcciones de combate en iPhone y la galería QA del PR no son mías. | Fusionado |
| Revisiones QA | Realicé QA de PR de compañeros a solicitud del profesor Avilés, en clase y en casa (ver lista abajo). | Realizado |

SHA base del PR #173: `7ed325393f82872c2be94ff2ada46948efa19152`.

### PR de compañeros en los que hice QA

Comenté o aprobé con «QA completed ✅» los siguientes PR, todos fusionados. Lista completa: [búsqueda en GitHub](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pulls?q=is%3Apr+commenter%3AAngelricardotgc+-author%3AAngelricardotgc).

[#143](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/143) · [#144](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/144) · [#146](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/146) · [#147](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/147) · [#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151) · [#153](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/153) · [#154](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/154) · [#155](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/155) · [#156](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/156) · [#157](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/157) · [#158](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/158) · [#160](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/160) · [#161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) · [#165](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/165) · [#166](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/166) · [#168](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/168) · [#169](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/169) · [#170](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/170) · [#171](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/171) · [#174](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/174) · [#175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) · [#177](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/177) · [#179](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/179) · [#181](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/181) · [#183](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/183) · [#184](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/184) · [#185](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/185)

### Tecnología y plataformas

- **Implementado en:** recursos de audio del juego dentro del proyecto Android / KMP.
- **PR #173 probado en:** dispositivo físico OPPO CPH2205, Android 13 (API 33).
- **Revisión de QA del PR #173** por @GoldPanter21 en un OPPO con Android 15 (Android Studio en Windows 11).

### Cómo compilar y ejecutar

1. Clonar [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) y abrirlo en Android Studio.
2. Ejecutar la configuración `app` en un emulador o dispositivo Android.
3. Entrar al modo de pelea, elegir a La Llorona (o al Charro Negro) y ganar el combate para escuchar el audio de victoria.

### Pruebas y límites

Resultados del PR #173 en el OPPO CPH2205:

| Caso | Qué se comprobó | Resultado |
|---|---|---|
| C01 | Pelea Huelum vs Goya: La Llorona gana y suena la victoria correcta, sin traslape | Aprobado |
| C02 | El «Ayyyy» al recibir daño usa solo el sonido de daño normal | Aprobado |
| C03 | El ataque especial reproduce su clip propio | Aprobado |
| C04 | Salir con Back y volver a entrar: el audio se detiene y la pelea funciona | Aprobado |
| C05 | Minimizar y volver a la app: sin cierres ni fallos de audio | Aprobado |
| C06 | Texto al tamaño máximo: el menú sigue completo y usable | Aprobado |

En el PR #188 mi cambio se limita a las voces del Charro Negro. La validación de combate e iPhone que aparece en ese PR es del trabajo del profesor y de otras personas; no la reclamo como mía.

### Créditos

Proyecto original: [@gabrielhuav](https://github.com/gabrielhuav) y el equipo de POW. Equipo AAZ y revisión QA: [@GoldPanter21](https://github.com/GoldPanter21) y [@NyaSanchez](https://github.com/NyaSanchez).

### Uso de IA

En el PR #173 usé Gemini como asistente para redactar la documentación técnica y guiarme con Git/GitHub; el código y las pruebas las validé y entendí yo. En mi parte del PR #188 (voces del Charro Negro) no usé IA.

## English

**Purpose.** POW is an IPN-themed fighting and open-world game. My work was audio and QA.

**My contribution.**

- [PR #173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173) (merged): fixed La Llorona's victory audio, which wrongly matched her special-attack clip, added a distinct victory sound, and documented tests C01–C06 with before/after videos. Validated on an OPPO CPH2205 (Android 13).
- [PR #188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188) (merged): **only the Charro Negro voices** — hurt, special and the missing victory line, processed with an adult-wolf timbre. The iPhone combat fixes and the QA gallery in that PR are not mine.
- QA testing of teammates' PRs requested by Prof. Avilés: 27 merged PRs, from #143 to #185 ([full list](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pulls?q=is%3Apr+commenter%3AAngelricardotgc+-author%3AAngelricardotgc)).

**Build and run.** Open the team repository in Android Studio, run the `app` configuration, enter a fight with La Llorona or the Charro Negro and win to hear the victory audio.

**AI use.** In PR #173 I used Gemini as a documentation and Git/GitHub assistant; I validated and understood all the work. I did not use AI for my part of PR #188.

## Video de mi aportación / Contribution video

[![Politécnico Open World – Mi aportación](https://i.ytimg.com/vi/FmPemoPHijw/hqdefault.jpg)](https://youtu.be/FmPemoPHijw)

**Qué se ve y se escucha:** el audio de victoria propio de La Llorona en lugar del clip de su ataque especial (PR #173); las tres voces del Charro Negro al recibir daño, al usar el especial y al ganar (PR #188); y mis revisiones de QA en GitHub.

**What it shows:** La Llorona's own victory sound (#173), the Charro Negro hurt, special and victory voices (#188), and my QA reviews on GitHub.

## Evidencias / Evidence

- [PR #173](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/173): videos de antes y después del arreglo del audio de victoria de La Llorona, en la carpeta `evidencia/` del fork del equipo, y el video de QA de @GoldPanter21.
- [PR #188](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/188): validación de las voces del Charro Negro en dispositivo físico.
