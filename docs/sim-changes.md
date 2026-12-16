# Differences between the simulated and the real robot

We run the **same** Perceptor bringup package (`amr_perceptor_bringup`) and the **same** Nav2 parameter file as on the real AMR.
The differences are small and are listed here, so you know what the demo does and does not show.

## Changes to the bringup package (simulation only, off by default)

| Change | Why |
|---|---|
| `use_sim_time` launch argument | All nodes, including the composable nodes and the map-to-odom guard, follow Isaac Sim's `/clock`. |
| `map_odom_on_wheel` option in the guard node (turned on when `use_sim_time` is true) | The simulated `/odom` carries the same timestamp as `/clock`. A map-to-odom transform stamped with "now" can be up to about 50 ms older than the odom-to-base transform, so the Nav2 controller (MPPI) tried to look up a transform in the future and the robot would not move. The option stamps map-to-odom with the timestamp of each `/odom` message. |

On the real AMR both options keep their default (off), so its behaviour is unchanged.

## Launch arguments that differ from the real AMR

| Argument | Simulation | Real AMR |
|---|---|---|
| `use_sim_time` | `True` | off |
| `disable_vgl` | `True` (start pose given by hand) | not set: cuVGL (visual global localization) localizes the robot |
| `vo_check`, `static_gate` | `True` | off by default |
| camera image fed to cuVSLAM | `color/rect` (RGB) | `gray/rect` (mono) |
| map | occupancy map generated from the scene collision model | map from a mapping run |

`vo_check` / `static_gate` make the map-to-odom guard ignore SLAM corrections when visual odometry disagrees with wheel odometry
(for example when the camera only sees a plain white wall) or when the wheels are not moving. The robot's pose then follows the wheels until SLAM agrees again.

## Simulated sensors and robot

- ZED X camera (Isaac Sim's Stereolabs ZED X asset), mounted at the front of the robot, RGB 1920x1200 and registered depth in metres at 15 Hz.
  The depth topic is the same one the real robot feeds to nvblox.
- Differential drive base, wheel odometry on `/odom`, `/cmd_vel` as input.
- Physics runs on the CPU (60 Hz); GPU physics reported missing collisions in this scene.
