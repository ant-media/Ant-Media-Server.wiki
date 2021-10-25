Ant Media Server has samples for demonstrating different use-cases. You can review these sample pages to see Ant Media Server in action.

Default applications in Enterprise Edition are `LiveApp` and `WebRTCAppEE`.  Default applications in Community Edition are `LiveApp` and `WebRTCApp`. 
 
1. [WebRTC Video Publishing](#1-webrtc-video-publishing) 
2. [WebRTC Video Playing](#2-webrtc-video-playing)
3. [WebRTC Audio Publishing](#3-webrtc-audio-publishing)
4. [WebRTC Audio Playing](#4-webrtc-audio-playing)
5. [WebRTC Conference](#5-webrtc-conference)
6. [WebRTC Peer to Peer](#6-webrtc-peer-to-peer)
7. [WebRTC Multitrack Player](#7-webrtc-multitrack-player)
8. [WebRTC Multipeer Player](#8-webrtc-multipeer-player)
9. [WebRTC Publish With Whiteboard](9-webrtc-publish-with-whiteboard)
10. [WebRTC Play With Whiteboard](10-webrtc-play-with-whiteboard)
11. [WebRTC Datachannel](11-webrtc-datachannel)

### 1. WebRTC Video Publishing

Ant Media Server can ingest WebRTC video of users from web browsers.

After installing the server and SSL, you can use the following url to publish video. For installation check out [the installation document](https://github.com/ant-media/Ant-Media-Server/wiki/Installation). 

File for publish sample is located at `/usr/local/antmedia/webapps/LiveApp/index.html`
````
https://domain-name.com:5443/LiveApp/index.html
````
![Screenshot from 2021-10-25 14-58-46](https://user-images.githubusercontent.com/32591015/138691164-04d3f2c7-f37a-4acd-a590-2af05477e256.png)

#### WebRTC Video Publishing without SSL installed
If you are running the Server on the localhost, there won't be a problem. However, for security reasons web browsers does not allow media device reach without the SSL. For bypassing that in the chrome for development, you can add your server's IP to the following chrome property and it will not ask for SSL, however, **it is not recommended to use it in such a way.**

`chrome://flags/#unsafely-treat-insecure-origin-as-secure`


### 2. WebRTC Video Playing
You can play the streams that is being published to the server with WebRTC video player.
WebRTC Video Playing is available **in Enterprise Edition**
````
https://domain-name.com:5443/LiveApp/player.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/player.html`

![Screenshot from 2021-10-25 15-32-03](https://user-images.githubusercontent.com/32591015/138695612-c4927dda-0e05-4bc5-b229-31e38b97111c.png)


### 3. WebRTC Audio Publishing

WebRTC Audio publishing is available **in Enterprise Edition**
````
https://domain-name.com:5443/LiveApp/audio_publish.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/audio_publish.html`

![Screenshot from 2021-10-25 15-37-03](https://user-images.githubusercontent.com/32591015/138696358-9d967d80-343b-4717-a587-1e934e63d5e3.png)


### 4. WebRTC Audio Playing

WebRTC Audio playing is available **in Enterprise Edition**
````
https://domain-name.com:5443/LiveApp/audio_player.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/audio_player.html`

![Screenshot from 2021-10-25 15-39-43](https://user-images.githubusercontent.com/32591015/138696730-9acb0de6-0c8d-42c4-9303-fd7f8a388aaf.png)



### 5. WebRTC Conference 

WebRTC Conference is available **in Enterprise Edition**. Latency in the conference will be around 0.5 seconds.

````
https://domain-name.com:5443/LiveApp/conference.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/conference.html`

For technical detailed information, please follow the [link](WebRTC-Conference-Call).

<img src="https://antmedia.io/wp-content/uploads/2019/12/ant-media-server-conference.jpg" alt="Conference Room Example" align="center" />


### 6. WebRTC Peer to Peer

WebRTC Peer to Peer is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/peer.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/conference.html`

You can analyze the WebRTC Video/Audio publish example. For technical detailed information, please follow the [link](WebRTC-Peer-to-Peer-Communication).

### 7. WebRTC Multitrack Player

WebRTC Multitrack Player is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/multitrackplayer.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/multitrackplayer.html`

### 8. WebRTC Multipeer Player

WebRTC Multitrack Player is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/multipeerplay.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/multipeerplay.html`


### 9. WebRTC Publish with Whiteboard
Broadcast WebRTC stream to the Ant Media Server with synchronized Whiteboard. Whiteboard is synchronized with all players. Make sure that data channel is enabled on the server side. It's disabled by default.
WebRTC Whiteboard Publisher is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/canvas-publish.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/canvas-publish.html`

![Screenshot from 2021-10-25 16-27-47](https://user-images.githubusercontent.com/32591015/138704308-6dccbd55-1bff-40e3-9c67-44fc23fc2b50.png)

### 10. WebRTC Play with Whiteboard
Play WebRTC stream with synchronized Whiteboard. Make sure that data channel is enabled on the server side. It's disabled by default.

````
https://domain-name.com:5443/LiveApp/canvas-play.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/canvas-play.html`

### 11. WebRTC Datachannel
Send only data through WebRTC via Ant Media Server no video or audio. It works the same way with WebRTC Publish and Play which means all data is delivered to subscribers
````
https://domain-name.com:5443/LiveApp/datachannel.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/datachannel.html

![Screenshot from 2021-10-25 16-36-43](https://user-images.githubusercontent.com/32591015/138705765-b0a913c8-25c2-4ce7-89d5-68a664694532.png)`
