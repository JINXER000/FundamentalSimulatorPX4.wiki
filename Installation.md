## System requirements: 
The system tested successfully on ubuntu 18.04, gazebo 9.10+. We recommend you use the same configuration.
## steps
We recommend you follow [XTDrone Document](https://www.yuque.com/xtdrone/manual_cn/basic_config_1.11) strictly to install dependencies. Run one demo before trying below. 
### Dependencies
```
sudo apt install ninja-build exiftool ninja-build protobuf-compiler libeigen3-dev genromfs xmlstarlet libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
pip2 install pandas jinja2 pyserial cerberus pyulog==0.7.0 numpy toml pyquaternion empy pyyaml 
pip3 install packaging numpy empy toml pyyaml jinja2 pyargparse
```
### Install ROS Melodic
Please follow the [official website](http://wiki.ros.org/melodic/Installation/Ubuntu).
Caution: Do not install desktop-full! Install desktop instead.
### Dependencies
```
sudo apt install ninja-build exiftool ninja-build protobuf-compiler libeigen3-dev genromfs xmlstarlet libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev
pip2 install pandas jinja2 pyserial cerberus pyulog==0.7.0 numpy toml pyquaternion empy pyyaml 
pip3 install packaging numpy empy toml pyyaml jinja2 pyargparse
```

### Gazebo 9
Gazebo includes Gazebo itself and ROS plugins, which need to be installed separately. You may have to uninstall the previous Gazebo.
```
sudo apt-get remove gazebo* 
sudo apt-get remove libgazebo*
sudo apt-get remove ros-melodic-gazebo* # replace melodic with kinetic or noetic
```
Then install gazebo:
```
sudo apt install ros-melodic-gazebo-*  # Melodic
```
Validate the installation:
```
roscore 
rosrun gazebo_ros gazebo
```
### Install Mavros
```
sudo apt install ros-melodic-mavros ros-melodic-mavros-extras       # for ros-melodic
wget https://raw.githubusercontent.com/mavlink/mavros/master/mavros/scripts/install_geographiclib_datasets.sh
sudo chmod a+x ./install_geographiclib_datasets.sh
sudo ./install_geographiclib_datasets.sh #This step needs to be installed for some time. Please wait patiently for Px4 configuration.
```

### PX4 configuration
Then you can download our repo:
```
git clone  https://gitee.com/jinxer000/fundamental_sys_xtdrone.git
```

```
git submodule update --init
cd ~/PX4_Firmware/Tools/sitl_gazebo
```


```
git submodule update --init --recursive
```


#### compilation     
Then compile two repos respectively.
For PX4_firmware, you can do
```
git tag -a v1.11.0 -m "init"
make px4_sitl_default gazebo
```

### Import customized models
```
  cp -r Tools/sitl_gazebo/models/*  ~/.gazebo/models/
  rm -r ~/.gazebo/models/stereo_camera/
  cp -r catkin_ws ~/
  cd ~/catkin_ws
  catkin_make
  ```
## Companion PC (PC)  configuration
- Download:
```
git clone https://jinxer000@bitbucket.org/microhiggs_uav/cpc_ws.git
```
If you don't have permission, please ask Shupeng to give you access.
- Compile and install
Make sure cpc_aux_mapping, cpc_motion_planning, cpc_reference_publisher,cpc_ws in imav branch.
You may set up the environment of CPC by following the [README](https://bitbucket.org/microhiggs_uav/cpc_ws/src/imav/README) in cpc_ws.

