# Gatos vs. Fantasmas

**Author:** Diego Mendieta González ([@DiegxMG](https://github.com/DiegxMG) / D1EGX 10)  
**Art Collaborator:** Sofía Ortega ([@sofiaortegar01](https://github.com/sofiaortegar01))  
**Technology:** Godot Engine 4 (GDScript) · Android  
**Package Identifier:** `com.d1egx.gatosvsfantasmas`  
**Language:** English · [Leer en Español](README.md)

---

## Purpose

**Gatos vs. Fantasmas** is a 2D mobile action video game in the *Arcade / Bullet Heaven* style, developed in Godot Engine 4 for Android devices.

The player controls a cat protagonist equipped with claw attacks, whose objective is to survive as long as possible against growing waves of ghosts. During the game, the player must defeat enemies, collect experience orbs, and find healing mice to stay alive.

---

## Main Mechanics

- **Claw Combat:** The cat protagonist performs claw attacks against nearby enemies while the player dodges the hordes that appear around the map.
- **Day and Night Cycle:** The game features different phases that modify the appearance and behavior of enemies.
- **Four Types of Ghosts:** Enemies have variants with progressively increasing difficulty, visually identified by the color of their glow:
  - **Green:** Basic level.
  - **Yellow:** Intermediate level.
  - **Blue:** Advanced level.
  - **Red:** Maximum danger level.
- **Progression and Survival:**
  - **Experience Orbs (XP):** Defeated enemies can drop orbs that allow the player to level up and improve their abilities.
  - **Healing Mice:** Collectible items that restore the health of the cat protagonist.
- **Progressive Difficulty:** Waves gradually increase in intensity to provide a constant challenge.
- **Touch Controls:** Interface adapted for mobile devices, with movement controls and a real-time HUD displaying health, level, and score.

---

## Technology and Platforms

| Tool / Resource | Use in the Project |
|---|---|
| Godot Engine 4 | Main 2D engine, physics, collisions, scene management, and Android export. |
| GDScript | Programming of entities, enemy behavior, waves, experience system, and HUD. |
| Android | Target mobile platform for the video game. |
| Google Play Console | Version management, closed testing, and Android package distribution. |

**Tested Platforms:**
- Physical Android devices through the Google Play Console closed testing package.
- Windows through direct execution from the Godot editor.

**Current Limitations:**

- The game has not been tested on iOS devices.

---

## How to Build and Run

### Requirements

- Godot Engine 4.x (version compatible with the `project.godot` file).
- Git (optional, for cloning the repository).
- Godot export templates for generating Android builds.

### Running the Game

1. Clone the repository or navigate to the project folder:

   ```bash
   cd proyectos/DiegxMG/gatos-vs-fantasmas
   ```

2. Open **Godot Engine 4**.
3. Select **Import** and locate the `project.godot` file.
4. Wait for Godot to import the project resources.
5. Press **F5** or use the play button to run the game.

### Exporting for Android

To generate an Android version:

1. Open the project in Godot.
2. Go to **Project → Export**.
3. Select the Android export preset.
4. Configure the export templates and corresponding signing credentials.
5. Generate the APK or AAB file.

> **Note:** Private keys or environment variables are not required to run the game in development mode. To generate a signed distribution build, each developer must configure their own export credentials.

---

## Project Structure

```text
gatos-vs-fantasmas/
├── assets/          # Sprites, fonts, sound effects, and music
├── entities/        # Scenes and scripts for the cat, ghosts, mice, and orbs
├── maps/            # Game environments and maps (day and night)
├── modes/           # Arcade / Bullet Heaven mode logic
├── resources/       # Custom resources and difficulty configurations
├── systems/         # Wave generator, experience system, and controllers
├── ui/              # Menus, main screen, pause, Game Over, and mobile HUD
├── capturas/        # Visual evidence of the game running
├── project.godot    # Main Godot project configuration
├── README.md        # Project documentation in Spanish
└── README.en.md     # Project documentation in English
```

---

## Verifiable Contributions and Credits

### Diego Mendieta González

[@DiegxMG](https://github.com/DiegxMG)

- Overall game design and development.
- Scene architecture and organization in Godot Engine.
- Gameplay mechanics programming in GDScript.
- Implementation of movement and claw attacks.
- Development of enemy behavior and difficulty scaling for the four types of ghosts.
- Implementation of the experience (XP) system and healing items.
- Development of the mobile interface and HUD.
- Android export configuration.
- Version management and closed testing through Google Play Console.

### Sofía Ortega

[@sofiaortegar01](https://github.com/sofiaortegar01)

- Design and integration of sprite animations for the protagonist cat.
- Design and integration of daytime ghost animations.

---

## Evidence

### Screenshots

Screenshots of the game are located in the project's visual documentation folder.

Save the images inside:

```text
docs/img/
```

```text
gatos-vs-fantasmas/
├── docs/
│   └── img/
│       ├── 10-12-26.png
│       ├── 12-10-26.png
│       ├── 26-12-10.png
```