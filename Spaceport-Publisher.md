### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
In this part, we are going to use Spaceport publisher nodes prepared for ROS using the Azure SDK.

## Prerequisites

```bash
sudo apt-get install -y ninja-build
sudo apt install libsoundio-dev
apt-get install libudev-dev
```
Step 1: Get and then extract the Spaceport from [here](https://drive.google.com/drive/folders/1TnPlCJm18fVKVvgJqS9CoDT_BGay3WjS?usp=sharing)

Step 2: You can use setup.sh script to build Azure SDK

```bash
cd publisher
bash setup.sh
```

Note: We use --postime to launch all cameras synchronously. That's why the entered parameter is important. You can use any number to test the publishers but to be able to capture correctly you have to use the following command
`--postime $(($(date +%s%N)/1000000))`

If all went well you will be able to open your device and see all connected Azure Kinects as above.
