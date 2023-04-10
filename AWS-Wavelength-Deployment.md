### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/clustering-and-scaling/aws/Deploying-on-AWS-Wavelength/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
AWS Wavelength needs some special care to make Ant Media Server run successfully. 

The first point is the SSL and STUN Server configurations both in standalone and cluster deployments. You can find the solutions in the below links for SSL and STUN servers. 

Secondly, there is no Elastic Load Balancer in Wavelength Zones for the Auto-scalable Cluster deployments. This problem is also addressed by providing a special NGINX load balancer that listens the auto-scalable group and updates its configuration. It's installed automatically through CloudFormation template below.

You can use Ant Media Server v2.4.1 and later for AWS Wavelength Deployments. 

  - [Install SSL](AWS-Wavelength-Install-SSL)
  - [Configure STUN Server](AWS-Wavelength-Configure-STUN-Server)
  - [Standalone Server Deployment with Cloudformation](AWS-Wavelength-Standalone-Deployment)
  - [Auto-Scalable Cluster Deployment with Cloudformation](AWS-Wavelength-Cluster-Deployment)