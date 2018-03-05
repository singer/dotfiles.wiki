### INSTALL and TEST
```sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0```
#### TEST
```gst-launch-1.0 videotestsrc ! ximagesink```

### Stream from source
```gst-launch-1.0 videotestsrc ! queue ! x264enc ! h264parse ! mpegtsmux ! rtpmp2tpay ! udpsink host=192.168.11.112 port=5000```


### OSS / Public videos for testing
https://gist.github.com/jsturgis/3b19447b304616f18657
http://commondatastorage.googleapis.com/gtv-videos-bucket/sample/TearsOfSteel.mp4  
http://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4  

### LINKS
https://gstreamer.freedesktop.org/documentation
https://github.com/MDHSRobotics/TeamWiki/wiki/Gstreamer--Install-and-UDP-stream-instructions
http://www.einarsundgren.se/gstreamer-basic-real-time-streaming-tutorial/
https://stackoverflow.com/questions/29794053/streaming-mp4-video-file-on-gstreamer
https://github.com/aospan/docker-gstreamer-vaapi/blob/master/Makefile

