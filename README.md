# Tic Tac Toe Game

A complete Tic Tac Toe implementation with two playable versions: Command-line and Web-based. Both versions feature an unbeatable AI opponent using the minimax algorithm.

## Features

- **Two Game Modes:**
  - Command-line Python version for terminal play
  - Interactive HTML/JavaScript web version for browser play
- **Intelligent AI:** Uses minimax algorithm for optimal play
- **User-friendly:** Clear instructions and intuitive interface
- **Responsive Design:** Web version works on desktop and mobile devices

## How to Play

### Web Version (Recommended for ease of use)

1. Open `index.html` in your web browser
2. Click on any empty cell to make your move (you are X)
3. The AI will automatically respond with its move (O)
4. First player to get 3 in a row (horizontal, vertical, or diagonal) wins
5. Click "New Game" to play again

### Command-line Version

1. Install Python (3.6+)
2. Open terminal/command prompt and navigate to the game folder:
   ```
   cd "path\to\tic tac toe game"
   ```
3. Run the game:
   ```
   python tic_tac_toe.py
   ```
4. Follow the on-screen instructions:
   - The board positions are numbered 0-8
   - Enter the position number (0-8) where you want to place your X
   - The AI will automatically place its O

## Game Rules

- Players take turns placing their symbol (X or O) on empty cells
- The first player to place three of their symbols in a horizontal, vertical, or diagonal line wins
- If all 9 cells are filled and no one has won, the game is a draw
- The AI is unbeatable - it plays optimally every turn

## Position Guide (Command-line)

```
 0 | 1 | 2
-----------
 3 | 4 | 5
-----------
 6 | 7 | 8
```

## AI Algorithm

The AI uses the **Minimax algorithm** with the following strategy:
- Evaluates all possible future game states
- Chooses the move that maximizes its chances of winning (or minimizes losses)
- Guarantees the best possible play in every situation

## Files

- `index.html` - Interactive web-based game
- `tic_tac_toe.py` - Command-line game (Python)
- `README.md` - This file

## Requirements

- **For Web Version:** Any modern web browser (Chrome, Firefox, Safari, Edge, etc.)
- **For Python Version:** Python 3.6 or higher

## Enjoy!

Whether you're playing in your browser or the command line, challenge yourself against the unbeatable AI!
# Tic-Tac-Toe
