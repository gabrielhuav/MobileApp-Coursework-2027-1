# Five Nights at ESCOM — General Tecla en la noche 1 y noche 2

**Proyecto de equipo:** [gabrielhuav/Five-Nights-at-ESCOM](https://github.com/gabrielhuav/Five-Nights-at-ESCOM) · GameMaker (GML) con exportación a Android

**Rama de trabajo:** `feature/general-tecla`

**PR:** [gabrielhuav/Five-Nights-at-ESCOM #15 — Feature/general tecla](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/pull/15) · fusionado el 08/12/2026 por @gabrielhuav

**Commit entregado (merge):** [`fee60d7`](https://github.com/gabrielhuav/Five-Nights-at-ESCOM/commit/fee60d72ef66ac0af61ed5be1d2658de496251a0)

## Español

### Propósito

El PR #15 agrega **General Tecla** a las noches 1 y 2 del juego. Incluye un mecanismo de cuerda de caja de música, un indicador de advertencia, sonidos, un screamer y la pantalla de Game Over. También corrige el láser de una puerta, los sonidos de la noche 2 y la transición hacia Intruso.

### Cambios principales

- **General Tecla en las noches 1 y 2:** mecanismo de cuerda de caja de música, indicador de advertencia, sonidos, screamer y pantalla de Game Over.
- **Cámara 17:** se ajusta junto con la mecánica de General Tecla.
- **Configuración de audio:** los nuevos sonidos se registran en los ajustes de volumen.
- **Láser de la puerta:** se corrige el error del láser.
- **Noche 2 e Intruso:** se corrigen las pantallas y la transición entre noches.
- **Continuar:** al borrar el progreso, la etiqueta vuelve a "(Noche 1)".
- **Proyecto:** se alinea con GameMaker LTS 2026 (solo cambia `IDEVersion`).

### Commits realizados

1. `c7c7db6` — fix(night-2): pantallas y transición de sonido corregidas.
2. `1c7751e` — fix(laser): corrección del láser.
3. `19816f5` — feat(general-tecla): animatrónico de la caja de música.

### Tecnología y plataformas

- **Motor:** GameMaker, con código GML.
- **Probado en:** Samsung Galaxy S23 Ultra (Android 14) y Windows 11.

### Cómo compilar y ejecutar

1. Instalar GameMaker (versión indicada en el proyecto) e iniciar sesión.
2. Clonar el repositorio y cambiar al commit entregado:

   ```bash
   git clone https://github.com/gabrielhuav/Five-Nights-at-ESCOM.git
   cd Five-Nights-at-ESCOM
   git checkout fee60d72ef66ac0af61ed5be1d2658de496251a0
   ```

3. Abrir `Five Nights at ESCOM.yyp`. Si GameMaker ofrece convertir el proyecto, cancelar.
4. Ejecutar la noche 1 y probar General Tecla: cuerda de la caja de música, advertencia, screamer y Game Over.
5. Probar la transición: ganar la noche 1, usar **Continuar** y entrar a la noche 2 con Intruso.

### Pruebas y límites

- El PR fue aprobado por @gabrielhuav con el comentario "QA Complete" el 08/12/2026.

| # | Caso | Esperado | Resultado |
|---|---|---|---|
| 1 | Noche 1 y 2: General Tecla | Cuerda de caja de música, advertencia, screamer y Game Over | Aprobado |
| 2 | Noche 1 → Noche 2: transición | Pantallas y sonidos correctos | Aprobado |

### Créditos

- **Juego original:** Carlos Adrián Hernández Torres ([CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM)).
- **Fork del curso y revisión:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).
- **Autor del PR #15:** Jonathan Chávez Romero ([@jony-cr26](https://github.com/jony-cr26)).
- *Five Nights at Freddy's* es marca de Scott Cawthon. Este es un fangame no oficial, sin fines de lucro y con fines educativos.

### Origen

- Cadena de repositorios: [proyecto original](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM) → [fork del curso](https://github.com/gabrielhuav/Five-Nights-at-ESCOM).
- El proyecto base no tiene licencia; se usa solo con fines académicos.

## English

### Purpose

PR #15 adds **General Tecla** to Nights 1 and 2 of the game. It includes a music box winding mechanism, a warning indicator, sounds, a jumpscare and the Game Over screen. It also fixes a door laser bug, the Night 2 sounds, and the transition to Intruso.

### Main changes

- **General Tecla in Nights 1 and 2:** music box winding mechanism, warning indicator, sounds, jumpscare and Game Over screen.
- **Camera 17:** adjusted together with the General Tecla mechanic.
- **Audio settings:** the new sounds are registered in the volume settings.
- **Door laser:** the laser bug is fixed.
- **Night 2 and Intruso:** the screens and the transition between nights are fixed.
- **Continue:** when progress is deleted, the label goes back to "(Noche 1)".
- **Project:** aligned with GameMaker LTS 2026 (only `IDEVersion` changed).

### Commits made

1. `c7c7db6` — fix(night-2): corrected screens and sound transition.
2. `1c7751e` — fix(laser): laser fix.
3. `19816f5` — feat(general-tecla): music box animatronic.

### Technology and platforms

- **Engine:** GameMaker, with GML code.
- **Tested on:** Samsung Galaxy S23 Ultra (Android 14) and Windows 11.

### How to build and run

1. Install GameMaker (the version indicated in the project) and sign in.
2. Clone the repository and switch to the delivered commit:

   ```bash
   git clone https://github.com/gabrielhuav/Five-Nights-at-ESCOM.git
   cd Five-Nights-at-ESCOM
   git checkout fee60d72ef66ac0af61ed5be1d2658de496251a0
   ```

3. Open `Five Nights at ESCOM.yyp`. If GameMaker offers to convert the project, cancel.
4. Run night 1 and test General Tecla: music box winding, warning, jumpscare and Game Over.
5. Test the transition: win night 1, press **Continue** and enter night 2 with Intruso.

### Tests and limits

- The PR was approved by @gabrielhuav with the comment "QA Complete" on 08/12/2026.

| # | Case | Expected | Result |
|---|---|---|---|
| 1 | Night 1 and 2: General Tecla | Music box winding, warning, jumpscare and Game Over | Passed |
| 2 | Night 1 → Night 2: transition | Correct screens and sounds | Passed |

### Credits

- **Original game:** Carlos Adrián Hernández Torres ([CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM)).
- **Course fork and review:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).
- **PR #15 author:** Jonathan Chávez Romero ([@jony-cr26](https://github.com/jony-cr26)).
- *Five Nights at Freddy's* is a trademark of Scott Cawthon. This is an unofficial, non-profit, educational fangame.

### Origin

- Repository chain: [original project](https://github.com/CarlosAdrianHernandezTorres/Five-Nights-at-ESCOM) → [course fork](https://github.com/gabrielhuav/Five-Nights-at-ESCOM).
- The base project has no license; it is used only for academic purposes.

## Evidencias / Evidence

| Archivo | Qué se comprueba / What it shows |
|---|---|
| ![Dar cuerda a la caja de música](docs/general-tecla-music-box.gif) | **ES:** La caja de música se recarga. **EN:** The music box is wound up. |
| ![Advertencia de agotamiento a la cuerda de música](docs/general-tecla-warning.gif) | **ES:** Sale una señal de advertencia de que la caja de música se esta agotando. **EN:** A warning signal appears indicating the music box is running low. |
| ![Jupscare del General Tecla](docs/general-tecla-jumpscare.gif) | **ES:** Jumpscare del General Tecla. **EN:** The General Tecla's jumpscare. |
| ![Game Over del General Tecla](docs/general-tecla-game-over.jpg) | **ES:** Pantalla "GENERAL TECLA TE HA EXTRANGULADO". **EN:** The "GENERAL TECLA TE HA EXTRANGULADO" Game Over screen. |