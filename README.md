# Gomoku (ESC180 Project #2)

A command-line Gomoku game and heuristic AI engine played on an $8 \times 8$ board, built in  Python with no external dependencies. Black (the AI) moves first and picks moves by maximizing a board-evaluation score, while White (the human player) responds via `(y, x)` coordinates.

## How It Works

1. **Board & Sequence Detection (`is_empty`, `is_bounded`, `detect_row`, `detect_rows`)**: Scans horizontal, vertical, and both diagonal directions to count exact-length runs and classify them as `OPEN`, `SEMIOPEN`, or `CLOSED`.
2. **Move Search & Heuristic Scoring (`search_max`, `score`)**: Simulates placing a Black stone on each empty square, evaluates the resulting board with weighted open/semi-open sequence counts (and terminal win/loss sentinels), and restores the board.
3. **Win Detection & Game Loop (`is_win`, `play_gomoku`, `analysis`)**: Checks for exact five-in-a-row victories or draws, prints board diagnostics after turns, and drives the interactive loop.

## Project Structure

- `gomoku.py` - Game loop, board helpers, sequence detectors, AI search.

## Usage

```bash
python gomoku.py
```

Enter row (`y`) and column (`x`) coordinates (`0`-`7` on an $8 \times 8$ board) when prompted for your move.

## Notes & Edge Cases

- **Exact 5-in-a-row rule**: `is_win` rejects longer adjacent runs (e.g., 6+ stones) as wins, matching this implementation's checks.
- **No input validation**: `play_gomoku` casts `input()` straight to `int` and does not guard against out-of-range or occupied coordinates.
- **Search depth**: `search_max` is a 1-ply greedy evaluator, so it can miss multi-move tactics.

## Credits

- Starter code, provided helpers (`print_board`, `score`, `analysis`, `put_seq_on_board`, `play_gomoku`), and assignment spec: Michael Guerzhoy, with tests contributed by Siavash Kazemian (University of Toronto ESC180, Project #2). 