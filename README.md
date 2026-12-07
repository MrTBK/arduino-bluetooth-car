# Arduino Bluetooth car

Bluetooth-controlled 4-motor robot car built on Arduino Uno with an L298N motor driver and an HC-05 Bluetooth module.

## Required hardware

- Arduino Uno
- L298N motor driver
- 4 DC motors with chassis and wheels
- HC-05 Bluetooth module
- Battery power supply (12V to motor driver, shared ground with Arduino)

## Pinout

| Component | Signal | Arduino pin |
|---|---|---|
| HC-05 Bluetooth | TX | 0 (RX) |
| HC-05 Bluetooth | RX | 1 (TX) |
| HC-05 Bluetooth | VCC / GND | 3.3V / GND |
| L298N driver | ENA_m1 | 6 |
| L298N driver | ENB_m1 | 9 |
| L298N driver | IN_11 | 11 |
| L298N driver | IN_12 | 10 |
| L298N driver | IN_13 | 3 |
| L298N driver | IN_14 | 5 |

## Serial commands

`bluetooth.ino` reads single-character commands at 9600 baud (compatible with Android Bluetooth RC Controller apps):

| Command | Action |
|---|---|
| `F`, `B`, `L`, `R` | Move forward, backward, turn left, turn right |
| `I`, `G`, `J`, `H` | Diagonal forward-right, forward-left, back-right, back-left |
| `0` to `9` | Set PWM motor speed from 100 to 235 (step 15) |
| `q` | Set maximum PWM speed (255) |

## Upload and run

1. Disconnect the HC-05 RX/TX pins before flashing so USB serial upload is not blocked.
2. Open `bluetooth.ino` in the Arduino IDE and upload it to the Arduino Uno.
3. Reconnect the HC-05 module, power the board from the battery, pair with the HC-05 on your phone, and send commands from Bluetooth RC Controller.
