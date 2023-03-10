## Running VTR3 Offline

A comprehensive [video tutorial](https://www.youtube.com/watch?v=qM8b89Jftv4) was created to get new users familiar with the User Interface as well as explore the features available for VT&amp;R3. We recommend viewing this video before attempting to run any version of VT&amp;R3. This demo will show you how to:

- Initialize the user interface
- Enter teach mode and manually drive a new path
- Perform loop closures
- Align the pose graph with the satellite imagery
- Teach additional branches to a graph
- Repeat along a path to user defined waypoints
- Utilize multi-experience localization
- Load and initialize pose graphs from previous driving sessions

We also have some supplementary tutorials specific for the offline versions of [Stereo SURF-Feature-Based T&amp;R](https://drive.google.com/file/d/16LJa9N57bTkDeEL90D7CliiDgkvBFi1C/view?usp=sharing) and [LiDAR Point-Cloud-Based T&amp;R](https://drive.google.com/file/d/1JoUQFCaGD6I0egE4CGTMnAJjPPh4XN6I/view?usp=sharing).
Please note the offline data was recorded manually and as such the path tracking may not function correctly.

### Prerequisites

We use [tmux](https://github.com/tmux/tmux/wiki) and [tmuxp](https://github.com/tmux-python/tmuxp) to launch and run VT&amp;R3. They are useful tools that allow multiple terminal sessions to be launched and accessed simultaneously in a single window.

In addition, you must first:

- Install VT&amp;R3+UI inside `main` folder including all its dependencies
- Download the `utias_20210921_ros2bag` dataset from [here](https://drive.google.com/drive/folders/1mPgBBOGbbJ6zS2oaua_9PlK7r7nP_N1I?usp=sharing) into `${VTRDATA}`.

ASRL Lab Use Only:
See the internal page for details on installing on the Grizzly.

### Lidar Teach & Repeat

Launching VT&amp;R3 to use LiDAR point-clouds as input:

```bash
# launch command
tmuxp load ${VTRSRC}/launch/offline_honeycomb_grizzly.launch.yaml
```
Open the UI in browser at [localhost:5200](http://localhost:5200)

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
