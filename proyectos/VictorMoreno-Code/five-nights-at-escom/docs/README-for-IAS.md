# README for IAS — Five Nights at ESCOM

## Español

### Identificación y fuentes

- Responsable: **@VictorMoreno-Code** (equipo con @TheMike54 e @IanRey692). Este archivo documenta mi uso de IA; el de mis compañeros está en el registro del equipo enlazado abajo o en el repositorio de origen.
- Corte documental: **11 de diciembre de 2026**.
- [Ficha del proyecto y evidencia](../README.md).
- Código de referencia: [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (PR #12) y [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (PR #6).
- [Créditos y procedencia de recursos](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md) · [Guion de audios de la Noche 3](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md) · [QA del PR #12](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md).

### Uso de inteligencia artificial y revisión humana

Según `docs/LICENCIAS.md` del repositorio, los sprites de la Noche 3 se generaron con Google Flow (Nano Banana Pro) y se montaron con Python (Pillow); las voces se generaron con edge-tts y se procesaron con ffmpeg; los sonidos sin voz se sintetizaron con ffmpeg. Ese trabajo de recursos es de @TheMike54. Mi parte es código GML (la Operadora, el teléfono y la respiración en el PR #12; el volumen en el PR #6), revisado y probado por el equipo y por el responsable del curso en el QA del PR #12.

Para mi parte usé **Claude Code (Anthropic)** como apoyo para escribir y revisar el código GML (la lógica de la Operadora, los tiempos del teléfono y las llamadas perdidas, la respiración y la aplicación del volumen). Las imágenes de la Noche 3 se hicieron con **Google Flow**, como indica `docs/LICENCIAS.md`. Yo definí el comportamiento esperado, revisé el código generado, lo probé en GameMaker antes de subir mis commits y el equipo y el responsable del curso lo revisaron en los PR.

## English

### Identification and sources

- Author: **@VictorMoreno-Code** (team with @TheMike54 and @IanRey692). This file documents my own AI use; my teammates' use is in the team register linked below or in the source repository.
- Documentation date: **December 11, 2026**.
- [Project page and evidence](../README.md).
- Source reference: [`015dedd`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/015dedd) (PR #12) and [`ae1037c`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/ae1037c) (PR #6).
- [Asset provenance](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/LICENCIAS.md) · [Night 3 audio script](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/noche3/guion-de-audios.md) · [PR #12 QA record](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/main/docs/qa/pr-12-noche3-operadora.md).

### AI assistance and human review

Per the repository's `docs/LICENCIAS.md`, the Night 3 sprites were generated with Google Flow (Nano Banana Pro) and composited with Python (Pillow); the voices were generated with edge-tts and processed with ffmpeg; non-voice sounds were synthesized with ffmpeg. That asset work is by @TheMike54. My part is GML code (the Operator, the phone and the breathing in PR #12; the volume handling in PR #6), reviewed and tested by the team and by the course owner in the PR #12 QA.

For my part I used **Claude Code (Anthropic)** to help write and review the GML code (the Operator logic, the phone timing and missed calls, the breathing and the volume handling). The Night 3 images were made with **Google Flow**, as recorded in `docs/LICENCIAS.md`. I defined the expected behavior, reviewed the generated code, tested it in GameMaker before pushing my commits, and the team and the course owner reviewed it in the PRs.
