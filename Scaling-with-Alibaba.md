In this document, we’re going to explain how to setup a Scalable Ant Media Server Cluster in Alibaba. 

Here below is the diagram about how Ant Media Server is architecturized within Alibaba.


![AWS Cluster Architecture](https://antmedia.io/wp-content/uploads/2021/04/AWS-cluster-1.png)

Lets start with brief definitions

* **MongoDB Database Server:** Ant Media Server uses MongoDB in clustering. Streams information are saved to MongoDB so that edge instances can learn any stream’s origin node.
* **Load Balancer:**  LB is the entrance point for the publishers and players. Load Balancer accepts the requests from publishers or players and forwards the requests to the available node in the cluster.
* **Origin Auto-Scalable Group:** Nodes(Instances) in the origin group accepts the publish requests and ingest the incoming WebRTC stream. When an origin instance accepts a WebRTC stream, it saves the related information to the MongoDB Database Server.
There may be one node or multiple node in origin group. It may even be manually or auto scalable. In our deployment, it’s auto-scalable in Alibaba.
* **Edge Auto-Scalable Group:** Node(Instances) in the edge group accepts the play requests. Then it learns from MongoDB which origin node has the related stream. After that it gets the stream from related origin node and sends the stream to the player.

Then continue with installing MongoDB Server

## Step 1: Install MongoDB Server

The procedure below shows how to start an instance in Alibaba Elastic Compute Service as well. In other words, if you have no experience with Alibaba, you can even install MongoDB Server as follows. If you know how to start an instance in Alibaba, just skip to “Install MongoDB to Your Instance”

* [Signup](https://www.alibabacloud.com//) to Alibaba Cloud if you don’t have an account yet.  Login to [Alibaba Cloud Console](https://homenew-intl.console.aliyun.com/). Then click Elastic Compute Service as shown in the image below.

![](https://antmedia.io/wp-content/uploads/2021/08/1_alibaba_cloud_home_console.png)

* Click “Create Instance”.

![](https://antmedia.io/wp-content/uploads/2021/08/2_alibaba_cloud_create_instance.png)

* Select Billing model and Instance type according to your use case.

![](https://antmedia.io/wp-content/uploads/2021/08/3_alibaba_cloud_create_instance_step1.png)

* Choose Instance Type like Enhanced General Purpose Type g6e series.
  * You may optionally choose a bigger instance according to your streaming load.

Search for “Ubuntu” and Select “Ubuntu 18.04” and Click 

![](https://antmedia.io/wp-content/uploads/2021/08/4_alibaba_cloud_create_instance_step1.png)

* Click “Edit Security Groups” in the image.

![](images/aws5.png)

* Add “22” and “27017” TCP ports as follows in the image. Warning is critical for security. We’ll restrict source into a VPC later. Just click “Review and Launch” .

Important Note: You need to open TCP port range(TCP:5000-65000) for the internal network. It should not be open to public. 

![](images/aws6.png)

* In the coming window, Click “Launch” button again. Then it will ask to specify key file. Choose “Create new key pair” and click “Download Key Pair” button. After key file is downloaded. Click “Launch Instances”

![](images/aws7.png)

* Right now, your instances should be launching as shown in the image

![](images/aws8.png)

* Go to EC2 Instances and Click “Connect” button.

![](images/aws9.png)

* It shows a dialog as follow and connect to instance via ssh

![](images/aws10.png)

* Right now, you should connect to your instance. To Connect your instance, open a terminal and run a command something like. Please change {YOUR_KEY_FILE} and {INSTANCE_PUBLIC_IP} with your own credentials. For our case, they are “ant.pem” and “ec2-35-159-50-16.eu-central-1.compute.amazonaws.com”

> ssh -i {YOUR_KEY_FILE} ubuntu@{INSTANCE_PUBLIC_IP}

## Install MongoDB to Your Instance

* After you get connected, run the following commands in order to install MongoDB to your instance
```
wget -qO - https://www.mongodb.org/static/pgp/server-4.2.asc | sudo apt-key add -
echo "deb [ arch=amd64 ] https://repo.mongodb.org/apt/ubuntu `lsb_release -cs`/mongodb-org/4.2 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-4.2.list
sudo apt-get update
sudo apt-get install -y mongodb-org
```
* Open /etc/mongod.conf file with an editor like nano and change bind_ip value to 0.0.0.0  to let MongoDB accept connections in all interfaces and save it.

`sudo nano /etc/mongod.conf`

![](images/mongodb.png)

Press “Ctrl + X” to save the file.

Restart mongod and enable service.
```
sudo systemctl restart mongod
sudo systemctl enable mongod.service
```
MongoDB installation is complete, just save your MongoDB instance’s local address somewhere. We will use it in later.

