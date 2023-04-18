### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/recording-live-streams/user-defined-scripts/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
User-defined scripts are run automatically by the Ant Media Server after the MP4 Muxing process (recording) or VoD upload process finishes. Let’s have a look at that step by step.

## MP4 muxing(recording) finish process

It will work after the MP4 Muxing(recording) process finishes.

1. [Define MP4 Muxing run script location in App Settings](#1--define-mp4-muxing-run-script-location-in-app-settings)
2. [MP4 Muxing Script running instructions](#2--mp4-muxing-script-usage-instructions)

### 1- Define MP4 Muxing run script location in App Settings

Add script setting in `[AMS-DIR]` / `webapps` / `applications(LiveApp or etc.)` / `WEB-INF` / `red5-web.properties`

Usage:

    settings.muxerFinishScript

Example Usage:

    settings.muxerFinishScript=/Script-DIR/scriptFile.sh

Save the file and restart the server

    sudo service antmedia restart

**The script should be able to executable permission**

Mark the file as executable with below code:

    chmod +x scriptFile.sh

Setting References: [settings.muxerFinishScript Setting](Application-Configuration-Documentation)

### 2- MP4 Muxing Script usage instructions

After the muxing process is finished, the AMS runs the following code snippets.

    scriptFilePath fullPathOfMP4File

Example:

    ~/test_script.sh /usr/local/antmedia/webapps/LiveApp/streams/test_stream.mp4

When script is finished successfully, AMS writes in INFO log as below:

    running muxer finish script: ~/test_script.sh /usr/local/antmedia/webapps/LiveApp/streams/test_stream.mp4

## VoD upload finish process

It will work after the VoD upload process finishes.

1. [Define VoD upload run script location in App Settings](#1--define-vod-upload-run-script-location-in-app-settings)
2. [VoD Upload Script running instructions](#2--vod-upload-script-usage-instructions)

### 1- Define VoD upload run script location in App Settings

Add script setting in `[AMS-DIR]` / `webapps` / `applications(LiveApp or etc.)` / `WEB-INF` / `red5-web.properties`

Usage:

    settings.vodUploadFinishScript

Example Usage:

    settings.vodUploadFinishScript=/Script-DIR/scriptFile.sh

Save the file and restart the server

    sudo service antmedia restart

**The script should be able to executable permission**

Mark the file as executable with below code:

    chmod +x scriptFile.sh

Setting References: [settings.vodUploadFinishScript Setting](Application-Configuration-Documentation)

### 2- VoD Upload Script usage instructions

After the VoD upload process is finished, the AMS runs the following code snippets.

    scriptFilePath fullPathOfMP4File

Example:

    ~/test_script.sh /usr/local/antmedia/webapps/LiveApp/streams/test_stream.mp4

When script is finished successfully, AMS writes in INFO log as below:

    running muxer finish script: ~/test_script.sh /usr/local/antmedia/webapps/LiveApp/streams/test_stream.mp4