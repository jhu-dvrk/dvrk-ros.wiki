## About 
This is documentation for dvrk_model 

## Usage 

Now let's visualize a MTMR in Rviz   
```sh
roslaunch dvrk_model mtm_right_rviz.launch
```
Now Rviz should show up with a MTMR robot. At the same, a python GUI with 
slider bar should show up. You can move the robot using the GUI. 

**All available launch files**  
```
# MTMR 
roslaunch dvrk_model mtm_right_rviz.launch

# MTML
roslaunch dvrk_model mtm_left_rviz.launch

# MTMR + PSM1

# Full system 

```

## For Developer 
#### File organization
* CAD: cad design files (SolidWorks)
* meshes: Collada (dae) and stl files 
* model: for model file descriptions see [Readme](https://github.com/jhu-dvrk/dvrk-ros/tree/master/dvrk_model/model)

## Reference
* TODO: add ROS robot visualization pipeline link 