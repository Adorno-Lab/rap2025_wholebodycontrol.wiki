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
unitree@unitree:~$ docker images
REPOSITORY                      TAG                         IMAGE ID       CREATED         SIZE
sas_robot_driver_unitree_b1z1   latest                      1f1b308b4822   4 seconds ago   4.91GB
```

### 10. Launch the drivers

```shell
launch_ROS2_drivers
```

### 11. Check the ROS2 topics in your desktop computer

```shell
clerice@clerice:~$ ros2 topic list
/parameter_events
/rosout
/sas_b1/sas_B1/get/FL_joint_states
/sas_b1/sas_B1/get/FR_joint_states
/sas_b1/sas_B1/get/IMU_state
/sas_b1/sas_B1/get/RL_joint_states
/sas_b1/sas_B1/get/RR_joint_states
/sas_b1/sas_B1/get/battery_state
/sas_b1/sas_B1/get/pose_state
/sas_b1/sas_B1/set/holonomic_target_velocities
/sas_z1/z1_1/get/home_states
/sas_z1/z1_1/get/joint_positions_max
/sas_z1/z1_1/get/joint_positions_min
/sas_z1/z1_1/get/joint_states
/sas_z1/z1_1/set/clear_positions
/sas_z1/z1_1/set/homing_signal
/sas_z1/z1_1/set/target_joint_forces
/sas_z1/z1_1/set/target_joint_positions
/sas_z1/z1_1/set/target_joint_velocities
```
