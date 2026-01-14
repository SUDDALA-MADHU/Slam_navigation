# Robot Visualization Package

This package provides visualization capabilities for the Cobot using ROS. It allows you to visualize the robot's motion using RVIZ

## Prerequisites

- ROS Noetic (or compatible distribution) installed

## Installation

1. Create a Catkin workspace (if you don't have one already):

```bash
git clone https://gitlab.addverb.com/at-robotics/development-core/cobot/simulation.git
cd simulation
catkin_make
```

## Launching

1. To launch RVIZ, 
```bash
roslaunch cobot_mesh_loader display.launch
```
2. To launch the gazebo simulation,
```bash
roslaunch cobot_mesh_loader v2_gazebo.launch
```