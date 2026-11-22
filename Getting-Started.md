# Getting Started

## 1. Supported platform

The physical stack targets ROS 2 Humble on Ubuntu 22.04, including ARM64 Jetson systems. Humble Debian packages target Jammy; use the official [ROS 2 Humble installation instructions](https://docs.ros.org/en/humble/Installation/Ubuntu-Install-Debs.html) rather than mixing distributions or Ubuntu releases.

The ZED wrapper additionally requires a compatible NVIDIA driver/CUDA environment and ZED SDK. Follow the [Stereolabs ROS 2 prerequisites](https://docs.stereolabs.com/docs/integrations/ros-2) for the installed JetPack/Ubuntu combination.

## 2. Clone with the ZED submodule

```bash
git clone --recurse-submodules \
  https://github.com/Johns-Hopkins-URC-Mars-Rover/AutonomousPathPlanning.git
cd AutonomousPathPlanning
git switch rover-physical
git submodule update --init --recursive
```

The ZED wrapper is a Git submodule. A plain clone without the final submodule command leaves `src/zed-ros2-wrapper` incomplete.

## 3. Install ROS dependencies

```bash
source /opt/ros/humble/setup.bash
sudo rosdep init       # only once per machine
rosdep update
rosdep install --from-paths src --ignore-src -r -y
```

`rosdep` reads each package manifest and resolves released ROS/system dependencies. See the official [rosdep guide](https://docs.ros.org/en/humble/Tutorials/Intermediate/Rosdep.html).

Hardware Python modules used directly by the custom drivers may also be needed:

```bash
python3 -m pip install sparkfun-qwiic-icm20948 smbus2 pyserial
```

On a Jetson, install/use NVIDIA's supported `Jetson.GPIO` package. Do not install an unrelated package with the same import name.

See [[Dependencies]] for the explicit dependency inventory and ZED requirements.

## 4. Hardware access

### ICM-20948

The committed configuration expects:

```text
I2C bus:     7
I2C address: 0x69
```

Verify before launch:

```bash
sudo i2cdetect -y 7
```

If the device appears at `0x68` or on another bus, update `icm20948_imu_interface/config/imu_params.yaml` and rebuild.

### L76X GPS HAT

The current driver opens `/dev/ttyUSB0`, configures 9600 baud, and uses Jetson GPIO BCM pins 17 (`FORCE`) and 4 (`STANDBY`). Confirm device ownership and permissions:

```bash
ls -l /dev/ttyUSB0
groups
```

Add the operating user to the appropriate serial group (commonly `dialout`) and log out/in after changing group membership. The exact device path is currently hard-coded in `l76x_gps_interface/config.py`.

### ZED

Confirm the camera works in Stereolabs tools before debugging ROS. The wrapper can then be checked independently:

```bash
ros2 launch zed_wrapper zed_camera.launch.py camera_model:=zed2i
```

## 5. Build

From the workspace root:

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install \
  --packages-skip zed_debug \
  --cmake-args -DCMAKE_BUILD_TYPE=Release
```

Then open a new terminal and source the overlay:

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
```

`--symlink-install` lets edits to installed Python, YAML, and launch resources take effect with minimal rebuilding. The [colcon documentation](https://colcon.readthedocs.io/en/main/user/quick-start.html) explains workspace build and test selection.

## 6. Validate the base contract first

Before autonomous testing, the physical wheel system must already publish odometry and accept commands:

```bash
ros2 topic info /diff_drive_controller/odom --verbose
ros2 topic info /diff_drive_controller/cmd_vel_unstamped --verbose
```

With the rover safely supported and an emergency stop ready, validate direction at very low speed:

```bash
timeout 1 ros2 topic pub -r 10 \
  /diff_drive_controller/cmd_vel_unstamped \
  geometry_msgs/msg/Twist \
  "{linear: {x: 0.05}, angular: {z: 0.0}}"
```

Positive `linear.x` must turn the wheels in the physical-forward direction, and forward encoder motion must produce positive odometry `linear.x`.

## 7. Launch the physical rover stack

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash

ros2 launch rover_bringup rover.launch.py \
  enable_imu:=true \
  enable_gps:=true \
  enable_zed:=true \
  enable_robot_state_publisher:=true \
  enable_localization:=true \
  use_sim_time:=false
```

`enable_localization` is false by default so individual sensor bringup can be diagnosed without starting the estimators. It must be true for GPS navigation.

Wait until the sensor, odometry, and TF checks in [[Operations and Troubleshooting]] are healthy.

## 8. Launch GPS navigation

In a second sourced terminal:

```bash
ros2 launch rover_navigation navigation_launch.py \
  lat:=39.000000 \
  lon:=-76.000000 \
  heading:=0.0 \
  use_sim_time:=false
```

Replace the coordinates. The launch file intentionally requires latitude and longitude. `heading` is the desired final map yaw in degrees: east/`+X` is `0`, north/`+Y` is `90`, west is `180`, and south is `-90`.

The goal client rejects invalid coordinates, waits for the required services/lifecycle states, and reports detailed progress once per second.

## 9. Stop safely

Cancel navigation with Ctrl-C and verify the downstream controller receives/stays at zero velocity. Removing ROS processes is not a substitute for a physical motor-disable or emergency-stop circuit.
