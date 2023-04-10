### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/clustering-and-scaling/aws/AWS-Wavelength-Standalone-Deployment/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
In this documentation, we would like to demonstrate how to set up an Ant Media Server Standalone on the Wavelength zone. In this template, you can add SSL automatically if you want, or you can install it manually.

The template creates the VPC, Carrier IP, and Internet Gateway configuration automatically. The VPC network has the `10.0.0.0/16, 10.0.1.0/24` subnets in use.

# Prerequisite

- Subscribe the [Ant Media Server on AWS Marketplace](https://aws.amazon.com/marketplace/pp/prodview-464ritgzkzod6). If you don't know how to do that [just follow the 3 steps here](https://github.com/ant-media/Ant-Media-Server/wiki/CloudFormation-Installation-For-Scaling-Ant-Media-Server)

# Step by Step Deployment

## 1. [Download the template](https://raw.githubusercontent.com/ant-media/Scripts/master/cloudformation/wavelength/ams-wavelength-standalone.yaml) and import to the AWS Cloudformation

  [![Image](images/wavelength/wavelength-standalone-1.png)](images/wavelength/wavelength-standalone-1.png)

## 2. Fill the Cloudformation Form 
  
  [![Image](images/wavelength/wavelength-standalone-2.png)](images/wavelength/wavelength-standalone-2.png)
If you do not configure SSL automatically, you should leave these fields (**DomainName, Route53HostedZoneId, PolicyName**) blank and set **`EnableSSL: False`** and you can use [this link](https://github.com/ant-media/Ant-Media-Server/wiki/SSL-Setup#create-lets-encrypt-certificate-with-dns-01-challenge-through-route-53) to install SSL later.

 Here are the information about fields. 
 - **StackName:** it will describe your stacks, it will be like a skeleton. Give any name you want. 
 - **AntMediaServerInstanceType:** Choose the Instance Type that Ant Media Server will be deployed
 - **EnableSSL:** If you want to enable SSL for Ant Media Server, select True and fill the "DomainName, Route53HostedZoneId" and "PolicyName" fields.
 - **DomainName:** Fill in this field if you selected `EnableSSL` true. The domain name that you will use in Ant Media Server.
 - **KeyName:** Name of an existing EC2 KeyPair to enable SSH access to the instances. If there is no value here, you must create an ssh key (EC2 > Key Pairs).
 - **PolicyName:** Fill in this field if you selected EnableSSL true. Policy name with Route53 access granted.
 - **Route53HostedZoneId:** Fill in this field if you selected EnableSSL true. HostedZoneId of Domain Name on Route53
 - **STUNServerAddress:** STUN Server Address. You can use [your own Stun Server](https://raw.githubusercontent.com/ant-media/Scripts/master/cloudformation/wavelength/stunserver.yaml) or provided by Ant Media.
 - **WavelengthZones:** Available Wavelength Zones

## 3. Click the “Next”

[![Image](images/wavelength/wavelength-standalone-3.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-3.png)

## 4. Review the Deployment

[![Image](images/wavelength/wavelength-standalone-4-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-4-1.png)

## 5. Allow IAM permission to get the Latest Ant Media Server AMI from AWS Marketplace

[![Image](images/wavelength/wavelength-standalone-4-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-4-2.png)

## 6. Wait to see "Create Complete" message for the cloudformation deployment

[![Image](images/wavelength/wavelength-standalone-5.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-5.png)

## 7. Visit the Web panel, create and login to your account

[![Image](images/wavelength/wavelength-standalone-6.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/wavelength/wavelength-standalone-6.png)

