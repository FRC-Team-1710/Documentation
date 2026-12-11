## Overview

`Shooter` controls the flywheel and adjustable hood. Its responsibilities include applying state-based targets, reporting whether the flywheel and hood are ready, and connecting the simulation to `FuelSim`.   

- **State-based control** selects targets and update periods by operating mode.
- **Dynamic targeting** uses `ShooterMath4` for scoring and passing solutions.
- **Shared IO interface** supports CTRE hardware and simulation implementations.

## Architecture

```text
Shooter (state machine and target application)
  └── ShooterIO
        ├── ShooterIOCTRE (TalonFX hardware)
        └── ShooterIOSIM (mechanism visualization and fuel simulation)
```

`Shooter` sends targets and reads measurements through `ShooterIO`; it does not access motor controllers directly.

| Dependency | Type | Purpose |
|---|---|---|
| `io` | `ShooterIO` | Hardware or simulation implementation |
| `consumer` | `TimesConsumer` | Reschedules the subsystem when its period changes |
| Fuel simulation | `FuelSim` | Supplied separately through `setFuelSim()` |

## State Machine

The active state is held in `m_currentState`. `SHOOT` and `PASS` take their targets from `ShooterMath4`; the other states use fixed enum values.

| State | Period | Flywheel target | Hood target |
|---|---:|---:|---:|
| `STOP` | 60 ms | 0 RPS | Minimum |
| `IDLE` | 60 ms | 0 RPS | Minimum |
| `SHOOT` | 20 ms | Scoring solution | Scoring solution |
| `PASS` | 20 ms | Passing solution | Passing solution |
| `TEST` | 20 ms | 40 RPS | Midpoint of hood limits |
| `TEST_FAST` | 20 ms | 85 RPS | Midpoint of hood limits |
| `TRENCH` | 20 ms | 0 RPS | Minimum |
| `CORNER` | 20 ms | 0 RPS | Minimum |
| `TOWER` | 20 ms | 0 RPS | Minimum |

When a state change uses a different period, the subsystem notifies `TimesConsumer` to reschedule it.

`setState()` ignores requests while testing or while override is enabled. `override(enabled, state)` sets the state and controls whether normal state changes are blocked. When testing is enabled, `setStateTesting()` is the state-changing method; `setState()` and `override()` return without changing the state.

## Dynamic Targeting

`ShooterMath4.calculate(robotPose)` updates scoring and passing solutions. In `SHOOT`, `Shooter` reads the scoring solution’s flywheel velocity and hood angle; in `PASS`, it reads the passing solution’s values. The scoring solution also contains a robot heading, which is not applied by `Shooter` itself.

The distance-to-target interpolation points are:

| Scoring distance | Flywheel | Hood | Passing distance | Flywheel | Hood |
|---:|---:|---:|---:|---:|---:|
| 1.51 m | 47 RPS | 14° | 0 m | 45 RPS | 40° |
| 1.65 m | 47.5 RPS | 14° | 1.51 m | 45 RPS | 40° |
| 2.01 m | 50 RPS | 18° | 2.24 m | 55 RPS | 43° |
| 2.53 m | 53 RPS | 20° | 3.67 m | 70 RPS | 46° |
| 3.02 m | 56.5 RPS | 22° | 5.36 m | 90 RPS | 47° |
| 3.50 m | 59.75 RPS | 23° |  |  |  |
| 4.00 m | 63.25 RPS | 24.5° |  |  |  |
| 4.51 m | 68 RPS | 26° |  |  |  |

SmartDashboard tuning mode replaces interpolated speed and angle with `tuning/speedTransferEfficiency` and `tuning/preferredMinArrivalAngleDeg`. See `ShooterMath4` for the targeting calculations and map details.

## Hardware Control

`ShooterIOCTRE` uses a `MotionMagicVelocityTorqueCurrentFOC` request for the flywheel leader and `MotionMagicVoltage` with FOC enabled for the hood. Hood targets are clamped to 10°–50°.

| Configuration | Flywheel | Hood |
|---|---:|---:|
| Control mode | Motion Magic Velocity Torque Current FOC | Motion Magic Voltage |
| kS | 4.6 | 0 |
| kV | 0.01 | 0 |
| kA | 0 | — |
| kP | 10 | 600 |
| kD | 0 | 0 |
| Cruise velocity | 100 | 5 |
| Acceleration | 85 | 5 |
| Neutral mode | Coast | Coast |
| Current limits | 60 A supply; 80 A stator | — |

The left flywheel leader drives three followers: one aligned and two opposed. The hood sensor-to-mechanism ratio is `5 × 5 × (70/11)`, and its motor position is initialized to the 10° minimum.

Basic flywheel and hood status signals, plus the flywheel reference-slope signal, are refreshed at 50 Hz. The leader’s torque-current signal is set to 200 Hz, and the TalonFX devices use `optimizeBusUtilization()`.

## Readiness

`isAtTargetVelocity()` uses the flywheel’s closed-loop reference slope on real hardware, not measured velocity error:

```java
Math.abs(m_flywheelSetpointVelocitySignal.getValueAsDouble()) <= 2.5
```

On real hardware it reports not-ready until 100 ms after a state change, then checks the slope. Outside real mode it reports ready after that delay.

`isHoodAtTargetAngle()` checks whether measured hood position is within 2.5° of its target on real hardware. Outside real mode it reports ready.

## Simulation

`ShooterIOSIM` updates two flywheel visual mechanisms and a hood mechanism, and publishes them to SmartDashboard. It stores commanded flywheel velocity and a clamped hood target; its velocity getter returns the commanded target rather than a simulated measurement.

When a `FuelSim` instance is provided and shooting is enabled, five debouncers govern fuel spawning. The simulation uses the current shooter solution to calculate launch direction and speed, removes fuel from storage, and logs remaining and scored fuel. A SmartDashboard `tuning/ShooterMult` value (default `0.201`) scales the simulated launch velocity.

## IO Comparison

| Operation | CTRE | Simulation |
|---|---|---|
| Flywheel target | Commands the leader with Motion Magic | Stores the target velocity |
| Flywheel velocity | Average absolute velocity of four motors | Returns the stored target |
| Hood target | Motion Magic position, clamped to 10°–50° | Stores a clamped target angle |
| Hood position | Reads motor position | Returns the stored target angle |
| Fuel simulation | Not used | Spawns and removes fuel through `FuelSim` |
| `stop()` | Inherits the interface’s no-op default | Sets stored velocity to zero |

**Important:** Calling `stop()` through CTRE IO does not stop the hardware motors. The CTRE implementation stops the flywheel leader when it receives a zero velocity target.

## Logging

`Shooter` marks its IO, current state, target velocity, hood target, and readiness checks as critical; `m_shouldOverride` is logged at INFO importance. Motor references in CTRE IO are also marked critical.

Simulation publishes the flywheel and hood mechanisms, while `ShooterMath4` publishes shot-solution telemetry. SmartDashboard tuning keys include `tuning/ShooterMult`, `tuning/preferredMinArrivalAngleDeg`, `tuning/speedTransferEfficiency`, and `tuning/tuningShooter`.  