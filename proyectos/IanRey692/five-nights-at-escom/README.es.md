# Five Nights at ESCOM — Contribuciones del equipo

[![English](../../../.github/assets/english.svg)](README.md)

Contribuciones del equipo integradas en el repositorio del curso [`gabrielhuav/Five-Nights-at-ESCOM`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) por **Miguel Ángel Rodríguez Candelario (`TheMike54`)**, **Víctor Moreno López (`VictorMoreno-Code`)** e **Ian Reyna (`IanRey692`)**.

## Propósito

Ampliar y modernizar el juego del curso en GameMaker mediante una auditoría técnica de código/recursos y tres paquetes de mejoras integrados en `main`:

| PR | Commit integrado (`main`) | Resumen | Participantes |
|---|---|---|---|
| [PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5) | Seguimiento en [`docs/auditoria-pr-5.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/auditoria-pr-5.md) | Auditoría técnica de código y recursos (37 hallazgos atendidos posteriormente en el repositorio) | `TheMike54` |
| [PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6) | [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (14-nov-2026) | **Panel de Opciones**: volumen de música y efectos persistente en `progreso.ini`, borrado de progreso con confirmación y control táctil de pausa en Android | `TheMike54`, `VictorMoreno-Code`, `IanRey692` |
| [PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12) | [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (9-dic-2026) | **Noche 3: La Operadora**: nuevo enemigo en la línea telefónica (`obj_Operadora`, `obj_OperadoraJS`, `obj_Telefono`), llamadas de inicio en Noche 1 y 3, pantalla de llamadas perdidas, respiración con batería baja (`obj_Respiracion`), flujo de Noche 3 (`Continuar` / `WinManager`), susto de aturdimiento (`obj_Aturdimiento`) que bloquea cámaras 3 s, 23 audios y 6 sprites | `TheMike54`, `VictorMoreno-Code`, `IanRey692` |
| [PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11) | [`5f0afd3`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/5f0afd3) (10-dic-2026) | **Oficina de noche**: rediseño nocturno de oficina y puerta, interruptor físico del láser con rayos detrás de la puerta, terminal de seguridad en el monitor y parpadeo de luz | `TheMike54` |

## Tecnología y plataformas probadas

- **Motor**: GameMaker LTS `2026.0.0.16` (Runtime `2026.0.0.23`), GML.
- **Validación estática**: `python tools/validate_project.py` (324 recursos validados).
- **Plataformas probadas**:
  - **PR #6**: Windows VM y teléfono Android físico (Samsung Galaxy S22+, Android 16, `arm64`, documentado en [`docs/pruebas-pr-6-2026-11-14.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/pruebas-pr-6-2026-11-14.md)).
  - **PR #12**: Windows VM (matriz manual de 12 casos en [`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md)) y reporte de QA del curso ([`docs/qa/pr-12-noche3-operadora.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md)).
  - **PR #11**: Windows VM y reporte de QA del curso ([`docs/qa/pr-11-oficina-noche.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-11-oficina-noche.md)).
  - No probado en iOS ni en emuladores x86 (compilación Android `arm64`).

## Cómo compilar y ejecutar

1. Instalar **GameMaker LTS 2026.0.0.16** (Runtime `2026.0.0.23`).
2. Clonar [`gabrielhuav/Five-Nights-at-ESCOM`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) en `main`.
3. Ejecutar `python tools/validate_project.py` para validar integridad de recursos.
4. Abrir `Five Nights at ESCOM.yyp` y ejecutar en destino **Windows VM** o **Android VM (`arm64`)**.

## Aportación por integrante

