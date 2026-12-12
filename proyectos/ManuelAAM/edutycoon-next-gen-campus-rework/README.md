# EduTycoon — Optimización 60 FPS, Drag 1:1 y Rework Estilo *Los Sims 3* (`PR #29`)

> 🔗 **Pull Request:** [JulioCesarCaballero/EDU_Tycoon#29](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/29) · **Issue:** [#28](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/28) · **Rama:** `next-gen-campus-rework`

---

## Español

- **Propósito.** Resuelve de raíz la caída severa de FPS y el arrastre lento al hacer zoom out en el mapa isométrico, elimina por completo el fondo negro ampliando el terreno verde y realiza un rework visual inspirado en *Los Sims 3* móvil (edificios más grandes con mipmaps, cercas blancas en lotes comprados, sombras de contacto, cipreses, árboles frondosos, árboles otoñales y arbustos con flores), además de renderizar **pasto en degradado Vice City con textura orgánica** exclusivamente cuando el Easter Egg está activo.
- **Diagnóstico técnico y solución.**
  - *Causa raíz:* `Mapa_General.tmx` tenía **250,000 celdas (500×500)** donde el **98.81%** era pasto plano sobre un tileset de 100 PNGs independientes, obligando a `IsometricTiledMapRenderer` a iterar ~40,000–65,000 tiles/frame en zoom out; además `camera.position.lerp(0.2f)` dependía de los FPS.
  - *Solución:* `OptimizedCampusRenderer` dibuja el terreno en **1 solo draw call** con textura repetible y usa `CampusSpatialIndex` (culling por chunks 2D) para dibujar solo los ~2,977 tiles reales de calles visibles en `SpriteBatch(4096)`. `MapCameraController` aplica **pan 1:1 instantáneo** e inercia `fling` con integral analítica independiente de FPS.
- **Tecnología y plataformas.** Kotlin `2.2.10`, libGDX `1.14.0`, `SpriteBatch(4096)`, mipmaps GPU (`MipMapLinearLinear`). Probado en dispositivo físico Android (API 36) y JUnit 4 (`65/65` pruebas en verde).
- **Cómo compilar y ejecutar.**
  1. Clonar `https://github.com/JulioCesarCaballero/EDU_Tycoon.git` en la rama `next-gen-campus-rework`.
  2. Abrir la carpeta raíz en Android Studio y ejecutar **`android`**, o por CLI:
     ```bash
     ./gradlew :core:test
     ./gradlew assembleDebug
     ```
- **Pruebas y límites.**
  - **Pruebas unitarias (`:core:test`):** `MapCameraControllerTest` (4 pruebas: pan 1:1, consistencia de `fling` 15 FPS vs. 60 FPS, clamping y zoom) y `CampusSpatialIndexTest` (2 pruebas). Total: **65/65 pruebas exitosas**.
  - **Limitaciones:** Conserva intactos los hitboxes originales de `Mapa_General.tmx` (`Logica_Clics` y `Puntos_origen`).
- **Aportación y créditos.**
  - **Autor:** Manuel Alejandro Aragón Martínez ([ManuelAAM](https://github.com/ManuelAAM)) — `OptimizedCampusRenderer.kt`, `CampusSpatialIndex.kt`, `MapCameraController.kt`, sprites en `assets/campus_rework/`, documentación bilingüe (`README.md`, `README_EN.md`, `docs/entrega-3.md`, `docs/pruebas.md`) y pruebas unitarias.
  - **Commits:** `1b30a8c`, `87d65ef`, `506256c`, `75d9117`, `c756da4`, `98f0aaa` · **PR:** [#29](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/29).
- **Origen.** Fork de equipo [JulioCesarCaballero/EDU_Tycoon](https://github.com/JulioCesarCaballero/EDU_Tycoon) (basado en [gabrielhuav/EDU_Tycoon](https://github.com/gabrielhuav/EDU_Tycoon)).
- **Documentación.** [`README_for_IAs`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/README_for_IAs/README.md) · [`docs/entrega-3.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/entrega-3.md) · [`docs/pruebas.md`](https://github.com/JulioCesarCaballero/EDU_Tycoon/blob/next-gen-campus-rework/docs/pruebas.md).

---

## English

- **Purpose.** Eliminates severe zoom-out FPS drops and sluggish panning by replacing brute-force 250,000-cell `IsometricTiledMapRenderer` passes with `OptimizedCampusRenderer` (1 mipmapped repeating grass quad + `CampusSpatialIndex` spatial culling of ~2,977 road tiles + `SpriteBatch(4096)`) and `MapCameraController` (instant 1:1 finger tracking + exact analytical FPS-independent `fling` inertia). Removes the black background void completely, enlarges buildings (`ESCALA = 1.42f`) with GPU mipmaps, adds *The Sims 3* mobile-inspired white picket fences and foliage, and renders Vice City gradient textured grass exclusively during Easter Egg sessions.
- **Verification.** **65/65 JUnit 4 tests passing** (`./gradlew :core:test`) and `./gradlew assembleDebug` Exit 0 in [PR #29](https://github.com/JulioCesarCaballero/EDU_Tycoon/pull/29) (Issue [#28](https://github.com/JulioCesarCaballero/EDU_Tycoon/issues/28)).

---

## Evidencias / Evidence

| Antes (Fondo Negro, Edificios Pequeños y Lag) | Después (Terreno *Sims 3* Continuo, Árboles y 60 FPS) |
| :---: | :---: |
| <img src="docs/img/01_antes_fondo_negro.jpg" width="380" alt="Before black void" /> | <img src="docs/img/02_despues_terreno_sims3.jpg" width="380" alt="After Sims 3 rework" /> |

* **Video demostrativo en YouTube:** [▶ Ver demo de fluidez 60 FPS, rework y menú interactivo](https://youtu.be/EXZPWsRJTgE)
