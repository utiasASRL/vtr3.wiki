## Sensor & Robot

We try to design our navigation algorithms to be generalizable to a wide variety of robots and sensors. Have a look at our VT&amp;R3 papers for what sensors and robots we have used. This guide focuses on installing the **VT&amp;R3 navigation system**, which communicates with sensors and robots via ROS2 interfaces. You are responsible for setting up your own sensors and robots.

## Directory Structure

The following environment variables and their respective directories are assumed to be present. Feel free to change them to your own preference.
These should be appended to the end of `~/.bashrc`

```bash
export VTRROOT=~/ASRL/vtr3         # (INTERNAL default) root directory
export VTRSRC=${VTRROOT}/src       # source code (this repo)
export VTRDATA=${VTRROOT}/data     # datasets
export VTRTEMP=${VTRROOT}/temp     # default output directory
export VTRMODELS=${VTRROOT}/models # .pt models for TorchScript
```

Make sure these directories exist.

```bash
mkdir -p ${VTRSRC} ${VTRDATA} ${VTRTEMP} ${VTRMODELS}
```

Clone this repository **and its submodules** into `VTRSRC`:

```bash
git clone --recurse-submodules  git@github.com:utiasASRL/vtr3.git ${VTRSRC}
```

## System Dependencies

We use Docker to manage packages and create the vtr3 development environment. 
By default, you should use the prebuilt image available on Dockerhub.
If you need to use the vision pipeline or run TorchScript models on the GPU, use the GPU version:
```bash
docker pull utiasasrl/vtr3:latest
```
If you are running only the lidar or radar pipelines, you can use the smaller CPU image.
```bash
docker pull utiasasrl/vtr3:cpu-latest
```

These images are updated automatically whenever any changes to the associated Dockerfiles are pushed to `main`.


You can then run the GPU Docker image using the following command:

```bash
docker run -it --name vtr3 \
  --privileged \
  --network=host \
  --ipc=host \
  --gpus=all \
  -e USER_ID=$(id -u) \
  -e GROUP_ID=$(id -g) \
  -e USER_NAME=$(id -un) \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix \
  -v ${VTRROOT}:${VTRROOT}:rw \
  -v /dev:/dev \
  utiasasrl/vtr3:latest
```
If you have want to use the CPU dockerfile, remove `--gpus=all` and change `utiasasrl/vtr3:latest` to `utiasasrl/vtr3:cpu-latest`.
The run command will set the username and permissions to match your user. This will make it easier to run.

Note that if you wish to attach another terminal to the same container, you will need to explicitly request the entrypoint.
`docker exec -it vtr3 entrypoint.sh bash`

## Building VT&amp;R3

Inside Docker container:

```bash
# source the ROS2 workspace
source /opt/ros/humble/setup.bash

# install node dependencies
npm --prefix ${VTRUI} install ${VTRUI}

# build and install all VTR3 packages
cd ${VTRSRC}/main
colcon build --symlink-install

#If you have < 64 GB of RAM, it is recommended to limit the number of threads CMake uses to reduce RAM. 
MAKEFLAGS="-j2" colcon build --symlink-install

#If you only want one pipeline, use the env variable
VTR_PIPELINE=LIDAR colcon build --symlink-install

```

## Building Dockerfiles Locally

You should not need to build Dockerfiles yourself unless you are modifying them.

This [Dockerfile](https://github.com/utiasASRL/vtr3/blob/main/Dockerfile) can be used as a reference for installing the system dependencies. The easy way is to create a Docker image from this Dockerfile and then install VT&amp;R3 in a container. Note that you must change the [environment variables](https://github.com/utiasASRL/vtr3/blob/main/Dockerfile#L27-L30) in the Dockerfile to match your own setup above.

The cuda version should be based on your machine. 
For newer nvidia drivers, you can run `nvidia-smi --query-gpu=compute_cap --format=csv,noheader` to query your GPU's capability.
For older nvidia drivers, look up your GPU  in [this link](https://developer.nvidia.com/cuda-gpus) to find the capability. Use the value **without** the dot. (e.g. "7.5" -> "75")
You can build the Docker image using the following example command, replacing the 86 with your value as determined using the methods above:

```bash
cd ${VTRSRC}
docker build -t vtr3 \
  --build-arg USERID=$(id -u) \
  --build-arg GROUPID=$(id -g) \
  --build-arg USERNAME=$(whoami) \
  --build-arg HOMEDIR=${HOME} \
  --build-arg CUDA_ARCH="86" .
```