- **Miguel Ángel Rodríguez Candelario ([`TheMike54`](https://github.com/TheMike54))**:
  - Auditoría de código y recursos ([PR #5](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/5)); panel de Opciones y control táctil de pausa ([PR #6](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/6)); arte de Noche 3, 23 audios, importación, guion ([`docs/noche3/guion-de-audios.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md)), licencias ([`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md)) y capturas comparativas ([PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/12)); rediseño de oficina nocturna, interruptor de láser y terminal del monitor ([PR #11](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/11)).
- **Víctor Moreno López ([`VictorMoreno-Code`](https://github.com/VictorMoreno-Code))**:
  - **PR #6**: aplicación de volumen de música/efectos y sonido de prueba (`obj_Opciones/Other_12.gml`, `Other_13.gml`).
  - **PR #12**: `obj_Operadora` (CAM 13, CAM 11 y puerta de la oficina con 3 poses alternas), `obj_OperadoraJS` y `case 3` en `obj_GOManager`, `obj_Telefono` (llamadas de inicio N1/N3, timbres cada 60–90 s, 5 s para contestar, pantalla de llamadas perdidas y llamada final automática) y respiración con batería baja (`obj_Respiracion`).
- **Ian Reyna ([`IanRey692`](https://github.com/IanRey692))**:
  - **PR #6** (`4131c6c`, `ffbd91f` → `ae1037c`): carga y guardado de `global.vol_music` y `global.vol_sfx` en `progreso.ini` (`obj_Opciones/Other_10.gml`, `Other_11.gml`) y borrado de progreso conservando los ajustes de audio (`obj_Opciones/Other_14.gml`).
  - **PR #12** (`a2eb6b3`, `fe8c1cd`, `0945d1d` → `015dedd`): flujo de Noche 3 en `obj_Continuar` (`min(noche_ganada + 1, 3)`), `rooms/Culturales1/RoomCreationCode.gml` y `obj_WinManager/Alarm_0.gml`; susto de aturdimiento `obj_Aturdimiento` (`spr_Asomado` alineado a bordes por 0.5 s con temblor y `snd_Aturdido`, bloqueo de cámaras por 3 s con `global.AturdidoCamaras` en `obj_ButtonDown/Gesture_0.gml`, suprimido en pausa, apagón y timbre telefónico); matriz de 12 pruebas en [`docs/noche3/pruebas.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/pruebas.md), incluyendo el hallazgo del warning de consola en `obj_Telefono/Step_0.gml` corregido antes de integrar el PR.

## Evidencias (capturas in-game en `gabrielhuav/Five-Nights-at-ESCOM`)

| Funcionalidad | Vista previa |
|---|---|
| **Noche 3 — La Operadora en CAM 13** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/despues-cam13.jpg" width="360" alt="La Operadora en CAM 13"> |
| **Noche 3 — Llamada perdida en el teléfono** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/despues-telefono-1-perdida.jpg" width="360" alt="1 llamada perdida en el teléfono"> |
| **Noche 3 — Susto de aturdimiento (`obj_Aturdimiento`)** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/nuevo-aturdimiento.jpg" width="360" alt="Susto de aturdimiento de La Operadora"> |
| **Noche 3 — Game Over de La Operadora** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/noche3/nuevo-game-over.jpg" width="360" alt="Game Over de La Operadora"> |
| **Oficina de noche — Terminal del monitor e interruptor** | <img src="https://raw.githubusercontent.com/gabrielhuav/Five-Nights-at-ESCOM/main/docs/capturas/oficina-noche/despues-monitor.jpg" width="360" alt="Terminal de seguridad de la oficina nocturna"> |

Galerías completas: [`docs/capturas/noche3/`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/noche3) y [`docs/capturas/oficina-noche/`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/tree/main/docs/capturas/oficina-noche).

## Limitaciones, créditos y uso de IA

- **Limitaciones**: `docs/noche3/pruebas.md` se verificó manualmente en Windows VM (la validación física en Android no formó parte de esa corrida); el video original del susto de Prismoso (`vd_PSJS1.mp4`) conserva el fondo de oficina de día por no contar con el archivo fuente original.
- **Créditos**: juego original de Carlos Adrián Hernández Torres; fork del curso, publicación en Android y revisión de PRs por Gabriel Hurtado Avilés ([`gabrielhuav`](https://github.com/gabrielhuav)). *Five Nights at Freddy's* es marca registrada de Scott Cawthon; este es un fangame educativo sin fines de lucro.
- **Origen de recursos y uso de IA**: voces generadas con `edge-tts` y procesadas con `ffmpeg`; efectos sin voz sintetizados con `ffmpeg`; arte de Noche 3 y Oficina de noche generado con Google Flow (Nano Banana Pro); código y documentación con apoyo de herramientas de IA bajo revisión y pruebas del equipo. Detalle completo en [`docs/LICENCIAS.md`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md).
