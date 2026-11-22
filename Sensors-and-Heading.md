# Sensors and Heading

## ICM-20948 interface

The custom driver publishes raw inertial quantities, not an invented orientation. `/imu/data_raw` has `orientation_covariance[0] = -1`, the standard ROS indication that orientation is unavailable. Madgwick is responsible for estimating orientation from `/imu/data_raw` and `/imu/mag`.

### Conversion and configuration

The driver configures:

- gyro full-scale range: ±2000 deg/s;
- accelerometer range: ±16 g;
- publication target: 50 Hz;
- frame: `imu_link`;
- I2C bus/address: bus 7, `0x69`.

It converts acceleration to m/s², angular velocity to rad/s, and magnetic field to tesla, following [REP 103 SI conventions](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst).

The committed gyro and accelerometer covariance matrices were measured from stationary samples. Re-measure them if sensor range, sample rate, mounting, power, or vibration environment changes.

### Gyro bias modes

- Default: no startup calibration and zero fixed bias.
- Fixed bias: configure exactly three values in rad/s.
- Startup calibration: set `calibrate_gyro: true`; the rover must remain stationary while samples are collected. Motion causes the window to be rejected and restarted.

The calibration removes a stationary mean; it does not establish absolute yaw.

## Madgwick absolute orientation

`rover_bringup` starts `imu_filter_madgwick_node` whenever `enable_imu:=true`. It subscribes to the conventional `imu/data_raw` and `imu/mag` inputs and publishes the corrected orientation on `/imu/data`.

Committed settings:

| Parameter | Value | Purpose |
| --- | ---: | --- |
| `use_mag` | `true` | Make yaw earth-referenced rather than gyro-integrated only |
| `world_frame` | `enu` | Match ROS geographic convention |
| `publish_tf` | `false` | Avoid an additional dynamic TF authority |
| `declination` | `0.1898918226` rad | Correct magnetic north to true north for the measured operating region |
| `yaw_offset` | `2.26893` rad | Correct sensor mounting/heading alignment |
| `mag_bias_*` | measured tesla values | Remove hard-iron magnetic offsets |

The [official `imu_tools` repository](https://github.com/CCNYRoboticsLab/imu_tools) describes Madgwick as fusing gyro, acceleration, and optional magnetic data into an orientation.

These calibration numbers are rover- and location-specific. Recalibrate after moving the IMU, changing nearby ferrous/electrical hardware, or operating far enough away for magnetic declination to change meaningfully.

### Why `navsat_transform` uses zero offsets

`navsat.yaml` sets `magnetic_declination_radians: 0.0` and `yaw_offset: 0.0` because the corrections are already applied by Madgwick. Applying them a second time would rotate the GPS-derived map incorrectly. `navsat_transform_node` expects ENU heading with yaw zero pointing east; see the official [`robot_localization` parameter template](https://github.com/cra-ros-pkg/robot_localization/blob/rolling-devel/params/navsat_transform.yaml).

## L76X GPS interface

The GPS driver validates NMEA checksums and accepts `GPRMC`/`GNRMC` plus `GPGGA`/`GNGGA`. RMC provides validity, latitude, longitude, date, and UTC acquisition time. GGA supplies fix/altitude information. The node pairs sentences from the same epoch before publishing.

The output `/gps/fix` contains:

- signed decimal-degree latitude/longitude;
- WGS84 ellipsoid altitude when usable GGA values exist;
- the receiver acquisition timestamp;
- `gps_link` as `frame_id`;
- configured diagonal ENU position covariance.

The committed variances are `[21.12529224, 39.88831046, 152.76019892]` m². They correspond to standard deviations of roughly 4.6 m east, 6.3 m north, and 12.4 m vertical. They must be remeasured for the actual antenna, site, sky view, multipath environment, and receiver settings before they are treated as trustworthy. The Waveshare module and NMEA characteristics are documented in the [L76X manual](https://files.waveshare.com/upload/c/c2/L76X_GPS_HAT_user_manual_en.pdf).

Indoors, a missing/no-fix result is expected. Do not debug global localization using an indoor GPS signal.

## ZED 2i

The official wrapper supplies:

- visual-inertial odometry on `/zed/zed_node/odom`;
- registered colored point cloud on `/zed/zed_node/point_cloud/cloud_registered`;
- camera images/depth;
- ZED IMU and status topics;
- camera-internal static frames.

The local/global EKFs fuse selected twist components from ZED odometry. Nav2 costmaps consume the registered point cloud. The rover does not use the ZED wrapper as the `map -> odom` or `odom -> base_link` TF authority.

The bringup defaults to 30 FPS acquisition and 5 Hz point-cloud output to reduce Jetson load. Stereolabs specifically warns that heavy RViz point-cloud/image visualization on a Jetson can affect node reliability; see [Getting Started with ZED ROS 2](https://docs.stereolabs.com/docs/integrations/ros-2).

### Timestamp policy

ZED normally stamps data at acquisition time, which is the correct physical meaning. If messages arrive after the TF cache has advanced beyond their timestamps, Nav2 message filters can drop them. First fix clock synchronization and compute/load issues. `zed_use_pub_timestamps:=true` is a same-computer workaround that changes the timestamp semantics and must be provided at launch because the ZED parameter is read-only after startup.

Official context: Stereolabs notes that ZED images/clouds use acquisition timestamps in its [topic benchmark documentation](https://docs.stereolabs.com/docs/integrations/ros-2/topic-benchmark-tool).
