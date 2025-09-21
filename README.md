# 📚 Smart Library Assistant Robot (ROS Melodic + SLAM)

A Bachelor’s thesis project implementing a **smart library assistant robot** that can autonomously map, navigate, and assist in a library environment.  
The system integrates **ROS Melodic**, **Gazebo simulation**, **Raspberry Pi**, **Arduino Uno**, **RFID sensors**, and a **Kinect camera** for SLAM and path planning.

---

## 🚀 Features
- **SLAM & Navigation**
  - Mapping using Kinect depth camera (gmapping)
  - Path planning & autonomous navigation in Gazebo and real-world
- **Sensor Integration**
  - RFID sensor used as odometry feedback
  - Kinect for map detection and localization
- **Hardware Control**
  - Raspberry Pi as ROS master
  - Arduino Uno controlling motor driver and actuators
- **Simulation**
  - Gazebo simulation with robot model for testing
  - RViz visualization for SLAM and navigation

---

## 🛠️ System Architecture
```mermaid
graph TD;
    RaspberryPi(🤖 Raspberry Pi (ROS Master)) -->|ROS Nodes| Gazebo(Gazebo Simulation);
    RaspberryPi -->|Serial| Arduino(Arduino Uno);
    Arduino --> MotorDriver(Motor Driver + Wheels);
    RaspberryPi --> Kinect(Kinect Sensor);
    RaspberryPi --> RFID(RFID Sensor);
# Smart-Library-Assistant-Robot-SLAM-ROS-Melodic-
