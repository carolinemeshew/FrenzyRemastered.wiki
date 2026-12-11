# Results

The finished game runs at 640x480 on a VGA monitor, is playable from the start screen to game over with our custom controller, generating a new random room every level.

- Every game element runs in parallel hardware; there is no CPU.
- Up to 18 enemies and 128 laser slots are tracked at once. Although due to the space available on the board, the maximum number of enemies implemented was reduced to 10.
- Rooms generate on-chip in a fraction of a second, with a "watchdog" that requests a new generation upon stalled generation.
- AI help with reducing compile time below 30 minutes and generating the `.mif`/`.rom` files cut down waiting on Quartus (see [Citations](Citations-and-Acknowledgments)).
