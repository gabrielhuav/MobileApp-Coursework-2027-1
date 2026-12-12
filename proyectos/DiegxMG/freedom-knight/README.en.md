# Freedom Knight — Sprint Mechanic, Blue Speed Potion, and Systems Integration

**Original Project:** [gabrielhuav/Freedom-Knight](https://github.com/gabrielhuav/Freedom-Knight) · Godot Engine 4.6.3  
**My Fork:** [DiegxMG/Freedom-Knight](https://github.com/DiegxMG/Freedom-Knight)  
**Contribution:** Individual — Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG))  
**Pull Requests Merged Upstream:** [#2](https://github.com/gabrielhuav/Freedom-Knight/pull/2) · [#3](https://github.com/gabrielhuav/Freedom-Knight/pull/3)  
**Language:** English · [Leer en Español](README.md)

---

## Purpose

Documentation of my individual contributions developed and integrated into the official **Freedom Knight** repository (`gabrielhuav/Freedom-Knight`) during the 2027-1 semester. The complete source code is hosted in the official course repository; this folder documents my verifiable contributions, their traceability, and functional evidence.

---

## My Verifiable Contributions

### Pull Requests Merged into `gabrielhuav/Freedom-Knight`

| Official PR | Source Branch | Merge Commit (SHA) | Title / Integrated Scope | Status |
|---|---|---|---|---|
| **[#2](https://github.com/gabrielhuav/Freedom-Knight/pull/2)** | `DiegxMG:feature/mejoras-movilidad` | `88288ba` (head `df47fb3`) | `feat: add sprint, Shadow Guardian and equipment inventory for Godot 4.6.3` (`+1,233` / `-14`, 27 files) | Approved and merged (`2/2`) |
| **[#3](https://github.com/gabrielhuav/Freedom-Knight/pull/3)** | `DiegxMG:feature/pocion-velocidad` | `b67fd75` (head `c59ea30`) | `feat: synchronize speed potions and consolidate repository approval rules` (`+234` / `-5`, 12 files) | Approved and merged (`2/2`) |

### Contribution Traceability in My Fork (`DiegxMG/Freedom-Knight`)

- **Double-tap Sprint:** Issue `#5` and PR `#6` (commit `c63332a` in my fork), subsequently integrated along with the Shadow Guardian and equipment inventory in official **PR #2**.
- **Blue Speed Potion:** Issue `#7` and PR `#8` in my fork, refined and synchronized for multiplayer in official **PR #3**.

---

## Technical Implementation Details

### 1. Double-tap Sprint Mechanic (PR #2)

- Implemented in `caballero.gd` using a `300 ms` detection window when releasing and pressing the movement control again, applying a dynamic speed multiplier (`1.5x`).
- Sprint automatically stops when the movement control is fully released, when attacking, or when defending. A new double press is required to activate it again.
- Integrated alongside the Shadow Guardian fixes (animations, second phase, Arcade/Boss Rush encounters), the 12-slot equipment inventory, and the CI workflow in Godot 4.6.3.

### 2. Blue Speed Potion and Multiplayer Synchronization (PR #3)

- Implementation of the collectible blue speed potion (`PocionDeVelocidad.tscn` / `pocion_de_velocidad.gd`), with automatic spawning in the scene and speed priority (`2.2x`) over the base sprint.
- **Host Authority and ENet Synchronization:** The host validates ownership, distance, alive status, and active effects before consuming and despawning the potion; a persistent RPC in `NetworkManager` applies the speed increase only to the local owning player.
- The effect timer belongs to the player, respects single-player pause, prevents duplicate stacking, and returns to the base sprint/speed when it expires.
- Consolidation of repository rules (`AGENTS.md`, `CONTRIBUTING.md`, `CODEOWNERS`).

---

## Technology and Validation

- **Engine and Language:** Godot Engine 4.6.3 (GDScript) and local ENet networking.
- **Automated Validation (CI):**
  - Successful GitHub Actions runs on Ubuntu 24.04 with Godot 4.6.3 (clean import, validation of 67 scripts/scenes, main scene startup, `actionlint`, and `git diff --check`).
- **Functional Testing:**
  - **PR #2:** Passed **54 local behavior checks** and visual verification confirmed before auxiliary file cleanup.
  - **PR #3:** Passed **17 local behavior checks** (6 in single-player mode and 11 between two Godot processes connected through ENet, validating synchronization, duplicate rejection, despawning, and expiration).
- **Limitations:** ENet multiplayer tests were performed between two processes on the same PC; physical testing on separate Android devices and AAB generation/signing remained pending for the publishing phase.

---

## How to Build and Run

1. Clone the official course repository:

   ```bash
   git clone https://github.com/gabrielhuav/Freedom-Knight.git
   ```

2. Open **Godot Engine 4.6.3**, click **Import**, and select `project.godot`.
3. Run the game (**F5**) to test double-tap sprinting, collect the blue speed potion (multiplier `2.2x`), open the equipment inventory, and face the **Shadow Guardian** boss.

---

## Credits

- **Base Project, Integration, and Review:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)).
- **Documented Contributions:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG)).

---

## Evidence

Videos demonstrating the implemented mechanics are located inside the `docs/` folder of this submission.

### Blue Speed Potion Videos (PR #3)

| **Evidence** | **File** | **Description** |
|---|---|---|
| **Potion Collection** | `docs/pocionVelocidad` | Shows the blue speed potion available in the environment and its collection by the player. |
| **Speed After** | `docs/VelocidadDespues` | Shows the character's movement after activating the speed increase. |
| **Speed Before** | `docs/VelocidadAntes` | Shows the character's movement before activating the potion. |

### Visual Comparison

The evidence allows a comparison of the character's movement before and after using the blue potion, as well as showing the collectible item within the environment.

**Related Pull Requests:**

- [PR #2 — Sprint, Shadow Guardian and Equipment Inventory](https://github.com/gabrielhuav/Freedom-Knight/pull/2)
- [PR #3 — Speed Potions and Multiplayer Synchronization](https://github.com/gabrielhuav/Freedom-Knight/pull/3)