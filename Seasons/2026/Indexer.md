## Overview

The `Indexer` moves game pieces toward the shooter and reverses briefly when a roller jam is detected.

- **State-driven motor control** — `IndexStates` supplies the motor speed and subsystem update period.
- **Automatic jam recovery** — debouncers require a persistent high-current, low-velocity condition before reversing the roller.
- **Simulation-ready IO** — `Indexer` uses the `IndexerIO` interface for both CTRE hardware and visual simulation.

## Architecture

```text
Indexer (state machine)
  └── IndexerIO
        ├── IndexerIOCTRE (TalonFX hardware)
        └── IndexerIOSIM (Mechanism2d visualization)
```

`Indexer` does not reference a motor controller directly. It sends normalized roller speeds to `IndexerIO` and receives sensor readings through the same interface.

| Dependency | Type | Purpose |
|---|---|---|
| `io` | `IndexerIO` | Hardware or simulation implementation |
| `consumer` | `TimesConsumer` | Reschedules the subsystem when its period changes |

## State Machine

The active state is held in `m_currentState`, starting at `Idle`.

| State | Period | Motor speed |
|---|---:|---:|
| `Idle` | 60 ms | 0 |
| `Indexing` | 20 ms | 0.5 |
| `Jammed` | 20 ms | −0.25 |

`setState()` changes the state unless testing mode is enabled. If the requested state uses a different period, `TimesConsumer` reschedules `Subsystems.Indexer`.

Testing mode is enabled with `setTesting(true)`. Normal `setState()` calls are then ignored, and only `setStateTesting()` can change the state.

## Jam Detection and Recovery

Jam detection runs only while the state is `Indexing`.

A jam is detected when both conditions remain true:

```text
Motor current >= 80 A
Motor velocity <= 10 RPS
```

Three debouncers control the recovery sequence:

| Timer | Purpose |
|---|---|
| `m_minimumJamTime` | Waits 0.5 seconds before enabling detection |
| `m_jamTime` | Requires the jam condition for 0.5 seconds |
| `m_jamUndoTime` | Runs reverse output for 0.5 seconds |

The sequence is:

1. Wait for the startup delay.
2. Detect a persistent jam.
3. Set `m_wasJammed = true`.
4. Command `Jammed` speed (`−0.25`) until the undo timer expires.
5. Reset the debouncers and resume `Indexing` speed (`0.5`).

Once a jam is detected, `m_wasJammed` keeps reversal active until the full undo interval finishes, even if the measured jam condition briefly clears.

> **Current implementation:** `IndexerIOCTRE` does not override `getIndexMotorCurrent()` or `getIndexMotorVelocity()`. Those methods therefore return the interface defaults of 0 A and 0 RPS, so hardware jam detection cannot currently detect a jam.

## Hardware Control

`IndexerIOCTRE` controls one TalonFX with a FOC-enabled `VoltageOut` request.

```java
m_indexerMotor.setControl(
    m_indexerVoltageOutput.withOutput(speed * 12));
```

State speeds are normalized values in the range `[-1.0, 1.0]` and are converted to volts.

| Configuration | Value |
|---|---|
| Neutral mode | Brake |
| Output direction | Counter-clockwise positive |
| Status-signal frequency | 50 Hz |
| Voltage control | FOC enabled |

The motor uses `TalonFXUtil.getBasicStatusSignals()` and `optimizeBusUtilization()` to reduce CAN bus traffic.

## Simulation

`IndexerIOSIM` stores the requested normalized motor speed and updates two `IndexerVisualSim` mechanisms. These mechanisms are published as:

- `Indexer Alpha Visual`
- `Indexer Beta Visual`

It also publishes telemetry named:

- `Indexer Alpha Speed`
- `Indexer Beta Speed`

The visual update uses `m_speed * 20`; no physics-backed motor simulation or simulated sensor values are implemented.

Like `IndexerIOCTRE`, `IndexerIOSIM` does not provide sensor getters. `isJammed()` receives zero current and zero velocity from the interface defaults.

## IO Comparison

| Operation | CTRE | Simulation |
|---|---|---|
| Motor command | Sets a voltage equal to `speed × 12` | Stores the normalized speed |
| Motor measurement | Expected sensor getter | Interface default |
| Update | Refreshes CTRE status signals | Updates visual mechanisms |
| Jam detection | Not currently functional | Not currently functional |

## Logging

`Indexer` and its IO implementations use Epilogue `@Logged` annotations.

| Field | Importance |
|---|---|
| `m_io` | CRITICAL |
| `m_currentState` | CRITICAL |
| `m_wasJammed` | INFO |
| `isJammed()` | INFO |
| Motor controller | CRITICAL |
| Status signals and motor configuration | Not logged |