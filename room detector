/* HeatPath V5.1 with Room D — Arduino Uno R3 classroom model.
   First floor: Rooms A and B. Second floor: Rooms C and D.

   LM35 signals: A0, A1, A2, A3 for Rooms A through D.
   Power each LM35 from 5 V and GND. Fit a 100 kΩ resistor from
   each LM35 output to GND, as in the original circuit.

   Buttons A, B, C: D2, D3, D4 to GND when pressed.
   RESET button: RESET to GND. Room D alarms through its LM35.
   Exit 1 HC-SR04: TRIG D5, ECHO D6.
   Exit 2 HC-SR04: TRIG D7, ECHO D8.
   Servo signals: D9, D10. Use a separate regulated 5 V supply
   for the servos, with its ground connected to Arduino GND.
   Buzzer: D11. I2C LCD: SDA A4, SCL A5.

   Default LED wiring:
   Disconnect the original status LEDs from A3, D12, and D13.
   Room D red LED: D12. Room D green LED: D13.
   Use one 220 Ω series resistor per LED and connect cathodes to GND.

   Optional LED expander:
   Set USE_LED_EXPANDER to 1 and install the Adafruit MCP23017 library.
   Use a 5 V MCP23017 at 0x20, with address pins low and RESET high.
   Share A4/SDA, A5/SCL, and GND with the Uno.
   System red/yellow stay on D12/D13. System green goes to GPA0.
   Room D red goes to GPA1 and Room D green goes to GPA2.

   The route logic monitors the two downstairs exits and assumes
   the model staircase is clear.
*/

#include <Wire.h>
#include <Servo.h>
#include <hd44780.h>
#include <hd44780ioClass/hd44780_I2Cexp.h>

#define USE_LED_EXPANDER 0

#if USE_LED_EXPANDER
#include <Adafruit_MCP23X17.h>
#endif

const bool ENABLE_SERVOS = false;
const bool ENABLE_BUZZER = false;
// true for an active buzzer module, false for a low-current passive piezo.
const bool ACTIVE_BUZZER = true;
const bool LATCH_HEAT_ALARM = true;
const bool LOW_READING_IS_FAULT = false;
const bool USE_INTERNAL_REF = false;

const byte ROOM_COUNT = 4;
const byte BUTTON_COUNT = 3;
const byte ROOM_D = 3;

const byte TEMP_PINS[ROOM_COUNT] = {A0, A1, A2, A3};
const byte BUTTON_PINS[BUTTON_COUNT] = {2, 3, 4};
const byte TRIG_PINS[2] = {5, 7};
const byte ECHO_PINS[2] = {6, 8};
const byte SERVO_PINS[2] = {9, 10};
const byte BUZZER_PIN = 11;

#if USE_LED_EXPANDER
const byte SYSTEM_RED_PIN = 12;
const byte SYSTEM_YELLOW_PIN = 13;
const byte SYSTEM_GREEN_PIN = 0;
const byte ROOM_D_RED_PIN = 1;
const byte ROOM_D_GREEN_PIN = 2;
Adafruit_MCP23X17 ledExpander;
bool ledExpanderReady = false;
uint16_t previousExpanderLeds = 0;
#else
const byte ROOM_D_RED_PIN = 12;
const byte ROOM_D_GREEN_PIN = 13;
#endif

const float ADC_REFERENCE_VOLTS = USE_INTERNAL_REF ? 1.10 : 5.00;
const float WARNING_C = 40.0;
const float DANGER_C = 50.0;
const float RELEASE_MARGIN_C = 2.0;
const float MIN_PLAUSIBLE_C = 5.0;
const float MAX_PLAUSIBLE_C = 150.0;
const byte TEMP_CONFIRM_READS = 2;
const float OBSTACLE_CM = 15.0;
const float EXIT_CLEAR_CM = 18.0;
const unsigned long ECHO_START_TIMEOUT_US = 5000UL;
const unsigned long ECHO_MAX_US = 25000UL;
const unsigned long LCD_SERVICE_MS = 5000UL;

// Rows are Rooms A through D. Columns are Exit 1 and Exit 2.
const bool FIRE_BLOCKS_EXIT[ROOM_COUNT][2] = {
  {true,  false},  // Room A rules out Exit 1.
  {false, false},  // Room B leaves both exits available for checking.
  {false, true },  // Room C keeps the original Exit 2 demo rule.
  {false, false}   // Room D uses the exit sensor readings.
};

const byte ARROW_TO_EXIT_DISTANCE[2][2] = {
  {10, 40},
  {40, 10}
};

