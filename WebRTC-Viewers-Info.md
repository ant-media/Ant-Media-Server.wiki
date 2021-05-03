Ant Media Server doesn't get any information for WebRTC viewers in the server side. But you can set such an information text for each client on your application. This information may be a unique id, IP address, location etc. 
This data is involved in the return of the [webrtc-client-stats](https://antmedia.io/rest/#/BroadcastRestService/getWebRTCClientStatsListV2) REST method and also graphana data. 

You should pass this information by setting the `viewerInfo` field of `WebRTCAdaptor` object in your WebRTC player.