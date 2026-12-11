# Extending the Project

If you want to build on Frenzy Remastered, these are the natural next steps. However, given time permitting for the team, progress towards completing will continue until completion.

| Idea | Where to start |
|---|---|
| **Wire in Crazy Otto** | Instantiate `crazy_otto.v` in `FrenzyRemastered.v`, add a room timer that spawns him, and hook up hit detection and movement allowed flags like the other enemies. |
| **Decreasing exits** | The count is fixed at five in `maze.v`. Make it depend on `current_level`. |
| **Reflective / destructible walls** | Fully build and implement `special_walls.v` |

## Building the project

1. Open `FrenzyRemastered.qpf` in Quartus Prime.
2. Compile, then program the DE1-SoC over USB
3. Connect a VGA monitor and the Arduino controller (see [Hardware and Setup](Hardware-and-Setup))
4. `KEY[0]` is reset

