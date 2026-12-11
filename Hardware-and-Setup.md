# Hardware and Setup

## Parts

| Component | Role |
|---|---|
| Altera DE1-SoC (Cyclone V) | FPGA logic; VGA output and 50 MHz clock |
| VGA monitor | 640x480 display |
| Arduino UNO R3 | Reads the joystick (analog) and button, sends them as a serial packet |
| KY-023 joystick | Analog X/Y movement |
| 4-pin push button | Fire / start |
| Custom Atari style case | Our controller enclosure|
| Quartus Prime | Synthesis and programming |

## How the controller talks to the FPGA

The Arduino reads the joystick on two analog pins (10-bit values, 0 to 1023) and the button on a digital pin. It repeatedly sends a 6-byte packet over one wire to the FPGA's GPIO header:

| Byte | Contents |
|---|---|
| 1 | Start byte `0xA5` |
| 2 | Upper bits of X |
| 3 | Lower 8 bits of X |
| 4 | Upper bits of Y |
| 5 | Lower 8 bits of Y |
| 6 | Button (1 = pressed) |

The wire connects to `joystick_uart_rx` on the top-level module.

The joystick and button connected to the arduino through a varitety of different pins: A0 for the X coordinate and A1 for the Y coordinate of the joystick, digital pin 2 for the button. The joystick outputs then go through a voltage divider to lower the 5V output down to 3.3V, and connect to the GPIO_0[0] pin on the DE1-SOC. The GPIO_0 pin 29 for the 3.3V input into the arduino and pin 30 for the shared ground across both boards, the joystick, and the button. The analog translator code can be found in [Arduino](https://github.com/carolinemeshew/FrenzyRemastered/tree/Arduino).

## Photos

**Our custom Atari-style controller.** The case is 3D printed. Instead of "ATARI", the label reads ATROLLI.

<img src="images/ATROLLI_Controller.jpeg" alt="Custom Atari-style controller labelled ATROLLI, next to the DE1-SoC" width="400">

**Arduino and FPGA setup.** The Arduino and breadboard sit between the controller and the DE1-SoC's GPIO header.

<img src="images/SystemSetup.jpeg" alt="DE1-SoC connected to the breadboard and Arduino, with the controller in the foreground" width="400">
