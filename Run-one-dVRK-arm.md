## Prerequisite: 
Compile ```cisst-saw``` and ```dvrk-ros```

### Run one arm 

```sh
# replace /path/to/config to the path that you store your config files
roslaunch dvrk_robot dvrk_arm_rviz.launch arm:=ECM config:=/path/to/config/console-ECM_KIN_SIMULATED.json
```