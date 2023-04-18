### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
Follow the instructions below to configure RTMP Load Balancer in Ant Media Server Auto Scaling structure.

**1.** Click on Create Load Balancer and create a new Load Balancer. (EC2 > Load Balancers > Create Load Balancer )
![](images/aws-rtmp-2.png)


**2.** Create a Network Load Balancer.
![](images/aws-rtmp-3.png)


**3.** Adjust the settings as follows.
![](images/aws-rtmp-4.png)


**4.** In this section, select your vpc and subnets.
![](images/aws-rtmp-5.png)


**5.** If don't have a Target Group, click "Create target group".
![](images/aws-rtmp-6.png)


**6.** Adjust the settings as follows.
![](images/aws-rtmp-7.png)


**7.** Adjust the protocol as TCP and 1935 as the port and click Next.
![](images/aws-rtmp-8.png)


**8.** Select the Instances that will broadcast RTMP, click "Include as pending below" and click "Create target group".
![](images/aws-rtmp-10.png)


**9.** Go to LoadBalancer again, select the target group that you have created and click next.
![](images/aws-rtmp-11.png)

That' s it. You can publish as follows.

rtmp://Antmedia-RTMP-LB-962025612.eu-west-2.elb.amazonaws.com/WebRTCAppEE/

If you want to use it on AutoScale, follow the steps below.

**1.** Auto Scaling > Go to Auto Scaling > Auto Scaling Groups and select your Origin Group. Edit the Load Balancing setting from this section.
![](images/aws-rtmp-14.png)


**2.** In this window, add the Network Load Balancer you have added to the Choose A Load Balancer section and click the Update button.
![](images/aws-rtmp-13.png)


**3.** If everything is fine, you should see the origin instance when you click the Instance tab from Load Balancing> Load Balancers> Antmedia-RTMP-LB.
![](images/aws-rtmp-16-1.png)

Since a new load balancer has been installed, your RTMP URL will be the Load Balancer URL.

**Example:**
```
rtmp://Antmedia-RTMP-LB-962025612.eu-west-2.elb.amazonaws.com/WebRTCAppEE/
```
![](images/aws-rtmp-url.png)