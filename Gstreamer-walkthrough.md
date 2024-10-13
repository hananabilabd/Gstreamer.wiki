


## Elements:

The elements are GStreamer's basic construction blocks. They process the data as it flows downstream from the source elements (data producers) to the sink elements (data consumers), passing through filter elements.

![](https://gstreamer.freedesktop.org/documentation/tutorials/basic/images/figure-1.png)
## Handy Elements:
### File input/output

#### filesrc:
This element reads a local file and produces media with ANY Caps.
```bash
gst-launch-1.0 filesrc location=f:\\media\\sintel\\sintel_trailer-480p.webm ! decodebin ! autovideosink
```
#### filesink
This element writes to a file all the media it receives. Use the location property to specify the file name.
```bash
gst-launch-1.0 audiotestsrc ! vorbisenc ! oggmux ! filesink location=test.ogg
```
### Test media generation

#### videotestsrc
This element produces a video pattern (selectable among many different options with the pattern property). Use it to test video pipelines.
```bash
gst-launch-1.0 videotestsrc ! videoconvert ! autovideosink
```
#### audiotestsrc
This element produces an audio wave (selectable among many different options with the wave property). Use it to test audio pipelines.
```bash
gst-launch-1.0 audiotestsrc ! audioconvert ! autoaudiosink
```

### Video adapters

#### videoconvert
This element converts from one color space (e.g. RGB) to another one (e.g. YUV). It can also convert between different YUV formats (e.g. I420, NV12, YUY2 …) or RGB format arrangements (e.g. RGBA, ARGB, BGRA…).

This is normally your first choice when solving negotiation problems. When not needed, because its upstream and downstream elements can already understand each other, it acts in pass-through mode having minimal impact on the performance.

As a rule of thumb, always use **videoconvert** whenever you use elements whose Caps are unknown at design time, like autovideosink, or that can vary depending on external factors, like decoding a user-provided file.
```bash
gst-launch-1.0 videotestsrc ! videoconvert ! autovideosink
```

#### videoscale
This element resizes video frames. By default the element tries to negotiate to the same size on the source and sink Pads so that no scaling is needed.

If the video is to be output to a window whose size is controlled by the user, it is a good idea to use a videoscale element, since not all video sinks are capable of performing scaling operations.
```bash
gst-launch-1.0 uridecodebin uri=https://gstreamer.freedesktop.org/data/media/sintel_trailer-480p.webm ! videoscale ! video/x-raw,width=178,height=100 ! videoconvert ! autovideosink
```

###Audio adapters
#### audioconvert
This element converts raw audio buffers between various possible formats. It supports integer to float conversion, width/depth conversion, signedness and endianness conversion and channel transformations.

Like videoconvert does for video, you use this to solve negotiation problems with audio, and it is generally safe to use it liberally, since this element does nothing if it is not needed.

gst-launch-1.0 audiotestsrc ! audioconvert ! autoaudiosink
vaudioresample
This element resamples raw audio buffers to different sampling rates using a configurable windowing function to enhance quality.

Again, use it to solve negotiation problems regarding sampling rates and do not fear to use it generously.

gst-launch-1.0 uridecodebin uri=https://gstreamer.freedesktop.org/data/media/sintel_trailer-480p.webm ! audioresample ! audio/x-raw,rate=4000 ! audioconvert ! autoaudiosink
audiorate
This element takes an incoming stream of time-stamped raw audio frames and produces a perfect stream by inserting or dropping samples as needed. It does not allow the sample rate to be changed as videorate does, it just fills gaps and removes overlapped samples so the output stream is continuous and “clean”.

It is useful in situations where the timestamps are going to be lost (when storing into certain file formats, for example) and the receiver will require all samples to be present. It is cumbersome to exemplify this, so no example is given.

WarningMost of the time, audiorate is not what you want.
