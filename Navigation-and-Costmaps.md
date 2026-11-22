# Navigation and Costmaps

## GPS goal flow

```mermaid
sequenceDiagram
  participant U as Operator
  participant C as navigation_client
  participant N as navsat_transform
  participant M as Global costmap
  participant B as Nav2 BT Navigator
  participant D as Base controller

  U->>C: latitude, longitude, final heading
  C->>N: /fromLL request
  N-->>C: map x/y
  C->>M: /global_costmap/get_costmap
  M-->>C: current rolling bounds
  C->>C: choose final or in-window waypoint
  C->>B: NavigateToPose(map pose)
  B->>D: cmd_vel (remapped)
  B-->>C: path distance, action state, recoveries
  C->>C: compare map->base_link with final target
```

The target conversion is handled by `navsat_transform_node`, not by an ad-hoc latitude/longitude approximation in the navigation client. This keeps the datum, heading, and projection consistent with localization.

## Rolling long-distance waypoints

There is no pre-existing static map. Both costmaps roll with the rover. A GPS target can therefore lie outside the current 50 m × 50 m global window.

The client obtains the current global costmap bounds and chooses the farthest safe point along the target bearing that remains inside the window and its margin. After Nav2 reaches that intermediate point, the client repeats the process. `max_goal_distance` is an upper limit, not permission to send an out-of-window goal.

## Nav2 server choices

### Smac Hybrid-A* global planner

The planner is `nav2_smac_planner/SmacPlannerHybrid`, a cost-aware, kinematically feasible Hybrid-A* planner. The official [Smac Hybrid documentation](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/planners_plugins/smac/smac_hybrid/configuring_smac_hybrid/) describes its motion models and analytic expansion.

Repository choices:

- `motion_model_for_search: DUBIN` makes normal global plans forward-only.
- `minimum_turning_radius: 0.5` m supplies the positive radius required by Hybrid-A*. The skid-steer controller may still rotate in place locally.
- `allow_unknown: false` is paired with `track_unknown_space: false`, so the rolling sensor-only environment is treated as known free unless marked by observations.
- planning time is bounded at 5 seconds.
- analytic expansion length is 2.5 m, five times the configured turning radius.

### DWB local controller

DWB samples velocities, simulates trajectories, and scores them using path, goal, rotation, oscillation, and full-footprint obstacle critics. See the official [DWB controller reference](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/controller_plugins/dwb_controller/).

The physical baseline is conservative:

- maximum forward speed: 0.25 m/s;
- normal minimum forward speed: 0.0 m/s, so ordinary tracking cannot reverse;
- maximum yaw rate: 0.5 rad/s;
- acceleration/deceleration limits protect the base;
- `ObstacleFootprint` checks the polygon rather than only the robot center.

### Progress and goal checks

- Progress: at least 0.10 m within 30 seconds.
- Goal position tolerance: 5.0 m, selected to reflect the current GPS accuracy rather than indoor-navigation precision.
- Goal yaw tolerance: 0.35 rad.

A wheels-off-ground bench test may fail the progress checker because the localized rover does not translate. Do not permanently disable progress checking to accommodate that test fixture.

### Velocity smoother

The Nav2 velocity smoother limits acceleration and interpolates commands at 20 Hz. Its purpose is to reduce abrupt commands and hardware wear; see the [official smoother documentation](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_velocity_smoother/).

## Recovery behavior

The custom behavior tree replans at 1 Hz and can clear costmaps, spin, wait, or execute one explicit slow reverse:

```text
distance: 0.20 m
speed:    0.05 m/s
```

No `DriveOnHeading` behavior is loaded. Reverse is therefore isolated to a visible recovery action rather than ordinary DWB tracking. Nav2's behavior-tree navigator exists specifically to compose navigation and recovery logic; see the [BT Navigator reference](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/configuring_bt_navigator/).

## Costmaps

Nav2 creates both costmaps from `rover_navigation/config/nav2_params.yaml`. The retired custom `rover_costmap` package is archived.

| Property | Global | Local |
| --- | ---: | ---: |
| Frame | `map` | `odom` |
| Rolling window | yes | yes |
| Size | 50 m × 50 m | 10 m × 10 m |
| Resolution | 0.5 m/cell | 0.1 m/cell |
| Sources | ZED registered PointCloud2 | ZED registered PointCloud2 |
| Layers | obstacle + inflation | obstacle + inflation |

The obstacle layer uses 2D raycasting to project valid cloud points into the navigation plane. It marks and clears up to approximately 5 m, accepts points 0.05–2.0 m above the costmap reference, and uses the measured rover footprint plus 0.02 m padding. Nav2 documents PointCloud2 support and raytracing in its [Obstacle Layer reference](https://docs.nav2.org/rolling/configuration_and_development/configuration_guide/core_servers/costmap_2d/costmap_plugins/obstacle/).

### What this representation does not know

This is a 2D costmap fed by 3D points, not a terrain-traversability map. It does not intrinsically distinguish a wall from a broad uphill surface, reason about slope/roughness, or detect every negative obstacle/drop-off. A long hill can be marked as a wall if its points fall in the obstacle-height band.

Adding a 3D lidar improves coverage but does not by itself classify terrain. A future rough-terrain pipeline should preprocess the cloud into traversable ground versus obstacles, or produce a 2.5D elevation/traversability grid before Nav2.

## Arrival validation and transparent feedback

Nav2's path-distance feedback is advisory. A zero value does not itself mean arrival. The client logs:

- action state;
- TF straight-line distance to the final GPS target;
- TF distance to the active intermediate waypoint;
- Nav2 path distance;
- heading error;
- current command and its age;
- recovery count.

After Nav2 reports success at the final waypoint, the client samples `map -> base_link` five times, one second apart, and requires at least 80% to fall within the 5 m tolerance. A single GPS or feedback glitch cannot independently declare success.

## Main topics

| Topic/action/service | Type/purpose |
| --- | --- |
| `/navigate_to_pose` | `nav2_msgs/action/NavigateToPose` |
| `/global_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` |
| `/local_costmap/costmap` | `nav_msgs/msg/OccupancyGrid` |
| `/plan` | global `nav_msgs/msg/Path` |
| `/local_plan` | controller path/trajectory output |
| `/diff_drive_controller/cmd_vel_unstamped` | final `geometry_msgs/msg/Twist` command |
| `/global_costmap/get_costmap` | `nav2_msgs/srv/GetCostmap` |
| `/fromLL` | `robot_localization/srv/FromLL` |
