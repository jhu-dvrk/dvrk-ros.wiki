### About
ECM URDF file notes. 

### ECM

#### Launch 
```sh 
roslaunch dvrk_model ecm.launch
```

#### Links 
|   | Name           | Type     | Link Name            | Comments                              |
|---|----------------|----------|----------------------|---------------------------------------|
| 0 | Base (World)   | N/A      | top_panel            | N/A                                   |
| 1 | Outer Yaw      | Revolute | outer_yaw_link       | N/A                                   |
| 2 | Shoulder Pitch | Revolute | back_parallel_link   | N/A                                   |
| 3 | Elbow Pitch    | Revolute | bottom_parallel_link | N/A                                   |
| 4 | Platform       | Revolute | wrist_platform_link  | Not same as manual, moved up to wrist |

##### ECM displayed in Rviz
![ECM Rviz Example](/jhu-dvrk/dvrk-ros/wiki/imgs/ecm_urdf.png)

### Page Log  
| Date       | Author     | Comment          |
|------------|------------|------------------|
| 2014-10-09 | Zihan Chen | Initial Revision |