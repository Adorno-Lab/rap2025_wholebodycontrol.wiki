
Prerequisites:
 - Set the connection with the Windows computer, which runs the Vicon system.
 - Connect your computer to the B1 WiFi network (unitree-b1-5g-xx)
 - Run the drivers on the onboard B1Z1 setup. (check [here](https://github.com/Adorno-Lab/rap2025_wholebodycontrol/wiki/Prepare-the-sas-drivers-on-the-B1-computer)) 

### Teleoperation:

```shell
cd ~/git/rap2025_wholebodycontrol/docker/demo_b1z1/
xhost +local:root
docker compose up --build
```