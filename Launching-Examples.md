The basic steps to test your algorithms are:
- Launch simulator
- Launch compulsory modules (motion planning and mapping)
- Launch task-dependent modules (Object detection, task planning, etc)
Note that the pose is given by gazebo directly.

## The common step to launch simulator:
```
cd PX4_Firmware
source ~/catkin_ws/devel/setup.bash   
source Tools/setup_gazebo.bash $(pwd) $(pwd)/build/px4_sitl_default
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)
export ROS_PACKAGE_PATH=$ROS_PACKAGE_PATH:$(pwd)/Tools/sitl_gazebo
```
We will refer the steps above as **step 0**.
## Use simulator without offboard
After finishing **step 0**:
```
roslaunch px4 imav_indoor_rich.launch 

cd control_scripts
python multirotor_communication_manual.py iris 0
python multirotor_keyboard_control.py iris 1 vel

```
Then you might control the UAV manually.
If you want to use 3d lidar, please replace line 15 with line 14 in launch file
## indoor demo with offboard
After finishing **step 0**:
```
roslaunch px4 imav_indoor_rich.launch 

cd control_scripts
python multirotor_communication.py iris 0


cd cpc_ws
roslaunch cpc_aux_mapping hitl_sim.launch
roslaunch cpc_motion_planning motion_nf1_sitl.launch

roslaunch mobile_cylinder multi_box.launch
```
Then use 2d navigation goal to set target

## task-motion with BT
After finishing **step 0**:
```
cd core_module/cpc_motion_planing
git checkout "emergency"


roslaunch px4 imav_indoor_rich.launch 

cd control_scripts
python multirotor_communication.py iris 0


cd cpc_ws
roslaunch cpc_aux_mapping hitl_sim.launch
roslaunch cpc_motion_planning motion_nf1_sitl.launch

cd Behavior_tree_ws
roslaunch behavior_tree_leaves guard_robot_behavior_tree.launch
```
The task is go to (2,10,2).
Note the target cannot be set in RVIZ  for now.

## Dummy detection with YOLO
After finishing **step 0**:
```
roslaunch px4 imav_indoor_yolo.launch

cd control_scripts
python multirotor_communication_manual.py typhoon_h480 0
python gimbal_control.py typhoon_h480 0
python multirotor_keyboard_control.py typhoon_h480 1 vel

cd darknet_ros_ws
roslaunch darknet_ros task1.launch

```
or
```
python multirotor_communicationl.py typhoon_h480 0
roslaunch cpc_aux_mapping hitl_sim.launch  vehicle:=typhoon_h480_0
roslaunch cpc_motion_planning motion_nf1_sitl.launch vehicle:=typhoon_h480_0
```
## multi-agent demo with offboard
Since the target is the same, agents will crash with each other.
A remedy is setting offsets in targets.

After finishing **step 0**:
```
roslaunch px4  multi_vehicle.launch

cd control_scripts
python multirotor_communication.py iris 0
python multirotor_communication.py iris 1
rosservice call /iris_0/engage
rosservice call /iris_1/engage

cd cpc_ws
roslaunch cpc_aux_mapping hitl_multi.launch
roslaunch cpc_motion_planning motion_hitl_multi.launch

```
## HITL mode

First, follow https://docs.px4.io/master/en/simulation/hitl.html and do a demo with RC.
After modifying sdf, turn off RC.

After finishing **step 0**:
```

roslaunch px4 imav_indoor_hitl.launch 

cd control_scripts
python multirotor_communication.py iris 0
rosservice call /iris_0/engage
```
You will see the UAV takes off. 
Then
```
cd PX4_Firmware
cp launch/mavros_hitl.launch ~/catkin_ws/src/mavros/launch/
cd ~/catkin_ws/
roslaunch mavros mavros_hitl.launch

cd cpc_ws
roslaunch cpc_aux_mapping hitl_sim.launch
roslaunch cpc_motion_planning motion_nf1_sitl.launch

roslaunch mobile_cylinder multi_box.launch
```
Then you can set target in rviz!

## cooperative 
you need to install gazebo_ros_link_attacher plugin following this:
```
mkdir -p gazebo_link_attacher_ws/src
cd gazebo_link_attacher_ws/src
catkin_init_workspace
git clone https://github.com/SwonGao/gazebo_ros_link_attacher.git
cd ..
catkin_make
```

Then, you 'd better copy the following lines into the ~/.bashrc file:
```
source ~/gazebo_link_attacher_ws/devel/setup.bash     #This should above the line "source px4..."
export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_ros_link_attacher/devel/lib
```
After finishing **step 0**:
```
export GAZEBO_PLUGIN_PATH=${GAZEBO_PLUGIN_PATH}:~/gazebo_ros_link_attacher/devel/lib

roslaunch px4 amu_cooperative_assembly.launch
```


Then:
cd ~/XTDrone/communication
python multirotor_communication_manual.py iris 0
python multirotor_communication_manual.py iris 1
python multirotor_communication_manual.py iris 2

cd ~/XTDrone/control
python multirotor_keyboard_control.py iris 3 vel

After taking off, you need to delete the shelfs:
rosservice call /gazebo/delete_model "model_name: 'shelfs'"

## IMAV outdoor
After finishing **step 0**:
```
roslaunch px4 imav_outdoor.launch 

cd apf_ws
roslaunch px4_controller px4_control.launch

cd cpc_ws
roslaunch cpc_aux_mapping hitl_sim.launch 
roslaunch cpc_motion_planning motion_nf1_sitl.launch

rosservice call /iris_0/engage
```
Then click on RVIZ to set targets.

If u want to try task:
```
cd NUC-CODE
roslaunch zbar_ros example.launch
cd ltl_ros_ws/
source devel/setup.bash
python src/P_MAS_TG/guo_thesis_algorithm/imav_outdoor_px4.py
```
## IMAV outdoor-2drone
After finishing **step 0**:
```
roslaunch px4 imav_outdoor_2drone.launch 

cd apf_ws
roslaunch px4_controller px4_control_2drone.launch

cd cpc_ws
roslaunch cpc_aux_mapping hitl_sim.launch 
roslaunch cpc_motion_planning motion_nf1_sitl.launch

rosservice call /iris_0/engage
rosservice call /iris_1/engage
```
Then click on RVIZ to set targets.

NOTE: the output pose is $(vehicle_name)/ground_truth/state
If u want to try task:
```
cd NUC-CODE
roslaunch zbar_ros zbar_2drone.launch
cd ltl_ros_ws/
source devel/setup.bash
python src/P_MAS_TG/guo_thesis_algorithm/imav_outdoor_px4.py
```
