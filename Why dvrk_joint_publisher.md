
### Why 
So you must be wondering what the heck is the **dvrk_joint_publisher** package 
and why do we need it. The ONLY reason for these nodes is to populate **name** field 
in _sensor_msgs::JointState_, which is expected by _joint_state_publisher_ node.

### Node API
**Published Topics**
* _joint_states_robot_ (sensor_msgs::JointState)
* NOTE: 
  * The topic is for joint_state_publisher 
  * You need to set rosparam _source_list _ correctly for joint_state_publisher
  * See joint_state_publisher [wiki](http://wiki.ros.org/joint_state_publisher) 

**Subscribed Topics**   
* _joint_position_current_ (sensor_msgs::JointState)
* _joint_velocity_current_ (snesor_msgs::JointState)
* NOTE: 
  * These topics come from real robot using cisst_ros_bridge

### Usage
See README.md in _dvrk_joint_publisher_ package:   
https://github.com/jhu-dvrk/dvrk-ros/tree/master/dvrk_joint_publisher


### Reference
* http://wiki.ros.org/joint_state_publisher
* http://docs.ros.org/api/sensor_msgs/html/msg/JointState.html

Date: 2014-09-06   
Author: Zihan Chen  