const int8_t NO_EXIT = -1;
const byte LEFT_ANGLES[2] = {30, 30};
const byte RIGHT_ANGLES[2] = {150, 150};
const byte NEUTRAL_ANGLES[2] = {90, 90};

enum ExitState { CHECKING, CLEAR, BLOCKED, SENSOR_FAULT };
enum Route { NEUTRAL, EXIT_1, EXIT_2, NEAREST, NO_ROUTE };

const char *exitLabel(ExitState state);
ExitState measureExit(byte index);
Route planRoute(const bool avoid[], int8_t targets[2]);
bool moveArrows(Route route, const int8_t targets[2]);

hd44780_I2Cexp lcd;
Servo arrows[2];
bool lcdReady = false;
float temperatures[ROOM_COUNT] = {};
bool latchedFire[ROOM_COUNT] = {};
bool hot[ROOM_COUNT] = {};
bool warm[ROOM_COUNT] = {};
bool temperatureFault[ROOM_COUNT] = {};
byte hotCounts[ROOM_COUNT] = {};
byte warmCounts[ROOM_COUNT] = {};
byte faultCounts[ROOM_COUNT] = {};

byte rawButtons[BUTTON_COUNT] = {HIGH, HIGH, HIGH};
byte stableButtons[BUTTON_COUNT] = {HIGH, HIGH, HIGH};
unsigned long buttonChangedAt[BUTTON_COUNT] = {0, 0, 0};

ExitState exits[2] = {CHECKING, CHECKING};
ExitState candidates[2] = {CHECKING, CHECKING};
byte candidateCounts[2] = {0, 0};
Route previousRoute = NEUTRAL;
int8_t previousTargets[2] = {NO_EXIT, NO_EXIT};
unsigned long lastTemperatureRead = 0;
unsigned long lastExitRead = 0;
unsigned long lastLcdService = 0;
byte nextExit = 0;
bool previousBeep = false;
char previousLines[2][17] = {"", ""};

const char *exitLabel(ExitState state) {
  switch (state) {
    case CLEAR:        return "OK";
    case BLOCKED:      return "BLKD";
    case SENSOR_FAULT: return "FLT";
    default:           return "...";
  }
}

byte roomLetters(const bool flags[], char *out) {
  byte count = 0;
  for (byte room = 0; room < ROOM_COUNT; room++) {
    if (flags[room]) out[count++] = 'A' + room;
  }
  out[count] = '\0';
  return count;
}

bool confirmChange(bool current, bool measured, byte &count) {
  if (measured == current) {
    count = 0;
    return current;
  }
  if (++count < TEMP_CONFIRM_READS) return current;
  count = 0;
  return measured;
}

void displayLine(byte row, const char *text) {
  char padded[17];
  memset(padded, ' ', 16);
  padded[16] = '\0';
  memcpy(padded, text, min((size_t)16, strlen(text)));
  if (strcmp(previousLines[row], padded) == 0) return;
  strcpy(previousLines[row], padded);
  if (lcdReady) {
    lcd.setCursor(0, row);
    lcd.print(padded);
  }
}

void startLcd() {
  lcdReady = lcd.begin(16, 2) == 0;
  Wire.setWireTimeout(25000UL, true);
  Wire.clearWireTimeoutFlag();
  if (lcdReady) lcd.backlight();
  else Serial.println(F("LCD failed: check wiring and run I2CexpDiag."));
  previousLines[0][0] = '\0';
  previousLines[1][0] = '\0';
}

void serviceLcd(unsigned long now) {
  if (Wire.getWireTimeoutFlag()) {
    Serial.println(F("I2C timeout: restarting LCD."));
    startLcd();
    lastLcdService = now;
    return;
  }
  if (now - lastLcdService < LCD_SERVICE_MS) return;
  lastLcdService = now;
  if (!lcdReady) {
    startLcd();
  } else {
    previousLines[0][0] = '\0';
    previousLines[1][0] = '\0';
  }
}

void readButtons(unsigned long now) {
  for (byte room = 0; room < BUTTON_COUNT; room++) {
    byte reading = digitalRead(BUTTON_PINS[room]);
    if (reading != rawButtons[room]) {
      rawButtons[room] = reading;
      buttonChangedAt[room] = now;
    }
    if (now - buttonChangedAt[room] >= 30 &&
        stableButtons[room] != reading) {
      stableButtons[room] = reading;
      if (reading == LOW) latchedFire[room] = true;
    }
  }
}

