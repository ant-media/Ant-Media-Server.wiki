### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/clustering-and-scaling/aws/Updating-AMS-with-CloudFormation/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
If you have installed Ant Media Server with Cloudformation and then want to update it, simply follow the steps below.


>## Please note that your old Instances will be terminated after this update.


**1.** Log in to the AWS Dashboard and find CloudFormation in the search box. Then, click on the "stack" that you created earlier.

**2.** Please proceed by clicking “**Stack actions > Create change set for current stack**” button
[![Image](images/cloudformation-update/cf-update-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-1.png)

**3.** In this part, select the “**Replace current template**” and “**Amazon S3 URL**” options. Pass the URL below as Amazon S3 input and click “**Next**” button.

[https://ams-cloudformation.s3.eu-central-1.amazonaws.com/antmedia-aws-autoscale-update-template.yaml](https://ams-cloudformation.s3.eu-central-1.amazonaws.com/antmedia-aws-autoscale-update-template.yaml)

[![Image](images/cloudformation-update/cf-update-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-2.png)

**4.** The values in this section are your previous settings, you can also change the parts you want to change here. Then please proceed by clicking “**Next**” button.

[![Image](images/cloudformation-update/cf-update-3-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-3-1.png)

[![Image](images/cloudformation-update/cf-update-3-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-3-2.png)

**5.** Please proceed by clicking “**Next**” button

[![Image](images/cloudformation-update/cf-update-4.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-4.png)

**6.** Please proceed by clicking “**Create change set**” button.

[![Image](images/cloudformation-update/cf-update-5.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-5.png)

**7.** Click "**Create change set**" in the window that comes up.

[![Image](images/cloudformation-update/cf-update-6.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-6.png)

**8.** Please proceed by clicking “**Execute**” button.

[![Image](images/cloudformation-update/cf-update-7.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-7.png)

**9.** Please proceed by clicking “**Execute change set**” button then Let's start the update process.

[![Image](images/cloudformation-update/cf-update-8.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-8.png)

**10.** When the update process is completed, you will see the "**UPDATE_COMPLETE**" event as below.

[![Image](images/cloudformation-update/cf-update-9.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/cloudformation-update/cf-update-9.png)


If you have any questions, please just drop a line to contact (at) antmedia.io

