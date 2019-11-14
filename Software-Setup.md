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

### ToDo
Instructions for running

References: 
1. http://ardupilot.org/dev/docs/building-setup-linux.html#building-setup-linux
2. http://ardupilot.org/dev/docs/sitl-simulator-software-in-the-loop.html
3. http://ardupilot.org/dev/docs/setting-up-sitl-on-linux.html#setting-up-sitl-on-linux
4. https://www.ardusub.com/developers/sitl.html

# QGroundControl
### ToDo

References:
1. https://docs.qgroundcontrol.com/en/getting_started/download_and_install.html
2. https://www.ardusub.com/hardware/components.html
3. https://github.com/ArduPilot/ardupilot/blob/master/BUILD.md

# Gazebo
### ToDo

References:
1. https://github.com/bluerobotics/freebuoyancy_gazebo#install
2. http://gazebosim.org/tutorials?tut=install_ubuntu