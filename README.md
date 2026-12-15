# Smart Delivery Robot - ROS2

Autonomous mobile robot that creates a map using SLAM and navigates to multiple delivery points using Nav2.

This project is based on TurtleBot3 in Gazebo. I forked the base navigation project and customized it for multi-point delivery use case.

## Features
- SLAM Mapping using LiDAR
- Autonomous Navigation using Nav2
- Multi-point Delivery (Go to Table 1, Table 2, Home)
- Obstacle Avoidance

## Tech Used
ROS2 Humble, Gazebo, RViz, Python, TurtleBot3, Nav2, SLAM Toolbox

## How It Works
1. Robot scans environment with LiDAR and builds map with SLAM
2. Map is saved and loaded in Nav2
3. User gives delivery goals in RViz
4. Robot navigates autonomously avoiding obstacles

## How to Run
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
ros2 launch turtlebot3_navigation2 navigation2.launch.py

## Demo
Screenshots in /images folder

By Priyanka Mahajan - TE(A&R)