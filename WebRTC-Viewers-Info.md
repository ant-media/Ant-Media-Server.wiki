### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/Frequently-Asked-Questions/#where-can-i-get-webrtc-viewers-information?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
Ant Media Server doesn't get any information for WebRTC viewers in the server side. But you can set such an information as text format for each client in your application. This information may be a unique id, IP address, location etc. 

This data is involved in the return of the [webrtc-client-stats](https://antmedia.io/rest/#/BroadcastRestService/getWebRTCClientStatsListV2) REST method and also in Grafana reports. 

You should pass this information by setting the `viewerInfo` field of `WebRTCAdaptor` object in your WebRTC player as in the image:

![](images/viewer_info.png)


**For example**, to assign IDs to viewers according to the time, you may add such a line `viewerInfo : "test_"+Date.now(),` in the [player.html](https://github.com/ant-media/StreamApp/blob/master/src/main/webapp/player.html) 

Then you can check it by calling this REST method:

`http://AMS_URL/APP_NAME/rest/v2/broadcasts/STREAM_ID/webrtc-client-stats/0/5`
