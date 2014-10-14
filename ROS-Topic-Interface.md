## About
This page documents ROS topics used in the repository 

## MTM 

**MTM Component**  

|   | Name                 | Topic                              | Publisher/Subscriber |
|---|----------------------|------------------------------------|----------------------|
| 1 | GetPositionCartesian | /dvrk_mtm/cartesian_pose_current   | Publisher            |
| 2 | GetGripperPosition   | /dvrk_mtm/gripper_position_current | Publisher            |
| 3 | GripperPinchEvent    | /dvrk_mtm/gripper_pinch_event      | Publisher            |
| 4 | SetRobotControlState | /dvrk_mtm/set_robot_state          | Subscriber           |
| 5 | SetPositionCartesian | /dvrk_mtm/set_position_cartesian   | Subscriber           |


**PID Component**  

|   | Name             | Topic                            | Publisher/Subscriber |
|---|------------------|----------------------------------|----------------------|
| 1 | GetPositionJoint | /dvrk_mtm/joint_position_current | Publisher            |
| 2 | GetEffortJoint   | /dvrk_mtm/joint_effort_current   | Publisher            |
| 3 | SetPositionJoint | /dvrk_mtm/set_position_joint     | Subscriber           |
| 4 | SetTorqueJoint   | /dvrk_mtm/set_joint_effort       | Subscriber           |


## PSM

**MTM Component**  

|   | Name                 | Topic                              | Publisher/Subscriber |
|---|----------------------|------------------------------------|----------------------|
| 1 | GetPositionCartesian | /dvrk_psm/cartesian_pose_current   | Publisher            |
| 2 | SetOpenAngle         | /dvrk_psm/set_open_angle           | Subscriber           |
| 3 | SetRobotControlState | /dvrk_psm/set_robot_state          | Subscriber           |
| 4 | SetPositionCartesian | /dvrk_psm/set_position_cartesian   | Subscriber           |

NOTE: Open Angle is available as joint[6] (0 index)

**PID Component**  

|   | Name             | Topic                            | Publisher/Subscriber |
|---|------------------|----------------------------------|----------------------|
| 1 | GetPositionJoint | /dvrk_psm/joint_position_current | Publisher            |
| 2 | GetEffortJoint   | /dvrk_psm/joint_effort_current   | Publisher            |
| 3 | SetPositionJoint | /dvrk_psm/set_position_joint     | Subscriber           |
| 4 | SetTorqueJoint   | /dvrk_psm/set_joint_effort       | Subscriber           |


## ECM

**ECM Component**

|   | Name                 | Topic                            | Publisher/Subscriber |
|---|----------------------|----------------------------------|----------------------|
| 1 | GetPositionCartesian | /dvrk_ecm/cartesian_pose_current | Publisher            |
| 2 | SetRobotControlState | /dvrk_ecm/set_robot_state        | Publisher            |
| 3 | SetPositionCartesian | /dvrk_ecm/set_position_cartesian | Subscriber           |
| 4 | ManipClutchBtn       | /dvrk_ecm/manip_clutch           | Publisher (Event)    |
| 5 | SUJClutchBtn         | /dvrk_ecm/suj_clutch             | Publisher (Event)    |

**PID Component**  

|   | Name             | Topic                            | Publisher/Subscriber |
|---|------------------|----------------------------------|----------------------|
| 1 | GetPositionJoint | /dvrk_ecm/joint_position_current | Publisher            |
| 2 | GetEffortJoint   | /dvrk_ecm/joint_effort_current   | Publisher            |
| 3 | SetPositionJoint | /dvrk_ecm/set_position_joint     | Subscriber           |
| 4 | SetTorqueJoint   | /dvrk_ecm/set_joint_effort       | Subscriber           |

## Foot Pedal 

|   | Pedal  | Topic                    | Type           |
|---|--------|--------------------------|----------------|
| 1 | Clutch | /dvrk_footpedal/clutch   | std_msgs::Bool |
| 2 | Camera | /dvrk_footpedal/camera   | std_msgs::Bool |
| 3 | Cam+   | /dvrk_footpedal/camplus  | std_msgs::Bool |
| 4 | Cam-   | /dvrk_footpedal/camminus | std_msgs::Bool |
| 5 | Coag   | /dvrk_footpedal/coag     | std_msgs::Bool |



