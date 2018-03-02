# Setting up the ROS network 

1. SSH to RPi (run on client)
    ``` Bash
    ssh pi@10.0.1.139 #password flotflot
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
    rosrun base_station image_pub.py
    rosrun base_station blimp_cmd_pub.py
    ```

5. Launch blimp launch file on the RPi
    
    ``` Bash
    # Make sure that camera_stream.sh is pointing to the correct client IP before running this
    source ~/flot/rasp/blimp_ws/devel/setup.bash
    roslaunch blimp_control blimp.launch
    ```

# Running the neural network inference on the Client

1. Running the runAgent.py on the Client

    ``` Bash
    python3 runAgent.py --config RobotConfig --agent RobotAgent
    ```



