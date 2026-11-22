# Robot Model, Control, and Simulation

## Full rover URDF

`rover_description/urdf/rover.urdf` is the detailed visual/physical model used by physical bringup and RViz. It defines:

- `base_link` and chassis;
- left/right rocker or hub links;
- six continuous wheel joints;
- GPS, ICM-20948, ZED camera, camera optical, and ZED IMU frames;
- visual meshes, collision geometry, mass, and inertia;
- Gazebo GPS/depth/IMU plugins;
- a Gazebo `ros2_control` system for the wheel joints.

`robot_state_publisher` receives the URDF through its `robot_description` parameter. It publishes fixed joints on `/tf_static` and movable joints on `/tf` using `/joint_states`, as documented by the official [`robot_state_publisher`](https://github.com/ros/robot_state_publisher).

## Why the optical frame is rotated

The camera body frame follows the rover convention (`x` forward, `y` left, `z` up). A ROS optical frame must use `z` forward, `x` right, `y` down. The fixed `rpy="-1.5708 0 -1.5708"` transform converts between those conventions. The additional axes visible in RViz are expected frames, not accidental duplicate geometry.

## Differential-drive configuration

The six wheels are grouped as three left and three right joints:

```text
left_front_joint, left_mid_joint, left_back_joint
right_front_joint, right_mid_joint, right_back_joint
```

Committed geometry:

```text
wheel separation: 0.52 m
wheel radius:     0.10 m
controller rate:  50 Hz
odometry rate:    50 Hz
command timeout:  0.5 s
```

The [ROS 2 control differential-drive documentation](https://control.ros.org/humble/doc/ros2_controllers/diff_drive_controller/doc/userdoc.html) explains why wheel separation controls turning behavior and wheel radius controls distance/speed scale. Both values should be calibrated against measured physical motion, especially for six-wheel skid steer where lateral scrub changes the effective turning geometry.

`enable_odom_tf: false` is intentional: the local EKF owns `odom -> base_link`.

## Physical versus simulated control

The URDF's `<ros2_control>` hardware plugin is `gazebo_ros2_control/GazeboSystem`. It is not a physical motor driver. On the rover, another controller stack must expose compatible command and odometry topics. See [[System Architecture]].

## Simplified Gazebo model

`simp_rover.urdf` replaces expensive detailed collision meshes with boxes/cylinders while retaining the rover appearance, wheel actuation, and simulated GPS/IMU/depth-camera interfaces. `gazebo_launch.py`:

1. loads `park.world` in Gazebo Classic;
2. publishes the simplified robot description with simulated time;
3. spawns the rover;
4. starts the joint-state broadcaster after 3 seconds;
5. starts the differential-drive controller after 5 seconds.

Launch:

```bash
ros2 launch rover_description gazebo_launch.py
```

Simulation uses `use_sim_time:=true`. Physical operation uses `false`.

## Simulated sensors

- GPS publishes `/gps/fix`.
- IMU publishes the configured simulated IMU topic.
- The visual ZED model is backed by one Gazebo depth camera, not a complete stereo ZED SDK simulation.
- The depth plugin publishes images, camera info, and `/depth/points`.

The physical Nav2 parameters expect `/zed/zed_node/point_cloud/cloud_registered`, so simulation needs an explicit topic remap or a simulation-specific parameter override before using the physical navigation configuration unchanged.

## RViz URDF inspection

```bash
ros2 launch rover_description rviz_launch.py
```

Use RViz TF and RobotModel displays to inspect joint orientation and sensor frames. RViz visualization proves that the tree is connected and meshes resolve; it does not prove that the physical mount coordinates or wheel signs are correct.

## Measured mount workflow

For each sensor, measure the translation in meters and roll/pitch/yaw in radians relative to `base_link` using ROS axes. Update the URDF for the normal all-in-one launch. If the URDF cannot run on a sensor host, copy `sensor_mounts.example.json`, enter measurements, set `verified: true`, and launch the mount publisher with an absolute path.

Never publish the same sensor child frame from both mechanisms.
