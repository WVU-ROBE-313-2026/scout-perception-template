# ROBE-313: Scout Perception Package

This repository contains the starter package for **Session 3: Closing the Perception Loop** of the ROBE-313 Final Project Assessment.

## Overview
In this lab, you will bridge the gap between your ROS 2 Gazebo simulation and your Computer Vision pipelines. You will write a Python node that ingests simulated camera data, converts it into an OpenCV matrix using `cv_bridge`, and actively detects ArUco markers in the virtual world.

## Prerequisites
Ensure your Ubuntu 24.04 VM is fully updated and has the following packages installed:
* ROS 2 Jazzy
* Gazebo Harmonic
* ROS-Gazebo Bridge (`ros-jazzy-ros-gz`)
* OpenCV and `cv_bridge`

## Installation
Clone this repository directly into your ROS 2 workspace's source directory:

```bash
cd ~/ros_ws/src
git clone <YOUR_GROUP_CLONE_URL> scout_perception
