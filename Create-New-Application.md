Ant Media Server has 2 built-in applications. Our customers want to able to use different settings for each application and able to specify the name of the application.

Because of that, customers want to add/create new applications. The fastest and easies way to create new applications on the web panel.

## Web Panel

### Step 1

  Login to the web panel & Click the New Application

  <img src="images/click_new_application.png" width=800 />

### Step 2

  Enter application name and click the `Create` button

  <img src="images/new_application_form.png" width=800 />


The good thing is that if the server is cluster mode, it will deploy the application to all nodes in the cluster. If the application is deleted, it'll also be deleted in all nodes. 

## Shell Script

 There a script that creates new applications in Ant Media Server easily. You just need to type a few simple commands.

Let’s have a look at the steps:

### Step 1

Go to the folder where Ant-Media-Server is installed. Default directory is `/usr/local/antmedia`

    cd /usr/local/antmedia

### Step 2

create_app.sh usage in below.

    sudo ./create_app.sh -n applicationName -p AMS-Installation-Directory

For example:

`sudo ./create_app.sh -n streamHive -p /usr/local/antmedia`

![](https://i1.wp.com/antmedia.io/wp-content/uploads/2019/11/ant-media-server-new-application.png)

### Step 3

Restart Ant Media Service

    sudo service antmedia restart

*This feature is available in Ant Media Server 1.9.0+ versions.


