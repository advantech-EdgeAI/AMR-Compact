# AMR-Compact

Working AMR with one RGBd Camera.

This repository documents our **AMR navigating in simulation** with a single RGB-D camera, using
[NVIDIA Isaac Perceptor](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/index.html)
(cuVSLAM + nvblox) and Nav2 on [NVIDIA Isaac Sim](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/installation/install_container.html).
The same Perceptor bringup that runs on our real AMR (MIC-732) runs against the simulated robot with only a few simulation options (see [docs/sim-changes.md](docs/sim-changes.md)).

> [!TIP]
> For more technical and parameter details, see [Visual Navigation with Isaac ROS Perceptor](https://github.com/advantech-EdgeAI/AMR-DevKit/wiki/03-visual-navigation) in the AMR DevKit wiki.
>
> The wiki is based on a real robot with **three ZED X cameras**, while this repository uses **one front camera**. Adjust the parameters for your camera configuration. Maps cannot be shared between the two configurations.

## Demo

![AMR-Compact demo preview](media/demo_preview.gif)

_Preview (36 s, 2x faster than the full video). Full video: [`media/demo.mp4`](media/demo.mp4) (71 s, no audio, download to play)._

- **Left:** Isaac Sim, chase camera following the robot.
- **Right:** Foxglove, 3D view behind the robot: map, global and local costmaps, the Nav2 plan and the robot's TF frames.
- The robot drives about **19 m** to a goal on the other side of the hall (across the table-and-chair area, along the south aisle, then through a doorway) and Nav2 reports **success** (2 recovery behaviours on the way).
- The simulation runs at about 0.3x real time on our shared server, so the video is **sped up 5x**.

## The environment

A 2nd-floor hall ("Sunny 2F") with tables and chairs, a reception desk and glass doors, modelled from the real building.
The robot is an AMR50 (differential drive) with one front-mounted Stereolabs ZED X camera.
The pictures below are from the scene used in the demo above.

![Doorway at the end of the demo route](media/scene_doorway.jpg)
_The goal of the demo run: the robot in front of the glass doors._

![Table area where the demo run starts](media/scene_tables.jpg)
_Top-down view in the table-and-chair area, where the demo run starts._

| Item           | Value                                                                                                |
| -------------- | ---------------------------------------------------------------------------------------------------- |
| Simulator      | Isaac Sim 6.0.1 (container), built-in ROS 2 Humble bridge                                            |
| Robot software | Isaac ROS 3.2 (`release-3.2`, ROS 2 Humble, Ubuntu 22.04 container, CUDA 12.6)                       |
| Perception     | Isaac Perceptor: cuVSLAM (visual odometry/SLAM) + nvblox (3D mapping, costmap layer)                 |
| Navigation     | Nav2 (MPPI controller) with the same parameters as the real AMR                                      |
| Camera         | ZED X, RGB 1920x1200 + registered depth, 15 Hz                                                       |
| Odometry       | Wheel odometry on `/odom`, fused with cuVSLAM by a map-to-odom guard node                            |
| Map            | 2D occupancy map (0.05 m) generated from the scene's collision model; map frame = Isaac world frame  |
| Visualisation  | Foxglove (Studio + `foxglove_bridge`)                                                                |
| GPU            | NVIDIA RTX class GPU. We run Isaac Sim on one GPU (about 8 GB of VRAM) and Perceptor on a second GPU |

### What is real and what is simulated (please read)

- **No fake values are fed into the pipeline.** Localization and navigation only use sensor data (camera images, depth, wheel odometry) that the simulated robot publishes on the same ROS topics as the real AMR. No simulator ground truth is given to localization or Nav2.
- **Localization works the same way as on the real AMR:** cuVGL (visual global localization) gives the pose at start-up, and cuVSLAM fused with wheel odometry keeps correcting it while the robot drives. In the runs shown here the start pose was entered once by hand instead (see [docs/run.md](docs/run.md), step 4).
- The sensors themselves (camera, wheel encoders) are simulated by Isaac Sim, and the occupancy map is generated from the scene model.
- The scene, robot model and map are Advantech assets and are **not included** in this repository.

## Set up the environment

Everything below is NVIDIA's software. Please follow NVIDIA's own documentation to install it, then use [docs/run.md](docs/run.md) for the exact commands we use.

1. **Isaac Sim 6.0.1** (container install, GUI or headless):
   [Container Installation](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/installation/install_container.html)
2. **Isaac Sim ROS 2 bridge** (we use the built-in Humble libraries and enable `isaacsim.ros2.bridge`):
   [ROS 2 Installation](https://docs.isaacsim.omniverse.nvidia.com/latest/installation/install_ros.html) (use the version selector for 6.0.1)
3. **Isaac ROS 3.2 developer environment** (Docker-based, `release-3.2`):
   [Developer Environment Setup](https://nvidia-isaac-ros.github.io/v/release-3.2/getting_started/dev_env_setup.html),
   [Getting Started](https://nvidia-isaac-ros.github.io/v/release-3.2/getting_started/index.html)
4. **Isaac Perceptor** packages and concepts:
   [Isaac Perceptor](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/index.html),
   [Perceptor on RGB-D cameras](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/run_perceptor_on_rgbd.html),
   [isaac_ros_visual_slam](https://nvidia-isaac-ros.github.io/v/release-3.2/repositories_and_packages/isaac_ros_visual_slam/isaac_ros_visual_slam/index.html),
   [isaac_ros_nvblox](https://nvidia-isaac-ros.github.io/v/release-3.2/repositories_and_packages/isaac_ros_nvblox/isaac_ros_nvblox/index.html)
5. **Nav2**: [docs.nav2.org](https://docs.nav2.org/)
6. **Foxglove**: [docs.foxglove.dev](https://docs.foxglove.dev/)

Our own setup notes (what we run, in which order, known issues) are in [docs/run.md](docs/run.md).
The small changes we made to the Perceptor bringup for simulation are described in [docs/sim-changes.md](docs/sim-changes.md).

## Repository layout

```
README.md            this file
docs/run.md          the commands we use, step by step
docs/sim-changes.md  what differs between the simulated and the real robot setup
media/               demo video and screenshots
```

## License

MIT, see [LICENSE](LICENSE). NVIDIA software and assets referenced here are covered by their own licenses.
