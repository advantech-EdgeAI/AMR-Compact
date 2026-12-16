# How we run it

These are the commands we use, in order. They assume you installed the NVIDIA software from the links in the [README](../README.md).
Replace the placeholders in `<angle brackets>` with your own paths. The scene, robot model and map are not part of this repository.

Two containers run side by side on the same machine and talk over ROS 2 (domain `30`):

```
 Isaac Sim 6.0.1 container  --- ROS 2 topics --->  Isaac ROS 3.2 container
 (scene, robot, ZED X camera)  <--- /cmd_vel ---   (Perceptor + Nav2)
                                                          |
                                                    foxglove_bridge  --->  Foxglove (your screen)
```

## 1. Start Isaac Sim

Use the container from the [Isaac Sim container guide](https://docs.isaacsim.omniverse.nvidia.com/6.0.1/installation/install_container.html).
We add three things to NVIDIA's `docker run` command: host networking, the ROS 2 domain id, and NVIDIA's built-in Humble libraries.

```bash
docker run --name isaac-sim-amr --rm -d --network=host --ipc=host --gpus "device=0" -u 1234:1234 \
  -e ACCEPT_EULA=Y -e PRIVACY_CONSENT=Y \
  -e ROS_DISTRO=humble -e RMW_IMPLEMENTATION=rmw_fastrtps_cpp \
  -e LD_LIBRARY_PATH=/isaac-sim/exts/isaacsim.ros2.core/humble/lib \
  -e ROS_DOMAIN_ID=30 \
  -e DISPLAY=$DISPLAY -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v <your-project-dir>:/amr_sim:rw \
  --entrypoint ./isaac-sim.sh nvcr.io/nvidia/isaac-sim:6.0.1 \
  --enable isaacsim.ros2.bridge
```

(Add NVIDIA's cache/log/config volume mounts from the guide as well.)
Open the scene, then press **Play**. ROS 2 topics only publish while the simulation is playing.

The robot publishes: ZED X left/right RGB and registered depth (15 Hz), camera info, `/clock`, `/odom` (wheel odometry), `/tf`, `/tf_static`.
It subscribes to `/cmd_vel`.

## 2. Start the Isaac ROS 3.2 container

Follow [Developer Environment Setup](https://nvidia-isaac-ros.github.io/v/release-3.2/getting_started/dev_env_setup.html) and enter the container
(for example with `./scripts/run_dev.sh`). Inside it:

```bash
source /opt/ros/humble/setup.bash
source ${ISAAC_ROS_WS}/install/setup.bash
export ROS_DOMAIN_ID=30
```

If the two containers run as different Linux users, Fast DDS shared memory does not connect (you will see the topics but get no data).
Force UDP only with this profile:

```xml
<!-- fastdds_udp.xml -->
<profiles xmlns="http://www.eprosima.com/XMLSchemas/fastRTPS_Profiles">
  <transport_descriptors><transport_descriptor><transport_id>udp</transport_id><type>UDPv4</type></transport_descriptor></transport_descriptors>
  <participant profile_name="udp_only" is_default_profile="true"><rtps><userTransports><transport_id>udp</transport_id></userTransports><useBuiltinTransports>false</useBuiltinTransports></rtps></participant>
</profiles>
```

```bash
export FASTRTPS_DEFAULT_PROFILES_FILE=/path/to/fastdds_udp.xml
```

## 3. Start Perceptor (cuVSLAM + nvblox)

```bash
CUDA_VISIBLE_DEVICES=1 ros2 launch amr_perceptor_bringup perceptor.launch.py \
  camera:=zed zed_serial:=48131268 \
  use_sim_time:=True wheel_odom:=True disable_vgl:=True \
  left_ir_image:=/zed_48131268/zed_node/left/color/rect/image \
  left_ir_camera_info:=/zed_48131268/zed_node/left/color/rect/camera_info \
  right_ir_image:=/zed_48131268/zed_node/right/color/rect/image \
  right_ir_camera_info:=/zed_48131268/zed_node/right/color/rect/camera_info \
  occupancy_map_yaml_file:=<path-to>/map.yaml \
  vo_check:=True static_gate:=True
```

- `use_sim_time:=True` makes every node use Isaac Sim's `/clock`.
- `disable_vgl:=True` skips the startup global relocalization step; instead we give the start pose by hand in step 4.
  **On the real AMR, leave this argument out (and `use_sim_time`): cuVGL (visual global localization) then localizes the robot against its map.**
- `CUDA_VISIBLE_DEVICES=1` runs Perceptor on the second GPU. Isaac Sim and nvblox together did not fit on one GPU in our shared server.
- Wait about 25 seconds for the cuVSLAM tracker to start.

`amr_perceptor_bringup` is the same bringup package as on the real AMR; the extra simulation options are explained in [sim-changes.md](sim-changes.md).
For the NVIDIA side of this launch, see [Perceptor on RGB-D cameras](https://nvidia-isaac-ros.github.io/v/release-3.2/reference_workflows/isaac_perceptor/run_perceptor_on_rgbd.html).

## 4. Give the start pose

The map frame equals the Isaac world frame, so the start pose is simply where the robot was placed in the scene (x, y in metres, yaw in radians):

(Example in plain ROS 2 form. In our own setup a small helper reads the pose from the simulator and sends it.)

```bash
ros2 topic pub --once /initialpose geometry_msgs/msg/PoseWithCovarianceStamped \
 '{header: {frame_id: map}, pose: {pose: {position: {x: -1.5, y: -5.5}, orientation: {z: 0.0, w: 1.0}}}}'
```

Check that localization is alive: `ros2 topic echo /planar_map_odom/status` should show `localized: True`.

## 5. Start Nav2

```bash
ros2 launch nav2_bringup navigation_launch.py use_sim_time:=True \
  params_file:=<path-to>/amr_navigation_narrow.yaml
```

We use the same Nav2 parameter file as the real AMR; only `use_sim_time` differs. The speed limit in it is 0.35 m/s.

## 6. Send a goal

In Foxglove use *Publish* on `/goal_pose`, or from the command line:

```bash
ros2 action send_goal /navigate_to_pose nav2_msgs/action/NavigateToPose \
 '{pose: {header: {frame_id: map}, pose: {position: {x: 18.0, y: -12.0}, orientation: {z: -0.7, w: 0.7}}}}' --feedback
```

## 7. Watch it in Foxglove

Inside the Isaac ROS container:

```bash
ros2 run foxglove_bridge foxglove_bridge --ros-args -p port:=8765 -p use_sim_time:=true
```

In Foxglove connect to `ws://<host>:8765` ("Foxglove WebSocket"). In a 3D panel turn on:
`/map`, `/global_costmap/costmap`, `/local_costmap/costmap`, `/plan`, `/visual_slam/tracking/slam_path`, and the TF tree.
For a view from behind the robot: *Display frame* = `base_link`, *Follow mode* = *Pose*, then set the camera angle in the panel's *View* settings.

`foxglove_bridge` advertises every topic; Foxglove only subscribes to the ones you switch on.
If you restrict `topic_whitelist` you will only see those topics.

## Known issues

- **Stop then Play in Isaac Sim resets the simulation time.** Restart Perceptor and Nav2, then send the start pose again.
- **The simulation can be slower than real time** when the machine is busy (ours ran at about 0.3x). Everything still works because all nodes use the simulated clock, but a drive takes proportionally longer in wall-clock time.
- **Robot stuck close to a chair:** Nav2 may report "Starting point in lethal space" and abort. Back the robot out a little (`/cmd_vel` with a small negative `linear.x`) and send the goal again.
- **`/nvblox_node/dynamic_occupancy_layer_marker` shows "has no points"** unless something moves in front of the camera. That is expected.
