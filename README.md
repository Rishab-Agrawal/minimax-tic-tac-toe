# Tic-Tac-Toe in C

A terminal-based Tic-Tac-Toe game implemented in C, having both multiplayer and single-player vs computer modes with three difficulty levels.

---

## Features

- Implements the **Minimax algorithm** with depth control for difficulty.
- Two-player local multiplayer
- Single-player mode against computer with 3 difficulty levels:
  - Easy – Random moves
  - Medium – 1-step look-ahead using Minimax
  - Hard – Full Minimax search tree

---

## Usage Instructions

1. Compile the code using a C compiler like `gcc`:
   ```bash
   gcc -o tictactoe tictactoe.c
   ```

2. Run the compiled binary:

- On Linux/macOS:
  ```bash
  ./tictactoe
  ```

- On Windows:
  ```bash
  tictactoe.exe
  ```

3. Follow the prompts to:
   - Choose to play against the computer or a friend.
   - Select difficulty level (if applicable).
   - Decide who plays first.
   - Enter your move (1-9) corresponding to this grid layout:

    ```
    -------------------
    |     |     |     |
    |  1  |  2  |  3  |
    |     |     |     |
    -------------------
    |     |     |     |
    |  4  |  5  |  6  |
    |     |     |     |
    -------------------
    |     |     |     |
    |  7  |  8  |  9  |
    |     |     |     |
    -------------------
    ```

---

## Author

Rishab Agrawal

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for more details.
