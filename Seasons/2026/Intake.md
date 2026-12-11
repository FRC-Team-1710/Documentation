## Overview

`Intake` coordinates the roller assembly and deployment arm. It selects motion targets by state, monitors for roller jams and a stuck arm, and drives either CTRE hardware or a simulation backend through `IntakeIO`.

- **State-driven control** sets arm angle, roller output, and deployment motion constraints.
- **Jam and stuck monitoring** use current, velocity, and timed debouncers.
- **Bump override** runs the rollers in reverse without changing the active state.

## Architecture

Text

```
Intake (state machine and recovery logic)
  └── IntakeIO
        ├── IntakeIOCTRE (TalonFX hardware)
        └── IntakeIOSIM (arm physics and mechanism visualization)
```

`Intake` communicates with motors and sensors through `IntakeIO`.

|Dependency|Type|Purpose|
|---|---|---|
|`io`|`IntakeIO`|Hardware or simulation backend|
|`consumer`|`TimesConsumer`|Reschedules the subsystem when its period changes|
|`bumpSupplier`|`BooleanSupplier`|Activates the reverse-roller override|

## State Machine

Each state sets a deployment target, roller speed, and deployment velocity and acceleration constraints. `setState()` changes the state unless testing is enabled; `setStateTesting()` works only in testing mode. A state change with a different period notifies `TimesConsumer`.

|State|Arm target|Roller output|Period|
|---|---|---|---|
|`Up`|0.29 rot|0|Frequent|
|`UpAndIntake`|0.29 rot|0.7|Frequent|
|`Half`|0.15 rot|0.7|Frequent|
|`Down`|0 rot|0|Frequent|
|`Jostle`|0.05 ↔ 0.125 rot|0.7|Infrequent|
|`Jammed`|0 rot|−0.3|Infrequent|
|`Intaking`|0 rot|0.7|Infrequent|
|`IntakingAuto`|0 rot|0.7|Infrequent|

The current source refers to `IntakeConstants.kFrequentInterval` and `kInfrequentInterval`, but those constants are not present in the checked `IntakeConstants.java`; the actual periods therefore need to be verified.

When `bumpSupplier` is true, `periodic()` commands the rollers to −1.0 instead of running the normal roller and jam logic. Deployment control continues according to the active state.

## Jam and Stuck Recovery

Roller jam detection runs only in `Intaking`. It requires roller current at or above the configured threshold and velocity at or below the speed threshold. After the detection delay, a persistent jam starts a timed reversal using the `Jammed` state’s −0.3 output. The `m_wasJammed` flag keeps the reversal active until its timer completes.

Stuck detection runs only in `Up`. After a settling delay, sustained deployment current above the threshold commands the arm down for a timed interval, then resumes the `Up` target. Other states clear the stuck-detection timers and flag.

**Configuration caveat:** In the current constants, the roller jam threshold is 10,000,000 A and the jam persistence time is 100,000 seconds. Those values make automatic jam recovery effectively inactive. The stuck threshold is 100 A; its detection delay and recovery interval are 0.5 seconds, with a 0.1-second persistence time.

In `Jostle`, the arm switches between its two targets when the deployment Motion Magic reference slope is exactly zero.

## Hardware Control

`IntakeIOCTRE` uses `DynamicMotionMagicVoltage` with FOC for deployment and `VoltageOut` with FOC for the rollers. State roller speeds are scaled by 12 to produce the voltage request. The follower roller motor follows the leader in opposition.

|Configuration|Deployment|Rollers|
|---|---|---|
|Control|Dynamic Motion Magic Voltage|Open-loop Voltage Out|
|kG / kS / kV|0.4 / 0.05 / 6.25|—|
|kP / kI / kD / kA|0.75 / 0 / 0 / 0|—|
|Sensor-to-mechanism ratio|50:1|—|
|Current limits|70 A supply; 45 A stator|50 A supply; 80 A stator|
|Voltage ramp|—|0.0625 s|

The deployment motor starts at 0.29 rotations. A soft stop stops it if its measured position is below 0.0875 rotations and its target is the `Down` setpoint. Basic status signals and the deployment reference-slope signal are refreshed at 50 Hz; bus utilization is optimized on all three motors.

## Simulation

`IntakeIOSIM` contains a `SingleJointedArmSim` controlled by a profiled PID controller (`kP = 5`) and an `IntakeVisualSim` for the arm and rollers. Roller behavior is visual; dashboard values provide simulated roller velocity/current and deployment current for recovery testing.

**Implementation caveat:** `IntakeIO` declares `setAngle(angle, velocity, acceleration)`, but `IntakeIOSIM` only defines `setAngle(angle)`. Calls made by `Intake` through the interface therefore use the default no-op method, so the arm simulation does not receive its state targets as currently written. The simulation also uses fixed PID constraints rather than the per-state velocity and acceleration values.

## IO Comparison

|Operation|CTRE|Simulation|
|---|---|---|
|Deployment target|Dynamic Motion Magic with state constraints|Arm physics method exists, but does not match the interface signature|
|Roller output|Voltage request scaled from state speed|Updates roller visualization|
|Jam/stuck inputs|Motor current and velocity signals|SmartDashboard test values|
|Signal update|Refreshes cached TalonFX signals|No `update()` override|

## Logging

`Intake` logs its IO at CRITICAL importance, state and recovery flags at INFO, and `isJammed()` / `isStuck()` at CRITICAL. IO current and velocity inputs are DEBUG; the CTRE deployment angle setpoint is INFO. Simulation dashboard keys include `Intake/JamTest/Velocity`, `Intake/JamTest/Current`, `Intake/StuckTest/DeploymentCurrent`, and `ArmVisuals`.