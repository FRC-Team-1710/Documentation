## Overview

`ShooterMath4` converts the robot’s field pose into shooter targets. It recalculates scoring and passing parameters whenever the drivetrain publishes a new pose.

- **Scoring calculations** produce a flywheel speed, hood angle, and target-facing robot heading.
- **Passing calculations** produce flywheel speed and hood angle for a pass.
- **Interpolated maps** translate robot distance into tuned mechanical targets.
- **SmartDashboard tuning** can temporarily replace the lookup maps with manual values.

## Architecture

```text
Robot pose
  └── ShooterMath4.calculate(Pose2d)
        ├── Scoring solution
        └── Passing solution
              ↓
        Shooter reads the current solutions
```

`CommandSwerveDrivetrain` calls `ShooterMath4.calculate(getPose())` during its periodic control cycle.

The shooter subsystem reads the resulting public static values:

- `ShooterMath4.currentSolution`
- `ShooterMath4.currentPassingSolution`
- `ShooterMath4.currentPose`

The class uses `Alliance.redAlliance` to select either the blue or red hub.

## Output Types

### `ShooterSolution`

The scoring solution contains all information needed for a shot:

| Field | Type | Purpose |
|---|---|---|
| `robotHeading` | `Rotation2d` | Direction from the robot toward the hub |
| `hoodAngle` | `Angle` | Hood position |
| `flywheelOmega` | `AngularVelocity` | Flywheel target speed |

### `SimpleSolution`

The passing solution contains only the mechanical targets:

| Field | Type | Purpose |
|---|---|---|
| `hoodAngle` | `Angle` | Hood position |
| `flywheelOmega` | `AngularVelocity` | Flywheel target speed |

## Scoring Calculation

For a scoring shot, `ShooterMath4`:

1. Stores the current robot pose.
2. Selects the alliance hub center.
3. Calculates the distance from the robot to the hub.
4. Interpolates the hood angle and flywheel speed.
5. Calculates the heading directly toward the hub.

The scoring target maps are:

| Distance | Flywheel | Hood |
|---:|---:|---:|
| 1.51 m | 47 RPS | 14° |
| 1.65 m | 47.5 RPS | 14° |
| 2.01 m | 50 RPS | 18° |
| 2.53 m | 53 RPS | 20° |
| 3.02 m | 56.5 RPS | 22° |
| 3.50 m | 59.75 RPS | 23° |
| 4.00 m | 63.25 RPS | 24.5° |
| 4.51 m | 68 RPS | 26° |

Within the map range, WPILib interpolation supplies values between neighboring entries. The robot heading is always calculated independently from the target maps.

## Passing Calculation

Passing uses a separate simple distance measurement:

```text
Passing distance =
    absolute(robot X - alliance hub X)
    + 12 inches
```

The passing map is:

| Distance | Flywheel | Hood |
|---:|---:|---:|
| 0 m | 45 RPS | 40° |
| 1.51 m | 45 RPS | 40° |
| 2.24 m | 55 RPS | 43° |
| 3.67 m | 70 RPS | 46° |
| 5.36 m | 90 RPS | 47° |

The passing solution does not include a robot heading.

## Alliance Selection

Alliance selection is provided by `Alliance.redAlliance`.

| Alliance | Hub target |
|---|---|
| Blue | `FieldConstants.kHubCenterBlue` |
| Red | `FieldConstants.kHubCenterRed` |

The alliance state is updated during robot initialization and whenever autonomous or teleop begins.

## SmartDashboard Tuning

When `tuning/tuningShooter` is true, both the scoring and passing calculations replace interpolated targets with:

| Key | Value |
|---|---|
| `tuning/preferredMinArrivalAngleDeg` | Manual hood angle |
| `tuning/speedTransferEfficiency` | Manual flywheel speed |

The robot heading still comes from the robot and hub positions while tuning mode is active.

The class initializes these SmartDashboard values:

- `tuning/preferredMinArrivalAngleDeg`
- `tuning/speedTransferEfficiency`
- `tuning/tuningShooter`

## Logging

When INFO logging is enabled, `ShooterMath4` publishes:

| Key | Information |
|---|---|
| `ShotSolution/Scoring/Heading` | Target robot heading |
| `ShotSolution/Scoring/Angle` | Scoring hood angle |
| `ShotSolution/Scoring/Omega` | Scoring flywheel speed |
| `ShotSolution/Passing/Angle` | Passing hood angle |
| `ShotSolution/Passing/Omega` | Passing flywheel speed |
| `SHOTDIST` | Distance to the alliance hub |
| `PASSDIST` | Passing calculation distance |

## Relationship to the Shooter Subsystem

`ShooterMath4` only calculates targets. It does not command motors or change shooter states.

- `SHOOT` reads `currentSolution`.
- `PASS` reads `currentPassingSolution`.
- `ShooterIOSIM` uses `currentSolution` when spawning fuel.
- `Shooter` sends the resulting targets through `ShooterIO`.