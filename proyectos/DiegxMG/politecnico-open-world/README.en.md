# Politécnico Open World (POW) — Accessible Feedback for Inventory Slot Selection

**Original Project:** [gabrielhuav/PolitecnicoOpenWorld](https://github.com/gabrielhuav/PolitecnicoOpenWorld) · Android / Kotlin Multiplatform  
**Contribution:** Individual — Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG))  
**Merged Pull Request:** [#175 — feat: add accessible inventory slot selection feedback](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) · merged on 05/11/2026 (`cbe0f8a`)  
**Language:** English · [Leer en Español](README.md)

---

## Purpose

In the inventory interface of **Politécnico Open World**, tapping or navigating through unlocked slots did not provide clear visual or semantic feedback indicating which slot was selected. I implemented an animated visual indicator, full accessibility support, and keyboard navigation while preserving existing mission-item restrictions.

The complete source code is hosted in the official course repository; this folder documents my contribution and stores the video evidence.

---

## My Verifiable Contribution

| Element | Details / Link |
|---|---|
| **Pull Request** | [gabrielhuav/PolitecnicoOpenWorld#175](https://github.com/gabrielhuav/PolitecnicoOpenWorld/pull/175) (merged) |
| **Source Branch** | `DiegxMG:feature/inventory-slot-selection` |
| **Merge Commit (SHA)** | `cbe0f8a` (November 5, 2026) |
| **Manual QA Commit (SHA)** | `caae27c3` |
| **Scope of Changes** | 7 files modified (`+214` lines / `-20` lines) |

### Technical Details of the Changes

- **Animated Visual Indicator:** Selected unlocked inventory slots now highlight with an animated green background and border. When another slot is selected, the indicator moves accordingly; when the inventory is closed and reopened, the selection is automatically cleared.
- **Accessibility, Touch, and Keyboard Support (`combinedClickable`):** Support for touch interaction, keyboard navigation, and screen readers was integrated through `combinedClickable`, adding localized labels for each slot and the semantic selection state (`selected`).
- **Locked Slot and Item Discard Handling:** Locked slots remain disabled. Long-pressing an occupied slot selects it and invokes the existing discard handler in the `ViewModel`, respecting mission-item restrictions.
- **Resource Integrity:** Changes were updated with `main` (including version `1.0.0.20` in `303603dc`), and the two original Granadero PNG source files were preserved without modifications.

---

## Technology and Platforms

- **Technology:** Kotlin Multiplatform (KMP), Jetpack Compose, Android.
- **Automated Testing and Static Analysis:**
  - Debug APK build and **415 unit tests passed** (`136` in `app` + `279` in `shared`).
  - Successful quality checks: **Detekt**, Kotlin/Native test naming guard, and `git diff --check`.
  - **3 instrumented tests passed** on a Pixel 9 emulator / Android 16 / API 36 (semantic click changes the selection, a locked slot rejects the tap, and long-press selects/discards the item exactly once).
- **Manual Testing on a Physical Device:** Validated by the author on a **Samsung Galaxy S24+** (Android 16 / API 36.1) in commit `caae27c3`, verifying selection, switching between slots, closing/reopening the inventory, large font support, stability, and absence of regressions.

---

## How to Build and Run

1. Clone the official course repository:

   ```bash
   git clone https://github.com/gabrielhuav/PolitecnicoOpenWorld.git
   ```

2. Open it in **Android Studio** and run the `app` configuration on a physical Android device or emulator.
3. Open the inventory in the game, tap or navigate between different unlocked slots to observe the animated green highlight, try selecting a locked slot, and test long-pressing a discardable item.

---

## Credits

- **Original Project and Direction:** M. en C. Gabriel Hurtado Avilés ([@gabrielhuav](https://github.com/gabrielhuav)) and POW contributors.
- **Contribution Documented Here:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG)).

---

## Video Evidence

The comparative videos showing the inventory before and after implementation are located inside the `docs/` subfolder of this submission:

| **Evidence** | **File** | **Description** |
|---|---|---|
| **Before the Change** | [`docs/invAntes.mp4`](docs/invAntes.mp4) | Previous inventory behavior without visual feedback or semantic state when selecting slots. |
| **After the Change** | [`docs/invDespues.mp4`](docs/invDespues.mp4) | Inventory with animated green highlighting when selecting slots, selection clearing when closing/reopening, and locked slot handling. |