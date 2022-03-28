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

7. Type your node name and create the [Node IAM Role](https://docs.aws.amazon.com/eks/latest/userguide/create-node-role.html).

[![Image](images/eks/eks-8.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-8.png)

8. Click on the `Next` button after you configure the scaling of the `AMI type, Capacity type, Instance type, Disk and Node Group`.

[![Image](images/eks/eks-9.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-9.png)

9. Select your subnets and click on the `Next` button.

[![Image](images/eks/eks-10.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-10.png)

10. Finally, after checking the configurations, create the Node Pool by clicking on the `Create` button.

[![Image](images/eks/eks-10.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-11.png)

11. Update your Kubernetes `kubeconfig` settings as below, then list your nodes with the `kubectl get nodes` command.

```
aws eks –region your_region update-kubeconfig –name clustername
```

[![Image](images/eks/eks-12.png)](https://raw.githubusercontent.com/wiki/ant-media/Ant-Media-Server/images/eks/eks-12.png)

12. Now, it’s time to deploy the Ant Media Server. Create the `yaml` files in order as follows.


