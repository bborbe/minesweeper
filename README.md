# Minesweeper

Classic Minesweeper game implemented in vanilla JavaScript.

**Play online:** https://bborbe.github.io/minesweeper/

## Features

- Three difficulty levels (Easy, Medium, Hard)
- Timer tracking
- Flag placement
- Flood fill reveal for empty cells
- Top 10 leaderboard per difficulty
- First click never hits a mine

## How to Play

Open `index.html` in browser.

### Controls

- **Left click** - Reveal cell
- **Right click** - Place/remove flag
- **Smiley face** - Restart game

## Difficulty Levels

| Level | Grid | Mines |
|-------|------|-------|
| Easy | 9×9 | 10 |
| Medium | 16×16 | 40 |
| Hard | 30×16 | 99 |

## Gameplay

- Reveal all non-mine cells to win
- Numbers show adjacent mine count
- Flag suspected mines with right click
- First click is always safe (mines placed after)

### Number Colors

- 1: Blue
- 2: Green
- 3: Red
- 4: Dark Blue
- 5: Dark Red
- 6: Cyan
- 7: Black
- 8: Gray

## Technical

- Pure JavaScript (no dependencies)
- LocalStorage for leaderboards (per difficulty)
- Click-based (no game loop needed)
- Flood fill algorithm for empty cells
