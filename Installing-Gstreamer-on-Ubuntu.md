In this tutorial we will install GStreamer on Ubuntu.

> Make sure you have superuser (root) access rights to install GStreamer.

#### Install GStreamer on Ubuntu

Run the following command:
  ```bash
apt-get install libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgstreamer-plugins-bad1.0-dev gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-tools gstreamer1.0-x gstreamer1.0-alsa gstreamer1.0-gl gstreamer1.0-gtk3 gstreamer1.0-qt5 gstreamer1.0-pulseaudio
```

#### Building applications using GStreamer
The only other “development environment” that is required is the gcc compiler and a text editor. In order to compile code that requires GStreamer and uses the GStreamer core library, remember to add this string to your gcc command:

```bash
pkg-config --cflags --libs gstreamer-1.0
```

If you're using other GStreamer libraries, e.g. the video library, you have to add additional packages after gstreamer-1.0 in the above string (gstreamer-video-1.0 for the video library, for example).

##### Getting the tutorial's source code
It is also available in a GIT repository in the $${\color{red}subprojects/gst-docs/examples/tutorials}$$ subdirectory.


The GIT repository can be cloned with:
```bash
git clone https://gitlab.freedesktop.org/gstreamer/gstreamer
```
##### Building the tutorials
```bash
gcc basic-tutorial-1.c -o basic-tutorial-1 `pkg-config --cflags --libs gstreamer-1.0`
```
##### Running the tutorials
To run the tutorials, simply execute the desired tutorial:
```bash
./basic-tutorial-1
```

