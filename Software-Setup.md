# Software in the Loop Simulator (SITL) 

## Setup on Ubuntu
Ensure software is up to date and git is installed.

```
git clone https://github.com/ArduPilot/ardupilot
cd ardupilot
git submodule update --init --recursive
```

Then run the included script that will install the required packages.
```
Tools/environment_install/install-prereqs-ubuntu.sh -y
```
And reload the path to make the changes permanent [1].
```
. ~/.profile
```

SITL is now installed. To simulate properly, ensure QGroundControl is installed next.

## Running SITL
First ensure that QGroundControl is running.
To run ArduSub SITL, first enter the ArduSub directory:
```
cd ardupilot/ArduSub
```
If running the simulation for the first time:
```
sim_vehicle.py -w
```
The above ensures that the simulation is compiled correctly. Once the default parameters are loaded, use Ctrl-C to exit [1].

Now run the simulation with the following command to start with a position in the water [2]:
```
sim_vehicle.py -L RATBeach --out=udp:0.0.0.0:14550 --map --console
```
Once the simulation is running, QGroundControl should detect the simulation and connect automatically.  The map can be navigated by the submarine and using a controller.  See Gazebo setup next.

References: 
1. http://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html#setting-up-sitl-on-linux
2. https://www.ardusub.com/developers/sitl.html
3. http://ardupilot.org/dev/docs/building-setup-linux.html#building-setup-linux
4. http://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html

# QGroundControl
It is recommended to disable the serial modem manager on Ubuntu before using QGroundControl as it can interfere with the serial communication. To do this:
```
sudo usermod -a -G dialout $USER
sudo apt-get remove modemmanager -y
sudo apt install gstreamer1.0-plugins-bad gstreamer1.0-libav -y
```
It's recommended to restart to ensure the above changes take effect.

Now download the QGroundControl Image at [QGroundControl.AppImage](https://s3-us-west-2.amazonaws.com/qgroundcontrol/latest/QGroundControl.AppImage)

Now give the image executable permissions
```
chmod +x ./QGroundControl.AppImage
```
And to run the program [1]
```
./QGroundControl.AppImage
```

### ToDo
Instructions for running

References:
1. https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html
2. https://www.ardusub.com/hardware/components.html
3. https://github.com/ArduPilot/ardupilot/blob/master/BUILD.md

# Gazebo
### ToDo

References:
1. https://github.com/bluerobotics/freebuoyancy_gazebo#install
2. http://gazebosim.org/tutorials?tut=install_ubuntu