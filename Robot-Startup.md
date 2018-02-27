1. SSH to RPi (run on client)
    ``` Bash
    ssh pi@10.0.1.139 #password flotflot
    ```
2. Start roscore
    ``` Bash
    roscore
    ```

3. Make sure ROS network is set up on client
    ``` Bash
    # Add to ~/.bashrc
    # ROS Setup
    source /opt/ros/kinetic/setup.bash
    export ROS_IP=10.0.1.49 # your host IP
    export ROS_MASTER_URI=http://10.0.1.139:11311 # Pi's IP
    ```

4. Launch datacollection launch file
    - Make sure that image_stream.sh is pointing to the correct client IP
    
    ``` Bash
    roslaunch blimp_control datacollect.launch
    ```