void readTemperatures() {
  for (byte room = 0; room < ROOM_COUNT; room++) {
    analogRead(TEMP_PINS[room]);  // Discard the first sample after switching inputs.
    unsigned int total = 0;
    for (byte sample = 0; sample < 8; sample++) {
      total += analogRead(TEMP_PINS[room]);
    }

    float average = total / 8.0;
    temperatures[room] = average * ADC_REFERENCE_VOLTS * 100.0 / 1024.0;
    bool faultNow = average >= 1020.0 ||
                    temperatures[room] > MAX_PLAUSIBLE_C ||
                    (LOW_READING_IS_FAULT && temperatures[room] < MIN_PLAUSIBLE_C);

    float dangerLimit = hot[room] ? DANGER_C - RELEASE_MARGIN_C : DANGER_C;
    float warningLimit = warm[room] ? WARNING_C - RELEASE_MARGIN_C : WARNING_C;

    temperatureFault[room] =
        confirmChange(temperatureFault[room], faultNow, faultCounts[room]);
    hot[room] = confirmChange(hot[room],
        !faultNow && temperatures[room] >= dangerLimit, hotCounts[room]);
    warm[room] = confirmChange(warm[room],
        !faultNow && temperatures[room] >= warningLimit, warmCounts[room]);

    if (LATCH_HEAT_ALARM && hot[room]) latchedFire[room] = true;

    Serial.print((char)('A' + room));
    Serial.print('=');
    Serial.print(temperatures[room], 1);
    Serial.print(temperatureFault[room] ? F("C! ") : F("C "));
  }
  Serial.print(F("E1="));
  Serial.print(exitLabel(exits[0]));
  Serial.print(F(" E2="));
  Serial.println(exitLabel(exits[1]));
}

ExitState measureExit(byte index) {
  if (digitalRead(ECHO_PINS[index]) == HIGH) return SENSOR_FAULT;

  digitalWrite(TRIG_PINS[index], LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG_PINS[index], HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG_PINS[index], LOW);

  unsigned long started = micros();
  while (digitalRead(ECHO_PINS[index]) == LOW) {
    if (micros() - started > ECHO_START_TIMEOUT_US) return SENSOR_FAULT;
  }

  unsigned long rose = micros();
  while (digitalRead(ECHO_PINS[index]) == HIGH) {
    if (micros() - rose > ECHO_MAX_US) return CLEAR;
  }

  float distance = (micros() - rose) * 0.0343 / 2.0;
  if (distance <= OBSTACLE_CM ||
      (exits[index] == BLOCKED && distance < EXIT_CLEAR_CM)) {
    return BLOCKED;
  }
  return CLEAR;
}

void readExit(byte index) {
  ExitState measured = measureExit(index);
  if (measured != candidates[index]) {
    candidates[index] = measured;
    candidateCounts[index] = 1;
  } else if (candidateCounts[index] < 3) {
    candidateCounts[index]++;
  }
  if (candidateCounts[index] >= 3) exits[index] = measured;
}

void findUnsafeExits(const bool avoid[], bool unsafe[2]) {
  for (byte exitIndex = 0; exitIndex < 2; exitIndex++) {
    unsafe[exitIndex] = false;
    for (byte room = 0; room < ROOM_COUNT; room++) {
      if (avoid[room] && FIRE_BLOCKS_EXIT[room][exitIndex]) {
        unsafe[exitIndex] = true;
      }
    }
  }
}

Route planRoute(const bool avoid[], int8_t targets[2]) {
  targets[0] = targets[1] = NO_EXIT;
  if (exits[0] == CHECKING || exits[1] == CHECKING) return NEUTRAL;

  bool unsafe[2];
  findUnsafeExits(avoid, unsafe);
  bool usable[2];
  for (byte e = 0; e < 2; e++) usable[e] = exits[e] == CLEAR && !unsafe[e];

  for (byte arrow = 0; arrow < 2; arrow++) {
    for (byte e = 0; e < 2; e++) {
      if (!usable[e]) continue;
      if (targets[arrow] == NO_EXIT ||
          ARROW_TO_EXIT_DISTANCE[arrow][e] <
              ARROW_TO_EXIT_DISTANCE[arrow][(byte)targets[arrow]]) {
        targets[arrow] = e;
      }
    }
  }

  if (targets[0] == NO_EXIT) return NO_ROUTE;
  if (targets[0] == targets[1]) return targets[0] == 0 ? EXIT_1 : EXIT_2;
  return NEAREST;
}

const char *exitReason(byte e, const bool fireUnsafe[2], const bool faultUnsafe[2]) {
  if (exits[e] == SENSOR_FAULT) return "SENSOR FAULT";
  if (exits[e] == BLOCKED) return "BLOCKED";
  if (exits[e] == CHECKING) return "CHECKING";
  if (fireUnsafe[e]) return "UNSAFE (FIRE)";
  if (faultUnsafe[e]) return "UNSAFE (TEMP FAULT)";
  return "OK";
}

