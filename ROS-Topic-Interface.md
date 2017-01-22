## About

This page documents ROS topics used in the repository.  To make sure the ROS bridges have a standardized set of topics, use the status functions provided in `#include <dvrk_utilities/dvrk_add_topics_functions.h>`.  Latest sets of topics are defined in [`dvrk_add_topics_functions.cpp`](https://github.com/jhu-dvrk/dvrk-ros/blob/master/dvrk_robot/src/dvrk_add_topics_functions.cpp).

## All arms

The actual ROS namespace may vary (e.g. MTMR, PSM2, ECM, ...).

| SAW command    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| GetPositionJoint     | /\<dvrk_arm\>/position_joint_current | Publisher            | cisst_msgs::vctDoubleVec |
| GetPositionJointDesired | /\<dvrk_arm\>/position_joint_desired | Publisher         | cisst_msgs::vctDoubleVec |
| GetPositionCartesian     | /\<dvrk_arm\>/position_cartesian_current | Publisher    | geometry_msgs::PoseStamped (>=1.4) |
| GetPositionCartesianDesired | /\<dvrk_arm\>/position_cartesian_desired | Publisher | geometry_msgs::PoseStamped (>=1.4) |
| SetRobotControlState | /\<dvrk_arm\>/set_robot_state | Subscriber | std_msgs::String | 
| SetPositionJoint | /\<dvrk_arm\>/set_position_joint | Subscriber | cisst_msgs::vctDoubleVec |
| SetPositionGoalJoint | /\<dvrk_arm\>/set_position_goal_joint | Subscriber | cisst_msgs::vctDoubleVec |
| SetPositionCartesian | /\<dvrk_arm\>/set_position_cartesian | Subscriber | geometry_msgs::Pose |
| SetPositionGoalCartesian | /\<dvrk_arm\>/set_position_goal_cartesian | Subscriber | geometry_msgs::Pose |

| SAW event    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| Error | /\<dvrk_arm\>/error | Publisher | std_msgs::String |
| Warning | /\<dvrk_arm\>/warning | Publisher | std_msgs::String |
| Status | /\<dvrk_arm\>/status | Publisher | std_msgs::String |
| RobotState | /\<dvrk_arm\>/robot_state | Publisher | std_msgs::String |
| GoalReached | /\<dvrk_arm\>/goal_reached | Publisher | std::msgs::Bool |

## MTM specific

| SAW command    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| GetGripperPosition   | /\<dvrk_mtm\>/gripper_position_current | Publisher | std_msgs::Float32 |

| SAW event    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| GripperPinchEvent | /\<dvrk_mtm\>/gripper_pinch_event | Publisher | std_msgs::Empty |
| GripperClosedEvent | /\<dvrk_mtm\>/gripper_closed_event | Publisher | std_msgs::Bool |

## PSM specific

| SAW command    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| SetJawPosition   | /\<dvrk_psm\>/set_jaw_position | Subscriber | std_msgs::Float32 |

| SAW event    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| ManipClutch | /\<dvrk_psm\>/manip_clutch | Publisher | std_msgs::Bool |
| SUJClutch | /\<dvrk_psm\>/suj_clutch | Publisher | std_msgs::Bool |

## ECM specific

| SAW event    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| ManipClutch | /\<dvrk_ecm\>/manip_clutch | Publisher | std_msgs::Bool |
| SUJClutch | /\<dvrk_ecm\>/suj_clutch | Publisher | std_msgs::Bool |
## Foot Pedal 

| SAW event    | ROS topic                          | Type | Payload |
|----------------------|------------------------------------|----------------------|----|
| Clutch | /\<dvrk_footpedal\>/clutch   | Publisher | std_msgs::Bool |
| Camera | /\<dvrk_footpedal\>/camera   | Publisher | std_msgs::Bool |
| Cam+   | /\<dvrk_footpedal\>/camplus  | Publisher | std_msgs::Bool |
| Cam-   | /\<dvrk_footpedal\>/camminus | Publisher | std_msgs::Bool |
| Coag   | /\<dvrk_footpedal\>/coag         | Publisher | std_msgs::Bool |


