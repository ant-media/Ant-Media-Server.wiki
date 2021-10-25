Ant Media Server has samples for demonstrating different use-cases. You can review these sample pages to see Ant Media Server in action.

Default applications in Enterprise Edition are `LiveApp` and `WebRTCAppEE`.  Default applications in Community Edition are `LiveApp` and `WebRTCApp`. 
 
1. [WebRTC Video Publishing](#1-webrtc-video-publishing) 
2. [WebRTC Video Playing](#2-webrtc-video-playing)
3. [WebRTC Audio Publishing](#3-webrtc-audio-publishing)
4. [WebRTC Audio Playing](#4-webrtc-audio-playing)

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


### WebRTC Peer to Peer

WebRTC Peer to Peer is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/peer.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/conference.html`

You can analyze the WebRTC Video/Audio publish example. For technical detailed information, please follow the [link](WebRTC-Peer-to-Peer-Communication).

### WebRTC Multitrack Player

WebRTC Multitrack Player is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/multitrackplayer.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/multitrackplayer.html`

### WebRTC Multipeer Player

WebRTC Multitrack Player is available **in Enterprise Edition**

````
https://domain-name.com:5443/LiveApp/multipeerplay.html
````
File is located at `/usr/local/antmedia/webapps/LiveApp/multipeerplay.html`