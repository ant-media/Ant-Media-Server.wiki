Today, I’m going to show you **How to record streams to S3 compatible systems(OVH, Digital Ocean, Wasabi)**. Using S3 services is more cost-effective than storing files on your own server. It’s also easy to manage. Furthermore, **S3 services** have a lot of API capabilities. For example, you can add CORS policies, rules, and triggers to your system.

### Table of Contents

* How to record streams on OVH Object Storage?
* How to record streams on Digital Ocean Spaces?
* How to record streams on Wasabi Storage?

### How to record streams on OVH Object Storage?

OVH is a cost-effective cloud provider and it is preferred by many people. If you installed Ant Media Server on an OVH cloud instance, you may want to upload your stream recordings to S3 storage. You could do that with a few steps. Let start!

Firstly, you need to generate Secret Key and Access Key with your OpenStack username/password. You can learn more about it in [OVH's docs.](https://docs.ovh.com/us/en/public-cloud/getting_started_with_the_swift_S3_API/)

After generating Secret Key and Access, you just need to create an Object Storage as an image.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ovh-create-object-storage.png)

You will see the Dashboard below after clicking the **Create the Container**.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/ovh-object-storage-dashboard.png)

You need to add a new bean to `red5-web.xml` of your app as seen below. `red5-web.xml` file is under `WEB-INF` folder of your app. For example: `webapps / LiveApp / WEB-INF / red5-web.xml`

Here you see the sample S3 credentials. You need to set to yours:

```
<bean id="app.storageClient" class="io.antmedia.storage.AmazonS3StorageClient">
    <property name="accessKey" value="xxxxxxxxxxxxxxxxxxxxxxxxxxxxx" />
    <property name="secretKey" value="yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy" /> 
    <property name="endpoint" value="https://s3.sbg.cloud.ovh.net" />
    <property name="region" value="sbg" />
    <property name="storageName" value="test-storage" />
</bean>
```
Save the file and restart the server
```
sudo service antmedia restart
```
Your MP4 files and Preview files will be uploaded to your OVH Object Storage automatically.

### How to record streams on Digital Ocean Spaces?

DigitalOcean is another cloud provider that is preferred by many Ant Media Server users. You could integrate your DigitalOcean cloud instance easily with S3 cloud storage. Let’s see how it can be done with a few steps!

Firstly, you need to create **Spaces**. Just click the **Space** button and fill in the blanks.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/create-a-digital-ocean-spaces.png)

After creating Spaces you need to create **API** keys for Access and Secret keys. Just click the API button on the left side and then click **Generate New Key**.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/generate-new-api-key-digital-ocean.png)

Just type the **Name** parameter and click the create button.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/digital-ocean-spaces-access-secret-keys.png)

After generating Access keys and Secret keys, there is only one step left.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/digital-ocean-s3-endpoint.png)

You need to add a new bean to `red5-web.xml` of your app as seen below. `red5-web.xml` file is under `WEB-INF` folder of your app. For example: `webapps / LiveApp / WEB-INF / red5-web.xml`

```
<bean id="app.storageClient" class="io.antmedia.storage.AmazonS3StorageClient">
    <property name="accessKey" value="xxxxxxxxxxxxxxxxxxxxxxxxxxxxx" />
    <property name="secretKey" value="yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy" /> 
    <property name="endpoint" value="fra1.digitaloceanspaces.com" />
    <property name="region" value="fra1" />
    <property name="storageName" value="test-storage-s3" />
</bean>
```
Save the file and restart the server
```
sudo service antmedia restart
```
Your MP4 files and Preview files will be uploaded to your Digital Ocean Spaces automatically.

### How to record streams on Wasabi Storage?

Wasabi is another cloud provider that is preferred by many Ant Media Server users. You could integrate your Wasabi storage. Let’s see how it can be done with a few steps!

Firstly, you need to create a new access key in your Wasabi account.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/wasabi-create-new-access-key.png)

After generating Access keys and Secret keys, you need to create a bucket. Just click the **Create Bucket** on the right side.

![](https://github.com/ant-media/Ant-Media-Server/wiki/images/wasabi-create-a-bucket.png)

You need to add a new bean to `red5-web.xml` of your app as seen below. `red5-web.xml` file is under `WEB-INF` folder of your app. For example: `webapps / LiveApp / WEB-INF / red5-web.xml`

```
<bean id="app.storageClient" class="io.antmedia.storage.AmazonS3StorageClient">
    <property name="accessKey" value="xxxxxxxxxxxxxxxxxxxxxxxxxxxxx" />
    <property name="secretKey" value="yyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyyy" />
    <property name="region" value="us-west-1" />
    <property name="endpoint" value="https://s3.us-west-1.wasabisys.com" />
    <property name="storageName" value="testselim" />
</bean>
```

Save the file and restart the server
```
sudo service antmedia restart
```
Your MP4 files and Preview files will be uploaded to your Wasabi storage automatically.

### Conclusion:

In this blog post, you learned how easy to integrate Ant Media Server with S3 storage. By following this blog post, you could start uploading MP4, WebM, and preview records to your storage automatically.



