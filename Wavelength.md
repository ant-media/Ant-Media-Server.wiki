In this documentation, we would like to demonstrate how to set up an Ant Media Server cluster on the Wavelength zone. We will be using the Cloudformation template and we will go over the steps to set up a cluster.

Before we start with the installation, let’s take a look at what exactly the template does. The template generates the VPC, Carrier IP and Internet Gateway configuration automatically. The VPC network it uses has the 10.0.0.0/16, 10.0.10.0/24, 10.0.11.0/24 subnets in use. It also configures 2 Nginx Instances for load balancing and these operate as Active/Passive. These instances are also assigned the addresses 10.0.10.201 and 10.0.11.201.



[![Image](images/wavelength/wavelength-eip1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-eip1.png)
[![Image](images/wavelength/wavelength-eip1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-eip2.png)
[![Image](images/wavelength/wavelength-eip1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-eip3.png)
[![Image](images/wavelength/wavelength-cf1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf1.png)
[![Image](images/wavelength/wavelength-cf2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf2.png)
[![Image](images/wavelength/wavelength-cf3.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf3.png)
[![Image](images/wavelength/wavelength-cf4.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf4.png)
[![Image](images/wavelength/wavelength-cf5-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf5-1.png)
[![Image](images/wavelength/wavelength-cf5-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf5-2.png)
[![Image](images/wavelength/wavelength-cf6.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf6.png)
[![Image](images/wavelength/wavelength-cf7.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf7.png)
[![Image](images/wavelength/wavelength-cf1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-cf1.png)
