# MineSweeper

Minesweeper in the terminal, written in Python 3 with the standard library only (2020).

![Python 3](https://img.shields.io/badge/Python-3-3776ab) ![no dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)

```text
     a   b   c   d   e   f   g   h
   ---------------------------------
 1 |   |   |   |   |   |   |   |   |
   ---------------------------------
 2 |   |   |   |   |   |   |   |   |
```

## Play

```bash
python MineSweeper/Minesweeper.py
```

| Type | Does |
| --- | --- |
| `a5` | Open column a, row 5 |
| `a5f` | Put or remove a flag |
| `help` | Show the controls again |

The first cell you open is always safe: mines are placed after it. Opening an empty cell clears its neighbours in a flood fill, and the game times each round and offers another when it ends. The board is 8 by 8 by default (`gridsize` and `numberofmines` in `playgame`).
