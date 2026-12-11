## Overview

`Leds` monitors robot conditions and controls LED indicators through an external Arduino connected over SPI. It converts robot states into prioritized command values that determine the displayed LED patterns.

- State-based indicators display shooter readiness, intake activity, and robot conditions.
    
- Priority-based selection ensures only the highest-priority active condition determines the LED command.
    
- Manual override allows commands to be selected through SmartDashboard.
    

## Architecture

text

```
Leds (condition detection and command selection)
  ├── Superstructure (shooter readiness and intake state)
  ├── MatchState / Alliance (autonomous winner)
  ├── DriverStation / RobotController (robot conditions)
  └── SPI
        └── Arduino LED Controller
```

`Leds` handles condition detection and command selection, while the Arduino handles the actual LED patterns.

|Dependency|Type|Purpose|
|---|---|---|
|`superstructure`|`Superstructure`|Provides shooter readiness and intake state information|
|`spi`|`SPI`|Communicates with the Arduino LED controller|
|`MatchState`|Static state|Provides autonomous winner information|
|`Alliance`|Static state|Determines the robot's alliance|

SPI uses onboard chip select 0, Mode 3, a 500 kHz clock, and active-low chip select.

## LED State Detection

The `set()` method updates eight boolean inputs representing robot conditions.

|Index|Condition|Description|
|---|---|---|
|0|Autonomous winner present|Activates the temporary winner indication.|
|1|Winning alliance matches|Determines the winner's LED command relative to the robot's alliance.|
|2|Can shoot|Shooter is requested, flywheel is ready, and drivetrain is aligned.|
|3|Cannot shoot|Shooter is requested, but flywheel or drivetrain is not ready.|
|4|Intake active|Current Superstructure state uses the intake.|
|5|Brownout|Robot controller detects a brownout.|
|6|Driver Station disconnected|Driver Station is not attached.|
|7|Disabled|Robot is disabled.|

All conditions are logged through Epilogue telemetry.

### Autonomous Winner Indication

When an autonomous winner becomes available, a timer starts and the winner indication takes priority over every other condition for three seconds.

The selected command depends on whether the winning alliance matches the robot's alliance.

## Command Selection

The `encoder()` method converts the boolean inputs into a single integer command.

When manual mode is disabled, priority is:

|Priority|Condition|Command|
|---|---|---|
|1|Autonomous winner|0 or 1|
|2|Can shoot|2|
|3|Cannot shoot|3|
|4|Intake active|4|
|5|Brownout|5|
|6|Driver Station disconnected|6|
|7|Disabled|7|

The first active condition determines the command; lower-priority conditions are ignored.

When manual mode is enabled, the command is taken directly from `Leds/manualNum` instead.

## Hardware Communication

### SPI Transmission

`sendData(int value)` converts the selected command into a single byte and transmits it to the Arduino.

- Only the lowest 8 bits of the command are transmitted.
    
- Transmission uses the configured SPI interface.
    
- The command value is logged through Epilogue.
    

The Arduino interprets the received value and controls the corresponding LED pattern.

## Periodic Execution

`periodic()` performs three operations in sequence:

1. `set()` – Reads robot conditions and updates the boolean inputs.
    
2. `encoder()` – Selects the highest-priority condition or manual command.
    
3. `sendData()` – Transmits the selected command to the Arduino.
    

This process continuously updates the LED indicators.

## SmartDashboard Controls

|Key|Type|Purpose|
|---|---|---|
|`Leds/manual`|Boolean|Enables manual LED control.|
|`Leds/manualNum`|Number|Sets the command transmitted in manual mode.|

## Logging

|Signal|Description|
|---|---|
|`LEDBooleans/0–7`|Current state of each LED condition.|
|`LEDBooleans/CommandValue`|Selected command transmitted to the Arduino.|

## Implementation Notes

- The autonomous winner timer starts when a winner first becomes available but is not reset if the winner changes.
    
- The winner indication lasts three seconds; afterward, normal priority selection resumes.
    
- Manual commands are transmitted without validating whether the Arduino supports the selected value.
    
- The `Leds` class does not directly control individual LEDs; all LED pattern interpretation happens on the Arduino.