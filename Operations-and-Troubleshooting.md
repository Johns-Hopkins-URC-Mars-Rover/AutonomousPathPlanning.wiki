# Operations and Troubleshooting

## Pre-navigation checklist

### Nodes

```bash
ros2 node list | sort
```

Expected core nodes include the IMU/GPS/ZED drivers, Madgwick, `robot_state_publisher`, `local_ekf_node`, `global_ekf_node`, and `navsat_transform_node`. After navigation starts, expect Nav2 lifecycle servers plus `navigation_client`.

### Sensor rates

```bash
ros2 topic hz /imu/data_raw
ros2 topic hz /imu/data
ros2 topic hz /gps/fix
ros2 topic hz /zed/zed_node/odom
ros2 topic hz /zed/zed_node/point_cloud/cloud_registered
ros2 topic hz /diff_drive_controller/odom
```

GPS may publish no usable fix indoors. That is a test-environment limitation, not necessarily a driver failure. If your /gps/fix publishes nan for latitude, longitude, and altitude, this is usually due to the lack of a positional lock. Ensure your antenna has direct access to the sky to lock onto a satellite. 

### Localization and TF

```bash
ros2 topic hz /odometry/local
ros2 topic hz /odometry/global
ros2 topic hz /odometry/gps

ros2 run tf2_ros tf2_echo map odom
ros2 run tf2_ros tf2_echo odom base_link
ros2 run tf2_ros tf2_echo base_link zed_camera_link
```

### Nav2 lifecycle and costmaps

```bash
ros2 lifecycle get /planner_server
ros2 lifecycle get /controller_server
ros2 lifecycle get /bt_navigator
ros2 lifecycle get /velocity_smoother

ros2 topic hz /global_costmap/costmap
ros2 topic hz /local_costmap/costmap
```

In RViz, set Fixed Frame to `map`, then add:

- RobotModel;
- TF;
- Map → `/global_costmap/costmap`;
- Map → `/local_costmap/costmap`;
- PointCloud2 → `/zed/zed_node/point_cloud/cloud_registered`;
- Path → `/plan` and `/local_plan`.

## Costmap message-filter drops

Typical message:

```text
Message Filter dropping message ... timestamp earlier than all data in transform cache
```

This means the point cloud's acquisition timestamp cannot be transformed through the required TF chain at that time.

Check in this order:

1. Confirm every computer uses synchronized system time (chrony/NTP/PTP as appropriate).
2. Verify `map -> odom -> base_link -> ... -> cloud frame` exists.
3. Measure delay:

   ```bash
   ros2 run tf2_ros tf2_monitor map zed_left_camera_frame
   ```

4. Reduce compute load: keep the point cloud near 5 Hz, avoid full-resolution RViz on the Jetson, and inspect CPU/GPU saturation.
5. On one computer only, try `zed_use_pub_timestamps:=true` at bringup launch. It cannot be changed after the ZED node starts.

Do not increase transform tolerances blindly; that may hide timing problems while causing navigation to use stale geometry.

## Costmaps are active but publish nothing

Verify:

```bash
ros2 topic info /zed/zed_node/point_cloud/cloud_registered --verbose
ros2 topic echo /zed/zed_node/point_cloud/cloud_registered --once
ros2 param get /global_costmap/global_costmap global_frame
ros2 param get /local_costmap/local_costmap global_frame
```

The expected frames are `map` globally and `odom` locally. Confirm the message's `frame_id` is connected to `base_link`, and confirm Nav2 was launched with the installed `rover_navigation/config/nav2_params.yaml`.

## `odom` or `base_link` does not exist

- Ensure localization was launched with `enable_localization:=true`.
- Confirm `/diff_drive_controller/odom`, `/zed/zed_node/odom`, and `/imu/data` are publishing.
- Check parameters on the actual node names:

  ```bash
  ros2 param get /local_ekf_node odom0
  ros2 param get /local_ekf_node odom1
  ros2 param get /global_ekf_node odom2
  ```

- If the parameters are absent, the wrong launch/configuration was loaded.
- Confirm no other node publishes the same dynamic transform.

## Nav2 commands backward motion unexpectedly

Ordinary DWB tracking is configured with `min_vel_x: 0.0`, and the planner uses Dubins. Negative `linear.x` should occur only during the named slow backup recovery.

Inspect:

```bash
ros2 topic echo /diff_drive_controller/cmd_vel_unstamped
```

If positive commands physically move backward, fix the downstream wheel/motor sign convention. Do not compensate by reversing Nav2 commands; that would make odometry, heading, planning, and recovery semantics inconsistent.

## “Failed to make progress”

The checker requires 0.10 m of localized translation within 30 seconds. Common causes:

- rover supported with wheels off the ground;
- command not reaching the motor controller;
- encoder odometry is zero or sign-inverted;
- localization has stopped updating;
- footprint/costmap blocks every candidate trajectory;
- motors cannot overcome friction at the commanded speed.

Setting the required radius to zero is acceptable only for a narrow command-path bench test; restore a nonzero value before autonomous operation.

## Goal distance suddenly appears as zero

Read the custom feedback line rather than Nav2 path distance alone. It separates:

- `tf_to_final_gps_target`;
- `tf_to_active_waypoint`;
- `nav2_path_to_active_waypoint` (advisory);
- action state and recovery count.

Final success additionally requires 4 of 5 TF samples inside the configured tolerance.

## `/cmd_vel` appears unused

The launch remaps Nav2's `/cmd_vel` to:

```text
/diff_drive_controller/cmd_vel_unstamped
```

Inspect that destination topic. The absence of an active `/cmd_vel` publisher is expected after remapping.

## EKF misses its update rate

Both EKFs run at 20 Hz. Warnings mean callbacks and filter processing cannot meet that period. Check CPU load, ZED processing/RViz, sensor rates, DDS traffic, and repeated TF lookup failures. Do not increase EKF frequency merely because sensors publish faster; 20 Hz is adequate for the current low-speed baseline when timestamps and inputs are healthy.

## GPS conversion is reasonable but direction is wrong

Check absolute heading outdoors:

1. Point rover `+X` physically east; fused yaw should be near 0°.
2. Point north; yaw should be near +90°.
3. Turn counter-clockwise; yaw must increase.
4. Verify `map` +X east and +Y north.
5. Revisit magnetic declination, hard-iron bias, sensor mount orientation, and yaw offset.

Reasonable target distance does not prove correct map orientation.
