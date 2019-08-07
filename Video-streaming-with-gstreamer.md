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



#### Stream and receive rtp stream with docker

```
# [decodebin]    - auto-magically constructs a decoding pipeline using available 
#                  decoders and demuxers via auto-plugging.
# [x264enc]      - element encodes raw video into H264 compressed data, also 
#                  otherwise known as MPEG-4 AVC
# [rtph264pay]   - payload-encode H264 video into RTP packets
# [videoconvert] - Convert video frames between a great variety of video 
#                  formats
# [mpegtsmux]    - mpegtsmux muxes different streams into an MPEG Transport 
#                  stream
#
# Input: red21.mp4 (210M)
# Output: (103M)
#       pub: decodebin ! x264enc ! rtph264pay
#       sub: rtph264depay ! decodebin ! videoconvert ! x264enc ! mpegtsmux

version: "3"
services:
    publisher:
        container_name: publisher
        image: hmlatapie/gstreamer
        volumes:
            - ./red21.mp4:/input.mp4
        command: >
            bash -c "gst-launch-1.0  filesrc location=/input.mp4 ! 
            decodebin ! x264enc ! rtph264pay ! 
            udpsink host=192.168.21.10 port=7001"
        networks:
            vc_net:
                ipv4_address: 192.168.21.11
    subscriber:
        container_name: subscriber
        image: hmlatapie/gstreamer
        volumes:
            - ./result:/outputs
        depends_on:
            - publisher
        command: >
            bash -c "gst-launch-1.0 udpsrc port=7001 
            caps = \"application/x-rtp, media=(string)video, clock-rate=(int)90000, encoding-name=(string)H264, payload=(int)96\" !
            rtph264depay ! decodebin ! x264enc ! avimux ! 
            filesink location=/outputs/output.mp4"
        networks:
            vc_net:
                ipv4_address: 192.168.21.10
networks:
  vc_net:
    ipam:
      config:
      - subnet: 192.168.21.0/24
```

