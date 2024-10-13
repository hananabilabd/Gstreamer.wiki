The elements are GStreamer's basic construction blocks. They process the data as it flows downstream from the source elements (data producers) to the sink elements (data consumers), passing through filter elements.

![](https://gstreamer.freedesktop.org/documentation/tutorials/basic/images/figure-1.png)


Elements:
filesrc:
This element reads a local file and produces media with ANY Caps.
```bash
gst-launch-1.0 filesrc location=f:\\media\\sintel\\sintel_trailer-480p.webm ! decodebin ! autovideosink
```
filesink
This element writes to a file all the media it receives. Use the location property to specify the file name.
```bash
gst-launch-1.0 audiotestsrc ! vorbisenc ! oggmux ! filesink location=test.ogg
```
videotestsrc
This element produces a video pattern (selectable among many different options with the pattern property). Use it to test video pipelines.
```bash
gst-launch-1.0 videotestsrc ! videoconvert ! autovideosink
```
audiotestsrc
This element produces an audio wave (selectable among many different options with the wave property). Use it to test audio pipelines.