### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href=https://resources.antmedia.io>this link</a> for the latest and up-to-date documentation.
***
**_NOTE:_** We have updated our documentation. This page is outdated. You can access updated version from the sidebar menu.
***
## What is in Docker Container?
After building the dockerfile we get a docker image which contains all necessary software and artifacts for load test.
### Installed Softwares
- *Java:* Used by WebRTCTest Tool and test web application.
- *FFmpeg:* Used for RTMP publishing and, RTMP and HLS playing.
- *Ant Media Tools:* WebRTCTest (used for both publishing and playing) and Test web application (used for managing tests).

### Directory Structure  
```
   /home/antmedia/test
   |-- webrtctest
   |   |-- run.sh
   |   |-- lib
   |   |-- test.mp4
   |   '-- webrtctest.jar
   |
   |-- loadtester.jar
   |
   |-- Test.mp4
   |
   '-- results      (created after first test)
       '-- YYYY-MM-DD_hh:mm:ss
    
```