# HeatPath room detector

HeatPath is an Arduino Uno R3 classroom model. It monitors temperatures in four model rooms, checks two model exits with ultrasonic sensors, and displays status on a 16×2 I²C LCD. Use it for classroom demonstration only.

## Open the sketch

1. In Arduino IDE, install the `Servo` and `hd44780` libraries through Library Manager. `Wire` comes with the Arduino AVR Boards core.
2. If your checkout contains the extensionless `room detector` file, copy its contents to `room_detector/room_detector.ino` before opening the sketch in Arduino IDE.
3. Select **Arduino Uno** as the board. Use **Verify** to compile, then select the connected board's port before uploading.
4. Open Serial Monitor at **9600 baud** to read room temperatures and exit status.

## Default configuration

- The sketch header lists the pin assignments and wiring. Use the default Room D LED wiring when `USE_LED_EXPANDER` is `0`.
- Servo and buzzer outputs are disabled by default.
- The optional MCP23017 LED expander requires the `Adafruit MCP23017 Arduino Library` when `USE_LED_EXPANDER` is enabled.
