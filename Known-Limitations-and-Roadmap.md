# Known Limitations and Roadmap

This page separates deliberate baseline choices from missing safety/perception capabilities.

## Physical motor interface is external

The repository has the Nav2-to-controller topic contract and a Gazebo `ros2_control` system, but no physical wheel hardware plugin. End-to-end operation depends on the external base controller correctly implementing velocity commands, encoder odometry, command timeout, and sign conventions.

**Next:** document the exact physical controller package, firmware, encoder scale, motor polarity, watchdog, and emergency-stop interface.

## Sensor mounts require physical verification

The URDF contains current sensor transforms, but CAD/estimated coordinates are not a substitute for measured mounts. Lever-arm and orientation errors affect point-cloud placement, IMU interpretation, and GPS conversion.

**Next:** measure every mount, verify axes experimentally, and add a mount-validation record.

## GPS covariance is environment-specific

The L76X driver now publishes configured nonzero covariance, but the values must be revalidated with the final antenna and representative field conditions. Single-frequency GNSS can experience multipath and multi-meter jumps.

**Next:** perform stationary and traversed-ground-truth datasets, quantify horizontal error distribution, and revisit the 5 m arrival tolerance.

## Magnetic heading is calibration-sensitive

The committed declination, hard-iron biases, and yaw offset were field-derived. Motor current, chassis changes, nearby steel, and location can invalidate them.

**Next:** repeat calibration with all rover electronics/motors in representative states and validate east/north headings outdoors before each major test campaign.

## Costmaps are 2D projections

The ZED PointCloud2 is projected into an ObstacleLayer. The stack does not classify slope, roughness, vegetation, overhang clearance, or drop-offs. Hills may appear as obstacles.

**Next options:**

1. slope-aware ground/obstacle filtering before the costmap;
2. a 2.5D elevation/traversability grid;
3. Voxel or Spatio-Temporal Voxel Layer for richer obstacle persistence;
4. 360° lidar plus close-range rear/side sensors;
5. ultrasonic `sensor_msgs/msg/Range` inputs through Nav2's RangeSensorLayer.

Nav2's [tuning guide](https://docs.nav2.org/rolling/configuration_and_development/tuning_guide/) explains the intended roles of Obstacle, Voxel, Spatio-Temporal Voxel, and Range layers.

## Rear perception is limited

The front ZED does not guarantee coverage behind the rover. Reverse is currently constrained to a 0.20 m recovery at 0.05 m/s, but this is not equivalent to rear collision safety.

**Next:** add rear/side coverage and a separate near-field safety stop. A 360° lidar can provide rear coverage but may have body/near-bumper blind zones.

## No static map or semantic keepouts

Both costmaps are rolling and sensor-only. This is appropriate for GPS traversal in unmapped outdoor space but provides no remembered walls, surveyed keepout zones, or persistent terrain semantics.

**Next:** add a map/route/keepout source only when the field representation and localization datum are defined consistently.

## Humble lifecycle

The stack targets ROS 2 Humble/Ubuntu 22.04 because that matches the rover platform and current ZED support. Humble approaches end of support in 2027.

**Next:** plan a controlled migration after physical behavior is stable. Do not copy Rolling/Jazzy parameter examples blindly into Humble; plugin identifiers and parameter names can differ.

## Simulation is not an exact digital twin

The simplified URDF improves Gazebo performance, and the simulated “ZED” is a generic depth camera. Sensor noise, terrain interaction, wheel slip, compute latency, GNSS multipath, and magnetic interference do not match the physical rover.

**Next:** maintain separate physical and simulation parameter overlays and validate algorithms against recorded physical bags.

## Legacy tooling

Several scripts and the duplicate `rover_description/config/nav2_params.yaml` remain for history/transition. Nav2 launch paths use `rover_navigation/config/nav2_params.yaml` as the authoritative copy.

**Next:** remove or clearly archive stale scripts after confirming no team workflow depends on them, and add a check that the old YAML cannot be edited as if it were active.
