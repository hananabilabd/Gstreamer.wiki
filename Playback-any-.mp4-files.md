gst-launch-1.0 filesrc location=omar.mp3 ! decodebin ! audioconvert ! audioresample ! osssink

gst-launch-1.0 filesrc location=t.mp4 ! decodebin name=decoder decoder. ! queue ! audioconvert ! audioresample ! autoaudiosink decoder. ! videoconvert ! xvimagesink
gst-launch-1.0 playbin uri=file:///path/to/foo.mp4


gst-launch-1.0 filesrc location=t.mp4 ! decodebin name=decoder decoder. ! queue ! audioconvert ! audioresample ! osssink decoder. ! videoconvert ! xvimagesink