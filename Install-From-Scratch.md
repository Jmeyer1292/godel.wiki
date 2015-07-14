1. Do a full install of ROS Indigo: http://wiki.ros.org/indigo/Installation/Ubuntu

2. Create a godel workspace
   ```
mkdir ros
mkdir ros/godel_ws
mkdir ros/godel_ws/src
cd ros/godel_ws/src
catkin_init_workspace
cd ..
catkin_make
```

3. In your home directory, create a directory for local, non ROS libraries:
   ```
cd ~
mkdir locallibs
cd locallibs
```

4. Install libsocket into this directory:
   ```
git clone https://github.com/dermesser/libsocket.git
cd libsocket
mkdir build && cd build
cmake ..
make
sudo make install
```