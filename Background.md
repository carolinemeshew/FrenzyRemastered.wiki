 Background

## The original game

*Frenzy* (1982) was developed and published by Stern Electronics as the direct sequel to *Berzerk* (1980). In *Berzerk*, the player navigates a maze of rooms, shooting enemies, avoiding their lasers and the electrified walls, and leaves through an exit to reach the next room. *Frenzy* added more enemy types, different wall features, and new enemy behavior. Additionally, the player can move in eight directions with a joystick and fire button.

More information: [Frenzy on Wikipedia](https://en.wikipedia.org/wiki/Frenzy_(1982_video_game)) · [Berzerk on Wikipedia](https://en.wikipedia.org/wiki/Berzerk_(video_game))

We studied the original game on the [Internet Archive](https://archive.org/details/arcade_frenzy) to learn how the gameplay works (see [Citations](Citations-and-Acknowledgments)). Screenshots of the original game:

| Title screen | High scores (attract) screen | Gameplay | Hall of fame initials screen |
|---|---|---|---|
| <img src="images/FrenzyGameStartScreen.png" alt="Original Frenzy title screen" width="200"> | <img src="images/Frenzy_Start_Game_Actual.png" alt="Original Frenzy high scores screen" width="200"> | <img src="images/FrenzyActualGameLevel.png" alt="Original Frenzy gameplay" width="200"> | <img src="images/FrenzyActualGameOver.png" alt="Original Frenzy hall of fame initials screen" width="200"> |

## Concepts to Understand

| Concept | Why it matters here |
|---|---|
| **VGA timing** | A 640x480 @ 60 Hz display needs a ~25 MHz pixel clock plus sync pulses. `vga_controller.v` divides the board's 50 MHz clock by two and counts 800 pixels per line. |
| **LFSR** | A linear feedback shift register is a pseudo-random number generator. We used it for walls, exits, enemy placement and enemy movement. |
| **UART** | A simple serial protocol. The Arduino sends controller state to the FPGA at 9600 baud. |
| **MIF / ROM** | Memory Initialization Files load image data into on-chip memory so it can be read like a ROM. We use them for the start, logo and game-over screens and sprites. |