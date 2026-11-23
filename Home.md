# Autonomous Navigation and Obstacle Avoidance Wiki

This wiki documents the physical-rover software on the `rover-physical` branch of the AutonomousPathPlanning Repository. For consistency, the rover's simulation software will be maintained in the same repository on the 'rover-simulation' branch. PS: Never merge 'rover-simulation' into main. The main branch serves as a placeholder for the most current working physical rover software. Any new additions to the physical rover software should first be tested by branching off rover-physical. Merging back into rover-physical and main will only be done via PRs that must be approved by another user. No one will directly commit to main or rover-physical.

This wiki explains not only how to run the entire autonavigation stack, but also how sensor data, localization, transforms, costmaps, planning, control, and safety behavior fit together, what their expected behavior should be, and how to debug. 

The intended mission is straightforward to state:

> Accept a target latitude and longitude, convert it into the rover's local Cartesian `map` frame, plan around perceived obstacles, and drive the physical rover to the target. In the future, we plan to extend our behavior tree with additional actions that can be triggered upon reaching a GPS waypoint. These may include executing predefined scripts for tasks such as rotating in place, scanning for ArUco tags, and performing other mission-specific operations.

The implementation is necessarily layered. GPS alone is globally referenced but noisy (We plan on getting RTK-compatible receivers). Wheel and visual odometry are locally smooth but drift. The IMU measures motion and, after magnetic correction, establishes absolute heading. Nav2 requires a complete transform tree and a locally useful obstacle representation. This repository connects those pieces while keeping ownership of each transform and command path explicit.

## Supported stack at a glance

```mermaid
flowchart LR
  GPS["L76X GPS"] --> Fix["/gps/fix"]
  ICM["ICM-20948"] --> Raw["/imu/data_raw + /imu/mag"]
  Raw --> Madgwick["Madgwick filter"]
  Madgwick --> Heading["/imu/data"]
  ZED["ZED 2i"] --> VO["/zed/zed_node/odom"]
  ZED --> Cloud["/zed/zed_node/point_cloud/cloud_registered"]
  Wheels["Wheel controller"] --> WheelOdom["/diff_drive_controller/odom"]

  Fix --> Navsat["navsat_transform_node"]
  Heading --> Navsat
  WheelOdom --> LocalEKF["Local EKF"]
  VO --> LocalEKF
  Heading --> LocalEKF
  LocalEKF --> LocalOdom["/odometry/local"]

  Fix --> Navsat
  Navsat --> GPSOdom["/odometry/gps"]
  WheelOdom --> GlobalEKF["Global EKF"]
  VO --> GlobalEKF
  Heading --> GlobalEKF
  GPSOdom --> GlobalEKF
  GlobalEKF --> GlobalOdom["/odometry/global"]

  Cloud --> Costmaps["Nav2 rolling costmaps"]
  LocalOdom --> Nav2["Nav2"]
  GlobalOdom --> Nav2
  Nav2 --> Cmd["/diff_drive_controller/cmd_vel_unstamped"]
  Cmd --> Wheels
```

## Start here

- [[Getting Started]] — install, build, connect hardware, and launch.
- [[System Architecture]] — node ownership and end-to-end data flow.
- [[Package Reference]] — what every active package contains.
- [[Sensors and Heading]] — GPS, ICM-20948, Madgwick, and ZED behavior.
- [[Localization and TF]] — dual EKFs, `navsat_transform`, and the transform tree.
- [[Navigation and Costmaps]] — GPS conversion, rolling waypoints, Nav2 choices, and obstacle handling.
- [[Robot Model Control and Simulation]] — URDF, `ros2_control`, command convention, and Gazebo.
- [[Dependencies]] — ROS, system, Python, ZED SDK, and hardware dependencies.
- [[Operations and Troubleshooting]] — verification commands and common failures.
- [[Testing and Development]] — automated tests, recordings, and tuning workflow.
- [[Known Limitations and Roadmap]] — what is deliberately incomplete or still needs field validation.

## Repository status terminology

This wiki uses three labels:

- **Supported**: part of the physical-rover launch path or covered by current tests.
- **Optional**: useful, but launched separately or only for visualization/simulation.
- **Archived/legacy**: retained for history and excluded from normal colcon discovery.

The `src/archives/COLCON_IGNORE` marker prevents packages under `src/archives` from being built. Archived code is not part of the supported physical stack.

## Conventions

The rover follows the ROS coordinate convention: `x` forward, `y` left, `z` up; positive yaw and `angular.z` are counter-clockwise. Geographic local Cartesian coordinates use east-north-up. Camera optical frames are the intentional exception: `z` forward, `x` right, `y` down. These conventions come from [REP 103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst).

The mobile frame hierarchy follows [REP 105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst):

```text
map -> odom -> base_link -> chassis -> sensor and wheel frames
```

## Safety

Navigation software is not an emergency-stop system. Initial motion tests should use a clear exclusion zone, a physical emergency stop, conservative speed limits, and a person able to remove motor power. Validate positive/negative wheel direction and odometry signs before enabling autonomous motion.
