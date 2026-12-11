# Design

The following information explains the project to allow for extending the project, understanding the components and connections, or for quenching curiosity.

Each module is its own `.v` file in the [repository](https://github.com/carolinemeshew/FrenzyRemastered).

## 1. Architecture

`FrenzyRemastered.v` is the top-level module that forms the connection point for the other modules.

```mermaid
flowchart LR
  A[Arduino + joystick] -->|UART 9600| B[uart_reciever / joystick_uart]
  B --> C[player.v]
  B --> G[game_controls.v]
  G --> R[Room controller in top module]
  R --> M[maze.v]
  M --> S[enemy_spawner.v]
  S --> E[robot / skeleton / tank]
  C --> L[laser_manager.v]
  E --> L
  C --> K[collision modules]
  E --> K
  L --> K
  K --> SC[score.v]
  M --> RN[maze_renderer.v]
  C --> RN
  E --> RN
  L --> RN
  SC --> RN
  RN --> V[vga_controller.v]
  V --> D[VGA monitor]
```

| Layer | Modules |
|---|---|
| Input | `uart_reciever.v`, `joystick_uart.v` |
| Game state | `game_controls.v`, room state machine in the top module |
| World | `maze.v`, `player.v`, `robot.v`, `skeleton.v`, `tank.v`, `enemy_spawner.v`, `laser.v`, `laser_manager.v` |
| Rules | `wall_collision.v`, `entity_collision.v`, `laser_collision.v`, `exit_collision.v`, `score.v` |
| Output | `vga_controller.v`, `maze_renderer.v`, `*_animation.v`, `*_sprite_rom.v`, `game_screens_rom.v` |

## 2. Game flow (`game_controls.v`)

A five-state machine runs the whole game:

| State | What happens |
|---|---|
| `START_LOGO` | Logo screen for 5 seconds (250 million cycles at 50 MHz) |
| `START_PROMPT` | "Press start" screen until the button is pressed |
| `PLAYING` | Gameplay. Button => fire. On death: lose a life and go to `WAIT_RESPAWN`, or `GAME_OVER` if no lives are left |
| `WAIT_RESPAWN` | Waits for the room controller to regenerate the room and respawn the player |
| `GAME_OVER` | Final score and level for 10 seconds, then reset game completely and back to `START_LOGO` |

The player starts with 3 lives. The button passes through a two-stage synchronizer and edge detector, so holding it fires one shot per press.

## 3. Input (`uart_reciever.v`, `joystick_uart.v`)

`uart_receiver` samples the serial line at 9600 baud (50 MHz / 9600 clocks per bit) after a two-flop synchronizer. `joystick_uart` is a small state machine that waits for `0xA5`, then assembles the X, Y and button fields into 10-bit values.

## 4. Player movement and shooting

`player.v` translates the joystick values into a direction and moves the player at a fixed rate calculated from using the 50 MHz clock. 

Every entity, enemy and player, computes its own *next* position, and the collision modules return an "allowed" flag per direction, so the player can't walk through walls, but can trigger the exit conditions.

When the fire pulse arrives, the player requests a laser from `laser_manager.v`. The manager stores laser slots (position, direction, owner), moves active lasers each tick and passes them to `maze_renderer.v`. Shooter 0 is the player; with each enemy having their own dedicated slot.

## 5. Collisions

Players, enemies and lasers all calculate where they are going next. The collision modules can use that *next* position to verify that next movement is allowed, checking it against walls, exits, the player, enemies, and lasers:

##### Some example of this are:
- Player's next X is inside a wall: that move is blocked
- Enemy laser touches the player: a life is lost
- Player laser touches an enemy: the enemy is defeated and score increases
- Player touches an exit tile: room complete

## 6. Random maze generation (`maze.v`)

Each room is a 12x12 grid of 36-pixel cells (144 cells, 4 bits each) starting at pixel (104, 24). A 16-bit LFSR drives a generation state machine:

1. Clear all cells and generate the solid outer border
2. Pick a random player spawn cell and protect a 4x4 area around it
3. Pick potential random exit locations along the border (never corners, overlapping, or adjacent on the same side) and open the border there
4. Create random interior walls as horizontal or vertical segments three cells long, preventing walls from surrounding the player spawn

The result is a flattened `collision_map` that the collision modules then read.

## 7. Enemies

`enemy_spawner.v` places up to 10 enemies at random valid locations (not in walls, away from the player) after each maze is generated.

| Levels | Enemies |
|---|---|
| 1-10 | 6 robots |
| 11-12 | 6 robots, 2 skeletons |
| 13-14 | 6 robots, 2 skeletons, 2 tanks |
| 15-16 | 4 robots, 3 skeletons, 3 tanks |
| 17-18 | 2 robots, 4 skeletons, 4 tanks |
| 19 | 10 skeletons |
| 20 | 10 tanks |
| 21-29 | 8-10 enemies, random types |
| 30+ | 10 enemies, random types; starting at level 30, every 5th level is a single type (robots, skeletons, tanks in rotation) |

- **Robots** (`robot.v`): starting enemy, 25% slower than the player. An LFSR picks a direction, the robot walks a set number of pixels, then picks again when done or when it hits a wall
- **Skeletons** (`skeleton.v`): thin and fast. They take the player's position and move toward it; mostly dangerous by touch, however, they are still able to shoot, albeit slower than the other enemy types
- **Tanks** (`tank.v`): wide and slow with a longer sight range. They approach the player but back away once the player is within 72 pixels

All enemies shoot through `enemy_shooter.v`: a timer sets the firing interval, the module checks whether the player is in range and lined up, and if so outputs a laser direction and a fire request to `laser_manager.v`. Tanks use a larger range value. Each enemy type has its own animation module and sprite ROM.

## 8. Score and screens

`score.v` draws the SCORE and LEVEL text using a built in 5x7 pixel font, without a font ROM. The player earns 50 points per enemy. The start, logo and game-over screens are image ROMs loaded from the three `.mif` files.

## 9. Crazy Otto (written, not integrated)

`crazy_otto.v` implements the special chaser from the original game: Otto tracks the player and, after three hits, is stopped for about 2 seconds (100 million cycles) before returning. The module and sprite files exist, but it is **not instantiated** in the game, so he never appears in play. The module has also not been tested for errors or rending issues as of December 11th, 2026.

Examples of what the modules above produce on screen:

| Robots (level 5) | Tanks (level 20) | Game over |
|---|---|---|
| <img src="images/RobotStartLevel5.jpeg" alt="Level 5 with robots" width="260"> | <img src="images/AllTanksLevel.jpeg" alt="Level 20 with tanks" width="260"> | <img src="images/Frenzy_Game-Over_Screen.png" alt="Game over screen" width="260"> |