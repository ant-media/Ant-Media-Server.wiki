## How to Measure E2E Latency

Ant Media Server developed a way to measure E2E latency between publisher and player. In brief explanation, we publish the timestamp with the stream through publisher_with_timestamp.html and extract it using OCR ( Optical Character Recognition ). It can be used to calculate the latency. Here, this will be step by step guide for calculating the latency with Google's Vision API.

Before starting, let me drop the required pages source codes, they work with our web SDK;
publish_with_timestamp.html : https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/player_with_timestamp.html
player_with_timestamp.html : https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/publish_with_timestamp.html

For versions 2.2.1 and above, you can download these files into /<ams_intallation_folder>/webapps/<app_name> ( ex. /usr/local/antmedia/webapps/LiveApp )

For older versions than 2.2.1 you need to update all of the javascript files according to this repo: https://github.com/ant-media/StreamApp/tree/master/src/main/webapp

### 1) Synch device with a TimeServer
It is required for both publisher and player devices to be in synchronization in terms of time for calculating the difference. We use NTP time provider for the tests, it is the default time provider for mostly used operating systems by default.

#### If the time servers can't be used:
Manuel synchronization can be done via our player_with_timestamp.html.

In the page you will see that there is a publisher and player offset. 

![Screenshot from 2021-02-05 18-36-47](https://user-images.githubusercontent.com/32591015/107055017-dee84a80-67e1-11eb-8312-3ac46d359d4a.png)

After you check the time difference manually from a time server, you can enter the offset at the player. **If the devices time is beyond the NTP time, offset value will be negative. Otherwise it will be positive.**

 For example;

![github](https://user-images.githubusercontent.com/32591015/107055569-7c437e80-67e2-11eb-84fd-9639b3af3070.png)

Here the local device is beyond NTP by 290 milliseconds. Let's say the device is publisher, then the publisher offset should be entered as -290. If the device was behind NTP by 290 milliseconds, the offset would be 290 without a negative sign.










How to synch device with TimeServer

How to synch if TimeServer cannot be used 

How to get vision token from AWS

How to measure e2e latency

Accuracy 
- Canvas Rendering
- Canvas FPS
- Time offset