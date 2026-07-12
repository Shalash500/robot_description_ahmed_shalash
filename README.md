# Two Wheeled Mobile Robot Description

A ROS 2 robot description package for a **two-wheeled differential-drive mobile robot**, built entirely in Xacro. The robot has two driven wheels, a passive caster wheel for balance, and mounted LiDAR and camera sensors with custom STL meshes.

![Robot in URDF Visualizer](screenshots/robot_with_frames.png)

## 1. Project Overview

This package defines the physical model of a mobile robot for use in ROS 2 (visualization in RViz, simulation in Gazebo, `robot_state_publisher`, etc.). The model is written as a single parametrized Xacro file so that dimensions can be changed from one place (`xacro:property` values) and repeated structures (the wheels) are generated from a reusable macro instead of being copy-pasted.

Every physical link defines `visual`, `collision`, and `inertial` properties. Inertia values for the primitive-shaped links (base, wheels, caster) are computed from the standard box/cylinder/sphere inertia formulas rather than guessed.

## 2. Robot Structure

**Link / joint tree:**

```
base_footprint
└── base_link                     (fixed: base_footprint_joint)
    ├── right_wheel_link          (continuous: right_wheel_joint)
    ├── left_wheel_link           (continuous: left_wheel_joint)
    ├── caster_wheel              (fixed: caster_wheel_joint)
    ├── lidar_link                (fixed: lidar_joint)
    └── camera_link                (fixed: camera_joint)
        └── camera_optical_link   (fixed: camera_optical_joint)
```

| Link | Shape | Purpose |
|---|---|---|
| `base_footprint` | (virtual, no geometry) | Ground-projected robot origin, standard ROS convention |
| `base_link` | Box (0.6 × 0.4 × 0.2 m) | Main chassis |
| `right_wheel_link` / `left_wheel_link` | Cylinder | Driven wheels (continuous joints, so they can rotate freely) |
| `caster_wheel` | Sphere | Passive caster that keeps the robot balanced front-to-back |
| `lidar_link` | Custom mesh (`lidar.STL`) | 2D LiDAR mounted on top of the chassis |
| `camera_link` | Custom mesh (`zed.stl`) | Camera mounted on the front of the chassis |
| `camera_optical_link` | (virtual, no geometry) | Optical frame (Z-forward) used by vision pipelines |

All chassis dimensions, wheel dimensions, and masses are defined once as `xacro:property` values near the top of `robot.urdf.xacro`, so the whole robot can be resized by editing a handful of numbers. The two wheels are generated from a single reusable `xacro:macro name="wheel"`, parametrized by `prefix` and `y_reflect`, instead of being duplicated.

## 3. Folder Structure

```
robot_description_ahmed_shalash/
├── urdf/
│   └── robot.urdf.xacro     # Robot model: links, joints, macros, properties
├── meshes/
│   ├── lidar.STL             # LiDAR sensor mesh
│   └── zed.stl                # Camera sensor mesh
├── screenshots/               # Preview screenshots (used below and for submission)
│   ├── robot_1.png
│   ├── robot_2.png
│   ├── robot_with_frames.png
│   └── collision_visualization.png
├── package.xml
├── CMakeLists.txt
└── README.md
```

## 4. How to Build the Package

```bash
# From the root of your ROS 2 workspace (e.g. ~/ros2_ws)
cd ~/ros2_ws/src
git clone <this-repo-url> robot_description_ahmed_shalash

cd ~/ros2_ws
colcon build --packages-select robot_description
source install/setup.bash
```

This installs `urdf/` and `meshes/` under `share/robot_description/`, which is what makes the `package://robot_description/meshes/...` mesh URIs in the Xacro file resolve correctly at runtime.

## 5. How to Preview the Robot

**Using the URDF Visualizer extension in VS Code** (used for the screenshots below):

1. Install the **URDF Visualizer** extension in VS Code.
2. Open this folder in VS Code.
3. Open `urdf/robot.urdf.xacro`.
4. Open the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) and run **"Preview URDF/Xacro"** (or use the preview icon in the top-right of the editor).
5. The 3D view should load the full robot: chassis, two wheels, caster, LiDAR, and camera, with all frames connected.

## 6. Screenshots

**Full robot, isometric view:**

![Robot isometric view](screenshots/robot_1.png)

**Front view:**

![Robot front view](screenshots/robot_2.png)

**Robot with TF frames shown:**

![Robot with frames](screenshots/robot_with_frames.png)

**Collision geometry:**

![Collision visualization](screenshots/collision_visualization.png)
