### INSTALL and TEST
```sudo apt-get install libgstreamer1.0-0 gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly gstreamer1.0-libav gstreamer1.0-doc gstreamer1.0-tools gstreamer1.0```
#### TEST
```gst-launch-1.0 videotestsrc ! ximagesink```

### Stream from source
```gst-launch-1.0 videotestsrc ! queue ! x264enc ! h264parse ! mpegtsmux ! rtpmp2tpay ! udpsink host=192.168.11.112 port=5000```

### Play mp4
```gst-launch-1.0 -v filesrc location = /home/singer/Videos/TearsOfSteel.mp4 ! decodebin ! videoconvert ! ximagesink```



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
https://stackoverflow.com/questions/42498991/how-to-use-gst-launch-to-streaming-mp4-audio-and-video-via-rtp-and-play-it  
https://stackoverflow.com/questions/13500893/decode-a-mp4-video-with-gstreamer
https://stackoverflow.com/questions/44774466/gstreamer-pipeline-to-playback-mp4-file-on-windows

##### Nvidia issues
http://gstreamer-devel.966125.n4.nabble.com/linux-vaapi-Could-not-initialize-supporting-library-td4676747.html
https://wiki.archlinux.org/index.php/Hardware_video_acceleration
https://forum.voidlinux.eu/t/nvidia-gpu-hardware-video-acceleration-preferrably-with-nouveau-driver/931/6

Solution
apt remove gstreamer1.0-vaapi