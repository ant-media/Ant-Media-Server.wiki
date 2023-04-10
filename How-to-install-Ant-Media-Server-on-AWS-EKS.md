### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/clustering-and-scaling/aws/Installing-Ant-Media-Server-on-AWS-EKS/?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
In this post, I'm going to guide you on how to run Ant Media Server on AWS EKS.

**1.** After you logged in to AWS, search the `EKS` keyword, find the `Elastic Kubernetes Service` and click the `Add Cluster > Create` button.

[![Image](images/eks/eks-1.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-1.png)

**2.** After setting a name for your cluster, the Kubernetes version and Cluster Service Role should be selected. You can follow this link to create a [Cluster Service Role](https://docs.aws.amazon.com/eks/latest/userguide/service_IAM_role.html).

[![Image](images/eks/eks-2.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-2.png)

**3.** In this section, subnets under VPC and VPC should be selected and a security group should be created.

[![Image](images/eks/eks-3.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-3.png)

Endpoint access should be selected as `Public` and the Next button is clicked.

[![Image](images/eks/eks-4.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-4.png)

**4.** You can activate the following options for logging.

[![Image](images/eks/eks-5.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-5.png)

**5.** Let’s check the configurations you set and create the cluster by clicking the `Create` button.

[![Image](images/eks/eks-6.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-6.png)

**6.** When your cluster’s status is changed from pending to active, click on the `Configuration > Compute` tab and click on the `Add Node Group` button.

[![Image](images/eks/eks-7.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-7.png)

**7.** Type your node name and create the [Node IAM Role](https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html).

[![Image](images/eks/eks-8.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-8.png)

**8.** Click on the `Next` button after you configure the scaling of the `AMI type, Capacity type, Instance type, Disk and Node Group`.

[![Image](images/eks/eks-9.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-9.png)

**9.** Select your subnets and click on the `Next` button.

[![Image](images/eks/eks-10.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-10.png)

10. Finally, after checking the configurations, create the Node Pool by clicking on the `Create` button.

[![Image](images/eks/eks-11.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-11.png)

**11.** Update your Kubernetes `kubeconfig` settings as below, then list your nodes with the `kubectl get nodes` command.

```
aws eks --region your_region update-kubeconfig --name clustername
```

[![Image](images/eks/eks-12.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-12.png)

**12.** Now, it’s time to deploy the Ant Media Server. Create the `yaml` files in order as follows.

First, you should organize your image field since you are going to change images. Here are the steps to organize your image field:
```
wget https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-deployment.yaml 
kubectl create -f ams-k8s-deployment.yaml
```
```
kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-hpa.yaml
kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-rtmp.yaml 
wget https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-ingress.yaml
```
[Deploy the ingress.](https://github.com/ant-media/Ant-Media-Server/wiki/Kubernetes-Ingress)

Once the changes on the `ams-k8s-ingress.yaml` file are done, let’s create our ingress.
```
kubectl create -f ams-k8s-ingress.yaml
```
If everything works well, you will see the public IP address/domain name in the `kubectl get ingress` command’s output. After you make your DNS registration, you will be able to access over the domain you have determined.

[![Image](images/eks/eks-14.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-14.png)

Run `kubectl get services` command to get the RTMP address. You can send broadcasts over 1935 to the domain name that appears as EXTERNAL-IP.

[![Image](images/eks/eks-17.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-17.png)

When we check the AMS dashboard, we can see that 2 nodes have joined the cluster.

[![Image](images/eks/eks-16.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-16.png)



