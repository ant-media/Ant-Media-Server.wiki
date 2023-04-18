### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/configuration-and-testing/s3-integration-http-forwarding/#record-streams-to-aws-s3?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
Today, I’m going to show you **How to record streams to S3 compatible systems(OVH, Digital Ocean, Wasabi)**. Using S3 services is more cost-effective than storing files on your own server. It’s also easy to manage. Furthermore, **S3 services** have a lot of API capabilities. For example, you can add CORS policies, rules, and triggers to your system.

### Table of Contents

* [How to record streams on AWS S3?](#Record-streams-to-AWS-S3)
* [How to record streams on OVH Object Storage?](#Record-streams-to-OVH-Object-Storage)
* [How to record streams on Digital Ocean Spaces?](#Record-streams-to-Digital-Ocean-Spaces)
* [How to record streams on Wasabi Storage?](#Record-streams-to-Wasabi-Storage)

## Record streams to AWS S3

In order to programmatically access to S3, you should have an access token and secret keys. You can create a programmatic user to have an access token and secret key from AWS IAM(Identity and Access Management) console.

![](https://antmedia.io/wp-content/uploads/2019/12/1-aws-iam-management-console.png)

![Add User in IAM](https://antmedia.io/wp-content/uploads/2019/12/2-aws-add-user-iam-management-console.png)

Just `Add User` by checking `Programmatic Access` box and then in the next section click `Attach existing policies directly` and add `AmazonS3FullAccess` access permission to this user. Copy access token and secret key for this user. 

![Add User in IAM detail](https://antmedia.io/wp-content/uploads/2019/12/3-aws-add-user-detail-in-iam.png)

![](https://antmedia.io/wp-content/uploads/2019/12/4-aws-add-user-detail2-in-iam.png)

* Right now, you should have `access token`, `secret key`, `bucket name` in your hand.

![](https://antmedia.io/wp-content/uploads/2019/12/4-aws-add-user-detail3-in-iam.png)

You also need to know the region of your bucket. If you do not have any bucket, you can create it on [S3 Console](https://s3.console.aws.amazon.com/s3/home)  

![](https://antmedia.io/wp-content/uploads/2019/12/5-aws-add-s3-console.png)

![AWS S3 Create New Bucket](https://antmedia.io/wp-content/uploads/2020/05/aws-s3-create-new-bucket.png)

Here you see the sample S3 credentials. You need to set to yours:

Then, log in the `http://your_ams_server:5080`, enable the `Record Live Streams as MP4` and `Enable S3 Recording`, enter the S3 credentials you have created and save the settings.

![](https://antmedia.io/wp-content/uploads/2021/08/ams-s3-sample-credentials.png)

Your MP4 files and Preview files will be uploaded to your S3 Storage automatically.

## Record streams to OVH Object Storage

OVH is a cost-effective cloud provider and it is preferred by many people. If you installed Ant Media Server on an OVH cloud instance, you may want to upload your stream recordings to S3 storage. You could do that with a few steps. Let start!

Firstly, you need to generate Secret Key and Access Key with your OpenStack username/password. You can learn more about it in [OVH's docs.](https://docs.ovh.com/us/en/public-cloud/getting_started_with_the_swift_S3_API/)

After generating Secret Key and Access, you just need to create an Object Storage as an image.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ovh-create-object-storage.png)

You will see the Dashboard below after clicking the **Create the Container**.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ovh-object-storage-dashboard.png)

Here you see the sample S3 credentials. You need to set to yours:

Then, log in the `http://your_ams_server:5080`, enable the `Record Live Streams as MP4` and `Enable S3 Recording`, enter the S3 credentials you have created and save the settings.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ams_s3_ovh.png)

Your MP4 files and Preview files will be uploaded to your OVH Object Storage automatically.

## Record streams to Digital Ocean Spaces

DigitalOcean is another cloud provider that is preferred by many Ant Media Server users. You could integrate your DigitalOcean cloud instance easily with S3 cloud storage. Let’s see how it can be done with a few steps!

Firstly, you need to create **Spaces**. Just click the **Space** button and fill in the blanks.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/create-a-digital-ocean-spaces.png)

After creating Spaces you need to create **API** keys for Access and Secret keys. Just click the API button on the left side and then click **Generate New Key**.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/generate-new-api-key-digital-ocean.png)

Just type the **Name** parameter and click the create button.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/digital-ocean-spaces-access-secret-keys.png)

After generating Access keys and Secret keys, there is only one step left.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/digital-ocean-s3-endpoint.png)

Then, log in the `http://your_ams_server:5080`, enable the `Record Live Streams as MP4` and `Enable S3 Recording`, enter the S3 credentials you have created and save the settings.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ams_s3_do.png)

Your MP4 files and Preview files will be uploaded to your Digital Ocean Spaces automatically.

## Record streams to Wasabi Storage

Wasabi is another cloud provider that is preferred by many Ant Media Server users. You could integrate your Wasabi storage. Let’s see how it can be done with a few steps!

Firstly, you need to create a new access key in your Wasabi account.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/wasabi-create-new-access-key.png)

After generating Access keys and Secret keys, you need to create a bucket. Just click the **Create Bucket** on the right side.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/wasabi-create-a-bucket.png)

Then, log in the `http://your_ams_server:5080`, enable the `Record Live Streams as MP4` and `Enable S3 Recording`, enter the S3 credentials you have created and save the settings.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ams_s3_wasabi.png)

Your MP4 files and Preview files will be uploaded to your Wasabi storage automatically.

### Conclusion:

In this blog post, you learned how easy to integrate Ant Media Server with S3 storage. By following this blog post, you could start uploading MP4, WebM, and preview records to your storage automatically.



