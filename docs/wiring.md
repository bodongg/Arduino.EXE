# HeatPath wiring reference

These assignments apply to the Arduino Uno R3 classroom model with `USE_LED_EXPANDER` set to `0`.

| Component | Uno pins |
| --- | --- |
| LM35 analog outputs for Rooms A, B, C, D | A0, A1, A2, A3 |
| Room A, B, C alarm buttons | D2, D3, D4 |
| Exit 1 HC-SR04 | D5 TRIG, D6 ECHO |
| Exit 2 HC-SR04 | D7 TRIG, D8 ECHO |
| Exit 1 and Exit 2 servo signals | D9, D10 |
| Buzzer | D11 |
| Room D red and green LEDs | D12 and D13 |
| I²C LCD | A4 SDA, A5 SCL |
| Reset button | RESET |

- Connect each room button between its input and GND. The sketch enables internal pull-ups. Connect the reset button between RESET and GND.
- Power each LM35 from 5 V and GND. Fit a 100 kΩ resistor from each LM35 output to GND as specified in the sketch.
- Use a 220 Ω series resistor for each LED and connect its cathode to GND.
- Servo and buzzer outputs are disabled by default. If enabling servos, power them from a separate regulated 5 V supply and connect its ground to Uno GND.
