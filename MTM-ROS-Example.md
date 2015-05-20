Launch one MTM arm and control from ROS.

### Launch
```sh
# NOTE
# make sure you select correct IO and PID config file 
# in test_dvrk_mtm.launch 
roslaunch dvrk_robot test_dvrk_mtm.launch 
```

### Home Robot
```sh
# Other supported states (see mtsIntuitiveResearchKitMTM::SetRobotControlState):
#  - Home/Gravity/Clutch
rostopic pub /dvrk_mtm/set_robot_state std_msgs/String Home -1
```

### Read Robot 
```sh
rostopic echo /dvrk_mtm/cartesian_pose_current
```