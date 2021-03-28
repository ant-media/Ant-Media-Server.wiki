## What Is CMAF (Common Media Application Format)? 

Common Media Application Format (CMAF) is basically a new format to simplify the delivery of HTTP-based streaming media. It is an emerging standard to help reduce cost, complexity and provide latency around 3-5 secs in streaming. 

[![Image](https://i0.wp.com/antmedia.io/wp-content/uploads/2020/11/126611-CMAF-Fig1-ORG.jpg)](https://i0.wp.com/antmedia.io/wp-content/uploads/2020/11/126611-CMAF-Fig1-ORG.jpg)

## How to use CMAF?
Firstly, you need to enable it on your application’s configuration file. Let’s assume that you’ve already running Ant Media Server v.2.2 Enterprise on your server then we’re going to use WebRTCAppEE for CMAF streaming.

**1.** Open the following file with your favorite editor
```
/usr/local/antmedia/webapps/WebRTCAppEE/WEB-INF/red5-web.properties
```
**2.** Enable DASH by adding following property to the file above
```
settings.dashMuxingEnabled=true
```
**3.** Restart the Ant Media Server
```
sudo service antmedia restart
```
**4.** Send WebRTC stream to Ant Media Server on WebRTC publisher page. Let’s assume your stream id is `“stream1”`
```
https://YOUR_DOMAIN:5443/WebRTCAppEE
```
**5.** Play the stream with CMAF on the following url
```
https://YOUR_DOMAIN:5443/WebRTCAppEE/play.html?id=stream1&playOrder=dash
```
Measure the latency. You’ll see something between 3-5 secs. Let us give further configuration parameters for DASH muxing.
```
settings.dashSegDuration : Duration of segments in DASH. Default value is 2
settings.dashFragmentDuration : Duration of fragments. Default value is 0.5
settings.dashTargetLatency : Target latency for measurement. Default value is 3.5.
settings.dashWindowSize :  DASH window size. Number of files in manifest. Default value is 5
settings.dashExtraWindowSize : DASH extra window size. Number of segments kept outside of the manifest before removing from disk. Default value is 5
settings.deleteDASHFilesOnEnded : Delete DASH files after streaming is ended.  Default value is true
```
If you want to enable LL-HLS(experimental feature), you also need to set the following properties.

```
settings.dash.llHlsEnabled=true
```
