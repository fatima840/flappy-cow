# 🐮 Flappy Cow — Java Desktop Game

Flappy Cow is a fun 2D desktop arcade game developed in Java using Java Swing. Inspired by the classic Flappy Bird gameplay, the game features a cow character that navigates through obstacles while the player tries to achieve the highest possible score.

## Tech Stack

- **Java** — Core programming language
- **Java Swing** — Graphical User Interface (GUI)
- **Java AWT** — Graphics, drawing, and event handling
- **Java Timer** — Game loop and timed events
- **IntelliJ IDEA** — Development environment

## Features

- Interactive welcome and start screen
- Player name entry
- Cow character with gravity-based movement
- Keyboard-controlled jumping
- Moving obstacles with random positioning
- Collision detection
- Real-time score tracking
- Level progression with increasing difficulty
- High-score tracking during gameplay
- Pause and resume functionality
- Game Over screen
- Restart option

## Controls

| Key | Action |
|---|---|
| SPACE | Make the cow jump |
| P | Pause / Resume the game |
| Mouse Click | Interact with the start screen |

## Requirements

- Java Development Kit (JDK)
- Java Swing and AWT (included in standard Java)
- IntelliJ IDEA or another Java IDE

No third-party Java libraries are required.

## How to Run

1. Clone or download this repository.
2. Open the project in IntelliJ IDEA.
3. Make sure all required game image resources are available in the project's classpath root.
4. Open `Main.java`.
5. Run the `Main` class to start the game.

Alternatively, if the Java source files and image resources are in the same classpath directory, compile and run using:

```bash
javac Main.java CowGame.java
java Main
```

## Project Structure

```text
flappy-cow/
├── CowGame.java
├── Main.java
├── README.md
├── final.iml
└── [Game image resources]
```

## Game Assets

The game uses image resources for:

- Background
- Cow character
- Top and bottom obstacles
- Title screen

The image filenames must match the resource paths referenced in `CowGame.java`.

## Project Status

**Completed Academic Project / Java Desktop Game**

## Author

**Fatima Khan**
