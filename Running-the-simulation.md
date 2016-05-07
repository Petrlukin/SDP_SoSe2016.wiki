The following steps are essentials to run simulation of implemented nodes and visualise results in rviz. You need only 3 terminals to run it.

1.  Run the roscore - roscore

2. Launch
    1. simulation drivers  - roslaunch mdr_bringup_sim robot.launch
    2. the robot itself  - roslaunch mdr_bringup robot.launch

3. Run the desired node 
    1. roslaunch sdp_egomapping demo.launch
    2. roslaunch sdp_allomapping demo.launch