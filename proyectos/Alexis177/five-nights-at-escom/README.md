# Five Nights at ESCOM

## Español

**Propósito.** Juego de supervivencia del curso. En la Noche 4, el jugador alterna entre la oficina, las cámaras y la vista trasera para dar cuerda a la caja de General Tecla mientras se defiende de los demás enemigos.

**Tecnología y plataformas.** GameMaker LTS y GML. Probé mi rama en Windows VM, con runtime 2026.0.0.23. El profesor probó posteriormente la integración en Windows VM y en un emulador Android 16. Son pruebas distintas. [Informe de QA de la integración](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/b7c56ef74d62b95d58c6e64ee1471a07d4cc5cea/docs/qa/pr-14-noche4.md).

**Compilar y ejecutar.** Clona el [repositorio del juego](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) y selecciona el [commit integrado `b7c56ef`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/b7c56ef74d62b95d58c6e64ee1471a07d4cc5cea). Abre `Five Nights at ESCOM.yyp` en GameMaker LTS. Para reproducir la prueba de la integración en Windows se utilizó IDE 2026.1.1.34, runtime 2026.1.1.30 y destino Windows VM. Ejecuta con **Run** y selecciona **Noche 4 → Comenzar turno → Voltear atrás**. Mantén presionado el botón para dar cuerda. Para comprobar la derrota, deja que la carga llegue a cero. Al frente, abre el monitor y selecciona **CAM 01** al inicio para localizar al Intruso.

**Aportación.** En el [PR #2](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/2) trabajé en el apagón por falta de batería, el atajo de victoria y su integración con el trabajo de otros equipos. La pausa de ese PR fue aportada por Luis Ángel Agustín Fuentes. En el [PR #14](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/14) implementé la entrada de Noche 4, la tarjeta inicial, la vista trasera, la caja musical y su descarga progresiva, General Tecla, el susto y la alucinación **TE VEO** con el atajo de prueba. Mi rama entregada quedó en [`560cbdc`](https://github.com/Alexis177/Five-Nights-at-ESCOM/commit/560cbdc8cc5e83fc2f596710761b477131e357a1). El PR original se cerró y el profesor incorporó el trabajo mediante el [PR #20](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/20), donde conservó mis commits y adaptó la integración con los demás cambios.

**Pruebas y límites.** En Windows se comprobó el acceso desde el menú, el Intruso en la CAM 01 y la secuencia de emergencia, susto y derrota. También confirmé que el atajo F8 activaba el efecto en mi compilación. En la integración, el atajo se habilita solo para QA con `#macro ALUCINACION_PRUEBA true` en `obj_CajaMusical/Create_0.gml`. La alucinación aparece al frente con el monitor cerrado. El informe de integración documenta las limitaciones de Android y la prueba de victoria. Puedes ejecutar `python tools/validate_project.py` para verificar la integridad del proyecto.

**Créditos e IA.** Juego original de Carlos Adrián Hernández Torres. Integración del curso a cargo de Gabriel Hurtado Avilés. Prismoso y el Intruso provienen del trabajo previo en el juego. La implementación y documentación recibieron apoyo de Codex. Los tres retratos de la Noche 4 se recortaron de fotografías proporcionadas para el proyecto con OpenAI ImageGen. Los tres sonidos de la Noche 4 se sintetizaron con scripts de Python. Consulta los [créditos del juego](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/b7c56ef74d62b95d58c6e64ee1471a07d4cc5cea/docs/LICENCIAS.md) para las condiciones de los recursos compartidos.

## English

Five Nights at ESCOM is a GameMaker survival game. Night 4 asks the player to switch between the office, the camera monitor and the rear view to keep General Tecla’s music box wound while surviving the other enemies.

I contributed the blackout and victory shortcut in [PR #2](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/2) and implemented Night 4 in [PR #14](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/14), including the menu entry, opening note, music box, jumpscare, and brief **TE VEO** hallucination. My submitted head was [`560cbdc`](https://github.com/Alexis177/Five-Nights-at-ESCOM/commit/560cbdc8cc5e83fc2f596710761b477131e357a1). The instructor integrated my commits and follow-up fixes in [PR #20](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/20). The original game is by Carlos Adrián Hernández Torres. Existing enemies and the pause menu belong to earlier team contributions.

To run the integrated version, check out [`b7c56ef`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/b7c56ef74d62b95d58c6e64ee1471a07d4cc5cea), open `Five Nights at ESCOM.yyp` in GameMaker LTS, select **Windows VM**, and press **Run**. Select **Noche 4 → Comenzar turno → Voltear atrás**. Hold the wind button to recharge the box or let it drain to see the defeat sequence. The Windows QA shortcut F8 requires the QA macro in the integrated build. Local evidence below is from Windows. The [integration QA report](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/blob/b7c56ef74d62b95d58c6e64ee1471a07d4cc5cea/docs/qa/pr-14-noche4.md) separately records the instructor’s Windows and Android emulator runs. Codex assisted with code and documentation, OpenAI ImageGen with the photo cutouts, and local Python scripts synthesized the new sounds.

## Evidencias / Evidence

[Video de evidencias de Noche 4 / Night 4 evidence reel](docs/noche-4-evidencia.mp4) · 25 s · Secuencia de capturas tomadas en Windows / Sequence of Windows screenshots.

Las capturas 01–07 son de partidas reales en Windows en `3a3c7e3`. Para la versión de la alucinación de 0.2 s, consulta la [prueba de F8 en la rama entregada](https://github.com/Alexis177/Five-Nights-at-ESCOM/blob/560cbdc8cc5e83fc2f596710761b477131e357a1/docs/evidencias/noche4/README.md).

| Captura / Screenshot | Qué se comprueba / What it shows |
| --- | --- |
| [01 · Menú / Main menu](docs/img/01-menu.jpg) | Noche 4 tiene su propia entrada. |
| [02 · Tarjeta / Opening note](docs/img/02-tarjeta.jpg) | La tarjeta indica que hay que voltear y dar cuerda. |
| [03 · CAM 01](docs/img/03-intruso-cam01.jpg) | El Intruso está activo durante la Noche 4. |
| [04 · Caja / Music box](docs/img/04-caja-musical.jpg) | La vista trasera muestra la carga y el botón para dar cuerda. |
| [05 · Carga baja / Low charge](docs/img/05-general-tecla-carga-baja.jpg) | General Tecla empieza a salir con carga baja. |
| [06 · Screamer / Jumpscare](docs/img/06-screamer.jpg) | Al agotarse la cuerda se activa el susto. |
| [07 · Game Over](docs/img/07-game-over.jpg) | La derrota identifica a General Tecla como la causa. |

![General Tecla se asoma con la caja al 10 por ciento](docs/img/05-general-tecla-carga-baja.jpg)

![Pantalla de Game Over de General Tecla](docs/img/07-game-over.jpg)
