# Install 
* Download & build cisst.
  * NOTE: you should already have this, if not please see
  * https://github.com/jhu-dvrk/sawIntuitiveResearchKit/wiki/Build

* Download & compile cisst-ros

```sh
# cd to catkin ws src dir
cd /PATH/TO/CATKIN_WS/src
# clone repo
git clone http://github.com/jhu-cisst/cisst-ros.git

# build 
cd ..
catkin_make
```
* download & compile dvrk-ros

```sh
# cd to catkin ws src dir
cd /PATH/TO/CATKIN_WS/src
# clone repo
git clone http://github.com/jhu-dvrk/dvrk-ros.git
# build 
cd ..
catkin_make
```

### Copy config file

```sh
ln -s ~/ros/ecm/isolated/cisst/source/sawIntuitiveResearchKit/share config
```

# List of Branches
* master: current stable version
* dev\_groovy: groovy development verison
* catkin: catkin version 