void logEvacuation(const char *fireRooms, const bool realFire[], const char *advice) {
  Serial.print(F("EVAC: "));
  if (fireRooms[0] == '\0') {
    Serial.println(F("no fire, arrows neutral"));
    return;
  }

  bool fireUnsafe[2], faultUnsafe[2];
  findUnsafeExits(realFire, fireUnsafe);
  findUnsafeExits(temperatureFault, faultUnsafe);

  Serial.print(F("fire in "));
  Serial.print(fireRooms);
  Serial.print(F(" | Exit 1 "));
  Serial.print(exitReason(0, fireUnsafe, faultUnsafe));
  Serial.print(F(" | Exit 2 "));
  Serial.print(exitReason(1, fireUnsafe, faultUnsafe));
  Serial.print(F(" -> "));
  Serial.println(advice);
}

bool moveArrows(Route route, const int8_t targets[2]) {
  if (route == previousRoute && targets[0] == previousTargets[0] &&
      targets[1] == previousTargets[1]) {
    return false;
  }

  previousRoute = route;
  previousTargets[0] = targets[0];
  previousTargets[1] = targets[1];

  if (ENABLE_SERVOS) {
    for (byte index = 0; index < 2; index++) {
      byte angle = NEUTRAL_ANGLES[index];
      if (targets[index] == 0) angle = LEFT_ANGLES[index];
      if (targets[index] == 1) angle = RIGHT_ANGLES[index];
      arrows[index].write(angle);
    }
  }
  return true;
}

void updateOutputs(unsigned long now) {
  bool realFire[ROOM_COUNT];
  bool avoid[ROOM_COUNT];
  bool tempFault = false;
  bool anyWarm = false;
  for (byte room = 0; room < ROOM_COUNT; room++) {
    realFire[room] = hot[room] || latchedFire[room];
    avoid[room] = realFire[room] || temperatureFault[room];
    tempFault = tempFault || temperatureFault[room];
    anyWarm = anyWarm || warm[room];
  }

  char fireRooms[ROOM_COUNT + 1];
  char faultRooms[ROOM_COUNT + 1];
  char warmRooms[ROOM_COUNT + 1];
  byte fireCount = roomLetters(realFire, fireRooms);
  roomLetters(temperatureFault, faultRooms);
  roomLetters(warm, warmRooms);

  bool alarm = fireCount > 0;
  bool checking = exits[0] == CHECKING || exits[1] == CHECKING;
  bool exitFault = exits[0] == SENSOR_FAULT || exits[1] == SENSOR_FAULT;
  bool exitBlocked = exits[0] == BLOCKED || exits[1] == BLOCKED;
  int8_t targets[2] = {NO_EXIT, NO_EXIT};
  Route route = alarm ? planRoute(avoid, targets) : NEUTRAL;
  bool warning = anyWarm || tempFault || exitFault || exitBlocked || checking;

  bool roomDRed = realFire[ROOM_D];
  bool roomDGreen = !roomDRed && !warm[ROOM_D] && !temperatureFault[ROOM_D];

#if USE_LED_EXPANDER
  digitalWrite(SYSTEM_RED_PIN, alarm);
  digitalWrite(SYSTEM_YELLOW_PIN, warning && !alarm);
  uint16_t expanderLeds = (uint16_t(!warning && !alarm) << SYSTEM_GREEN_PIN)
                        | (uint16_t(roomDRed) << ROOM_D_RED_PIN)
                        | (uint16_t(roomDGreen) << ROOM_D_GREEN_PIN);
  if (ledExpanderReady && expanderLeds != previousExpanderLeds) {
    ledExpander.writeGPIOAB(expanderLeds);
    previousExpanderLeds = expanderLeds;
  }
#else
  digitalWrite(ROOM_D_RED_PIN, roomDRed);
  digitalWrite(ROOM_D_GREEN_PIN, roomDGreen);
#endif

  bool beep = false;
  if (ENABLE_BUZZER) {
    if (alarm) beep = (now / 250UL) % 2 == 0;
    else if (tempFault || exitFault) beep = (now % 2000UL) < 100;
  }

  if (beep != previousBeep) {
    previousBeep = beep;
    if (ACTIVE_BUZZER) digitalWrite(BUZZER_PIN, beep);
    else if (beep) tone(BUZZER_PIN, 2000);
    else noTone(BUZZER_PIN);
  }

  char top[17];
  if (alarm && tempFault && (now / 2000UL) % 2 == 1) {
    snprintf(top, sizeof(top), "TEMP FAULT: %s", faultRooms);
  } else if (alarm) {
    snprintf(top, sizeof(top), "FIRE: ROOM%s %s", fireCount > 1 ? "S" : "", fireRooms);
  } else if (tempFault) {
    snprintf(top, sizeof(top), "TEMP FAULT: %s", faultRooms);
  } else if (anyWarm) {
    snprintf(top, sizeof(top), "HIGH TEMP: %s", warmRooms);
  } else if (checking) {
    strcpy(top, "SYSTEM STARTING");
  } else if (warning) {
    strcpy(top, "CHECK EXITS");
  } else {
    strcpy(top, "SYSTEM READY");
  }

  bool faultRuledOut = exitFault;
  for (byte room = 0; room < ROOM_COUNT; room++) {
    for (byte e = 0; e < 2; e++) {
      if (temperatureFault[room] && FIRE_BLOCKS_EXIT[room][e]) faultRuledOut = true;
    }
  }

  char bottom[17];
  if (checking) {
    strcpy(bottom, "CHECKING EXITS");
  } else if (alarm) {
    if (route == EXIT_1) strcpy(bottom, "USE EXIT 1");
    else if (route == EXIT_2) strcpy(bottom, "USE EXIT 2");
    else if (route == NEAREST) strcpy(bottom, "USE NEAREST EXIT");
    else if (faultRuledOut) strcpy(bottom, "NO VERIFIED EXIT");
    else strcpy(bottom, "NO SAFE EXIT");
  } else if (exits[0] == CLEAR && exits[1] == CLEAR) {
    strcpy(bottom, "ALL EXITS CLEAR");
  } else {
    snprintf(bottom, sizeof(bottom), "E1:%-4s  E2:%-4s",
             exitLabel(exits[0]), exitLabel(exits[1]));
  }

  displayLine(0, top);
  displayLine(1, bottom);
  if (moveArrows(route, targets)) logEvacuation(fireRooms, realFire, bottom);
}

