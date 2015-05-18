dvrk-ros release note
=============
### Version 1.0.1 (minor)
* revert footpedal topic names to old version 

### Version 0.3 (Beta)
* dvrk_full_ros
   * added test_dvrk_full.launch 
   * fixed json file config file load path issue (can not find config file when using roslaunch)
   * added -t option to turn on cisst teleop component 

### Version 0.2
* dvrk_joint_publisher
   * Changed dvrk_joint_publisher to take robot prefix e.g. left_
   * Now subscribe and publish topic use relative topic name
