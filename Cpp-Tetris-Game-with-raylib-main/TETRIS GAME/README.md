# Tetris (C++ / raylib)

A classic Tetris implementation in C++ using the raylib game library —
grid, block rotation, scoring, sound effects, and background music.

## Attribution
Built by following an open-source raylib Tetris tutorial project. Credit
to the original tutorial/repo this was based on. This version was built
hands-on to learn game-loop structure, collision handling, and raylib's
API — not written from scratch without reference.

*[Add the specific tutorial/repo link you followed here.]*

## Key features
- Grid-based board with full/partial line clearing and scoring
- All standard tetromino pieces with rotation
- Next-piece preview
- Sound effects (rotate, line clear) and background music
- Game-over detection

## Tech stack
C++, [raylib](https://www.raylib.com/)

## How it works
`main.cpp` runs the game loop (raylib's `InitWindow`/`BeginDrawing` cycle)
at a fixed timestep for block movement (`EventTriggered`), delegating game
state, input handling, and drawing to the `Game` class (`game.h`/`game.cpp`),
which composes `Grid` and `Block` objects.

## Project structure
```
src/            # main.cpp, game/grid/block/colors/position classes
Font/           # Game font
Sounds/         # rotate/clear SFX + music
Makefile
```

## Installation & setup
Requires raylib installed and a C++ compiler (MinGW on Windows, per the
included Makefile).

```bash
git clone https://github.com/Javeriaa367/TETRIS-GAME-.git
cd "TETRIS-GAME-/Cpp-Tetris-Game-with-raylib-main/TETRIS GAME"
make
```

## Usage
Run the built executable. Arrow keys to move/rotate, standard Tetris
controls.

## Future improvements
*[Add your own roadmap — e.g. hold piece, level-based speed increase.]*

## Author
**Javeria** — GitHub: [@Javeriaa367](https://github.com/Javeriaa367)
(built while learning from the referenced tutorial — see Attribution above)
