### Prerequisites

* Docker with sudo permissions on both computers (the desktop computer and the B1 onboard computer, the one with the `IP=192.168.123.220`).
* The desktop computer must be connected to the B1 WiFi network (unitree-b1-5g-xx)


### 1. Clone this repository

```shell
cd ~/Downloads
git clone https://github.com/Adorno-Lab/rap2025_wholebodycontrol
cd rap2025_wholebodycontrol
```

### 2. Build the Docker image

> [!IMPORTANT]
> The argument of the following command sets the ROS_DOMAIN_ID


```shell
sh build_sas_rd_unitree_b1z1_docker.sh 77
```

### 3. Save the Docker image

```shell
 docker save -o sas_robot_driver_unitree_b1z1.tar.gz sas_robot_driver_unitree_b1z1:latest
```

### 4. Send the image to the B1 onboard computer

```shell
scp -r sas_robot_driver_unitree_b1z1.tar.gz unitree@192.168.123.220:/home/unitree/
```

### 5. Enter the B1 computer

```shell
ssh unitree@192.168.123.220
```
### 6. Set the Docker image

Load the Docker image
```shell
docker load --input sas_robot_driver_unitree_b1z1.tar.gz
```

### 7. Create an ALIAS to start the Docker container

```
touch start_sas_robot_driver_unitree_b1z1.sh
vim start_sas_robot_driver_unitree_b1z1.sh
```
Put the following lines in the `start_sas_robot_driver_unitree_b1z1.sh` file. To do so, first enable the INSERT mode (type `i`). Paste the lines. Type `esc` and type `:qw`.
```
#!/bin/bash
docker run -it --name="sas_robot_driver_unitree_b1z1" --rm --privileged --network=host sas_robot_driver_unitree_b1z1 /bin/bash
```

### 8. Run the container and build the ROS2 packages

```shell
sh start_sas_robot_driver_unitree_b1z1.sh
```

```shell
buildros2
```

### 9. Commit the modifications

On another terminal, 
```shell
ssh unitree@192.168.123.220
```
Commit the changes
```shell
docker commit sas_robot_driver_unitree_b1z1 sas_robot_driver_unitree_b1z1:latest
```

By typing docker images, you can check the names of the images

```shell
nitree@unitree:~$ docker images
REPOSITORY                      TAG                         IMAGE ID       CREATED         SIZE
sas_robot_driver_unitree_b1z1   compiled                    688aed72c691   4 seconds ago   4.91GB
sas_robot_driver_unitree_b1z1   latest                      a815f2f0916e   9 hours ago     4.71GB
```
