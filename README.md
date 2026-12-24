# ROS 2 Autonomous Inspection Robot

An autonomous mobile robot simulation project developed using **ROS 2 Jazzy, Gazebo Sim 8 and RViz2**. The project focuses on robot modeling, differential-drive control, LiDAR-based sensing and communication between ROS 2 and Gazebo.

## Project Overview

The objective is to develop a simulated mobile inspection robot that can move through an environment, detect surrounding obstacles using LiDAR and provide a foundation for autonomous navigation.

## Technologies Used

- ROS 2 Jazzy
- Gazebo Sim 8
- RViz2
- Ubuntu 24.04
- Python
- URDF / Xacro
- ros_gz_bridge

## Implemented Features

- Robot modeling using URDF and Xacro.
- Robot visualization in RViz2.
- Robot spawning in Gazebo Sim.
- Differential-drive motion control.
- LiDAR sensor integration.
- Gazebo-to-ROS 2 communication using ros_gz_bridge.
- ROS 2 velocity commands using `/cmd_vel`.
- Odometry publishing through `/odom`.
- LiDAR data publishing through `/scan`.
- Simulation clock publishing through `/clock`.

## Robot Configuration

The robot model includes:

- Base link
- Left and right drive wheels
- Caster wheel
- LiDAR frame
- Camera frame
- IMU frame

**Note:** Camera and IMU frames are included in the robot model. Their simulated sensor integration is planned for a future update.

## Project Structure

```text
inspection_robot_ws/
├── src/
│   └── inspection_robot_description/
│       ├── launch/
│       │   └── display.launch.py
│       ├── urdf/
│       │   └── inspection_robot.urdf.xacro
│       ├── worlds/
│       │   └── inspection_world.sdf
│       ├── config/
│       ├── meshes/
│       ├── rviz/
│       ├── package.xml
│       └── CMakeLists.txt
├── README.md
└── .gitignore
```

## Requirements

- Ubuntu 24.04
- ROS 2 Jazzy
- Gazebo Sim 8
- Xacro
- ros_gz packages

Install the required packages:

```bash
sudo apt update
sudo apt install ros-jazzy-ros-gz
sudo apt install ros-jazzy-xacro
sudo apt install ros-jazzy-robot-state-publisher
sudo apt install ros-jazzy-joint-state-publisher-gui
```

## Installation

Clone the repository:

```bash
git clone https://github.com/Saichowdary33/ros2-autonomous-inspection-robot.git
```

Navigate into the workspace:

```bash
cd ros2-autonomous-inspection-robot
```

Build the package:

```bash
source /opt/ros/jazzy/setup.bash
colcon build --symlink-install
```

Source the workspace:

```bash
source install/setup.bash
```

## Running the Simulation

### Terminal 1: Start Gazebo

```bash
source /opt/ros/jazzy/setup.bash
gz sim -r install/inspection_robot_description/share/inspection_robot_description/worlds/inspection_world.sdf
```

### Terminal 2: Start RViz2 and Robot State Publisher

```bash
source /opt/ros/jazzy/setup.bash
source install/setup.bash
ros2 launch inspection_robot_description display.launch.py
```

### Terminal 3: Spawn the Robot

```bash
source /opt/ros/jazzy/setup.bash
ros2 run ros_gz_sim create -topic robot_description -name inspection_robot -z 0.15
```

### Terminal 4: Start ROS-Gazebo Bridge

```bash
source /opt/ros/jazzy/setup.bash

ros2 run ros_gz_bridge parameter_bridge \
  /cmd_vel@geometry_msgs/msg/Twist]gz.msgs.Twist \
  /odom@nav_msgs/msg/Odometry[gz.msgs.Odometry \
  /scan@sensor_msgs/msg/LaserScan[gz.msgs.LaserScan \
  /clock@rosgraph_msgs/msg/Clock[gz.msgs.Clock
```

Keep all simulation terminals running.

## ROS 2 Topics

| Topic | Message Type | Purpose |
|---|---|---|
| `/cmd_vel` | geometry_msgs/msg/Twist | Robot velocity commands |
| `/odom` | nav_msgs/msg/Odometry | Odometry data |
| `/scan` | sensor_msgs/msg/LaserScan | LiDAR measurements |
| `/clock` | rosgraph_msgs/msg/Clock | Simulation time |
| `/tf` | TF | Coordinate transforms |

## Test Robot Movement

Move the robot forward:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.2}, angular: {z: 0.0}}"
```

Rotate the robot:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.3}}"
```

Stop the robot:

```bash
ros2 topic pub --once /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.0}, angular: {z: 0.0}}"
```

## Future Improvements

- Integrate simulated camera and IMU sensors.
- Implement SLAM for environment mapping.
- Add localization using AMCL.
- Integrate Nav2 for autonomous navigation.
- Develop autonomous inspection missions.
- Add obstacle avoidance and waypoint navigation.

## Learning Outcomes

This project provides practical experience in:

- ROS 2 robot modeling and visualization.
- Gazebo-based robot simulation.
- Differential-drive kinematics and control.
- LiDAR sensor integration.
- ROS 2 and Gazebo communication.
- Robot coordinate frames and odometry.

## Author

**Sai Kumar Bollineni**

B.Tech – Electronics and Communication Engineering

GitHub: [Saichowdary33](https://github.com/Saichowdary33)

Project Repository: [ROS 2 Autonomous Inspection Robot](https://github.com/Saichowdary33/ros2-autonomous-inspection-robot)

---

*Developed as a hands-on robotics engineering project using ROS 2 and Gazebo.*
