# Setup on Pi

- SSH to RPi (run on client)
    ``` Bash
    ssh pi@10.0.1.139 #password flotflot
    ```
- Start roscore
    ``` Bash
    roscore
    ```
- Launch datacollection launch file
    - Make sure that image_stream.sh is pointing to the correct client IP
    
    ``` Bash
    roslaunch blimp_control datacollect.launch
    ```
- 

# Setup on Host