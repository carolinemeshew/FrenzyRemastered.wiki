# Frenzy Remastered

*A recreation of the 1982 arcade game **Frenzy** on the Altera DE1-SoC FPGA, written in Verilog.*

**Course:** ECE 287 (Digital Systems Design), Miami University, Fall 2026

**Team:** Cali Meshew and Jacob DeMong

**Source code:** [FrenzyRemastered repository](https://github.com/carolinemeshew/FrenzyRemastered)

<img src="images/SkeletonIntroduction.jpeg" alt="Frenzy Remastered gameplay: level 11, where skeletons first appear" width="500">

*Frenzy Remastered, level 11: the first level with skeletons (yellow) alongside robots (red).*

**Watch the gameplay demo:**

[![Frenzy Remastered - Gameplay](https://img.youtube.com/vi/UnUjN-lRQxk/hqdefault.jpg)](https://www.youtube.com/shorts/UnUjN-lRQxk)

More clips (robot, skeleton and tank behavior) are on the [Demo and Images](Demo-and-Images) page.

## Contents

| Page | What it covers |
|---|---|
| [Background](Background) | The original game and the basic concepts |
| [Hardware and Setup](Hardware-and-Setup) | Parts, the custom controller, wiring |
| [Design](Design) | How every part of the game works, module by module |
| [Features and Status](Features-and-Status) | What we finished, cut, and added |
| [Results](Results) | Metrics and what the finished game does |
| [Demo and Images](Demo-and-Images) | Video clips and photos |
| [Extending the Project](Extending-the-Project) | Where to start if you want to build on this |
| [Conclusion](Conclusion) | Summary |
| [Citations and Acknowledgments](Citations-and-Acknowledgments) | Sources, borrowed code, AI use |

## Overview

We built a "Remastered" version of the 1982 arcade game *Frenzy* for our ECE 287 final project. The goal was to design and build something bigger and more complex than the labs we had completed previously. 

Each piece of the game, the player, enemies, lasers, collision checks, maze generation, score display and VGA graphics are Verilog modules running in the FPGA, with no processor or software.

The game is played with a custom Atari style controller built from an Arduino UNO, KY-023 joystick, push button, and breadboard.

## The problem

- **Rendering:** draw a maze, a player, up to 10 enemies, lasers, text and full-screen images at 640x480 using only logic and on-chip memory.
- **Game logic:** run movement, shooting, enemy behavior, collisions, lives, levels and scoring concurrently in hardware.
- **Input:** get analog joystick values and a button press into the FPGA reliably.
- **Variety:** generate a new, always-playable room each level without storing designed levels.
