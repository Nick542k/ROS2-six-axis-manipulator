# 6 Axis Robot Manipulator using ROS2

A ROS2-based 6 Degree of Freedom (6-DOF) robotic manipulator developed for simulation and visualization using URDF, RViz2, and Robot State Publisher.

---

## Project Overview

This project implements a robotic manipulator consisting of:

- 6 Revolute joints
- Multi-link robotic arm
- End effector
- Two finger gripper
- URDF robot description
- RViz visualization
- Joint State Publisher GUI control

The manipulator can be visualized and controlled using ROS2 tools.

---

## Features

- ROS2 Humble compatible
- 6 Degree of Freedom arm
- URDF robot modeling
- RViz visualization
- Interactive joint sliders
- Robot TF tree generation
- End effector support
- Gripper mechanism

---

## Robot Structure

Robot Components:

- Base Link
- Joint 1 – Base Rotation
- Joint 2 – Shoulder
- Joint 3 – Elbow
- Joint 4 – Wrist Roll
- Joint 5 – Wrist Pitch
- Joint 6 – Wrist Rotation
- Tool Center Point (TCP)
- Two Finger Gripper

---

## Dependencies

Install required packages:

```bash
sudo apt update

sudo apt install ros-humble-rviz2

sudo apt install ros-humble-xacro

sudo apt install ros-humble-joint-state-publisher

sudo apt install ros-humble-joint-state-publisher-gui

sudo apt install ros-humble-robot-state-publisher
```

---

## Build

```bash
cd ~/manipulator_ws

colcon build

source install/setup.bash
```

---

## Run

Launch visualization:

```bash
ros2 launch manipulator display.launch.py
```

Move robot joints using:

- Joint State Publisher GUI

Visualize robot in:

- RViz2

---

## Folder Structure

```

manipulator/

├── urdf/
│   └── model.urdf

├── launch/
│   └── display.launch.py

├── config/
│   └── config.rviz

├── package.xml

├── CMakeLists.txt

└── README.md

```

---

## Technologies Used

- ROS2 Humble
- URDF
- RViz2
- Python Launch System
- Robot State Publisher
- Joint State Publisher

---

## Future Improvements

- Gazebo simulation
- Inverse Kinematics
- MoveIt2 integration
- Trajectory planning
- Collision detection
- Pick and Place operations

---

## Author

Nithish Kumar

Robotics and Automation Engineering

ROS2 | Robotics | Autonomous Systems

---

## License

Apache 2.0 License
