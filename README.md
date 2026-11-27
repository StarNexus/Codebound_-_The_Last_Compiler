# Codebound: The Last Compiler

**Codebound: The Last Compiler** is a 2D pixel-art platformer built with Unity. It combines classic side-scrolling movement and combat with programming-themed challenges, interactive objects, and quiz-based boss encounters.

Explore the level, defeat enemies, interact with objects, and put your problem-solving skills to the test as you make your way toward the final challenge.

## Features

- **2D platforming** – move through the environment, jump across obstacles, and explore the level.
- **Combat** – shoot projectiles to damage enemies.
- **Enemy encounters** – enemies have health, damage handling, and defeat effects.
- **Quiz-based boss fights** – answer questions to reduce a boss's health and progress through encounters.
- **Interactive objects** – discover objects that display contextual information, messages, and tips.
- **Camera behaviour** – camera following and fixed encounter views help frame important gameplay moments.
- **Pixel-art presentation** – 2D sprites, animations, tile assets, and a cave-themed environment.

## Technology

| Technology | Usage |
| --- | --- |
| [Unity 6](https://unity.com/) (6000.0.34f1) | Game engine |
| C# | Gameplay systems and scripting |
| Universal Render Pipeline (URP) 17.0.3 | 2D rendering pipeline |
| Cinemachine 2.10.3 | Camera control |
| TextMesh Pro | In-game text and UI |
| Unity Input System package | Included in project dependencies; some gameplay scripts currently use Unity's legacy Input API |

## Getting Started

### Requirements

- Unity Hub
- Unity Editor **6000.0.34f1**
- A desktop environment supported by Unity

Using the project's specified Unity Editor version is recommended to avoid package or project compatibility issues.

### Open the project

1. Clone the repository:

   ```bash
   git clone https://github.com/StarNexus/Codebound_-_The_Last_Compiler.git
   ```

2. Open **Unity Hub**.
3. Select **Add** (or **Add project from disk**) and choose the cloned `Codebound_-_The_Last_Compiler` folder.
4. Open the project using Unity **6000.0.34f1**.
5. Allow Unity to import the assets and resolve the packages.
6. Open a scene from `Assets/Scenes` or use the configured build scenes.

### Run the game

The project includes these scenes in its Build Settings:

1. `Assets/Scenes/StartMenu.unity`
2. `Assets/Scenes/GameScene.unity`
3. `Assets/Scenes/EndGame.unity`

Open **StartMenu** and press Play in the Unity Editor to start from the menu. You can also open **GameScene** directly for gameplay testing.

## Controls

The following controls are defined in the current gameplay scripts and default Unity horizontal-axis mapping:

| Action | Key |
| --- | --- |
| Move left | `A` / `Left Arrow` |
| Move right | `D` / `Right Arrow` |
| Jump | `Space` |
| Shoot | `F` |
| Submit typed input during the boss-room challenge | `Enter` / `Return` |
| Delete the last typed character | `Backspace` |

Movement uses Unity's horizontal input axis. The exact available bindings may depend on the project's Input Manager configuration.

## Gameplay Overview

### Exploration and movement

The player can move horizontally and jump while grounded. Movement animations respond to the player's movement state, and the character turns to face the direction of travel.

### Combat

Press **F** to fire a projectile from the player's weapon. Enemies can receive damage and are removed when their health reaches zero, with a death effect or animation where configured.

### Quiz encounters

Certain encounters stop normal player movement and present an on-screen question interface. Correct answers can reduce the boss's health. The questions, answers, and boss health values are configured through the Unity Inspector.

### Interactive objects

Some objects display a popup containing a title, description, and optional tip when the player enters their trigger area. These messages can provide context or guidance during gameplay.

## Project Structure

A simplified overview of the main project directories:

```text
Codebound_-_The_Last_Compiler/
├── Assets/
│   ├── Scenes/             # Start menu, gameplay, and ending scenes
│   ├── Settings/           # Rendering and project settings assets
│   ├── Resources/          # Runtime resources
│   ├── TextMesh Pro/       # TextMesh Pro assets
│   ├── Warped Caves/       # Cave environment art, sprites, and animations
│   ├── 2D Pixel Item Pack/ # Pixel-art item assets
│   └── *.cs                # Gameplay scripts
├── Packages/
│   ├── manifest.json       # Unity package dependencies
│   └── packages-lock.json  # Resolved package versions
└── ProjectSettings/        # Unity project and editor configuration
```

Key gameplay scripts include:

| Script | Responsibility |
| --- | --- |
| `PlayerMovement.cs` | Player movement, jumping, facing direction, and movement locking |
| `Weapon.cs` | Projectile firing |
| `Bullet.cs` | Projectile behaviour |
| `Enemy.cs` | Enemy health and defeat behaviour |
| `BossEnemy.cs` | Question-driven boss health and question progression |
| `QuestionUI.cs` | Question interface and player/camera handling |
| `QuizBoss.cs` | Quiz encounter flow and answer checking |
| `BossRoom.cs` | Typed-input boss encounter |
| `LockZoneTrigger.cs` | Starts a quiz encounter and locks the player/camera |
| `PopupScript.cs` | Interactive item popup content |
| `StartMenu.cs` | Start and quit menu actions |
| `EndGameTrigger.cs` | Loads the ending scene when the player reaches the end trigger |

## Configuration

Several gameplay elements are configured directly in the Unity Inspector. When editing scenes or prefabs, check that the required references are assigned, including:

- Player Rigidbody2D, Animator, and movement components.
- Weapon fire point and projectile prefab.
- Enemy health and optional death-effect prefab.
- Boss question and answer data.
- Quiz UI elements, buttons, and text components.
- Camera references and trigger-zone positions.

## Development Notes

This repository contains the Unity project, including its assets, scenes, scripts, package manifest, and project settings. It is intended to be opened and developed through the Unity Editor rather than compiled as a standalone C# application.

The project is a work in progress; individual mechanics and scene setup may evolve.

## Credits

The project uses third-party art and Unity packages included in the repository. Please refer to the relevant asset/package documentation and licenses before redistributing those materials separately.

## License

No license file is currently specified in this repository. Unless a license is added, the project should be treated as **all rights reserved**; do not assume that reuse, modification, or redistribution is permitted.
