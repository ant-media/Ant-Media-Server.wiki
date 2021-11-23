In this documentation, we would like to demonstrate how to set up an Ant Media Server Standalone on the Wavelength zone. In this template, you can add SSL automatically if you want, or you can install it manually.

The template generates the VPC, Carrier IP, and Internet Gateway configuration automatically. The VPC network it uses has the 10.0.0.0/16, 10.0.1.0/24 subnet in use.

1. Download the template from the link below and open the Cloudformation service to import the template.
**Template Link:** [https://raw.githubusercontent.com/ant-media/Scripts/master/cloudformation/wavelength/ams-wavelength-standalone.yaml](https://raw.githubusercontent.com/ant-media/Scripts/master/cloudformation/wavelength/ams-wavelength-standalone.yaml)

[![Image](images/wavelength/wavelength-standalone-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-1.png)

2. 
- StackName: it will describe your stacks, it will be like a skeleton
- AntMediaServerInstanceType: Ant Media Server Instance Type
- DomainName: Fill in this field if you selected EnableSSL true. The domain name that you will use in Ant Media Server.
- EnableSSL: If you want to enable SSL for Ant Media Server, select True and fill in the "DomainName, Route53HostedZoneId" and "PolicyName" fields.
- KeyName: Name of an existing EC2 KeyPair to enable SSH access to the instances. If there is no value here, you must create an ssh key (EC2 > Key Pairs).
- PolicyName: Fill in this field if you selected EnableSSL true. Policy name with Route53 access granted.
- Route53HostedZoneId: Fill in this field if you selected EnableSSL true. HostedZoneId of Domain Name on Route53
- STUNServerAddress: STUN Server Address
- WavelengthZones: Available Wavelength Zones
[![Image](images/wavelength/wavelength-standalone-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-2.png)
[![Image](images/wavelength/wavelength-standalone-3.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-3.png)
[![Image](images/wavelength/wavelength-standalone-4.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-4.png)
[![Image](images/wavelength/wavelength-standalone-5.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-5.png)
[![Image](images/wavelength/wavelength-standalone-6.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-6.png)
