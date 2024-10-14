Now that we know the important elements in GStreamer, we can construct our pipleine to display .mp4 files

![image](https://github.com/user-attachments/assets/665b30dd-b55e-4187-98b8-ae7933b6f3b8)

If we translate the image avove using gst-launch we get: 
```bash
gst-launch-1.0 filesrc location=PATH_TO_MP4_FILE.mp4 ! qtdemux name=demuxer \
demuxer. ! queue  ! avdec_h264 ! xvimagesink \
demuxer. ! queue  ! avdec_aac !  audioconvert ! audioresample ! autoaudiosink
```
let's try it on our machines, replacing 'PATH_TO_MP4_FILE' to our desired .mp4 file, we should be able to see & listen to the .mp4 file. 

###### Graph plotted by Gstreamer for our command: 
![output_mp4](https://github.com/user-attachments/assets/cf0416b1-4b54-4bc9-98ab-d30e2b59296c)



#### Getting pipeline graphs
* GStreamer has the capability to output graph files. These are .dot files, readable with free programs like [GraphViz](http://www.graphviz.org/), that describe the topology of your pipeline, along with the caps negotiated in each link.
* gst-launch-1.0 will create a .dot file at each state change, so you can see the evolution of the caps negotiation.
We only will need to install graphviz: 
```bash
sudo apt install graphviz
```
To obtain .dot files, simply set the GST_DEBUG_DUMP_DOT_DIR environment variable to point to the folder where you want the files to be placed. 
```bash
export GST_DEBUG_DUMP_DOT_DIR=/PATH_TO_DESIRED_FOLDER/
```
#### Playback .mp4 using decodebin
Now let's Try to display any .mp4 file using **decodebin** :
```bash
gst-launch-1.0 filesrc location=t.mp4 ! decodebin name=decoder decoder. ! queue ! audioconvert ! audioresample ! autoaudiosink decoder. ! videoconvert ! xvimagesink
```
Then plot the pipeline: 
``` bash
dot -Tpng input.dot > mp4_decodebin_pipeline.png
```
![decodebin](https://github.com/user-attachments/assets/0092df53-19e8-49bf-9e3b-00144a46f888)




** Side task to play with try to play any .mp4 using playbin and graph the output 
``` bash
gst-launch-1.0 playbin uri=file:///path/to/foo.mp4
```
To see the pipeline : 
``` bash
dot -Tpng input.dot > output.png
```