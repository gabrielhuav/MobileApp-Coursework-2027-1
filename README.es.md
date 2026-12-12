# MobileApp-Coursework-2027-1

<a href="https://github.com/gabrielhuav"><img src="https://avatars.githubusercontent.com/u/71236850?v=4&amp;s=160" width="84" height="84" alt="Foto de perfil de GitHub de Gabriel Hurtado Avilés"></a>

**Curso dirigido por [M. en C. Gabriel Hurtado Avilés](https://github.com/gabrielhuav)** · IPN · ESCOM

[![English](.github/assets/english.svg)](README.md)

Material del curso y portafolio de **Desarrollo de Aplicaciones Móviles Nativas (DAMN)**, semestre **2027-1**.

[Descarga el material del curso · Unidades I–V](material/README.es.md) o consulta el [contexto del curso](README/README.es.md). El portafolio y las entregas de estudiantes se mantienen separados.

[Actividad 5 · Prompt para documentar la publicación en Mac](README/ACTIVIDAD_05_MAC_APP_STORE.md).

La [Actividad 6. Entrega final de proyectos por fork](ACTIVIDAD_06.md) corresponde al grupo **7CV4**. Es independiente de la Actividad 5 de App Store y de la Práctica 10.

## Entrega por fork

1. Haz **Fork** del repositorio desde tu cuenta de GitHub y crea una rama como `entrega/tu-usuario`.
2. Agrega tus proyectos del semestre en `proyectos/tu-usuario/nombre-del-proyecto/`. Usa la [plantilla de README](plantillas/README_PROYECTO.md). Si ya existe un repositorio de origen, enlázalo e indica el commit. Conserva los créditos y las condiciones de licencia de los proyectos compartidos.
3. Abre un pull request de tu fork a `main` de este repositorio. **Escribe el título y la descripción en inglés.** Indica qué entregas, cómo se prueba y dónde está la evidencia. La [guía en español](.github/PULL_REQUEST_GUIDE.es.md) explica los campos sin cambiar el idioma de la entrega.
4. Pega en Classroom la **liga del pull request**. No adjuntes un ZIP ni un informe en Word o PDF.

## Catálogo del semestre

**4 portafolios · 9 proyectos.** Despliega una entrega para ver sus proyectos. La ficha completa de cada uno está en [proyectos](proyectos/), en una carpeta por cuenta de GitHub.

<details>
<summary><b>Chieloni</b> · Freedom Knight · Ritmo Descontrolado</summary>
<br>

| Proyecto | Qué se entrega | Ficha |
|---|---|---|
| Freedom Knight | Prototipo del modo historia en Godot 4 · [PR #11](https://github.com/gabrielhuav/Freedom-Knight/pull/11) | [Ver](proyectos/Chieloni/FreedomKnight/README.md) |
| Ritmo Descontrolado | Juego musical 2D original en Godot 4; el código fuente aún no está publicado | [Ver](proyectos/Chieloni/RitmoDescontrolado/README.md) |

<a href="https://youtu.be/Wf9zA7XW_Wg"><img src="https://i.ytimg.com/vi/Wf9zA7XW_Wg/mqdefault.jpg" width="200" loading="lazy" alt="Video de Freedom Knight"></a>
<a href="https://youtu.be/FkVBnXNqU3s"><img src="https://i.ytimg.com/vi/FkVBnXNqU3s/mqdefault.jpg" width="200" loading="lazy" alt="Video de Ritmo Descontrolado"></a>

</details>

<details>
<summary><b>DiegxMG</b> (Diego Mendieta González) · Gatos vs. Fantasmas · Freedom Knight · POW</summary>
<br>

**Autor:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG) / D1EGX 10) · **Grupo:** 7CV4 (IPN · ESCOM)  
**Repositorio general del semestre:** [DiegxMG/7CV4Moviles-MendietaGonzalezDiego](https://github.com/DiegxMG/7CV4Moviles-MendietaGonzalezDiego)

> Videojuego móvil 2D original estilo *arcade / bullet-heaven* desarrollado desde cero en Godot Engine 4 para Android (con prueba cerrada en Google Play Console), junto con aportaciones integradas de jugabilidad, sincronización multijugador y accesibilidad de interfaz en los proyectos oficiales del curso *Freedom Knight* y *Politécnico Open World*.

### Resumen del portafolio

| Proyecto | Tecnologías | Aportaciones clave y PRs integrados | Documentación |
|---|---|---|---|
| **Gatos vs. Fantasmas** | Godot 4 · GDScript · Android | Videojuego móvil 2D original estilo arcade / bullet-heaven; incluye código fuente, documentación bilingüe y capturas de pantalla | [ES](proyectos/DiegxMG/gatos-vs-fantasmas/README.md) · [EN](proyectos/DiegxMG/gatos-vs-fantasmas/README.en.md) |
| **Freedom Knight** | Godot 4.6.3 · GDScript · ENet | Sprint con doble toque (`1.5x`), poción azul de velocidad (`2.2x`) con sincronización ENet autoritativa por host, Guardián de las Sombras e inventario de equipo · [PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2) · [PR #3](https://github.com/gabrielhuav/Freedom-Knight/pull/3) | [ES](proyectos/DiegxMG/freedom-knight/README.md) · [EN](proyectos/DiegxMG/freedom-knight/README.en.md) |
| **Politécnico Open World** | Kotlin Multiplatform · Compose · Android | Indicador visual verde animado en ranuras de inventario, accesibilidad con `combinedClickable` para teclado/lectores de pantalla y control de ranuras bloqueadas · [PR #175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) | [ES](proyectos/DiegxMG/politecnico-open-world/README.md) · [EN](proyectos/DiegxMG/politecnico-open-world/README.en.md) |

---

### 1. Gatos vs. Fantasmas (Juego original para Android)

- **Propósito y mecánicas:** Videojuego móvil 2D *Arcade / Bullet Heaven* (`com.d1egx.gatosvsfantasmas`) donde un gato protagonista equipado con ataques de garra sobrevive a oleadas crecientes en un ciclo de día y noche frente a cuatro niveles de dificultad de fantasmas codificados por color (**Verde**, **Amarillo**, **Azul**, **Rojo**), recolectando **orbes de experiencia (XP)** y **ratones curativos** mediante controles táctiles y un HUD en tiempo real.
- **Plataformas y pruebas:** Verificado en Windows (editor de Godot 4) y en dispositivos físicos Android mediante la pista de prueba cerrada en Google Play Console.
- **Compilación y ejecución:** Importar `proyectos/DiegxMG/gatos-vs-fantasmas/project.godot` en Godot Engine 4 y presionar `F5`.
- **Créditos:** Diseño del juego, programación en GDScript, interfaz UI/HUD y publicación en Play Console por **Diego Mendieta González** ([@DiegxMG](https://github.com/DiegxMG)); diseño e integración de animaciones de sprites del gato protagonista y fantasmas diurnos por **Sofía Ortega** ([@sofiaortegar01](https://github.com/sofiaortegar01)).

<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/10-12-26.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: captura 1">
<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/12-10-26.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: captura 2">
<img src="proyectos/DiegxMG/gatos-vs-fantasmas/docs/img/26-12-10.png" width="220" loading="lazy" alt="Gatos vs. Fantasmas: captura 3">

---

### 2. Freedom Knight (Jugabilidad y sincronización multijugador en upstream)

- **Sprint con doble toque ([PR #2](https://github.com/gabrielhuav/Freedom-Knight/pull/2), commit `88288ba`):** Implementación de una ventana de reactivación de `300 ms` en `caballero.gd` (multiplicador de velocidad `1.5x`) que se cancela al soltar el control, atacar o defender; integrado junto con las correcciones del Guardián de las Sombras, inventario de equipamiento de 12 ranuras y CI en Godot 4.6.3 (54 comprobaciones de comportamiento locales aprobadas; trazabilidad desde mi fork [DiegxMG/Freedom-Knight](https://github.com/DiegxMG/Freedom-Knight) Issue `#5` / PR `#6`).
- **Poción azul de velocidad y sincronización ENet ([PR #3](https://github.com/gabrielhuav/Freedom-Knight/pull/3), commit `b67fd75`):** Poción azul coleccionable (`2.2x` de velocidad con prioridad sobre el sprint) con validación autoritativa en el host, RPCs persistentes en `NetworkManager`, temporizadores independientes en el jugador que respetan la pausa y bloqueo de acumulación duplicada (17 comprobaciones en un jugador y dos procesos ENet + CI en Ubuntu 24.04 aprobadas; trazabilidad desde Issue `#7` / PR `#8` de mi fork).

**Evidencia en video — Freedom Knight** *(respaldos locales en [`proyectos/DiegxMG/freedom-knight/docs/`](proyectos/DiegxMG/freedom-knight/docs/))*

*Velocidad base — Antes (`VelocidadAntes.mp4`):*

https://github.com/user-attachments/assets/c5faf6b5-377f-441c-a71b-082254f5ffdc

*Sprint con doble toque — Después (`VelocidadDespues.mp4`, PR #2):*

https://github.com/user-attachments/assets/1ec35952-b907-4e05-be10-a37753ed333b

*Poción azul de velocidad (`pocionVelocidad.mp4`, PR #3):*

https://github.com/user-attachments/assets/2efceecb-a104-4906-bef2-f73cdac46cf5

---

### 3. Politécnico Open World / POW (Interfaz accesible de inventario)

- **Aportación ([PR #175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175), commit `cbe0f8a`):** Indicador visual animado con fondo y borde verde para ranuras desbloqueadas seleccionadas (con limpieza automática al cerrar y reabrir), soporte táctil, de teclado y lectores de pantalla mediante `combinedClickable` con etiquetas localizadas y estado semántico `selected`, y manejo de ranuras bloqueadas y descarte respetando objetos de misión (`+214` / `-20` líneas en 7 archivos).
- **Validación:** 415 pruebas unitarias aprobadas (`136` en `app` + `279` en `shared`), análisis estático con Detekt, 3 pruebas instrumentadas aprobadas en Pixel 9 (Android 16 / API 36) y QA manual en dispositivo físico **Samsung Galaxy S24+** (Android 16 / API 36.1, commit `caae27c3`).

**Evidencia en video — Politécnico Open World** *(respaldos locales en [`proyectos/DiegxMG/politecnico-open-world/docs/`](proyectos/DiegxMG/politecnico-open-world/docs/))*

*Selección de inventario — Antes (`invAntes.mp4`):*

https://github.com/user-attachments/assets/1934be96-1d29-45b8-8065-48626429eb1e

*Selección de inventario — Después (`invDespues.mp4`, PR #175):*

https://github.com/user-attachments/assets/17771057-076a-4ba1-a0b7-27d0343727cc

</details>

<details>
<summary><b>Gera120312</b> · Freedom Knight · POW · Torre Pixel</summary>
<br>

| Proyecto | Qué se entrega | Ficha |
|---|---|---|
| Freedom Knight | Modo historia, jefe Guardián de las Sombras e inventario (Godot 4.6.3) · [PR #6](https://github.com/gabrielhuav/Freedom-Knight/pull/6) · [PR #10](https://github.com/gabrielhuav/Freedom-Knight/pull/10) | [Ver](proyectos/Gera120312/freedom-knight/README.md) |
| Politécnico Open World | Corrección del aviso de ataque en el HUD (Android/KMP) · [PR #161](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/161) | [Ver](proyectos/Gera120312/politecnico-open-world/README.md) |
| Torre Pixel | Juego individual en Flutter y Flame, con código fuente | [Ver](proyectos/Gera120312/torre-pixel/README.md) |

<img src="proyectos/Gera120312/freedom-knight/docs/img/historia_08_guardian_sombras.jpg" width="200" loading="lazy" alt="Freedom Knight: Guardián de las Sombras">
<img src="proyectos/Gera120312/politecnico-open-world/docs/img/03_despues_espanol.jpg" width="200" loading="lazy" alt="POW: aviso del HUD corregido">
<img src="proyectos/Gera120312/torre-pixel/docs/img/01_menu.jpg" width="200" loading="lazy" alt="Torre Pixel: menú principal">

</details>

<details>
<summary><b>JulioCesarCaballero</b> · EduTycoon</summary>
<br>

| Proyecto | Qué se entrega | Ficha |
|---|---|---|
| EduTycoon | Ciclo día/noche, eventos de decisión, regla de compra, autoguardado y CI (Kotlin y libGDX); 37 pruebas unitarias · [PR integrado #13](https://github.com/gabrielhuav/EDU_Tycoon/pull/13) | [Ver](proyectos/JulioCesarCaballero/README.md) |

</details>

## Repositorios de cursos y portafolios

| Curso o recurso | Repositorios públicos |
|---|---|
| Desarrollo de Aplicaciones Móviles Nativas (IPN · ESCOM) | [Portafolio 2026-1](https://github.com/gabrielhuav/MobileApp-Coursework-2026-1) |
| Bases de Datos (IPN · ESCOM) | [2026-1](https://github.com/gabrielhuav/DB-Coursework-2026-1), [2026-2](https://github.com/gabrielhuav/DB-Coursework-2026-2) y [2027-1](https://github.com/gabrielhuav/DB-Coursework-2027-1) |
| Teoría Computacional (IPN · ESCOM) | [Portafolio 2027-1](https://github.com/gabrielhuav/TC-Coursework-2027-1-) |

Estos enlaces son referencias. En la Actividad 6 entregas **tus proyectos de DAMN 2027-1**.
