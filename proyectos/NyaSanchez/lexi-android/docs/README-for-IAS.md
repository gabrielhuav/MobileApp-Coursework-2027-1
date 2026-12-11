# README for IAS — Lexi, portafolio académico

## Español

### Identificación y fuentes

- Responsable: **Sanchez Valadez Zyanya Maxi**.
- Corte documental: **10 de diciembre de 2026**.
- [Ficha del proyecto y evidencia](../README.md).
- Código de referencia: [62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7).
- [Guía técnica del equipo](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/GUIA_EQUIPO.md).
- [Auditoría y límites de las pruebas](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md).

### Decisiones técnicas registradas

Utilicé Kotlin y Jetpack Compose para Android y separé el catálogo, las reglas de juego, la presentación y la persistencia. Room almacena partidas terminadas y el identificador de partida evita duplicados al recuperar la interfaz. Implementé la entrada directa en casillas en el PR #10; en la ficha atribuyo las modificaciones posteriores del selector a su autor.

Conservo el código en el repositorio de origen. Los enlaces a SHA identifican una revisión reproducible y permiten distinguir la configuración 0.2.1 (3) de las evidencias históricas de 0.2.0. En la auditoría del PR #19 documenté hallazgos sin implementar correcciones.

### Uso de inteligencia artificial y revisión humana

Utilicé ChatGPT/Codex como apoyo para convertir los requisitos en avances, elaborar código y propuestas de pruebas, revisar resultados y preparar documentación. Los commits, PR, revisiones y comprobaciones manuales permiten seguir el trabajo realizado.

Definí el comportamiento esperado, ejecuté los recorridos manuales registrados en mi Xiaomi, reporté los resultados y realicé mis commits, publicaciones de ramas y solicitudes de revisión. Los otros integrantes revisaron los cambios y realizaron sus aportaciones según el historial. Las decisiones de publicación de Google Play corresponden al responsable indicado en el expediente del equipo.

Para preparar esta ficha, utilicé Codex para consultar el historial local y la API pública de GitHub, verificar autoría y merge de los PR, consultar las revisiones y examinar las imágenes utilizadas. No recompilé, ejecuté nuevas pruebas ni publiqué Lexi al preparar esta documentación.



## English

### Identification and sources

- Author: **Sanchez Valadez Zyanya Maxi**.
- Documentation date: **December 10, 2026**.
- [My project portfolio and evidence](../README.md).
- Source reference: [62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7](https://github.com/NyaSanchez/lexi-android/tree/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7).
- [Team technical guide](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/GUIA_EQUIPO.md).
- [Audit and testing limitations](https://github.com/NyaSanchez/lexi-android/blob/62a895a32a8d1fd2c8c4da78b7161b645dbbc4a7/docs/auditoria-vocabulario-accesibilidad.md).

### Technical decisions I documented

I used Kotlin and Jetpack Compose for the Android implementation and separated the catalog, game rules, presentation and persistence. Room stores completed games, and the game identifier prevents duplicate records when the interface is restored. I introduced direct cell input in PR #10. I credit the later selection-handle changes to their author in the main portfolio.

I keep the code in the original repository and link specific commits so the documented revision can be reproduced. These references distinguish the 0.2.1 (3) configuration from the historical 0.2.0 evidence. In PR #19, I documented audit findings without implementing fixes.

### AI assistance and human review

I used ChatGPT/Codex to help break requirements into development steps, prepare code and proposed tests, review results and write documentation. My commits, PRs, reviews and manual checks provide a record of the work.

I defined the expected behavior, performed the recorded manual walkthroughs on my Xiaomi, reported the results, and handled my commits, pushes and review requests. My teammates reviewed changes and added their own contributions as recorded in the history. The team report identifies the person responsible for Google Play publication decisions.

For this portfolio, I used Codex to consult local history and the public GitHub API, verify PR authorship and merge records, inspect reviews, and examine the images included here. I did not rebuild, rerun tests or publish Lexi while preparing this documentation.
