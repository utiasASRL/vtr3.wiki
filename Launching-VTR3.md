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

[![VTR3_Tutorial](https://imgur.com/a/VoOlpAr.png)](https://www.youtube.com/watch?v=qM8b89Jftv4 "VTR3 Tutorial")


We also have some supplementary tutorials specific for the offline versions of [Stereo SURF-Feature-Based T&amp;R](https://drive.google.com/file/d/16LJa9N57bTkDeEL90D7CliiDgkvBFi1C/view?usp=sharing) and [LiDAR Point-Cloud-Based T&amp;R](https://drive.google.com/file/d/1JoUQFCaGD6I0egE4CGTMnAJjPPh4XN6I/view?usp=sharing).
Please note the offline data was recorded manually and as such the path tracking may not function correctly.


### Offline Mode

When using the [VTR3 Sample Datasets](https://github.com/utiasASRL/vtr3/wiki/VTR3-Sample-Datasets), VT&amp;R3 can be run in offline mode without connecting to any sensor or robot.

#### Prerequisites
We use [tmux](https://github.com/tmux/tmux/wiki) and [tmuxp](https://github.com/tmux-python/tmuxp) to launch and run VT&amp;R3. They are useful tools that allow multiple terminal sessions to be launched and accessed simultaneously in a single window.

In addition, you must first:

- Install VT&amp;R3+UI inside `main` folder including all its dependencies.
- Install Grizzly robot description packages inside `robots` folder.
- Download the `utias_20210921_ros2bag` dataset from [here](https://drive.google.com/drive/folders/1mPgBBOGbbJ6zS2oaua_9PlK7r7nP_N1I?usp=sharing) into `${VTRDATA}`.
- Install `pgr_triclops` package inside `drivers/ros2` folder and `vtr_bumblebee_xb3` package inside `extra` folder. (For Stereo Camera version only)

#### Stereo SURF-Feature-Based T&R

Launching VT&amp;R3 to use stereo camera images as input:
  ```bash
  # launch command
  tmuxp load ${VTRSRC}/launch/offline_bumblebee_grizzly.launch.yaml
  ```

Data playback for teaching a path:
- Run these lines in a separate terminal after initializing the UI into teach mode.
  ```bash
  # replay the first ros2 bag
  source ${VTRSRC}/extra/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210921_ros2bag/rosbag2_2021_09_21-16_25_56
  ```

Data playback for repeating a path:
- Run these lines in a separate terminal after teaching a path, entering repeat mode, and specifying repeat waypoints.
  ```bash
  # replay the second ros2 bag
  source ${VTRSRC}/extra/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210921_ros2bag/rosbag2_2021_09_21-16_28_53
  ```

- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)

#### LiDAR Point-Cloud-Based T&R


Launching VT&amp;R3 to use LiDAR point-clouds as input:
  ```bash
  # launch command
  tmuxp load ${VTRSRC}/main/launch/offline_honeycomb_grizzly.launch.yaml
  ```
  
Data playback for teaching a path:
- Run these lines in a separate terminal after initializing the UI into teach mode.
  ```bash
  # replay the first ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210921_ros2bag/rosbag2_2021_09_21-16_25_56
  ```
  
Data playback for repeating a path:
- Run these lines in a separate terminal after teaching a path, entering repeat mode, and specifying repeat waypoints.
  ```bash
  # replay the second ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_20210921_ros2bag/rosbag2_2021_09_21-16_28_53
  ```
  
- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)

### (INTERNAL) Online Mode - VT&amp;R3 on Grizzly

#### Grizzly Connection and Control

Perform the following steps to start driving Grizzly manually. Steps marked with "\*" should be done with help from a lab mate during first attempt.
- \* Unplug Grizzly from wall charger
- \* Ensure 2 e-stops are active
- \* Turn on red power switch, set key to run
- \* Close panel
- \* [Configure Grizzly network](https://docs.google.com/document/d/1cEl4yywMoPAmXSkztuviJ0WbO6gnxGhJlt47_H44oBc/edit?usp=sharing).
- \*Connect Grizzly computer (via the yellow ethernet cable) and XBox controller (via usb) to your laptop.
- Use [grizzly_control.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/grizzly_control.launch.yaml) to start a tmux session that passes commands from the XBox controller to Grizzly, by opening a new terminal outside of Docker and inputting the following command. \*You will be asked to input Grizzly computer's password at the bottom pane. Ask a lab mate for password and controller key mappings.
  ```bash
  tmuxp load ${GRIZZLY}/launch/control.launch.yaml
  ```
E-stop remote:
To enable the remote, the Grizzly's e-stop remote must be connected.
To pair
- Press and hold green button until the light is green
- Press release twice
- Press green button until the light flashes
If the light is red, the battery is dead and must be replaced.

You should now be able to drive Grizzly manually (when emergency stop is released). Always keep the tmux session (launched by [grizzly_control.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/grizzly_control.launch.yaml)) on while running (Stereo/LiDAR) VT&R3.

How it works: your machine receives commands from the XBox controller and publishes them as ROS2 messages. The Grizzly computer receives ROS2 messages and converts them to ROS1 messages, which are then received by the internal micro-controller.

#### Stereo SURF-Feature-Based T&R

Connect the Bumblebee XB3 camera (via usb-c) to your machine. (You may be asked to authenticate this connection.) Use [online_bumblebee_grizzly.launch.yaml](https://github.com/utiasASRL/vtr3/blob/aae397c80642b8bc3e6089342ede4e085db9dba3/launch/online_bumblebee_grizzly.launch.yaml) to launch VT&amp;R3 and wait for a few seconds. 
To launch the camera, open a terminal in [Docker](TODO).
```bash
#Compilation is only required once
cd $GRIZZLY/ros2/vision
source /opt/ros/humble/setup.bash
colcon build --symlink-install


cd $GRIZZLY
tmuxp load launch/bumblebee.launch.yaml
```

The you should see left & right images received from the camera.

```bash
tmuxp load ${VTRSRC}/launch/online_bumblebee_grizzly.launch.yaml
```

You should now be able to use VT&R3. To start, open the [Web Interface](http://localhost:5200)

#### LiDAR Point-Cloud-Based T&R

Connect the Honeycomb LiDAR (blue ethernet-usb) to your machine. Use `honeycomb.launch.yaml` to turn on the sensor, which will then publish point-clouds as ROS1 and ROS2 messages (ros1_bridge is launched alongside).

```bash
tmuxp load ${GRIZZLY}/launch/honeycomb.launch.yaml
```

If VTR&R has been installed using docker, open the vtr3 docker image
and run. 

Use `online_honeycomb_grizzly.launch.yaml` to launch VT&amp;R3.
Open a web-browser and navigate to [localhost:5200](localhost:5200)

```bash
tmuxp load ${VTRSRC}/launch/online_honeycomb_grizzly.launch.yaml
```

You should now be able to use VT&R3. To start, open the [Web Interface](http://localhost:5200).
