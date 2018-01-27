# How to view FLOT camera feed

To test that it will be able to stream properly, try running the following commands:

```Bash
# On Pi Zero W
## This outputs raw H.264 video to STDIN (-) and sends to host IP at port 2222
raspivid -t 0 -w 640 -h 480 -hf -fps 40 -o - | nc 10.0.1.49 2222

# On Host
## Listen at port 2222 and play back video from STDIN
nc -l 2222 | mplayer -fps 20 -demuxer h264es -
```
Ensure that client is running image_pub node and starts listening before the Pi sends the stream. Ensure that they are communicating on the same port, undisturbed.

There should be ROS launch commands available that would also start the camera_output node for the stream.

By default, compressed image is published at /PI_CAM/image_raw

This can be viewed either by:

```Bash
rosrun image_view image_view _image_transport:=compressed image:=/PI_CAM/image_raw/
```

Or, first open a web video server:

```Bash
rosrun web_video_server web_video_server
```
Then viewing the video on a browser: `http://localhost:8080/stream?topic=/PI_CAM/image_raw&type=ros_compressed`

See `http://wiki.ros.org/web_video_server` for more information on how to use web_video_server.

To install this package, run:
```Bash
sudo apt-get install ros-kinetic-web-video-server
```