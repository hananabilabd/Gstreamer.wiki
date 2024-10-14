Let's try to construct a pipeline first:  

```bash
$ ls /dev/video*
/dev/video0  /dev/video1
```
In my case, there are two device nodes as you can see. If you have just one webcam device, this is normal (video0 for input and video1 for output).

Then : 
```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! autovideosink
```

You can add more elements to the pipeline to adjust the video properties, such as scaling or format conversion. For example:
This command scales the video to 640x480 resolution before displaying it.
```bash
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! videoscale ! video/x-raw,width=640,height=480 ! autovideosink
```

### using [camerabin](https://gstreamer.freedesktop.org/documentation/camerabin/camerabin.html?gi-language=c):
CameraBin is a high-level camera object that encapsulates gstreamer elements, providing an API for controlling a digital camera.
```bash
 gst-launch-1.0 -v -m camerabin
```
