<!--
## (TODO: Sherry, Yuchen) Sensor

Stereo camera

Any stereo camera that publishes left and righ recitified images shold be compatible with the Teach and Repeat framework.
The main changes that you will need to make on your fork of the repository sohld be limited to the configuration file.

Copy the file config/Bumblebee_Default.yaml
Change
`left_camera_topic` and `right_camera_topic` to match your sensor hardware.

Additionally, you may wish to rename the `camera_frame`.



## (TODO: Yuchen, Jordy) Robot

- how to use xacro to specify frames: sensor frame, control frame, etc
-->

## LiDAR
Any LiDAR sensor that generates `sensor_msgs/msg/PointCloud2` should be compatible with the system.
So far, we have used Velodyne HDL-64, VLP-32, and AlphaPrime as well as Ouster OS1, and Waymo Honeycomb.

Depending on what fields are stored in the point cloud, you may need to create a conversion module.
Ultimately all of X, Y, Z, time, and spherical coordinates rho, theta, phi must be present for the algorithm to function.
If per point timings are unavailable you can estimate them based on your LiDAR's scan pattern or you cannot use continuous time estimation.

The lidar frame and topic should be set in a custom config file. (Copy config/honeycomb_default.yaml to start)


