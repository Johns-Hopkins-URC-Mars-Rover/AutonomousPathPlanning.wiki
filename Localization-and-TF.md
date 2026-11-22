# Localization and TF

## Frame model

The supported physical tree is:

```mermaid
flowchart LR
  map --> odom --> base_link --> chassis
  chassis --> gps_link
  chassis --> imu_link
  chassis --> zed_camera_link
  zed_camera_link --> zed_camera_center
  zed_camera_center --> camera_frames[ZED camera and optical frames]
  chassis --> wheel_frames[hub and wheel frames]
```

`map` is the global, GPS-corrected frame. `odom` is the smooth local frame. `base_link` is rigidly attached to the rover. Sensor frames describe where measurements originate. This hierarchy follows [REP 105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst), while axes/units follow [REP 103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst).

The transform `map -> base_link` is not separately published. TF composes it from `map -> odom -> base_link`.

## Local EKF

Node: `/local_ekf_node`

Output: `/odometry/local`

TF: `odom -> base_link`

Configuration:

- 20 Hz;
- `two_d_mode: true`;
- `world_frame: odom`;
- wheel odometry twist: forward/lateral velocity and yaw rate;
- ZED odometry twist: forward/lateral velocity and yaw rate;
- Madgwick IMU: angular rates and planar linear acceleration.

The local filter deliberately excludes GPS. Its role is smooth short-term motion for Nav2 control, even if the estimate drifts over longer distances.

## NavSat transform

Node: `/navsat_transform_node`

Inputs:

- `/gps/fix` — geographic position;
- `/imu/data` — corrected, earth-referenced ENU orientation;
- `/odometry/global` — global EKF pose estimate.

Outputs/services:

- `/odometry/gps` — GPS expressed as Cartesian odometry in the map/world frame;
- `/gps/filtered` — filtered geographic position;
- `/fromLL` — latitude/longitude to map coordinate conversion;
- `/toLL` — inverse conversion;
- datum/UTM-related services supplied by `robot_localization`.

`zero_altitude: true` and both EKFs' `two_d_mode: true` make the navigation state planar. `use_odometry_yaw: false` means the heading input is the corrected IMU, not an integrated odometry heading.

The official [`robot_localization` GPS guide](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/integrating_gps.rst) explains the required GPS, heading, and world-frame pose inputs and the east-zero ENU convention.

## Global EKF

Node: `/global_ekf_node`

Output: `/odometry/global`

TF: `map -> odom`

The global filter fuses the same continuous wheel/ZED motion sources, the corrected IMU yaw/rates/acceleration, and `x/y` position from `/odometry/gps`. It uses `world_frame: map`, allowing GPS to correct accumulated local drift without making `odom -> base_link` discontinuous.

## Why sensor configuration arrays matter

Each `*_config` array selects elements of the 15-state vector in this order:

```text
x, y, z,
roll, pitch, yaw,
vx, vy, vz,
vroll, vpitch, vyaw,
ax, ay, az
```

Only enable quantities a sensor truly measures in a trustworthy frame. `robot_localization` transforms incoming data into the configured frames before fusion; its [sensor preparation guide](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/preparing_sensor_data.rst) explains frame semantics and covariance requirements.

## Sensor mount transforms

The full URDF currently places:

| Frame | Parent | Translation (m) | Rotation |
| --- | --- | --- | --- |
| `gps_link` | `chassis` | `[-0.1524, 0.025, 0.1238]` | identity |
| `imu_link` | `chassis` | `[-0.1524, -0.025, 0.1238]` | identity |
| `zed_camera_link` | `chassis` | `[0.2921, 0, 0.10]` | identity |
| `zed_camera_optical_frame` | `zed_camera_link` | `[0, 0, 0]` | optical-frame rotation |

These values must match measured hardware. The optical-frame rotation is correct: camera optical convention is `z` forward, `x` right, `y` down.

For a headless sensor computer, `sensor_mounts.launch.py` can publish measured `base_link` sensor transforms from JSON, but it refuses to run unless the file has `verified: true`. Never run it simultaneously with a URDF publisher that owns the same child frames.

## Verification

```bash
ros2 topic hz /odometry/local
ros2 topic hz /odometry/global
ros2 topic hz /odometry/gps

ros2 run tf2_ros tf2_echo map odom
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo base_link imu_link
ros2 run tf2_ros tf2_echo base_link gps_link
ros2 run tf2_ros tf2_echo base_link zed_camera_link
```

Generate a complete graph:

```bash
ros2 run tf2_tools view_frames
```

Expected dynamic ownership is one authority for `map -> odom` and one for `odom -> base_link`. Duplicate TF publishers cause unstable transforms and intermittent sensor-filter failures.

## Readiness utility

`ros2 run rover_navigation wait_for_localization` is an optional diagnostic gate. It requires fresh, finite `/odometry/local`, `/odometry/global`, and `/odometry/gps` messages plus fresh `map -> odom -> base_link` transforms. It is not currently wired into the standard navigation launch.
