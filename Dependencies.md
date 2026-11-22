# Dependencies

The preferred dependency workflow is: install ROS 2 Humble from official Debian packages, install the ZED SDK/CUDA through Stereolabs/NVIDIA instructions, run `rosdep`, then install the few hardware Python modules not fully expressed by the manifests.

## Operating system and core tooling

- Ubuntu 22.04 Jammy, x86_64 or ARM64.
- ROS 2 Humble.
- `git` with submodule support.
- `python3-colcon-common-extensions`.
- `python3-rosdep`.
- CMake/build tools for the ZED wrapper.

Official references: [ROS 2 Humble installation](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html), [colcon](https://colcon.readthedocs.io/en/main/), and [rosdep](https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html).

## Major ROS runtime dependencies

| Package family | Why it is needed |
| --- | --- |
| `navigation2`, `nav2_bringup` | Planner, controller, behavior tree, costmaps, lifecycle management, velocity smoother |
| `robot_localization` | Two EKFs, GPS transform, `/fromLL` conversion service |
| `imu_tools` / `imu_filter_madgwick` | Magnetic/gyro/accelerometer orientation fusion |
| `robot_state_publisher`, `tf2_ros` | URDF and transform publication |
| `ros2_control`, `ros2_controllers` | Differential-drive and joint-state interfaces, primarily simulation/config contract here |
| `gazebo_ros`, `gazebo_ros2_control` | Gazebo Classic simulation |
| `rviz2`, `joint_state_publisher_gui` | Visualization and URDF inspection |
| `sensor_msgs`, `nav_msgs`, `geometry_msgs`, `diagnostic_msgs` | Standard sensor, odometry, command, and diagnostic interfaces |

A practical explicit installation, in addition to a Humble desktop/base installation, is:

```bash
sudo apt update
sudo apt install \
  python3-colcon-common-extensions python3-rosdep i2c-tools \
  ros-humble-navigation2 ros-humble-nav2-bringup \
  ros-humble-robot-localization ros-humble-imu-tools \
  ros-humble-robot-state-publisher ros-humble-tf2-tools \
  ros-humble-ros2-control ros-humble-ros2-controllers \
  ros-humble-gazebo-ros-pkgs ros-humble-gazebo-ros2-control
```

Use `rosdep install --from-paths src --ignore-src -r -y` as the authoritative resolver; explicit lists age more quickly than package manifests.

## Python hardware dependencies

| Import | Purpose | Typical provider |
| --- | --- | --- |
| `qwiic_icm20948` | SparkFun IMU API | `sparkfun-qwiic-icm20948` |
| `smbus2` | Direct I2C bus access | `smbus2` |
| `serial` | GPS UART | `python3-serial` or `pyserial` |
| `Jetson.GPIO` | GPS HAT force/standby pins | NVIDIA Jetson.GPIO package |
| `yaml` | Tests/config tooling | `python3-yaml` |
| `numpy` | Footprint/configuration tests | `python3-numpy` |
| `pytest` | Python tests | `python3-pytest` |

Avoid `sudo pip` into the system interpreter. Prefer Ubuntu packages when available or a deliberate Python environment compatible with ROS 2's `rclpy` interpreter.

## ZED dependencies

The official wrapper is a Git submodule and requires:

- a supported ZED camera;
- a compatible NVIDIA CUDA/runtime environment;
- the ZED SDK version supported by the checked-out wrapper;
- released ZED ROS interfaces such as `zed_msgs`;
- USB 3 or the appropriate GMSL capture hardware.

Stereolabs' [ROS 2 getting-started guide](https://docs.stereolabs.com/docs/integrations/ros-2) is the source of truth because compatibility changes with JetPack, CUDA, SDK, and wrapper releases.

## Hardware dependencies

- SparkFun 9DoF ICM-20948 breakout on the configured I2C bus/address.
- Waveshare L76X GPS HAT or compatible NMEA source on `/dev/ttyUSB0`.
- ZED 2i by default.
- A physical motor/controller system implementing the command/odometry contract described in [[System Architecture]].
- Accurate physical sensor mounts matching the URDF or a verified mount file.
- Synchronized clocks if ROS nodes run on more than one computer.

Hardware references: [SparkFun ICM-20948 Python library](https://docs.sparkfun.com/qwiic_9dof_imu_icm20948_py/index.html), [Waveshare L76X documentation](https://www.waveshare.com/wiki/L76X_GPS_HAT), and [ZED ROS 2 documentation](https://docs.stereolabs.com/docs/integrations/ros-2).

## Package dependency philosophy

The repository uses released binaries for mature upstream projects such as Nav2, `robot_localization`, and Madgwick, while keeping rover-specific configuration locally. The ZED wrapper is the exception because it is hardware- and SDK-coupled and maintained as an explicit submodule. This reduces vendored code, preserves upstream fixes, and keeps rover-owned behavior reviewable.
