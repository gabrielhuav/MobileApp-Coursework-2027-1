# Five Nights at ESCOM

![La Operadora en la cámara 13](docs/img/01_operadora_cam13.jpg)

**Equipo:** [@TheMike54](https://github.com/TheMike54) · [@VictorMoreno-Code](https://github.com/VictorMoreno-Code) · [@IanRey692](https://github.com/IanRey692)
**Tecnología:** GameMaker LTS (GML) · Windows y Android `arm64`
**Origen:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) (fork del curso). PR integrados: [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) ([`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c)), [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) ([`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd)) y [#11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) ([`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3))
**Documentación de IA:** [README for IAS](docs/README-for-IAS.md)

## Español

### El juego y nuestra parte

*Five Nights at ESCOM* es un juego de terror y supervivencia hecho en GameMaker y ambientado en la ESCOM: se cuida la oficina de seguridad de 10 PM a 6 AM vigilando 19 cámaras, activando el láser y administrando la batería. El proyecto original es de Carlos Adrián Hernández Torres; el fork del curso lo continúa Gabriel Hurtado Avilés y los alumnos agregan funciones mediante Pull Requests. El juego está en una prueba cerrada de Google Play.

Nuestro equipo aportó cuatro cosas:

- **Auditoría de código** ([PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5)): revisión del commit `0adaaaa` (Android 0.1.1) con hallazgos de duplicación, código muerto, rendimiento en Android, errores de lógica, documentación, CI y publicación. Era sólo documentación y no se fusionó; el responsable del curso aplicó los hallazgos en [`95506ff`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/95506ff).
- **Panel de Opciones** ([PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6)): volumen de música y de efectos que se guarda en `progreso.ini`, sonido de muestra y borrado del progreso con confirmación.
- **Noche 3: la Operadora** ([PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12)): una enemiga nueva que avanza por las cámaras si no contestas el teléfono del escritorio, llamadas de inicio en las noches 1 y 3, llamadas perdidas en la pantalla del teléfono, un susto que bloquea las cámaras, respiración con batería baja, 23 sonidos y sus sprites.
- **Oficina de noche** ([PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11)): arte nocturno de la oficina y la puerta, palanca física del láser con los rayos detrás de la puerta, terminal de seguridad en el monitor y parpadeo de la luz.

### Tecnología y plataformas

- GameMaker LTS, lenguaje GML. Validación estática con `python tools/validate_project.py`.
- **PR #6:** probado en Windows y en un teléfono Android físico (Samsung Galaxy S22+); [resultados y límites](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/pruebas-pr-6-2026-11-14.md). Publicado en la versión 0.1.10 de la prueba cerrada de Google Play.
- **PR #12:** matriz manual de 12 casos en Windows ([`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md)) y [QA del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md).
- **PR #11:** [QA del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md) en Windows.
- **Límites:** la Noche 3 y la oficina de noche no se verificaron en un dispositivo Android; no se probó en iOS.

### Cómo compilar y ejecutar

1. Instala GameMaker LTS (IDE 2026.0.0.16, runtime 2026.0.0.23 o posterior).
2. `git clone https://github.com/gabrielhuav/Five-Nights-at-ESCOM.git`
3. `python tools/validate_project.py` para validar los recursos.
4. Abre `Five Nights at ESCOM.yyp`, elige el destino **Windows** y pulsa Run (F5). Nunca subas llaves ni contraseñas de firma.

### Qué hizo cada integrante

#### @TheMike54

| PR | Aportación | Commits |
|---|---|---|
| [#5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5) | Auditoría de código y recursos | — |
| [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | Botón de Opciones en el menú y su panel de volumen y progreso | [`081975c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/081975c) |
| [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | Sprites y los 23 sonidos de la Noche 3, guion de audios y procedencia de recursos, capturas de antes y después | [`060ad91`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/060ad91), [`4c52c4f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4c52c4f), [`43fbc62`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/43fbc62) |
| [#11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) | Oficina y puerta de noche, palanca del láser, terminal en el monitor y parpadeo de la luz | [`b5c24bf`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/b5c24bf), [`69f17cb`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/69f17cb), [`4a4cb0f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4a4cb0f), [`9433483`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/9433483) |

#### @VictorMoreno-Code

| PR | Aportación | Commits |
|---|---|---|
| [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | Aplicar el volumen de música y de efectos a los sonidos del juego y sonido de muestra al cambiar el volumen de efectos | [`634683a`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/634683a), [`4be76db`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4be76db) |
| [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | La Operadora (`obj_Operadora`: cámara 13, cámara 11 y puerta), su Game Over (`obj_OperadoraJS`), el teléfono con llamadas perdidas (`obj_Telefono`) y la respiración con batería baja (`obj_Respiracion`) | [`9d0c1c9`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/9d0c1c9) |

#### @IanRey692

| PR | Aportación | Commits |
|---|---|---|
| [#6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | Guardar y cargar el volumen en `progreso.ini` y borrar el progreso conservando el volumen | [`4131c6c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/4131c6c), [`ffbd91f`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ffbd91f) |
| [#12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | Abrir la Noche 3 desde Continuar y crear sus enemigos, el susto que bloquea las cámaras (`obj_Aturdimiento`) y la matriz de pruebas de la Noche 3 | [`a2eb6b3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/a2eb6b3), [`fe8c1cd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/fe8c1cd), [`0945d1d`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/0945d1d) |

La integración, el QA, la pausa táctil y las correcciones finales de los PR son de [@gabrielhuav](https://github.com/gabrielhuav).

### Créditos y licencias

Juego original: Carlos Adrián Hernández Torres. *Five Nights at Freddy's* es marca de Scott Cawthon; éste es un fangame educativo sin fines de lucro. Los sprites y voces de la Noche 3 y el arte de la oficina de noche se generaron con IA; su procedencia está en [`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md). No se copia código a este repositorio: se enlazan el origen, los PR y los commits.

## English

**Five Nights at ESCOM** is a GameMaker survival-horror fangame set at ESCOM. Our team contributed to the course fork [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) with a code audit and three merged pull requests. No game source is copied here.

- **PR #5 (audit, documentation only, not merged):** findings applied by the course owner in `95506ff`.
- **PR #6 (Options panel, merged `ae1037c`):** persistent music/SFX volume, sample sound and progress reset.
- **PR #12 (Night 3: the Operator, merged `015dedd`):** the Operator enemy, desk phone with missed calls, stun scare, low-battery breathing, 23 sounds and sprites.
- **PR #11 (Night Office, merged `5f0afd3`):** night office art, laser lever, monitor terminal and light flicker.
- **Who did what:**
  - **@TheMike54:** audit, Options panel UI, Night 3 art, sounds and docs, and the whole Night Office.
  - **@VictorMoreno-Code:** volume applied to game sounds; the Operator, her phone with missed calls and the low-battery breathing.
  - **@IanRey692:** volume save/load and progress reset; Night 3 flow, stun scare and the 12-case test matrix.
- **Run:** install GameMaker LTS, clone the course repo, run `python tools/validate_project.py`, open `Five Nights at ESCOM.yyp` and run the Windows target.
- **Testing:** PR #6 on Windows and a Galaxy S22+; PR #12 and PR #11 on Windows with course QA records (links above). Night 3 and the Night Office were not verified on an Android device; not tested on iOS.
- **Credits:** original game by Carlos Adrián Hernández Torres; course fork, integration and QA by Gabriel Hurtado Avilés. Night 3 and Night Office art and voices are AI-generated (see `docs/LICENCIAS.md`). Five Nights at Freddy's is a trademark of Scott Cawthon; this is an unofficial educational fangame.

## Evidencias / Evidence

Capturas del juego tomadas de [`docs/capturas/noche3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/noche3) del repositorio del curso (versión «después» del PR #12):

![La Operadora en CAM 11](docs/img/02_operadora_cam11.jpg)

La Operadora al avanzar a la cámara 11.

![La Operadora en la puerta](docs/img/03_operadora_puerta.jpg)

La Operadora en la puerta de la oficina.

![Teléfono con una llamada perdida](docs/img/04_telefono_llamada_perdida.jpg)

La pantalla del teléfono del escritorio muestra «1 llamada perdida» (`obj_Telefono`).
