At first, you need to
[Install MAS domestic robots software](https://mas.b-it-center.de/gitgate/mas-group/mas_domestic_robotics)

## Cloning and compiling SDPSS2016 
1. Clone the repository:

    cd ~/catkin_ws/src

    git clone git@github.com:oarriaga/SDP_SoSe2016.git

2. Install the default node for depthimage_to_laserscan:

    sudo apt-get install ros-indigo-depthimage-to-laserscan

3. Install the default node for gmapping:

    sudo apt-get install ros-indigo-slam-gmapping
4. Compile the repositories:

    cd ~/catkin_ws/
    catkin build

5. Alternatively, compile desired package 

    catkin build sdp_egomapping

    catkin build sdp_allomapping