# Features and Status

Our proposal had 11 base game goals and 7 additional features, that were to be added as time allowed.

Honest status as of Decemeber 11th 2026:

| Feature | Status | Notes |
|---|---|---|
| Player movement | Complete| Joystick through Arduino UART |
| Player shooting | Complete | Button in the same UART packet |
| Random maze generation | Complete | Playable, protected spawn area |
| Multiple rooms / level cycling | Complete | Endless; level counter increments |
| Robot opponents | Complete | Random walk and shoot |
| Opponent shooting | Complete | Range-checked, one laser slot per enemy |
| Scoring | Complete | 50 points per enemy. Room-clear bonus not implemented |
| Room exits | Partially | Exits work, decreasing exit amounts was cut and replaced with a different feature |
| Graphics and interface | Complete | Altered color scheme, score and level on screen |
| Start and game-over screens | Complete | Image ROMs; game over returns to start |
| Controller support | Complete | Custom Atari-style controller |
| Tanks | Complete | |
| Skeletons | Complete | |
| Reflective walls | Not Started | |
| Destructible walls | Not Started | |
| Explosive deaths | Not Started | |
| Crazy Otto | Uninstantiated| Written but not integrated |

The features that have not been started were cut from the scope of the project due to time constraints. 

## Our own addition: custom level enemy mixes

Instead of decreasing exit amounts, we designed enemy compositions for the early levels (see the table in [Design](Design#7-enemies)). We wanted to implement this feature as playing it during testing proved to be extremely challenging. We found that by not giving the player an introduction to the enemies types and starting with a smaller number of enemies, the number of completed levels was much smaller than anticipated. Additionally, it caused the test players to opt for leaving the level instead of shooting the enemies, despite knowing that they wouldn't get any points. So in light of that we decided that our time would be better spent on making the game more playable, rather than adding features to make it harder. The game starts with only robots, introduces skeletons and tanks gradually, then has single type levels such as all skeletons on level 19 and all tanks on level 20, before moving to random levels and a set single type level every 5th level starting on level 30.
