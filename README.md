# catanatron_c

A fast Settlers of Catan game engine and AI in pure C. Based on [Catanatron](https://github.com/bcollazo/catanatron) by Bryan Collazo.

| | Python ([catanatron](https://github.com/bcollazo/catanatron)) | C (this repo) | Speedup |
|--|---|---|---|
| Random vs Random | 119 games/sec | **20,480 games/sec** | **172x** |
| AB:2 vs AB:2 | 1.15 games/sec | **781 games/sec** | **679x** |
| AB:2 (multi-threaded) | -- | **9,900 games/sec** | -- |
| Binary size | ~50 MB + deps | **66 KB** | 775x smaller |

66KB binary, zero dependencies, 2,813 lines of C.

## Build

```bash
make
```

Requires any C compiler with C99 support. No libraries needed.

## Usage

```bash
# AlphaBeta depth-2 vs itself, 1000 games
./catanatron --players=AB:2,AB:2 --num=1000 --quiet

# AB:2 vs 3 random players
./catanatron --players=AB:2,R,R,R --num=100

# Random vs Random, 10k games
./catanatron --players=R,R --num=10000 --quiet
```

### Player Types

| Code | Player | Description |
|------|--------|-------------|
| `R` | Random | Uniform random over legal actions |
| `AB:N` | AlphaBeta | Alpha-beta pruning at depth N (use 2) |

### Flags

| Flag | Description |
|------|-------------|
| `--players=X,Y,...` | 2-4 players, comma-separated |
| `--num=N` | Number of games |
| `--quiet` | Summary only, no per-game output |

## Performance

### Single-threaded

| Matchup | Games/sec |
|---------|-----------|
| R vs R (2p) | 20,480 |
| AB:2 vs AB:2 (2p) | 781 |
| AB:2 4-player | 282 |

### Multi-threaded (Apple M5 Max, 18 cores)

| Matchup | Games/sec |
|---------|-----------|
| R vs R (2p) | ~275,000 |
| AB:2 vs AB:2 (2p) | ~9,900 |
| AB:2 4-player | ~3,650 |

See [PARALLEL.md](PARALLEL.md) for multi-threaded setup.

## Using as a Library

See [INTEGRATION.md](INTEGRATION.md) for the full API reference. Quick version:

```c
#include "game.h"
#include "search.h"
#include "value.h"

// Setup
RngState rng; rng_init(&rng, 42);
CatanMap map; build_map(&map, MAP_BASE, NPLACE_OFFICIAL_SPIRAL, &rng);
board_init_static_graph(&map);

Color colors[] = {COLOR_RED, COLOR_BLUE};
Game game;
game_init_with_map(&game, &map, 2, colors, 42, 7, false, 10);

// Game loop
Action actions[MAX_ACTIONS];
int n = generate_playable_actions(&game.state, actions, MAX_ACTIONS);

while (game_winning_color(&game) == COLOR_NONE) {
    // Get AI move
    SearchCtx *ctx = malloc(sizeof(SearchCtx));
    ctx->depth_counter = 0;
    Game cp; game_copy(&cp, &game);
    SearchResult sr = alphabeta_search(ctx, &cp, actions, n,
        2, -1e30, 1e30, state_current_color(&game.state), base_value_fn);
    
    // Apply it
    game_execute(&game, sr.action, actions, &n);
    free(ctx);
}

printf("Winner: %d\n", game_winning_color(&game));
```

## Action Space

13 active action types:

| Action | What it does |
|--------|-------------|
| `AT_ROLL` | Roll dice |
| `AT_END_TURN` | End turn |
| `AT_BUILD_SETTLEMENT` | Place settlement at a node |
| `AT_BUILD_CITY` | Upgrade settlement to city |
| `AT_BUILD_ROAD` | Place road between two nodes |
| `AT_BUY_DEVELOPMENT_CARD` | Buy from dev deck |
| `AT_PLAY_KNIGHT_CARD` | Play knight, move robber |
| `AT_PLAY_YEAR_OF_PLENTY` | Take 1-2 resources from bank |
| `AT_PLAY_MONOPOLY` | Take all of one resource from opponents |
| `AT_PLAY_ROAD_BUILDING` | Build 2 free roads |
| `AT_MOVE_ROBBER` | Move robber, optionally steal |
| `AT_DISCARD_RESOURCE` | Discard on 7 (when over limit) |
| `AT_MARITIME_TRADE` | Bank/port trade (4:1, 3:1, 2:1) |

Domestic player-to-player trading types are defined but not active in the engine.

## Architecture

```
src/
├── catan_types.h       All enums, constants, Action struct
├── rng.c/h             MT19937 RNG (matches Python's random module)
├── map.c/h             Hex board generation, tiles, ports
├── board.c/h           Mutable board: buildings, roads, longest road
├── state.c/h           Full game state, player hands, decks
├── actions.c/h         Legal move generation
├── apply_action.c/h    Game rules engine
├── game.c/h            Game loop, copy, win detection
├── value.c/h           11-parameter evaluation function
├── search.c/h          Alpha-beta search with move ordering
└── main.c              CLI
```

### Design

- **Flat arrays** over hash maps: `player_state[4][29]` instead of string-keyed dicts
- **Bitsets** for node sets: 128-bit bitsets for connected components
- **memcpy cloning**: entire game state is a 2.9KB flat struct
- **No heap allocation** in the hot path (search uses pre-allocated pools)
- **LTO** (`-flto`): compiler inlines the value function across translation units

## License

Game logic based on [Catanatron](https://github.com/bcollazo/catanatron) (GPL-3.0).
