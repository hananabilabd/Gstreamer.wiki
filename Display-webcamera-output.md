* Let's try to construct a pipeline first: 
If we consider only the video from the webcam, we will need 3 main elements: 
     * webcam source that captures video frames. 
     * If the video sink selected does not support specific format, **videoconvert** will automatically convert the video to a format understood by the video sink.
     * video sink to display the video frames.

   ![image](https://github.com/user-attachments/assets/eeb9cdb5-c31d-4b9c-a3d0-27dd1ceed8d4)
 
* In my case, there are two device nodes as you can see. If you have just one webcam device, this is normal (video0 for input and video1 for output).
   ```bash
    $ ls /dev/video*
    /dev/video0  /dev/video1
    ```


* Display webcam output : 
   ```bash
    gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! autovideosink
    ```
   ![webcam](https://github.com/user-attachments/assets/728030e0-b402-4d67-b8b9-24618652669d)

* We can add more elements to the pipeline to adjust the video properties, such as scaling or format conversion. For example:
This command scales the video to 640x480 resolution before displaying it.
   ```bash
    gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! videoscale ! video/x-raw,width=640,height=480 ! autovideosink
   ```

* using [camerabin](https://gstreamer.freedesktop.org/documentation/camerabin/camerabin.html?gi-language=c):
   CameraBin is a high-level camera object that encapsulates gstreamer elements, providing an API for controlling a digital camera.
   ```bash
     gst-launch-1.0 -v -m camerabin
    ```
