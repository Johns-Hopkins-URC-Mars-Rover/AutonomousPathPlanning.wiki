# Testing and Development

## Standard build and test workflow

```bash
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-up-to rover_navigation rover_bringup
source install/setup.bash
colcon test --packages-select \
  icm20948_imu_interface l76x_gps_interface \
  rover_localization rover_navigation
colcon test-result --verbose
```

The [colcon how-to guide](https://colcon.readthedocs.io/en/main/user/how-to.html) documents package selection and test arguments.

## Navigation contract tests

`rover_navigation/test` verifies behaviors that are easy to accidentally break:

- only one supported physical Nav2 stack;
- the launched parameter file is `rover_navigation/config/nav2_params.yaml`;
- direct, non-inverted command remapping;
- forward-only planner/controller/smoother configuration;
- reverse restricted to the slow behavior-tree recovery;
- goal tolerance and independent arrival validation agree;
- costmap footprint contains the full URDF collision projection;
- rolling costmap waypoint selection works for every target bearing;
- timeouts, rejected goals, invalid conversions, and cancellation fail safely;
- feedback distinguishes TF distance, path distance, heading, command, state, and recoveries.

Run a focused test with:

```bash
colcon test --packages-select rover_navigation \
  --pytest-args -k arrival
```

## Driver tests

The GPS tests cover checksum validation, coordinate conversion, timestamp handling, altitude, covariance, and no-fix behavior. The IMU tests cover stationary gyro bias estimation and rejection of moving calibration windows.

## Localization container test

```bash
bash scripts/test_localization_container.sh
```

This builds `rover_localization` and `rover_bringup` against released ROS Humble packages in a read-only, network-disabled Docker run. It verifies packaging/launch compatibility, not physical sensor quality or real-time behavior.

## Recording and analyzing IMU runs

With the rover stack already running:

```bash
python3 scripts/run_imu_test.py stationary
python3 scripts/run_imu_test.py moving \
  --duration 90 \
  --notes "slow turns and figure eight"
```

The tool records raw ICM, ZED IMU, fused orientation, localization, GPS, diagnostics, and TF into a timestamped run directory. `imu_compare.py` can also print/log the sources directly, optionally transforming vectors into `base_link`.

## Covariance measurement

Stationary IMU samples live under `results/`, and `scripts/estimate_imu_covariance.py` supports deriving covariance values. Preserve the raw run and record:

- sensor range/settings;
- sample rate;
- mount and rover configuration;
- temperature and power state;
- whether motors/computers were operating.

Covariance is a measurement of uncertainty under a stated configuration, not a tuning knob to make an EKF “trust” a preferred sensor.

GPS covariance should likewise be estimated from representative outdoor stationary data with the final antenna installation and sky/multipath environment.

## Bag-based regression

A useful field-test bag should include:

```text
/imu/data_raw
/imu/mag
/imu/data
/gps/fix
/zed/zed_node/odom
/zed/zed_node/point_cloud/cloud_registered
/diff_drive_controller/odom
/odometry/local
/odometry/global
/odometry/gps
/diagnostics
/tf
/tf_static
/global_costmap/costmap
/local_costmap/costmap
/diff_drive_controller/cmd_vel_unstamped
```

Use `ros2 bag record` and store a test description next to the bag. For replay, use simulated time consistently and do not run real drivers on the same topics.

## Legacy scripts

Some root-level fake-sensor/check scripts predate the current configuration-only `rover_localization` package and still reference removed files such as `hardware_localization.launch.py` or old native sensor-contract code. Treat them as legacy until updated. The supported checks are package tests, the localization container test, and current bag/IMU tools.

## Review rules for architectural changes

Before merging a navigation/localization change, verify:

1. no new duplicate TF authority;
2. positive command and odometry conventions remain consistent;
3. package manifests include runtime dependencies;
4. launch files use installed package-share paths, not source-tree paths;
5. Nav2 tests inspect the exact YAML that the launch file installs;
6. costmap sensor topic and frame exist on the physical rover;
7. physical and simulation behavior are intentionally separated;
8. field-calibrated values are explained and not silently generalized.
