


## Elements:

The elements are GStreamer's basic construction blocks. 
1. They process the data as it flows downstream from the source elements (data producers) to the sink elements (data consumers), passing through filter elements.
2. By chaining together several such elements, you create a pipeline that can do a specific task, for example media playback or capture. 
3. GStreamer ships with a large collection of elements by default, making the development of a large variety of media applications possible.
4. Data always flows from a source in the pipeline to a sink, A chain that doesn't have a sink on the end is considered unlinked and will shut down when the first buffer reaches an unlinked pad.

![](https://gstreamer.freedesktop.org/documentation/tutorials/basic/images/figure-1.png)

## Pads
![](https://github.com/user-attachments/assets/2fadc704-6ddd-4d89-91a3-1c1b4350878a)

1. Pads are an element's input and output, where you can connect other elements. They are used to negotiate links and data flow between elements in GStreamer. 
2. A pad can source pad or sink pad on an element: **source pad produces data, sink pad consumes data**.
3. Pads have specific data handling capabilities: a pad can restrict the type of data that flows through it. Links are only allowed between two pads when the allowed data types (capabilities) of the two pads are compatible. Data types are negotiated between pads using a process called caps negotiation. 

![image](https://github.com/user-attachments/assets/1560e6bb-923f-4c12-b70a-057ff8d68933)


## Bins and pipelines
![](https://github.com/user-attachments/assets/4205c6e5-9681-4b6b-82da-1bd6cec5a8ba)

1. A bin is a container for a collection of elements. 
2. Since bins are subclasses of elements themselves, you can mostly control a bin as if it were an element.
3. A pipeline is a top-level bin. Pipeline = bin + clock + bus 
4. A clock is what elements use to synchronize.
5. events are objects sent between elements or from the application to elements. Events can travel upstream and downstream.
6. messages are objects posted by elements on the pipeline's message bus.

![](https://gstreamer.freedesktop.org/documentation/application-development/introduction/images/simple-player.png)

![](https://gstreamer.freedesktop.org/documentation/application-development/introduction/images/communication.png)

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

#### v4l2src
[v4l2src](https://gstreamer.freedesktop.org/documentation/video4linux2/v4l2src.html?gi-language=c) can be used to capture video from v4l2 devices, like webcams and tv cards.

This pipeline shows the video captured from /dev/video0 a webcam that delivers jpeg images.
```bash
 gst-launch-1.0 v4l2src ! jpegdec ! xvimagesink
```


### Audio adapters
#### audioconvert
This element converts raw audio buffers between various possible formats. It supports integer to float conversion, width/depth conversion, signedness and endianness conversion and channel transformations.

```bash
gst-launch-1.0 audiotestsrc ! audioconvert ! autoaudiosink
```
#### audioresample
This element resamples raw audio buffers to different sampling rates using a configurable windowing function to enhance quality.
```bash
gst-launch-1.0 uridecodebin uri=https://gstreamer.freedesktop.org/data/media/sintel_trailer-480p.webm ! audioresample ! audio/x-raw,rate=4000 ! audioconvert ! autoaudiosink
```

#### audiorate
This element takes an incoming stream of time-stamped raw audio frames and produces a perfect stream by inserting or dropping samples as needed. It does not allow the sample rate to be changed as videorate does, it just fills gaps and removes overlapped samples so the output stream is continuous and “clean”.

It is useful in situations where the timestamps are going to be lost (when storing into certain file formats, for example) and the receiver will require all samples to be present. It is cumbersome to exemplify this, so no example is given.

### Multithreading
#### queue
Basically, a queue performs two tasks:
1. Data is queued until a selected limit is reached. Any attempt to push more buffers into the queue blocks the pushing thread until more space becomes available.
2. The queue creates a new thread on the source Pad to decouple the processing on sink and source Pads.
Additionally, queue triggers signals when it is about to become empty or full (according to some configurable thresholds), and can be instructed to drop buffers instead of blocking when it is full.
![](https://gstreamer.freedesktop.org/documentation/tutorials/basic/images/tutorials/basic-tutorial-7.png)


#### tee
already showed how to use a tee element, which splits data to multiple pads. Splitting the data flow is useful, for example, when capturing a video where the video is shown on the screen and also encoded and written to a file.

One needs to use separate queue elements in each branch to provide separate threads for each branch. Otherwise a blocked dataflow in one branch would stall the other branches.
```bash
gst-launch-1.0 audiotestsrc ! tee name=t ! queue ! audioconvert ! autoaudiosink t. ! queue ! wavescope ! videoconvert ! autovideosink
```

#### Named elements
Elements can be named using the name property, in this way complex pipelines involving branches can be created. Names allow linking to elements created previously in the description, and are indispensable to use elements with multiple output pads, like demuxers or tees, for example.

Named elements are referred to using their name followed by a dot.
```bash
gst-launch-1.0 videotestsrc ! videoconvert ! tee name=t ! queue ! autovideosink t. ! queue ! autovideosink
```
You should see two video windows, showing the same sample video pattern.

This example instantiates a videotestsrc, linked to a videoconvert, linked to a tee that a tee copies to each of its output pads everything coming through its input pad). The tee is named simply ‘t’ (using the name property) and then linked to a queue and an autovideosink. The same tee is referred to using ‘t.’ (mind the dot) and then linked to a second queue and a second autovideosink.


### Bins
These are Bin elements which you treat as a single element and they take care of instantiating all the necessary internal pipeline to accomplish their task.


#### decodebin
1. This element automatically constructs a decoding pipeline using available decoders and demuxers via auto-plugging until raw media is obtained. 
3.  It has one sink pad, that u can basically send any data to, decodebin will try to figure out what that data is, it could be mp3, mp4, or whatever, then it will try to plug in a demuxer, and depending on each stream that the demuxer exposes, it might plug in a decoder, until it has raw video or audio or text, and then it will expose source pads with that raw video or audio or text.
4. It basically a magical bin where u can connect a source then feed it some data, once it figures out how to decode that data, it will expose pads, that u can then connect it to a sink
```bash
gst-launch-1.0 filesrc location=omar.mp3 ! decodebin ! audioconvert ! audioresample ! autoaudiosink
```

#### playbin
This element has been extensively used throughout the tutorials. It manages all aspects of media playback, from source to display, passing through demuxing and decoding. It is so flexible and has so many options that a whole set of tutorials are devoted to it.
```bash
gst-launch-1.0 playbin uri=file:///path/to/foo.mp4
```



