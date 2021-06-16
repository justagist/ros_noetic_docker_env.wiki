Welcome to the ros_noetic_docker_env wiki!

# Setting up docker

## Docker 

0. If your network is behind a proxy, make sure the instructions [here](https://gist.github.com/justagist/7b544626136537774961c5c5f563d18d) are followed for proper installation.

1. Install Docker CE (v >= 19.0), see [installation instructions](https://docs.docker.com/engine/installation/).

  * Also perform the [post installation instructions](https://docs.docker.com/engine/installation/linux/linux-postinstall/), so that docker can be run without requiring root privileges by a non-root user. (this is optional but recommended, otherwise scripts will have to be run as root)

2. (optional, but recommended) If you have an NVidia GPU and want to use GPU acceleration/CUDA in docker (required mainly for tensorflow and for boosting some visualisers), follow the instructions below; otherwise, don't. 

### NVidia Docker Setup

**You need to have nvidia graphics card (I haven't tested if this works without it, but you can try steps 2 and 3 and see if it works!). Skip this section if you don't.**

1) Install nvidia driver (>= nvidia-418)

  * Recommended method:

  ```
  sudo add-apt-repository ppa:graphics-drivers/ppa
  sudo apt update
  
  ```

  Then, on Ubuntu from the menu / Dash, open "Software and Updates", and in the tab "Additional Drivers", select the driver you want to use (eg. latest stable version available), and "Apply changes". Wait until the driver is downloaded and installed, and reboot.

2) Install [nvidia container toolkit](https://github.com/NVIDIA/nvidia-docker):

```
# Add the package repositories
distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list

sudo apt-get update && sudo apt-get install -y nvidia-container-toolkit
sudo systemctl restart docker
 ```

3) Install [nvidia-docker2](https://github.com/nvidia/nvidia-docker/wiki/Installation-(version-2.0)):

 ```
sudo apt-get install nvidia-docker2
sudo pkill -SIGHUP dockerd

 ```

Test if nvidia-docker was installed correctly: `docker run --runtime=nvidia --rm nvidia/cuda nvidia-smi`