## basic requirements: 
ubuntu 18.04, gazebo 9.10+
## steps
First we recommand you follow https://www.yuque.com/xtdrone/manual_cn/basic_config_1.11 strictly!
 to install dependencies. Run one demo before trying below. 

Then you can download our repo:
```
git clone  https://gitee.com/jinxer000/fundamental_sys_xtdrone.git
```
If you are in mainland China, we recommend you to update the submodules to point to gitee:

 revise .gitmodules
```
[submodule "mavlink/include/mavlink/v2.0"]
	path = mavlink/include/mavlink/v2.0
	url = https://gitee.com/robin_shaun/c_library_v2.git
	branch = master
[submodule "src/drivers/uavcan/libuavcan"]
	path = src/drivers/uavcan/libuavcan
	url = https://gitee.com/robin_shaun/uavcan.git
	branch = px4
[submodule "Tools/jMAVSim"]
	path = Tools/jMAVSim
	url = https://gitee.com/robin_shaun/jMAVSim.git
	branch = master
[submodule "Tools/sitl_gazebo"]
	path = Tools/sitl_gazebo
	url = https://gitee.com/jinxer000/sitl_gazebo_hitl.git
	branch = hitl_dev
[submodule "src/lib/matrix"]
	path = src/lib/matrix
	url = https://gitee.com/robin_shaun/Matrix.git
	branch = master
[submodule "src/lib/ecl"]
	path = src/lib/ecl
	url = https://gitee.com/robin_shaun/ecl.git
	branch = master
[submodule "boards/atlflight/cmake_hexagon"]
	path = boards/atlflight/cmake_hexagon
	url = https://gitee.com/robin_shaun/cmake_hexagon.git
	branch = px4
[submodule "src/drivers/gps/devices"]
	path = src/drivers/gps/devices
	url = https://gitee.com/robin_shaun/GpsDrivers.git
	branch = master
[submodule "src/modules/micrortps_bridge/micro-CDR"]
	path = src/modules/micrortps_bridge/micro-CDR
	url = https://gitee.com/robin_shaun/micro-CDR.git
	branch = px4
[submodule "platforms/nuttx/NuttX/nuttx"]
	path = platforms/nuttx/NuttX/nuttx
	url = https://gitee.com/robin_shaun/NuttX.git
	branch = px4_firmware_nuttx-9.1.0+
[submodule "platforms/nuttx/NuttX/apps"]
	path = platforms/nuttx/NuttX/apps
	url = https://gitee.com/robin_shaun/NuttX-apps.git
	branch = px4_firmware_nuttx-9.1.0+
[submodule "platforms/qurt/dspal"]
	path = platforms/qurt/dspal
	url = https://gitee.com/robin_shaun/dspal.git
[submodule "Tools/flightgear_bridge"]
	path = Tools/flightgear_bridge
	url = https://gitee.com/robin_shaun/PX4-FlightGear-Bridge.git
	branch = master 
[submodule "Tools/jsbsim_bridge"]
	path = Tools/jsbsim_bridge
	url = https://gitee.com/robin_shaun/px4-jsbsim-bridge.git
[submodule "src/examples/gyro_fft/CMSIS_5"]
	path = src/examples/gyro_fft/CMSIS_5
	url = https://gitee.com/mirrors/CMSIS_5
```
run 
```
git submodule update --init
cd ~/PX4_Firmware/src/drivers/uavcan/libuavcan
```
revise .gitmodules
```
[submodule "dsdl"]
	path = dsdl
	url = https://gitee.com/robin_shaun/dsdl
	branch = legacy-v0
[submodule "libuavcan/dsdl_compiler/pyuavcan"]
	path = libuavcan/dsdl_compiler/pyuavcan
	url = https://gitee.com/robin_shaun/pyuavcan
[submodule "libuavcan_drivers/kinetis"]
	path = libuavcan_drivers/kinetis
	url = https://gitee.com/robin_shaun/libuavcan_kinetis.git
```
```
git submodule update --init
cd ~/PX4_Firmware/Tools/jMAVSim
```
revise .gitmodules
```
[submodule "jMAVlib"]
	path = jMAVlib
	url = https://gitee.com/robin_shaun/jMAVlib
	branch = master
```
```
git submodule update --init
cd ~/PX4_Firmware/Tools/sitl_gazebo
```
```
git submodule update --init
cd ~/PX4_Firmware/Tools/sitl_gazebo
```

```
git submodule update --init --recursive
```
One additional step: 
```
  cp -r Tools/sitl_gazebo/models/*  ~/.gazebo/models/
  rm -r ~/.gazebo/models/stereo_camera/
  cp -r catkin_ws ~/
  cd ~/catkin_ws
  catkin_make
  ```
## Companion PC (PC)  configuration
- how to get code?
1. ask Shupeng for permission to bitbucket
2. Download from google drivers

Make sure cpc_aux_mapping, cpc_motion_planning, cpc_reference_publisher,cpc_ws in imav branch.
You may set up the environment of CPC by following the readme in cpc_ws.

## compilation     
Then compile two repos respectively.
For PX4_firmware, you can do
```
git tag -a v1.11.0 -m "init"
make px4_sitl_default gazebo
```