I’m tracing the repository’s Epilogue setup and custom telemetry usage so this guide teaches the project’s actual logging patterns, not a generic WPILib checklist.

# Logging

## Overview

The robot combines two logging systems:

- **Epilogue** — automatically records annotated Java fields and methods.
- **Custom telemetry** — explicitly publishes values using `Robot.telemetry().log(...)`.
- **SmartDashboard** — provides tuning values and mechanism visualization; it is less important than Epilogue for recorded match data.

`DataLogManager` starts alongside Epilogue, and the Epilogue backend writes to NetworkTables and the WPILib data log.

## Configuration

`Robot` configures Epilogue in the constructor:

| Setting | Real Robot | Simulation |
|---|---|---|
| Minimum importance | INFO | DEBUG |
| Backend | NetworkTables | NetworkTables |
| Root table | `Robot` | `Robot` |
| Logging period | 20 ms | 20 ms |
| Error handling | Print errors | Crash on errors |

The Epilogue updater is registered with the custom dynamic scheduler instead of relying on WPILib’s normal subsystem model.

Custom logs use `Epilogue.getConfig().backend.getNested("Outputs")`:

```java
Robot.telemetry().log("Alliance/RedAlliance", Alliance.redAlliance);
```

These values appear beneath `Outputs` in NetworkTables.

## Importance Levels

Use the smallest level that still provides useful data.

| Level | When to use it |
|---|---|
| `CRITICAL` | State, targets, readiness, active IO implementation, motor references, and other values needed to understand the robot’s behavior |
| `INFO` | Helpful match or tuning information such as alliance state, target angle, target speed, and mechanism state |
| `DEBUG` | Detailed sensor or simulation values that are mostly useful during debugging |

Real mode records INFO and above. Simulation records DEBUG and above.

## Automatic Epilogue Logging

Add `@Logged` to a class and Epilogue will inspect its fields and methods.

```java
@Logged
public class Shooter {
    @Logged(importance = Importance.CRITICAL)
    private SHOOTER_STATE m_currentState;
}
```

A method can also have an importance:

```java
@Logged(importance = Importance.CRITICAL)
public boolean isAtTargetVelocity() {
    return ...;
}
```

Methods such as `isJammed()` and `isHoodAtTargetAngle()` are logged because they represent useful subsystem decisions, not because Epilogue requires it.

Fields and methods that do not need logging should use `@NotLogged`:

```java
@NotLogged
private final TimesConsumer m_timesConsumer;
```

This repository excludes controllers, debouncers, timers, requests, scheduler objects, testing flags, status-signal arrays, and other implementation-only objects.

## What to Log in a Subsystem

Log values that help future programmers answer:

- Which state is active?
- What target is the subsystem trying to reach?
- Is that target reached?
- What implementation is currently running?
- Is a recovery or override behavior active?

Useful examples:

| Subsystem | Logged fields |
|---|---|
| Shooter | IO implementation, current state, target velocity, hood target, velocity readiness, hood readiness |
| Intake | IO implementation, arm state, jam/stuck flags, jam/stuck methods |
| Indexer | IO implementation, current state, `m_wasJammed`, `isJammed()` |
| Feeder | IO implementation, current state |
| Superstructure | Wanted state, current state, addable states, readiness and wait behavior |
| Drivetrain | Drive state, requested speeds, target pose, speed limits |

Sensor measurements from IO implementations are generally logged at DEBUG importance.

## Custom Output Logging

Use `Robot.telemetry().log(...)` for values that are calculated outside an annotated field or need a custom path.

```java
Robot.telemetry().log("Alliance/RedAlliance", Alliance.redAlliance);
Robot.telemetry().log("FuelLeft", m_fuelSim.getCurrentFuelStorage());
Robot.telemetry().log("FuelScored", FuelSim.Hub.BLUE_HUB.getScore());
```

Use slash-separated paths to group related values:

```text
Outputs/
  MatchState/
  ShotSolution/
  LEDBooleans/
  Vision/
  Alliance/
```

For WPILib structs, provide the struct as the third argument:

```java
Robot.telemetry().log("Vision/RawPose", estimatedPose, Pose3d.struct);
Robot.telemetry().log("Vision/AcceptedPose", pose, Pose2d.struct);
```

The custom logger can also guard expensive output:

```java
if (Epilogue.shouldLog(Importance.INFO)) {
    Robot.telemetry().log("ShotSolution/Scoring/Omega", velocity);
}
```

This avoids constructing or publishing detailed values unless INFO logging is active.

## SmartDashboard

Use `SmartDashboard` for values that programmers need to view or change interactively.

Common uses include:

- Entering tuning values.
- Enabling test or tuning modes.
- Triggering simulation resets.
- Publishing mechanism visualizations.
- Controlling manual dashboard behavior.

Example:

```java
SmartDashboard.putBoolean("tuning/tuningShooter", false);
SmartDashboard.putNumber("tuning/speedTransferEfficiency", 0);
```

Read tuning values only after defining defaults:

```java
SmartDashboard.getNumber("tuning/speedTransferEfficiency", 0);
```

SmartDashboard is convenient for testing and visualization, but Epilogue or `Robot.telemetry()` should be used for match-relevant recorded data.

## Custom TalonFX Logging

The project has a custom Epilogue logger for every `TalonFX`:

```java
@CustomLoggerFor(TalonFX.class)
public class TalonFXLogger extends ClassSpecificLogger<TalonFX>
```

It automatically records:

- Velocity
- Position
- Stator current
- Supply current
- Motor voltage
- Closed-loop reference
- Closed-loop error, at INFO importance or above

This means motor references do not need an individual custom `Robot.telemetry().log(...)` call for the common values. It also avoids refreshing signals already refreshed by each IO implementation.

## Adding Logging to a New Subsystem

1. Add `@Logged` to the subsystem and IO classes.
2. Mark the active state, target fields, IO implementation, and readiness flags with an importance.
3. Add `@Logged` to methods that represent decisions or status.
4. Mark internal plumbing with `@NotLogged`.
5. Put calculated or custom output beneath `Robot.telemetry()` using slash-separated paths.
6. Put interactive tuning and simulation controls in `SmartDashboard`.
7. Use DEBUG for repetitive sensor detail, INFO for useful match state, and CRITICAL for state that is essential to diagnosing behavior.

> **Avoid logging objects just because they are fields.** Debouncers, controllers, scheduler callbacks, motor requests, and status-signal caches can add noise or require repeated unnecessary work. Log the state they produce instead.