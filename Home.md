# Godel Wiki #
Welcome to the Godel Wiki! 

## Installation ##
Create a workspace for the Godel project
```
mkdir godel_ws
mkdir godel_ws/src
cd godel_ws/src
catkin_init_workspace && cd ..
catkin_make
```

Source the workspace
```
cd <path>/godel_ws
source devel/setup.bash
```
You'll need to do this on every individual terminal you use to communicate with Godel

Get the dependencies:

#### libsocket ####
In any folder you want (it does NOT have to be in the godel_ws):
```
git clone https://github.com/dermesser/libsocket.git
cd libsocket
cmake CMakeLists.txt
make
make install
```

#### libcurl ####
This one is available as a debian package:
```
sudo apt-get install libcurl4-openssl-dev
```
 
#### godel_openvoronoi ####
This package **DOES** need to be in the Godel ws:
```
cd <path>/godel_ws/src
git clone https://github.com/ros-industrial-consortium/godel_openvoronoi.git
sudo apt-get install libqd-dev
```

#### keyence_driver ####
This package **DOES** need to be in the Godel ws:
```
cd <path>/godel_ws/src
git clone https://github.com/ros-industrial/**TODO**
sudo apt-get install libqd-dev
```

#### abb_file_suite ####
This package **DOES** need to be in the Godel ws:
```
cd <path>/godel_ws/src
git clone https://github.com/Jmeyer1292/abb_file_suite.git
```

#### ROS Industrial Package ####
Clone the latest ROS-I core packages and the packages for hte robot you'll be using:
```
cd <path>/godel_ws/src
git clone https://github.com/ros-industrial/industrial_core.git
git clone https://github.com/ros-industrial/abb.git
```
Download the Motoman package, `https://github.com/ros-industrial/motoman.git` if that's what you need.

#### Kinect2 ####
To install follow the directions at: https://github.com/code-iai/iai_kinect2#install.

### July Demo Branch ###
In the godel ws:
```
cd <path>/godel_ws/src
git clone https://github.com/Jmeyer1292/godel.git
git checkout july_demo_gui
```

## Calibration ##
### Intrinsic Calibration of Camera ###
### Extrinsic Calibration of Camera to Robot ###

## Operation ##

## Best Practices ##