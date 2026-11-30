# ROS2 Gazebo RGB-D and LiDAR Sensors

A sensor-equipped mobile robot in Gazebo with ROS 2 bridges for camera images, LiDAR scans, odometry, and TF. RViz displays the robot and live scan data.

Completed as part of [WinteROS 2025](https://gymkhana.iitb.ac.in/instiapp/event/winteros-bootcamp--electronics-and-robotics-club-c538d1c6), a ROS bootcamp conducted by the Electronics and Robotics Club (ERC), IIT Bombay. Package and model provenance is documented in [Attribution](docs/ATTRIBUTION.md).

![Sensor rover in Gazebo](docs/evidence/sensor-rover-gazebo.png)

![Sensor rover and LiDAR points in RViz](docs/evidence/sensor-rover-rviz.png)

Both screenshots were captured from the same live launch. The Gazebo robot spawned, RViz reported a valid fixed frame, and `/scan` data appeared around the robot. The legacy RViz configuration may report missing optional IMU or satellite display plugins; those are unrelated to the camera/LiDAR bridge.

## Included packages

- `src/erc_gazebo_sensors`: robot model, camera/LiDAR sensor definitions, world, bridge, RViz configuration, and launch files.
- `src/mogi_trajectory_server`: upstream trajectory-path helper used by the historical sensor launch.
- `models/`: offline models referenced by the world.

This repository is a standalone ROS workspace. The [autonomous pickup and exploration project](https://github.com/bhavyapatel0711/ROS2-autonomous-pickup-and-exploration) adapts the sensor robot further.

## Requirements and build

Ubuntu 24.04, [ROS 2 Jazzy](https://docs.ros.org/en/jazzy/Installation/Ubuntu-Install-Debs.html), [Gazebo Harmonic](https://gazebosim.org/docs/harmonic/install_ubuntu/), and a desktop/VNC display.

```bash
bash scripts/bootstrap_ubuntu.sh
source scripts/env.sh
```

## Run and check

```bash
source scripts/env.sh
ros2 launch erc_gazebo_sensors spawn_robot.launch.py
```

With the launch running, inspect the sensor interfaces in another sourced terminal:

```bash
ros2 topic list | grep -E '/scan|/camera/image|/odom'
ros2 topic hz /scan
```

The launch starts Gazebo, bridges, robot state publisher, RViz, and the trajectory helper. Stop with Ctrl+C. For a new shell, source `scripts/env.sh` again.

## Evidence and provenance

- [Gazebo rover screenshot](docs/evidence/sensor-rover-gazebo.png).
- [RViz LiDAR screenshot](docs/evidence/sensor-rover-rviz.png).
- [Upstream credit and model note](docs/ATTRIBUTION.md).

