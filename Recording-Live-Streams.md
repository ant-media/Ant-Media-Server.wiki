Ant Media Server supports various types of Live Stream recording. Recording features are controlled by the REST API which some of the APIs are available from the web panel. There is two options for recording, you can either enable recording for all of incoming streams or you can enable recording for a specific stream ID. In this document, we will go through Mp4 and WebM recording and REST calls to enable them.

* [Record Live Streams as Mp4](#Automatic-Installation-Script)
* [Record Live Streams as WebM](#Automatic-Installation-Script)

# Enable Recording

## Mp4

To be able to record live streams as mp4, first we need to have the codecs which is supported by mp4 container. The most famous of those is H.264, which is enabled as the default codec in Ant Media Server. If h.264 is disabled, mp4 recording will not be available, you can either set the h264 enabled setting from /usr/local/antmedia/webapps/<your_app_name>/WEB-INF/red5-web.properties file as;

`settings.h264Enabled=true`

Or from the dashboard, under Applications' settings;

![Screenshot from 2021-12-06 17-03-19](https://user-images.githubusercontent.com/32591015/144859658-8a1887e2-3e3a-4247-948f-6c35e611684a.png)

### Enable Mp4 recording for every stream in application
You can enable mp4 recording from either the dashboard or settings under /usr/local/antmedia/webapps/<your_app_name>/WEB-INF/red5-web.properties file, to update from the settings file, please add;

`settings.mp4MuxingEnabled=true`

From the dashboard, click on the checkbox for **H264** and **Record Live Streams as mp4**;

![Screenshot from 2021-12-06 16-20-31](https://user-images.githubusercontent.com/32591015/144853316-ca9ef1ce-9bfd-428d-b396-3e2f935f56d0.png)

### Enable Mp4 recording for a specific stream

You can set each streams recording individually with a REST call. It allows users to start and stop recording a live stream when it is necessary and discard the rest to protect resources. The required API is: https://antmedia.io/rest/#/BroadcastRestService/enableRecording

An example curl command to start recording a particular stream;

`curl -X PUT "http://localhost:5080/LiveApp/rest/v2/broadcasts/{stream1}/recording/{true}?recordType=mp4"`

After enabling the mp4 recording, you can publish with webRTC, RTMP or you can pull the stream source, server will record incoming streams as Mp4 files as long as they have h.264 codec.

## WebM
To record webm formatted files, we need to have VP8 codec enabled at the Ant Media Server application. WebM recording mainly supported by webRTC since VP8 is supported. However, by adding adaptive bitrate, you can RTMP live streams as WebM too. You can either set the h264 enabled setting from /usr/local/antmedia/webapps/<your_app_name>/WEB-INF/red5-web.properties file as;

`settings.vp8Enabled=true`

Or from the dashboard, under Applications' settings;

![Screenshot from 2021-12-06 17-00-45](https://user-images.githubusercontent.com/32591015/144859285-9dedac37-f0a7-4f0d-94d5-de97f393d194.png)

### Enable WebM recording for every stream in application
