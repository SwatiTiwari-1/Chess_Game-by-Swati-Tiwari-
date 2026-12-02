# ♟️ Arcane Chess – A 3D Interactive Chess Game

**Arcane Chess** is a browser-based 3D chess game built with HTML, CSS, and JavaScript. It features a Gothic Cathedral-inspired theme, interactive 3D chess pieces, animated moves, and a basic AI opponent.

Players can choose to play against the AI or enjoy a two-player game on the same device. The project combines traditional chess gameplay with 3D graphics and interactive visual effects.

## ✨ Features

- **3D Chessboard:** Interactive chessboard and pieces rendered using Three.js.
- **Two Game Modes:** Play against a basic AI opponent or another player.
- **Legal Move Highlighting:** Displays possible moves when a chess piece is selected.
- **AI Opponent:** Uses board evaluation and piece values to select moves.
- **Animated Gameplay:** Includes animated piece movements and capture effects.
- **Camera Controls:** Switch between different camera views, including top, white-side, black-side, and cinematic views.
- **Move History:** Displays the moves made during the game.
- **Undo and Reset:** Undo moves or start a new game.
- **Pawn Promotion:** Allows a pawn to be promoted when it reaches the opposite end of the board.
- **Sound Effects:** Includes sound effects that can be switched on or off.
- **Game Status:** Displays check, checkmate, and draw-related game states.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the application |
| CSS3 | Styling and layout |
| JavaScript | Game logic and interactivity |
| Three.js | 3D graphics and rendering |
| Chess.js | Chess rules, legal moves, and game state management |
| OrbitControls | Camera rotation and navigation |
| Tone.js | Sound effects |
| Tailwind CSS | Additional styling utilities |

## 🤖 How the AI Works

The AI opponent uses a basic evaluation-based approach to choose its moves.

1. It gets the list of legal moves available to it.
2. It temporarily makes each possible move.
3. It evaluates the resulting board using chess piece values.
4. It gives additional preference to captures and moves that put the opponent in check.
5. It selects a move with a higher evaluation score.

The AI also includes a small random factor to add variation to its moves. It is a basic heuristic-based opponent and does not use advanced search algorithms such as Minimax.

## 🚀 Getting Started

You do not need to install any additional software or set up a backend to run this project.

### Prerequisites

- A modern web browser such as Google Chrome, Microsoft Edge, or Firefox.
- An active internet connection to load the external libraries and resources.

## 🎮 Game Modes

- **Play vs AI:** Play as White against the computer-controlled Black opponent.
- **Two Player Mode:** Two players can play on the same device by taking turns.

## 🔮 Future Improvements

- Implement a stronger AI using Minimax and Alpha-Beta Pruning.
- Add difficulty levels for the AI opponent.
- Introduce online multiplayer functionality.
- Add player profiles and game statistics.
- Improve responsiveness and optimize performance across devices.

## 📌 Project Information

- **Project Name:** Arcane Chess
- **Project Type:** Web Development / 3D Interactive Game
- **Platform:** Web Browser
- **Frontend:** HTML, CSS, JavaScript
- **3D Rendering:** Three.js

---

*Arcane Chess brings the traditional game of chess into a 3D Gothic Cathedral-inspired environment with interactive gameplay and visual effects.*
