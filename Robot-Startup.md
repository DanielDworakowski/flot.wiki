# Setting up the ROS network 

0. preparation, change the following files to change IP and file paths:
   ``` Bash
   flot/rasp/blimp_ws/src/blimp_control/src/camera_stream.sh (On Pi)
   flot/workspace/configs/RobotConfig.py (On client)
   ```

1. SSH to RPi (run on client)
    ``` Bash
    ssh pi@10.0.1.139
    # Password: flotflot
    ```
2. Start roscore on RPi
    ``` Bash
    rosmaster --core
    ```

3. Make sure ROS network is set up on client
    ``` Bash
    # Add to ~/.bashrc
    # ROS Setup
    source /opt/ros/kinetic/setup.bash

    export ROS_IP=10.0.1.49 # your host IP
    export ROS_MASTER_URI=http://10.0.1.139:11311 # Pi's IP

    # source the ~/.bashrc or open a new terminal to update the environment variables
    ```
4. Run image_pub.py and blimp_cmd_pub.py on the Client    
    ``` Bash
    source ~/flot/workspace/client_ws/devel/setup.bash

    # Do not run image_pub.py if running live agent
    rosrun base_station image_pub.py 

    rosrun base_station blimp_cmd_pub.py
    ```
5. Turn on propeller, and run the propeller node (Not necessary)
    ``` Bash
    source ~/flot/rasp/blimp_ws/devel/setup.bash

    rosrun blimp_control propeller_node.py 
    ```

6. Launch blimp launch file on the RPi
    
    ``` Bash
    # Make sure that camera_stream.sh is pointing to the correct client IP before running this
    source ~/flot/rasp/blimp_ws/devel/setup.bash

    roslaunch blimp_control blimp.launch
    ```

# Running the neural network inference on the Client

1. Running the runAgent.py on the Client

    ``` Bash
    # RobotObservation is currently configured to grab directly from image stream
    # Do not run image_pub.py if you are running this, as it will conflict
    # Future work can explore streaming simultaneously to different ports to avoid this issue
    python3 runAgent.py --config RobotConfig --agent RobotAgent
    ```



