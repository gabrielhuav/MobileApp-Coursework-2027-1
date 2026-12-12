# README for IAS: Extraordinary finishers and Resit Exam · POW

## Español

### Identificación y fuentes

- Responsable: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Corte documental: **10 de diciembre de 2026**.
- [Ficha del proyecto](../README.md).
- PR: [gabrielhuav/PolitecnicoOpenWorld#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151), fusionado. Commit de mi aportación: `eb65aeaa`.
- QA: [BrandonVel47/Examen1-POW-QA](https://github.com/BrandonVel47/Examen1-POW-QA) (plan de pruebas y evidencias).

### Decisiones técnicas

- Los remates se disparan desde `endRound`, solo cuando la ronda decide el combate. Las rondas normales no cambian.
- La distancia se mide en relación con el oponente, así que los comandos funcionan desde ambos lados.
- Los remates están detrás de un interruptor, `SfFinisher.ENABLED`. Ponerlo en `false` los desactiva sin revertir el PR.
- Los remates en línea están excluidos a propósito: la cinemática no se sincroniza por red.
- El patrón de la jerga se tomó de una foto de referencia de internet. Puede reemplazarse por arte original.
- Corregí un defecto de datos preexistente: los cuadros de TALK de los 18 peleadores tienen el origen en y=128 y deberían estar en y=224. La cinemática del Charro Negro usa TAUNT y una prueba impide volver a usar TALK.

### Estado

- Fusionado en `main`.
- Pruebas unitarias: 19 de 19 aprobadas.
- Pruebas manuales: 7 de 8 casos aprobados. La compatibilidad con otro dispositivo o idioma no se ejecutó.
- Pendientes: TalkBack, y el menú "Otros modos" con texto del sistema al máximo (H-2, preexistente, fuera de alcance).

### Uso de IA y verificación

- Herramienta: Claude (Anthropic), como asistente de código y documentación.
- Verifiqué los datos de este README contra la descripción del PR #151 y el plan de pruebas del repo de QA.
- Las pruebas, capturas y videos son del autor en su dispositivo.

## English

### Identification and sources

- Author: **Brandon Velázquez Beltrán** ([@BrandonVel47](https://github.com/BrandonVel47)).
- Documentation date: **December 10, 2026**.
- [Project record](../README.md).
- PR: [gabrielhuav/PolitecnicoOpenWorld#151](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/151), merged. My commit: `eb65aeaa`.
- QA: [BrandonVel47/Examen1-POW-QA](https://github.com/BrandonVel47/Examen1-POW-QA) (test plan and evidence).

### Technical decisions

- Finishers trigger from `endRound`, only when the round decides the match. Normal rounds are unchanged.
- Range is measured relative to the opponent, so commands work from both sides.
- Finishers sit behind a switch, `SfFinisher.ENABLED`. Setting it to `false` disables them without reverting the PR.
- Online finishers are excluded on purpose: the cinematic is not synced over the network.
- The jerga pattern comes from an internet reference photo. It can be replaced with original art.
- I fixed a pre-existing data defect: TALK frames of the 18 fighters have their origin at y=128 instead of y=224. The Charro Negro cinematic uses TAUNT, and a test prevents TALK from being used again.

### Status

- Merged into `main`.
- Unit tests: 19 of 19 passed.
- Manual tests: 7 of 8 cases passed. Compatibility with another device or language was not run.
- Open items: TalkBack, and the "Other modes" menu with the system font at maximum (H-2, pre-existing, out of scope).

### AI use and verification

- Tool: Claude (Anthropic), as a code and documentation assistant.
- I verified this document's data against the PR #151 description and the QA repository test plan.
- Tests, screenshots and videos were produced by the author on his device.
