# Installation
1. Clone [ROS Bridge Suite](https://github.com/RobotWebTools/rosbridge_suite) into your catkin workspace and build  
 `cd ~/catkin_ws/src`  
 `git clone https://github.com/RobotWebTools/rosbridge_suite.git`  
 `catkin build && source ~/.bashrc`  
1a. You can try to run the ROS Bridge now. If you have errors, come back and continue.
2. [Install and initialise rosdep](wiki.ros.org/rosdep#Quick_reference) if you have not done so already.  
3. Install the dependencies of the ROS Bridge Server:  
  `rosdep install rosbridge_server`  

You should now have everything you need to run the ROS Bridge as instructed in the [Home Page.](Home) 