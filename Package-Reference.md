# Package Reference

## Active rover packages

### `rover_bringup`

The supported physical-rover entry point. It launches the full URDF state publisher and conditionally includes the ICM-20948, L76X, ZED, Madgwick, and localization launches.

Important launch arguments:

| Argument | Default | Meaning |
| --- | --- | --- |
| `enable_imu` | `true` | Start the ICM driver and Madgwick filter |
| `enable_gps` | `true` | Start the L76X driver |
| `enable_zed` | `true` | Start the ZED wrapper |
| `enable_robot_state_publisher` | `true` | Publish rover URDF transforms |
| `enable_localization` | `false` | Start local/global EKFs and `navsat_transform` |
| `use_sim_time` | `false` | Use wall/ROS time rather than Gazebo `/clock` |
| `camera_model` | `zed2i` | Select the attached ZED model |
| `zed_grab_frame_rate` | `30` | Camera acquisition rate |
| `zed_point_cloud_freq` | `5.0` | Registered point-cloud publication rate |
| `zed_use_pub_timestamps` | `false` | Optional same-machine timestamp workaround |

The ZED timestamp parameter is supplied at node construction because it is read-only at runtime.

### `icm20948_imu_interface`

Python hardware driver for the SparkFun ICM-20948 breakout. It opens the configured Jetson I2C bus through `smbus2`, configures ±2000 deg/s gyro and ±16 g accelerometer ranges, converts values into SI units, publishes measured covariances, and reports diagnostics.

Outputs:

| Topic | Type | Content |
| --- | --- | --- |
| `/imu/data_raw` | `sensor_msgs/msg/Imu` | Acceleration and angular velocity; orientation explicitly unavailable |
| `/imu/mag` | `sensor_msgs/msg/MagneticField` | Magnetic field in tesla |
| `/diagnostics` | `diagnostic_msgs/msg/DiagnosticArray` | Connection/read/calibration status |

### `l76x_gps_interface`

UART driver and checksum-validated NMEA parser for the Waveshare L76X GPS HAT. It pairs RMC and GGA sentences by acquisition epoch, publishes acquisition time rather than receive time, converts coordinates to signed decimal degrees, and reports ellipsoid altitude when GGA provides both altitude and geoid separation.

Output: `/gps/fix` as `sensor_msgs/msg/NavSatFix`.

### `rover_localization`

Configuration-only wrapper around the system-installed `robot_localization` binaries. It does not vendor or fork `robot_localization`. It installs three YAML files and launches:

- `local_ekf_node` → `/odometry/local`;
- `global_ekf_node` → `/odometry/global`;
- `navsat_transform_node` → `/odometry/gps`, `/gps/filtered`, `/fromLL`, and related conversion services.

### `rover_navigation`

Owns the physical Nav2 configuration, custom behavior tree, GPS navigation client, localization-readiness utility, and tests.

The GPS client:

1. waits for `/fromLL`, `/navigate_to_pose`, active Nav2 lifecycle nodes, and the global costmap;
2. converts latitude/longitude to `map` coordinates;
3. chooses in-window intermediate waypoints when the final target is beyond the rolling global costmap;
4. sends `NavigateToPose` goals;
5. reports TF distance, Nav2 path distance, heading error, command velocity, action state, and recovery count;
6. accepts final arrival only after multiple independent TF position samples.

### `rover_description`

Contains the full and simplified URDFs, meshes, controller configuration, Gazebo worlds, sensor-mount utility, and visualization/simulation launches.

- `rover.urdf`: detailed model used by physical bringup and RViz.
- `simp_rover.urdf`: simplified collision geometry used by Gazebo for lower computational cost.
- `rover_controller.yaml`: six-wheel differential-drive controller settings.
- `sensor_mounts.launch.py`: optional headless static-transform publisher that refuses unverified mount files.

### `zed-ros2-wrapper`

Official Stereolabs Git submodule. It is intentionally not modified as rover-owned code. It provides the ZED component, camera launch files, model-specific configuration, depth, registered point cloud, IMU, and visual-inertial odometry. See the [official ZED ROS 2 guide](https://docs.stereolabs.com/docs/integrations/ros-2).

## Archived packages

`src/archives` contains retired implementations, including older localization, costmap, IMU-fusion, GNSS, and lidar experiments. `COLCON_IGNORE` excludes the entire directory. Do not add archived packages back to a launch file without a deliberate review of topic and TF ownership.

`rover_costmap` is archived because Nav2's planner and controller servers already instantiate their own global and local costmaps from `rover_navigation/config/nav2_params.yaml`.

## Build systems

- `ament_python`: ICM, GPS, localization configuration, and navigation.
- `ament_cmake`: bringup and description.
- External CMake components: official ZED submodule.
