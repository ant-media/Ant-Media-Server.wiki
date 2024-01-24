Good news! Our documentation has moved to <a href="https://antmedia.io/docs?utm_source=github&utm_medium=wiki">antmedia.io/docs</a>.

There are some limitations in AWS Wavelength zones about getting ICE candidates. In order to resolve this issue, Ant Media provides free to use STUN servers that is reachable in AWS Wavelength Zones. There are a couple of instances are running behind `stun.wavelength.antmedia.cloud` address. 

# How to use custom STUN Servers

## Configure Ant Media Server
1. Assume that you're using WebRTCAppEE, open the following file `/usr/local/antmedia/webapps/WebRTCAppEE/WEB-INF/red5-web.properties`
2. Add the following property
  ```
  settings.webrtc.stunServerURI=stun:stun.wavelength.antmedia.cloud
  ```
3. Save the file and restart the Ant Media Server
  ```
  sudo service antmedia restart
  ```

## Configure the Client Side
1. Open the html files under `/usr/local/antmedia/webapps/WebRTCAppEE`
2. Find the lines below 
   ```
   var pc_config = {
			'iceServers' : [ {
				'urls' : 'stun:stun1.l.google.com:19302'
			} ]
		};
   ```
3. Replace them with the following 
   ```
   var pc_config = {
			'iceServers' : [ {
				'urls' : 'stun:stun.wavelength.antmedia.cloud'
			} ]
		};
   ```
4. Save the files. You don't need to restart the Ant Media Server