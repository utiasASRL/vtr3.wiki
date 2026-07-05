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

Note that the video uses an older version of the UI. We will try to update it shortly. 

### Prerequisites
It is assumed that VT&R is [Installed](../Installation.md).
Follow the [Docker Instructions](../Running-VTR3-from-a-Docker-Container)
Download `utias_2023_lidar` and unzip into `$VTRDATA` from [this link.](https://drive.google.com/drive/u/1/folders/1Ek_Y31UtWC6NlaWKkqKVZvhzR8U9bLyk)

### Lidar Teach & Repeat

Launching VT&amp;R3 to use LiDAR point clouds as input:
The static transform between the lidar and the robot is required to lidar teach and repeat to start. 
Playing either bag during setup will publish the required TF. 
  ```bash
  # replay the first ros2 bag
  source /opt/ros/humble/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_teach
  ```
* Start V&amp;R3

```bash
# launch command
tmuxp load ${VTRSRC}/launch/offline_ouster_warthog.launch.yaml
```
Open the UI in browser at [localhost:5200](http://localhost:5200)

The startup page requires you to type in a new filename, after the `/home/$USER/ASRL/vtr3/temp/` text that will be prepopulated. 
Once you have created pose graphs, a list of files will appear on that page.

Once you are at the home screen, restart the teach bag and then use the use to "Add Goal", "Teach", and then "Begin Goals".

  ```bash
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_teach
  ```

The data should form a loop. You can merge to the start of the path if you wish.

Following the video tutorial, move the robot to the start of the path and then add goals, specifying waypoints along the loop.

After beginning goals, run
  ```bash
  # replay the second ros2 bag
  source ${VTRSRC}/main/install/setup.bash
  ros2 bag play ${VTRDATA}/utias_2023_lidar/utias_2023_lidar_repeat
  ```
- Terminate VT&amp;R3 (`Ctrl-C` once in terminal)
