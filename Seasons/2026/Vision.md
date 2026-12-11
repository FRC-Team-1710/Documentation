## Overview

The vision subsystem estimates the robot’s field-relative pose using PhotonVision and AprilTags, then adds accepted measurements to the drivetrain pose estimator.

- **AprilTag pose estimation** uses one `Vision` instance per physical pose camera.
- **Measurement filtering** rejects missing, stale, or ambiguous estimates.
- **Dynamic trust scaling** gives more confidence to close measurements with multiple visible tags.
- **Replay support** stores pose, timestamp, tag count, distance, and ambiguity values.

Fuel-camera processing exists as a placeholder but is not implemented.

## Architecture

```text
PhotonVision cameras
  └── Vision (one instance per pose camera)
        ├── PhotonCamera
        ├── PhotonPoseEstimator
        ├── HootAutoReplay
        └── CommandSwerveDrivetrain pose estimator
```

Each camera is configured in `VisionConstants.kPoseCameraConfigs`. `RobotContainer` creates one `Vision` object for every real-robot pose camera and cycles each camera every 20 ms. Simulation creates no camera objects.

| Dependency | Type | Purpose |
|---|---|---|
| `cameraName` | `String` | Exact PhotonVision NetworkTables camera name |
| `robotToCamera` | `Transform3d` | Mount position and orientation relative to the robot |
| `drivetrain` | `CommandSwerveDrivetrain` | Receives accepted vision measurements |

## Camera Configuration

| Camera | Mount location | Front-facing |
|---|---|---|
| `FrontLeft` | Forward and left | Yes |
| `FrontRight` | Forward and right | Yes |
| `BackLeft` | Rear and left | No |
| `BackRight` | Rear and right | No |

A separate `FuelCam` configuration exists, but `VisionIOFuel` contains no implementation.

## Pose Estimation

Each `Vision` instance creates a `PhotonPoseEstimator` using:

- The `FieldConstants.kAprilTags` field layout
- `PoseStrategy.MULTI_TAG_PNP_ON_COPROCESSOR`
- The camera’s robot-to-camera transform

The periodic cycle:

1. Fetches the latest PhotonVision result when not replaying.
2. Rejects results with no targets.
3. Optionally rejects measurements when disabled.
4. Estimates the robot pose.
5. Updates tag count, average tag distance, and ambiguity.
6. Filters and injects the estimate into the drivetrain.

`HootAutoReplay.update()` provides replay state for logs or simulation.

## Measurement Filtering

Raw estimates are cleared if:

- The camera returns no targets.
- The estimate is unavailable.
- A dashboard option enables rejection while disabled.
- The measurement is not passed to the drivetrain.

For accepted estimates:

- A measurement with no tags, timestamp, or nonzero pose is ignored.
- Single-tag measurements with ambiguity above `0.6` are rejected.
- Multi-tag measurements are not ambiguity-filtered.

> **Note:** `MAX_TAG_AMBIGUITY`, as well as the configured minimum and maximum standard deviations, are defined in `VisionConstants`, but only `BASE_XY_STD_DEV` and `MAX_TAG_AMBIGUITY` are currently used by the pose-fusion calculation.

## Pose Trust

The horizontal standard deviation starts at `0.4 m` per tag. It is adjusted using:

```text
XY standard deviation =
    base standard deviation
    ÷ tag count
    × 1.5 for teleop single-tag measurements
    × average tag distance²
```

More tags reduce uncertainty. Greater distance increases uncertainty more strongly because the scale is squared.

The resulting X and Y standard deviations are passed to the drivetrain as `N3` measurement values. Rotation standard deviation is fixed at `100000.0`, intentionally giving rotation from vision essentially no trust.

## Drivetrain Integration

Accepted measurements are supplied to:

```java
m_drivetrain.addVisionMeasurement(
    m_robotPose,
    m_robotPoseTimestamp,
    VecBuilder.fill(xyStdDev, xyStdDev, 100000.0));
```

The drivetrain converts the PhotonVision timestamp to the current FPGA time before adding the measurement to its pose estimator.

The drivetrain can be directed to apply vision heading once on the next accepted measurement. It then resets rotation using the vision pose plus 180°.

## Replay and Logging

The `HootAutoReplay` configuration records:

- Estimated robot pose
- Pose timestamp
- Tag count
- Average tag distance
- Pose ambiguity

Custom telemetry publishes:

| Key | Purpose |
|---|---|
| `<camera>/RawPose` | Estimated 3D robot pose before filtering |
| `<camera>/AcceptedPose` | 2D pose supplied to the drivetrain |
| `<camera>/XYStdDev` | Calculated horizontal measurement uncertainty |

Each pose and standard deviation is also available in its camera-specific SmartDashboard/NetworkTables path.

## Simulation

In simulation, `RobotContainer` creates no pose-camera objects. `Vision.periodic()` also skips PhotonVision input when `Utils.isReplay()` is active, allowing replay values to update instead.

`VisionIOFuel` is currently empty and has no fuel-camera behavior.

## Public State

Each camera instance exposes:

| Method | Information |
|---|---|
| `getRobotPose()` | Latest estimated field-relative pose |
| `getRobotPoseTimestamp()` | Timestamp in seconds |
| `getTagCount()` | Number of detected targets |
| `getAvgTagDistance()` | Average camera-to-tag distance |
| `getAmbiguity()` | Ambiguity of the best detected target |
| `isConnected()` | Whether the PhotonCamera is connected |
