# README for IAS — POW, aportación académica

## Español

### Identificación y fuentes

- Responsable: **Sanchez Valadez Zyanya Maxi**.
- Corte documental: **10 de diciembre de 2026**.
- [Ficha del proyecto y evidencia](../README.md).
- Revisión entregada: [6bae56746c9585d266b29dc4fbf5ba8869cc0dcc](https://github.com/gabrielhuav/PolitecnicoOpenWorld/tree/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc).
- [Índice README for IAS original](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/00_INDEX.md).
- [Arquitectura](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/01_ARCHITECTURE.md) y [otras funciones](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/07_OTHER_FEATURES.md).
- [Convenciones](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/09_CONVENTIONS_GOTCHAS.md) y [migración KMP](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/PLAN_MIGRACION_KMP.md).

### Decisiones de la aportación

En la galería inicial reutilicé imágenes locales del juego e incorporé categorías, carga de imágenes y navegación en Android. En mi segunda aportación la unifiqué con Coleccionables y trasladé el catálogo, la pantalla y el visor al módulo compartido KMP. Los cargadores específicos de Android e iOS mantienen la separación por plataforma. El visor utiliza imágenes originales, muestreo y límites de desplazamiento para gestionar ampliación y memoria.

Conservé los créditos del arte y los datos de progreso y desbloqueos. La entrega no incluye una copia del código, de los servicios ni de los recursos originales; enlaza los PR y el commit de integración. Las capturas previas de 22 peleadores se distinguen del catálogo final documentado de 23.

### Uso de inteligencia artificial y revisión humana

Para preparar este portafolio utilicé **ChatGPT/Codex** como apoyo para localizar y contrastar commits, PR, revisiones, configuración, CI y evidencia, y para redactar la ficha bilingüe. Los datos se contrastaron con el repositorio de origen y el fork académico. No ejecuté una nueva compilación ni generé evidencia nueva de uso de la app al preparar esta documentación.

Las revisiones de Angel Orozco, Angel Tellez y Gabriel Hurtado Avilés se enlazan desde los PR de origen. Los resultados de 492 pruebas y compilación iOS se atribuyen al registro del PR #184; el estado exitoso de las dos ejecuciones CI se consultó por separado. La compilación iOS no equivale a una comprobación manual de interfaz.


## English

### Identification and sources

- Author: **Sanchez Valadez Zyanya Maxi**.
- Documentation date: **December 10, 2026**.
- [My project portfolio and evidence](../README.md).
- Submitted revision: [6bae56746c9585d266b29dc4fbf5ba8869cc0dcc](https://github.com/gabrielhuav/PolitecnicoOpenWorld/tree/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc).
- [Original README for IAS index](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/00_INDEX.md).
- [Architecture](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/01_ARCHITECTURE.md) and [other features](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/07_OTHER_FEATURES.md).
- [Conventions](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/09_CONVENTIONS_GOTCHAS.md) and [KMP migration](https://github.com/gabrielhuav/PolitecnicoOpenWorld/blob/6bae56746c9585d266b29dc4fbf5ba8869cc0dcc/PolitecnicoOpenWorld/README%20for%20IAS/PLAN_MIGRACION_KMP.md).

### Decisions behind my contribution

For the initial gallery, I reused the game's local images and added categories, image loading and Android navigation. In my second contribution, I unified the gallery with Collectibles and moved the catalog, screen and viewer into the shared KMP module. Android and iOS image loaders keep platform-specific work separate. The viewer uses original images, sampling and pan bounds to manage zoom and memory use.

I preserved artwork credits and existing progress and unlock data. I link the PRs and merge commit instead of copying the original code, services or resources into this submission. I distinguish the earlier screenshots showing 22 fighters from the final documented catalog of 23.

### AI assistance and human review

I used **ChatGPT/Codex** to help locate and cross-check commits, PRs, reviews, configuration, CI and evidence, and to draft and translate this portfolio. The information was checked against the original repository and the academic fork. I did not run a new build or create new app-use evidence while preparing this documentation.

The original PRs contain the reviews by Angel Orozco, Angel Tellez and Gabriel Hurtado Avilés. I attribute the 492-test result and iOS compilation to the PR #184 record; the successful status of the two CI runs was checked separately. The iOS compilation does not establish a manual UI test.

