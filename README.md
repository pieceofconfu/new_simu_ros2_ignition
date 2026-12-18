# new_simu_ros2_ignition

Gazebo Ignition / SDF 1.6 prototype defining a three-link **camera turret** model and default ODE physics world for ROS 2 air-defense simulation experiments.

---

## Repository Structure

| File | Description |
| :--- | :--- |
| `camera_turret/model.config` | Gazebo model metadata descriptor referencing `camera_turret.sdf` (`SDF 1.6`). |
| `camera_turret/camera_turret.sdf` | SDF 1.6 world and `camera_turret` model definition with ODE physics (`max_step_size=0.001`, `1000 Hz`). |
| `camera_turret/camera_turret_world.sdf` | World SDF file containing the same ODE physics configuration and `camera_turret` model. |

---

## Model Overview (`camera_turret`)

| Link | Geometry | Mass | Role |
| :--- | :--- | :--- | :--- |
| `base_world` | Empty reference link | — | World attachment frame |
| `base_link` | Cylinder (`radius=0.12 m`, `length=0.06 m`) | `1.0 kg` | Stationary turret base |
| `mobile_link` | Box (`0.05 × 0.08 × 0.02 m`) | `0.3 kg` | Movable pan/tilt mount |
| `camera_link` | Box (`0.06 × 0.04 × 0.04 m`) | `0.2 kg` | Camera housing |

---

## Usage

Open the SDF world in Gazebo Ignition / Gazebo Sim:

```bash
ign gazebo camera_turret/camera_turret_world.sdf
# or on newer Gazebo Sim releases:
gz sim camera_turret/camera_turret_world.sdf
```

---

## Status & Related Repositories

- This repository is an early SDF geometry prototype (joints, camera sensor plugins, and `ros2_control` actuators are not yet attached).
- For the ROS 2 Gazebo workspace with launch files, OpenCV crosshair overlay, and 22-balloon arena, see [`new_simu_ros2`](https://github.com/pieceofconfu/new_simu_ros2).
- For the complete ROS Noetic / Gazebo Classic simulation, see [`new_simu_rosnoetic`](https://github.com/pieceofconfu/new_simu_rosnoetic).
