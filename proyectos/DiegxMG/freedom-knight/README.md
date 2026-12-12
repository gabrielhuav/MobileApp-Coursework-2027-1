# Freedom Knight — Mecánica de Sprint, Poción Azul de Velocidad e Integración de Sistemas

**Proyecto original:** [gabrielhuav/Freedom-Knight](https://github.com/gabrielhuav/Freedom-Knight) · Godot Engine 4.6.3  
**Mi fork:** [DiegxMG/Freedom-Knight](https://github.com/DiegxMG/Freedom-Knight)  
**Aportación:** Individual — Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG))  
**Pull Requests integrados en upstream:** [#2](https://github.com/gabrielhuav/Freedom-Knight/pull/2) · [#3](https://github.com/gabrielhuav/Freedom-Knight/pull/3)  
**Idioma:** Español · [Read in English](README.en.md)

---

## Propósito

Documentación de mis aportaciones individuales desarrolladas e integradas en el repositorio oficial de **Freedom Knight** (`gabrielhuav/Freedom-Knight`) durante el semestre 2027-1. El código fuente completo reside en el repositorio oficial del curso; esta carpeta registra mis contribuciones verificables, su trazabilidad y evidencia funcional.

---

## Mis aportaciones verificables

### Pull Requests fusionados en `gabrielhuav/Freedom-Knight`

| PR Oficial | Rama de origen | Commit de fusión (SHA) | Título / Alcance integrado | Estado |
|---|---|---|---|---|
| **[#2](https://github.com/gabrielhuav/Freedom-Knight/pull/2)** | `DiegxMG:feature/mejoras-movilidad` | `88288ba` (head `df47fb3`) | `feat: add sprint, Shadow Guardian and equipment inventory for Godot 4.6.3` (`+1,233` / `-14`, 27 archivos) | Aprobado y fusionado (`2/2`) |
| **[#3](https://github.com/gabrielhuav/Freedom-Knight/pull/3)** | `DiegxMG:feature/pocion-velocidad` | `b67fd75` (head `c59ea30`) | `feat: synchronize speed potions and consolidate repository approval rules` (`+234` / `-5`, 12 archivos) | Aprobado y fusionado (`2/2`) |

### Trazabilidad en mi fork (`DiegxMG/Freedom-Knight`)

- **Sprint con doble toque:** Issue `#5` y PR `#6` (commit `c63332a` en mi fork), posteriormente integrado junto con el Guardián de las Sombras y el inventario de equipamiento en el **PR #2** oficial.
- **Poción azul de velocidad:** Issue `#7` y PR `#8` en mi fork, refinado y sincronizado para multijugador en el **PR #3** oficial.

---

## Detalle técnico de las implementaciones

### 1. Mecánica de Sprint con doble toque (PR #2)

- Implementada en `caballero.gd` mediante una ventana de detección de `300 ms` al soltar y volver a accionar el control de movimiento, aplicando un multiplicador dinámico de velocidad (`1.5x`).
- El sprint se detiene automáticamente al soltar por completo el control, atacar o defender, y requiere una nueva pulsación doble para reactivarse.
- Integrado junto con la corrección del Guardián de las Sombras (animaciones, segunda fase, encuentros en Arcade/Boss Rush), la mochila de equipamiento de 12 ranuras y el flujo de CI en Godot 4.6.3.

### 2. Poción Azul de Velocidad y sincronización multijugador (PR #3)

- Implementación de la poción azul coleccionable (`PocionDeVelocidad.tscn` / `pocion_de_velocidad.gd`) con generación automática en escena y prioridad de velocidad (`2.2x`) sobre el sprint base.
- **Autoridad de host y sincronización ENet:** El host valida propiedad, distancia, estado vivo y efectos activos antes de consumir la poción y despawnearla; un RPC persistente en `NetworkManager` aplica el aumento únicamente al jugador propietario local.
- El temporizador del efecto pertenece al jugador, respeta la pausa en un jugador, bloquea acumulaciones duplicadas y regresa al sprint/velocidad base al expirar.
- Consolidación de reglas del repositorio (`AGENTS.md`, `CONTRIBUTING.md`, `CODEOWNERS`).

---

## Tecnología y validación

- **Motor y lenguaje:** Godot Engine 4.6.3 (GDScript) y red local ENet.
- **Validación automatizada (CI):**
  - Ejecuciones de GitHub Actions aprobadas en Ubuntu 24.04 con Godot 4.6.3 (importación limpia, validación de 67 scripts/escenas, arranque de escena principal, `actionlint` y `git diff --check`).
- **Pruebas funcionales:**
  - **PR #2:** Superó **54 comprobaciones de comportamiento locales** y verificación visual confirmada antes de la limpieza de archivos auxiliares.
  - **PR #3:** Superó **17 comprobaciones de comportamiento locales** (6 en modo un jugador y 11 entre dos procesos de Godot conectados por ENet validando sincronización, rechazo de duplicados, despawn y expiración).
- **Limitaciones:** Las pruebas multijugador ENet se ejecutaron entre dos procesos en una misma PC; las pruebas físicas en dispositivos Android separados y la generación/firma de AAB quedaron pendientes para la fase de publicación.

---

## Cómo compilar y ejecutar

1. Clona el repositorio oficial del curso:

   ```bash
   git clone https://github.com/gabrielhuav/Freedom-Knight.git
   ```

2. Abre **Godot Engine 4.6.3**, haz clic en **Importar** y selecciona `project.godot`.
3. Ejecuta el juego (**F5**) para probar el doble toque para hacer *sprint*, recolectar la poción azul de velocidad (multiplicador `2.2x`), abrir el inventario de equipo y enfrentar al jefe **Guardián de las Sombras**.

---

## Créditos

- **Proyecto base, integración y revisión:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).
- **Aportaciones documentadas:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG)).

---

## Evidencias

Los videos de evidencia de las mecánicas implementadas se encuentran dentro de la carpeta `docs/` de esta entrega.

### Videos de la Poción Azul de Velocidad (PR #3)

| **Evidencia** | **Archivo** | **Descripción** |
|---|---|---|
| **Recolección de poción** | `docs/pocionVelocidad` | Muestra la poción azul de velocidad disponible en el escenario y su recolección por el jugador. |
| **Velocidad después** | `docs/VelocidadDespues` | Muestra el comportamiento del personaje después de activar el aumento de velocidad. |
| **Velocidad antes** | `docs/VelocidadAntes` | Muestra el comportamiento y desplazamiento del personaje antes de activar la poción. |

### Comparación visual

Las evidencias permiten comparar el movimiento del personaje antes y después de utilizar la poción azul, así como observar el objeto recolectable dentro del escenario.

**Pull Requests relacionados:**

- [PR #2 — Sprint, Shadow Guardian and Equipment Inventory](https://github.com/gabrielhuav/Freedom-Knight/pull/2)
- [PR #3 — Speed Potions and Multiplayer Synchronization](https://github.com/gabrielhuav/Freedom-Knight/pull/3)