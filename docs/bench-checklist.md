# HeatPath bench checklist

Run these checks on the Arduino Uno R3 classroom model with the default sketch settings. Record the observation for each check and note any wiring or configuration differences.

| Check | Action | Expected result |
| --- | --- | --- |
| Start-up | Reset the Uno with both exit sensors connected and unobstructed. | The LCD reports `CHECKING EXITS` while the exit states settle. If both exits report clear and the room readings are normal, it shows `SYSTEM READY` and `ALL EXITS CLEAR`. |
| Temperature readings | Open Serial Monitor at 9600 baud. | The sketch prints a temperature for each room, labeled `A` through `D`, and both exit states at about one-second intervals. |
| Room A button | With normal room readings, press and hold the Room A button briefly, then release it. Keep both model exits clear. | The display reports `FIRE: ROOM A` and `USE EXIT 2`. The alarm stays latched after release. |
| Reset | Release all room buttons and press RESET. | The previous button alarm clears. The model checks the exits again before reporting ready. |

If the LCD is blank, check Serial Monitor for an LCD initialization message before repeating the checks.