void setup() {
  Serial.begin(9600);

  if (USE_INTERNAL_REF) {
    analogReference(INTERNAL);
    for (byte i = 0; i < 10; i++) {
      analogRead(TEMP_PINS[0]);
      delay(5);
    }
  }

#if USE_LED_EXPANDER
  pinMode(SYSTEM_RED_PIN, OUTPUT);
  pinMode(SYSTEM_YELLOW_PIN, OUTPUT);
#else
  pinMode(ROOM_D_RED_PIN, OUTPUT);
  pinMode(ROOM_D_GREEN_PIN, OUTPUT);
#endif

  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW);
  for (byte room = 0; room < BUTTON_COUNT; room++) {
    pinMode(BUTTON_PINS[room], INPUT_PULLUP);
  }

  for (byte index = 0; index < 2; index++) {
    pinMode(TRIG_PINS[index], OUTPUT);
    digitalWrite(TRIG_PINS[index], LOW);
    pinMode(ECHO_PINS[index], INPUT);

    if (ENABLE_SERVOS) {
      arrows[index].write(NEUTRAL_ANGLES[index]);
      arrows[index].attach(SERVO_PINS[index]);
    } else {
      pinMode(SERVO_PINS[index], OUTPUT);
      digitalWrite(SERVO_PINS[index], LOW);
    }
  }

  Wire.begin();
  Wire.setWireTimeout(25000UL, true);
  startLcd();

#if USE_LED_EXPANDER
  ledExpanderReady = ledExpander.begin_I2C(0x20);
  if (ledExpanderReady) {
    ledExpander.writeGPIOAB(0);
    ledExpander.pinMode(SYSTEM_GREEN_PIN, OUTPUT);
    ledExpander.pinMode(ROOM_D_RED_PIN, OUTPUT);
    ledExpander.pinMode(ROOM_D_GREEN_PIN, OUTPUT);
  } else {
    Serial.println(F("LED expander missing at 0x20."));
  }
#endif

  readTemperatures();
  lastTemperatureRead = millis();
  lastLcdService = millis();
  updateOutputs(millis());
}

void loop() {
  unsigned long now = millis();
  readButtons(now);

  if (now - lastTemperatureRead >= 1000UL) {
    lastTemperatureRead = now;
    readTemperatures();
  }
  if (now - lastExitRead >= 70UL) {
    lastExitRead = now;
    readExit(nextExit);
    nextExit = 1 - nextExit;
  }

  serviceLcd(millis());
  updateOutputs(millis());
}
