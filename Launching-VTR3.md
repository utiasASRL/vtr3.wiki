### VTR3 Tutorial

A comprehensive video tutorial was created to get new users familiar with the User Interface as well as explore the features available for VT&amp;R3. We recommend viewing this video before attempting to run any version of VT&amp;R3. This demo will show you how to:

- Initialize the user interface
- Enter teach mode and manually drive a new path
- Perform loop closures
- Align the pose graph with the satellite imagery
- Teach additional branches to a graph
- Repeat along a path to user defined waypoints
- Utilize multi-experience localization
- Load and initialize pose graphs from previous driving sessions

__EMBED VIDEO TUTORIAL HERE__ 


We also have some supplementary tutorials specific for the offline versions of [Stereo SURF-Feature-Based T&amp;R](https://drive.google.com/file/d/12OkMyHeFCCE6MkJDMRz89GfIJI7xFtJA/view?usp=sharing) and [LiDAR Point-Cloud-Based T&amp;R](https://drive.google.com/file/d/19xbPbynoPbpjamt2RJ0-OfQGhCUmqRqE/view?usp=sharing) which may be useful for seeing data playback sequencing.


### Offline Mode

When using the [VTR3 Sample Datasets](https://github.com/utiasASRL/vtr3/wiki/VTR3-Sample-Datasets), VT&amp;R3 can be run in offline mode without connecting to any sensor or robot.

#### Prerequisites
We use [tmux](https://github.com/tmux/tmux/wiki) and [tmuxp](https://github.com/tmux-python/tmuxp) to launch and run VT&amp;R3. They are useful tools that allow multiple terminal sessions to be launched and accessed simultaneously in a single window.

In addition, you must first:

- Install VT&amp;R3+UI inside `main` folder including all its dependencies.
- Install Grizzly robot description packages inside `robots` folder.
- Download the `utias_20210812_lidar_rosbag` dataset into `${VTRDATA}`. (For LiDAR version only)
- Download the `utias_20210412_camera_vtr_storage` dataset into `${VTRDATA}`. (For Stereo Camera version only)
- Install `pgr_triclops` package inside `drivers/ros2` folder and `vtr_bumblebee_xb3` package inside `extra` folder. (For Stereo Camera version only)

#### Stereo SURF-Feature-Based T&R

Launching VT&amp;R3 to use stereo camera images as input:
  ```bash
  tmuxp load ${VTRSRC}/launch/offline_bumblebee_grizzly.launch.yaml
  ```

Data playback for teaching a path:
- Run these lines in a separate terminal after initializing the UI into teach mode.
  ```bash
  # replay the first image sequence
  source ${VTRSRC}/extra/install/setup.bash
  # ros2 run vtr_bumblebee_xb3 BumblebeeReplay <dataset directory>                          <topic>   <manual scrub> <start> <end> <replay rate> <sequence>
  ros2 run vtr_bumblebee_xb3 BumblebeeReplay   ${VTRDATA}/utias_20210412_camera_vtr_storage front_xb3 false          900     3500  1             0
  ```

Data playback for repeating a path:
- Run these lines in a separate terminal after teaching a path, entering repeat mode, and specifying repeat waypoints.
  ```bash
  # replay the second image sequence
  source ${VTRSRC}/extra/install/setup.bash
  # ros2 run vtr_bumblebee_xb3 BumblebeeReplay <dataset directory>                          <topic>   <manual scrub> <start> <end> <replay rate> <sequence>
  ros2 run vtr_bumblebee_xb3 BumblebeeReplay   ${VTRDATA}/utias_20210412_camera_vtr_storage front_xb3 false          900     3500  1             1
  ```

- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)

#### LiDAR Point-Cloud-Based T&R


Launching VT&amp;R3 to use LiDAR point-clouds as input:
  ```bash
  # launch command
  tmuxp load ${VTRSRC}/launch/offline_honeycomb_grizzly.launch.yaml
  ```
  
Data playback for teaching a path:
- Run these lines in a separate terminal after initializing the UI into teach mode.
  ```bash
  # replay the first rosbag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210812_lidar_rosbag/rosbag2_2021_08_12-20_02_12
  ```
  
Data playback for repeating a path:
- Run these lines in a separate terminal after teaching a path, entering repeat mode, and specifying repeat waypoints.
  ```bash
  # replay the second rosbag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210812_lidar_rosbag/rosbag2_2021_08_12-20_14_20
  ```
  
- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)

### (INTERNAL) Online Mode - VT&amp;R3 on Grizzly

#### Grizzly Connection and Control

Perform the following steps to start driving Grizzly manually. Steps marked with "\*" should be done with help from a lab mate during first attempt.

- \*Turn on Grizzly and [configure Grizzly network](https://docs.google.com/document/d/1cEl4yywMoPAmXSkztuviJ0WbO6gnxGhJlt47_H44oBc/edit?usp=sharing).
- \*Connect Grizzly computer (via the ethernet cable) and XBox controller (via usb) to your laptop.
- Use [grizzly_control.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/grizzly_control.launch.yaml) to start a tmux session that passes commands from the XBox controller to Grizzly, by opening a new terminal and inputing the following command. \*You will be asked to input Grizzly computer's password at the bottom pane. Ask a lab mate for password and controller key mappings.
  ```bash
  tmuxp load ${VTRSRC}/launch/grizzly_control.launch.yaml
  ```

You should now be able to drive Grizzly manually (when emergency stop is released). Always keep the tmux session (launched by [grizzly_control.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/grizzly_control.launch.yaml)) on while running (Stereo/LiDAR) VT&R3.

How it works: your machine receives commands from the XBox controller and publishes them as ROS2 messages. The Grizzly computer receives ROS2 messages and converts them to ROS1 messages, which are then received by the internal micro-controller.

#### Stereo SURF-Feature-Based T&R

Connect the Bumblebee XB3 camera (via usb-c) to your machine. (You may be asked to authenticate this connection.) Use [online_bumblebee_grizzly.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/online_bumblebee_grizzly.launch.yaml) to launch VT&amp;R3 and wait for a few seconds. The web UI should start automatically, and you should see left&right images received from the camera.

```bash
tmuxp load ${VTRSRC}/launch/online_bumblebee_grizzly.launch.yaml
```

You should now be able to use VT&R3 same as in offline mode with datasets.

#### LiDAR Point-Cloud-Based T&R

Connect the Honeycomb LiDAR (ethernet-usb) to your machine. Use `honeycomb.launch.yaml` to turn on the sensor, which will then publish point-clouds as ROS1 and ROS2 messages (ros1_bridge is launched alongside).

```bash
tmuxp load ${VTRSRC}/launch/honeycomb.launch.yaml
```

Use `online_honeycomb_grizzly.launch.yaml` to launch VT&amp;R3. The web UI should start automatically.

```bash
tmuxp load ${VTRSRC}/launch/online_honeycomb_grizzly.launch.yaml
```

You should now be able to use VT&R3 same as in offline mode with dataset.
