# HeatPath route messages

These messages describe route choices in the classroom model. The second LCD row shows the current choice during an alarm. Serial Monitor emits an `EVAC:` line when the calculated route or arrow targets change. See the [serial diagnostics guide](serial-diagnostics.md) for exit sensor codes.

## How exits are selected

An exit is a candidate only when its published sensor state is clear. A Room A alarm or temperature sensor fault excludes Exit 1. A Room C alarm or temperature sensor fault excludes Exit 2. The room rules for B and D leave both exits eligible for sensor checks.

| LCD message | What the sketch found |
| --- | --- |
| `CHECKING EXITS` | At least one exit is still being checked. |
| `USE EXIT 1` or `USE EXIT 2` | Exactly one exit is eligible. Both arrows target it if servos are enabled. |
| `USE NEAREST EXIT` | Both exits are eligible. Each arrow targets the closer exit in the model. |
| `NO VERIFIED EXIT` | No exit is eligible, and an exit sensor fault or a temperature fault mapped to an exit is present. |
| `NO SAFE EXIT` | No exit is eligible, and the preceding fault condition is absent. |
