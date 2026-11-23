# System Architecture

The repository uses separation of responsibility as its main architectural rule. Sensor drivers publish measurements; state estimators own the dynamic world transforms; Nav2 owns planning, local control, recovery, and costmaps; the downstream base controller owns wheel actuation.

## Runtime layers

| Layer | Implementation | Responsibility |
| --- | --- | --- |
| Hardware input | `icm20948_imu_interface`, `l76x_gps_interface`, official ZED wrapper | Publish measurements with timestamps, frames, units, and covariance |
| Heading | `imu_filter_madgwick` | Fuse accelerometer, gyroscope, and magnetometer into an ENU orientation |
| Robot geometry | `rover_description` + `robot_state_publisher` | Publish fixed and joint transforms from the URDF |
| State estimation | `rover_localization` + system `robot_localization` binaries | Produce continuous local odometry, GPS-corrected global odometry, and `map -> odom -> base_link` |
| Environment | Nav2 costmaps | Convert the ZED point cloud into 2D obstacle and inflated-cost layers |
| Navigation | `rover_navigation` + Nav2 | Convert GPS targets, plan, control, recover, and validate arrival |
| Actuation | External physical base controller | Consume velocity commands and publish encoder odometry |
| Orchestration | `rover_bringup` | Launch enabled sensors, state publisher, heading filter, and localization |

## Why the system uses two EKFs

The local EKF fuses high-frequency sensor data from the IMU and wheel odometry to estimate the rover's position and orientation in the odom frame. It publishes the `odom -> base_link` transform, providing a smooth, continuous estimate of the rover's motion without sudden jumps. Although this estimate may accumulate drift over time due to wheel slip and sensor integration errors, its continuity makes it well-suited for local motion control, obstacle avoidance, and maintaining the local costmap.

The global EKF additionally fuses GPS-derived position and publishes `map -> odom`. GPS can correct long-term drift but can also move discontinuously. Keeping the correction above `odom` preserves a smooth local frame while maintaining a globally useful `map` frame. This is the dual-filter pattern recommended by the official [`robot_localization` GPS integration guide](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/doc/integrating_gps.rst) and matches [REP 105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst).

## Transform ownership

Every dynamic transform must have exactly one authority:

| Transform | Owner | Relevant setting |
| --- | --- | --- |
| `map -> odom` | Global EKF | `world_frame: map`, `publish_tf: true` |
| `odom -> base_link` | Local EKF | `world_frame: odom`, `publish_tf: true` |
| `base_link -> chassis -> sensors/wheels` | `robot_state_publisher` | Full rover URDF |
| ZED internal optical frames | ZED wrapper's URDF publisher | `publish_urdf` remains enabled |

The ZED wrapper is launched with `publish_tf:=false` and `publish_map_tf:=false`, and the differential-drive configuration has `enable_odom_tf: false`. Those settings prevent duplicate `map -> odom` or `odom -> base_link` publishers. Stereolabs documents these controls in its [positional-tracking reference](https://docs.stereolabs.com/docs/integrations/ros-2/zed-stereo-node/).

## Command ownership

ROS mobile-base convention is:

- positive `linear.x`: physical forward;
- negative `linear.x`: physical reverse;
- positive `angular.z`: counter-clockwise viewed from above.

`rover_navigation` remaps Nav2's `/cmd_vel` directly to `/diff_drive_controller/cmd_vel_unstamped`. Ordinary DWB tracking is forward-only; the behavior tree may command one short, slow reverse recovery if stuck. We will have backwards motion enabled in the future after incorporating necessary sensors. 

## Physical base boundary

The repository describes six wheel joints and contains a Gazebo `ros2_control` system, but it does **not** contain the physical motor hardware plugin. A physical base implementation must provide this contract:

```text
Subscribe: /diff_drive_controller/cmd_vel_unstamped  geometry_msgs/msg/Twist
Publish:   /diff_drive_controller/odom               nav_msgs/msg/Odometry
Optional:  /joint_states                             sensor_msgs/msg/JointState
```

The odometry signs must match the command convention. The physical controller must stop on stale commands; the simulation controller is configured with a 0.5-second timeout.

## Startup sequence

1. `robot_state_publisher` publishes fixed/static sensor geometry.
2. Hardware drivers begin publishing GPS, IMU, ZED, and wheel data.
3. Madgwick publishes an earth-referenced `/imu/data` orientation.
4. The local EKF establishes `odom -> base_link`.
5. `navsat_transform_node` combines GPS, global odometry, and heading and publishes `/odometry/gps` plus `/fromLL`.
6. The global EKF fuses `/odometry/gps` and establishes `map -> odom`.
7. Nav2 lifecycle nodes activate, costmaps consume the registered ZED cloud, and the GPS client submits `NavigateToPose` goals.

## Source files

- [Top-level bringup](https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning/blob/rover-physical/src/rover_bringup/launch/rover.launch.py)
- [Localization launch](https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning/blob/rover-physical/src/rover_localization/launch/dual_ekf_launch.py)
- [Navigation launch](https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning/blob/rover-physical/src/rover_navigation/launch/navigation_launch.py)
- [Nav2 parameters](https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning/blob/rover-physical/src/rover_navigation/config/nav2_params.yaml)
