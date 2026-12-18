ROS 2 Autonomy and Manipulation

A collection of robotics projects focused on autonomous mobile robot navigation, ROS 2 system monitoring, and robotic arm motion planning.

This repository brings together practical implementations using ROS 2, Gazebo, Nav2, MoveIt 2, and Python.

Projects Overview

1. Autonomous Mobile Robot Navigation
2. ROS 2 Navigation Monitoring
3. xArm6 Robotic Arm — Cone Toolpath Planning

---

1. Autonomous Mobile Robot Navigation

A differential-drive mobile robot simulation with autonomous navigation capabilities using ROS 2 and Nav2.

Technologies

- ROS 2 Humble
- Gazebo
- RViz2
- Nav2
- Python and C++
- URDF / Xacro
- ROS 2 Control

Features

- Mobile robot simulation
- Robot modeling using URDF/Xacro
- Differential-drive control
- Odometry and TF transformations
- Localization
- Map-based navigation
- Global and local costmaps
- Path planning
- Navigation controller
- Goal-based autonomous navigation
- Dynamic obstacle simulation
- RViz visualization

Package Structure

task1_navigation/
├── bumperbot_description/
│   ├── models/
│   ├── urdf/
│   ├── worlds/
│   └── rviz/
├── bumperbot_localization/
│   ├── config/
│   ├── include/
│   ├── src/
│   └── launch/
├── bumperbot_bringup/
│   └── launch/
├── bumperbot_controller/
│   ├── config/
│   ├── include/
│   ├── src/
│   └── launch/
├── maps/
├── config/
├── launch/
├── rviz/
└── worlds/

Navigation Maps

Maps included in the project:

- assignment_map
- navigation_map
- turtlebot3_map
- walls_only
- empty_map

Nav2 configuration:

"task1_navigation/config/nav2_params.yaml"

---

2. ROS 2 Navigation Monitor

A Python-based ROS 2 node designed to monitor navigation activity and provide information about the robot's navigation state.

Technologies

- ROS 2 Humble
- Python
- rclpy
- ROS 2 Actions
- Navigation Messages
- Geometry Messages

Monitored Information

- Navigation goals
- Goal status
- Robot pose
- Navigation progress
- Goal completion
- Navigation failures

Package Structure

task2_nav_monitor/
└── nav_monitor/
    ├── nav_monitor/
    │   ├── __init__.py
    │   └── nav_monitor_node.py
    ├── package.xml
    ├── setup.py
    └── setup.cfg

---

3. xArm6 Robotic Arm — Cone Toolpath Planning

A robotic arm project focused on generating and executing Cartesian cone trajectories using MoveIt 2.

Technologies

- ROS 2 Humble
- MoveIt 2
- Python
- xArm6
- Cartesian Path Planning
- Inverse Kinematics

Features

- Cone toolpath generation
- Cartesian trajectory generation
- Inverse kinematics testing
- Workspace probing
- IK diagnostics
- Trajectory generation
- Trajectory execution
- CSV trajectory storage

Scripts

scripts/
├── generate_cone_path.py
├── generate_trajectory.py
├── solve_cone_ik.py
├── test_moveit_ik.py
├── test_cone_pose.py
├── diagnose_cone_ik.py
├── probe_workspace.py
└── execute_cone_trajectory.py

Generated Data

- cone_cartesian_path.csv
- cone_ik_test.csv
- cone_toolpath.csv

---

Software Requirements

The projects use the following development environment:

- Ubuntu 22.04
- ROS 2 Humble
- Python 3
- Gazebo
- RViz2
- Nav2
- MoveIt 2
- CMake
- Git

Getting Started

Clone the Repository

git clone https://github.com/anandgawai123456-glitch/ros2-autonomy-and-manipulation.git

cd ros2-autonomy-and-manipulation

Source ROS 2 Humble

source /opt/ros/humble/setup.bash

Build the Workspace

colcon build --symlink-install

Source the Workspace

source install/setup.bash

Running the Projects

Task 1 — Autonomous Navigation

Build and source the workspace:

colcon build --symlink-install
source install/setup.bash

Launch the required simulation and navigation components using the launch files available inside:

task1_navigation/

The navigation system can be visualized and controlled through RViz2.

Task 2 — Navigation Monitor

Build and source the workspace:

colcon build --symlink-install
source install/setup.bash

Run the navigation monitor:

ros2 run nav_monitor nav_monitor_node

Task 3 — xArm6 Cone Toolpath

The xArm6 package contains launch files and scripts for testing the generated cone trajectory.

Main launch file:

task3_xarm6_cone_toolpath/
└── xarm6_cone_toolpath/
    └── launch/
        └── cone_demo.launch.py

Refer to the package-specific launch and execution requirements before running.

---

Repository Structure

ros2-autonomy-and-manipulation/
│
├── task1_navigation/
│   ├── bumperbot_description/
│   ├── bumperbot_localization/
│   ├── bumperbot_bringup/
│   ├── bumperbot_controller/
│   ├── config/
│   ├── launch/
│   ├── maps/
│   ├── rviz/
│   └── worlds/
│
├── task2_nav_monitor/
│   └── nav_monitor/
│
├── task3_xarm6_cone_toolpath/
│   └── xarm6_cone_toolpath/
│       ├── launch/
│       ├── scripts/
│       ├── test/
│       └── *.csv
│
└── README.md

Demonstration

"Project Demonstration and Files — Google Drive" (https://drive.google.com/drive/folders/1eDTWtdHiKA-JBSJRda-t8TLNrVZT6IpS)

Author

Anand Gawai

GitHub: "anandgawai123456-glitch" (https://github.com/anandgawai123456-glitch)

Project Repository: "ROS 2 Autonomy and Manipulation" (https://github.com/anandgawai123456-glitch/ros2-autonomy-and-manipulation)
