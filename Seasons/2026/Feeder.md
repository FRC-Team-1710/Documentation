## Overview

The `Feeder` moves game pieces from the indexer to the shooter. It is a small state machine with a single motor output and a hardware-independent IO interface.

- **State-based control** selects between stopped and feeding behavior.
- **Dynamic scheduling** allows feeding to run faster than idle operation.
- **Shared IO abstraction** supports CTRE hardware and simulation.

## Architecture

```text
Feeder (state machine)
  └── FeederIO
        ├── FeederIOCTRE (TalonFX hardware)
        └── FeederIOSIM (wheel mechanism visualization)
```

`Feeder` does not access motor controllers directly. It sends a normalized motor percentage through `FeederIO` and calls `update()` each scheduler cycle.

| Dependency | Type | Purpose |
|---|---|---|
| `io` | `FeederIO` | Hardware or simulation implementation |
| `consumer` | `TimesConsumer` | Reschedules the subsystem when its period changes |

## State Machine

The active state is held in `m_currentState`, starting at `STOP`.

| State | Period | Motor output |
|---|---:|---:|
| `STOP` | 60 ms | 0 |
| `FEEDING` | 20 ms | 0.75 |

`setState()` changes the state unless testing mode is enabled. If the requested state uses a different period, `TimesConsumer` reschedules `Subsystems.Feeder`.

Testing mode is enabled with `setTesting(true)`. Normal `setState()` calls are ignored until testing is disabled, and only `setStateTesting()` can change the state.

The `FEEDING` and default branches currently apply the state output in the same way; the switch documents the state behavior and preserves an expansion point for separate feeder modes.

## Hardware Control

`FeederIOCTRE` controls one TalonFX using a FOC-enabled `VoltageOut` request:

```java
m_feederMotor.setControl(
    m_feederVoltageOutput.withOutput(12 * percent));
```

State outputs are normalized percentages:

- `0` is stopped.
- `0.75` applies 9 volts.
- Negative values reverse the feeder.

| Configuration | Value |
|---|---|
| Neutral mode | Brake |
| Positive direction | Counter-clockwise |
| Stator current limit | 160 A |
| Status-signal frequency | 50 Hz |
| Voltage control | FOC enabled |

The feeder motor refreshes cached status signals at 50 Hz and uses `optimizeBusUtilization()` to reduce CAN traffic.

## Simulation

`FeederIOSIM` stores the normalized feeder output and converts it to a visual wheel speed.

```text
m_velocity = percent
Displayed speed = percent × 6000 RPM
```

For example, `FEEDING` at `0.75` produces a visual speed of 4500 RPM. The simulated wheel is published to SmartDashboard as `Feeder`.

The simulation does not model motor torque, current, belt motion, or fuel transport.

## IO Comparison

| Operation | CTRE | Simulation |
|---|---|---|
| Motor command | 12 volts × normalized output | Stores normalized output |
| Visualization | None | Rotates `WheelMechanism` |
| Sensor feedback | Status signals refresh, but no getters are exposed | Not implemented |
| Update | Refreshes TalonFX signals | Updates wheel angle and SmartDashboard |

## Logging

`Feeder` and both IO implementations use Epilogue `@Logged` annotations.

| Field | Importance |
|---|---|
| `m_io` | CRITICAL |
| `m_currentState` | CRITICAL |
| Feeder TalonFX | CRITICAL |
| Status signals and voltage request | Not logged |
| Testing flag and scheduler consumer | Not logged |
