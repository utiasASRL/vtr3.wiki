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
Please note that this video was created before changes to the GUI. Functionally, the steps remain similar but the look and feel of the UI has changed somewhat.
We will try to create a new video.

We also have some supplementary tutorials specific for the offline versions of [LiDAR Point-Cloud-Based T&amp;R](https://drive.google.com/file/d/1JoUQFCaGD6I0egE4CGTMnAJjPPh4XN6I/view?usp=sharing).
Please note the offline data was recorded manually and as such the path tracking may not function correctly.


### Offline Mode

When using the [VTR3 Sample Datasets](https://github.com/utiasASRL/vtr3/wiki/VTR3-Sample-Datasets), VT&amp;R3 can be run in offline mode without connecting to any sensor or robot.

#### Prerequisites
We use [tmux](https://github.com/tmux/tmux/wiki) and [tmuxp](https://github.com/tmux-python/tmuxp) to launch and run VT&amp;R3. They are useful tools that allow multiple terminal sessions to be launched and accessed simultaneously in a single window.

In addition, you must first:

- Install VT&amp;R3+UI inside `main` folder, including all its dependencies.
- Download the `utias_2023_lidar` dataset from [here](https://drive.google.com/drive/folders/1Ek_Y31UtWC6NlaWKkqKVZvhzR8U9bLyk?usp=drive_link) into `${VTRDATA}`.

#### LiDAR Point-Cloud-Based T&R

As VTR&amp;R3 will listen for the transform between the lidar and the base link on startup, play the teach rosbag before running. This will publish the required static transform.
  ```bash
  # replay the first ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_teach
  ```
In a different terminal, launch VT&amp;R3 to use LiDAR point clouds as input:
  ```bash
  # launch command
  tmuxp load ${VTRSRC}/main/launch/offline_ouster_warthog.launch.yaml
  ```

At this time, navigate to [localhost:5200](https://localhost:5200) in a web browser.
The GUI will ask you to select or create a new pose graph. The path of `$VTRTEMP` will be auto-filled in. Add a unique filename for the new pose graph. For example, if your user is `asrl`, `$VTRTEMP` will be located at `/home/asrl/vtr3/temp` add `sample_lidar` to the text field and click `Launch VT&R3`

At this time, restart the rosbag for teaching:
  ```bash
  # replay the first ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_teach
  ```
Select goals, Teach, and then `Begin Goals`. If data is being processed, you will see many log messages in the VT&R3 window and a red arrow will appear in the GUI.

Data playback for repeating a path:
- Run these lines in a separate terminal after teaching a path, entering repeat mode, and specifying repeat waypoints.
  ```bash
  # replay the second ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_repeat
  ```
  
- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)