# HeatPath serial diagnostics

Open Serial Monitor at **9600 baud**. The sketch prints temperature and exit status at startup and about once per second afterward.

```text
A=23.1C B=23.6C C=24.0C D=23.8C E1=OK E2=OK
```

The letters identify the four rooms. Temperatures are in Celsius. `C!` after a reading means the sketch has confirmed a temperature sensor fault for that room.

| Exit code | Meaning |
| --- | --- |
| `...` | The sketch is still checking the exit. |
| `OK` | The sensor reports the model exit clear. |
| `BLKD` | The sensor reports an obstruction. |
| `FLT` | The sketch has detected an exit sensor fault. |

An `EVAC:` line is emitted when the route or arrow targets change. If the LCD is blank, look for `LCD failed: check wiring and run I2CexpDiag.` An `I2C timeout: restarting LCD.` line means the sketch detected a bus timeout and is attempting to reinitialize the display.

## Interpreting ultrasonic readings

The sketch alternates between Exit 1 and Exit 2 at roughly 70 ms intervals. It publishes a new exit state after three consecutive matching readings for that exit. Serial Monitor prints the last published states on its separate one-second schedule.

- `BLKD` starts at a measured distance of 15 cm or less. Once blocked, the exit remains blocked until a valid reading reaches at least 18 cm, or a different state is confirmed.
- ECHO already high before the trigger, or no rising edge within 5 ms, produces a fault reading.
- If ECHO rises and stays high past 25 ms, the current sketch treats that reading as clear. See [issue #3](https://github.com/bodongg/Arduino.EXE/issues/3) for the planned bench verification.
