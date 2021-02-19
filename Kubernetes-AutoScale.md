I’m going to mention how to make autoscale with Kubernetes in this content.

You are able to scale automatically the clusters you create by using Kubernetes to optimize resource usage. You are able to do this manually, however, Horizontal Pod Autoscaler is a built-in component that can do this automatically.

Kubernetes has to have a Metrics Server to collect the metrics of the pods. To provide metric via the Metrics API, a metric server monitoring must be deployed on the cluster. Horizontal Pod Autoscaler uses this API to collect metrics.

Don't forget to change your deployment name according to yours before starting how it is done.

In Metric Server installation, cloud providers usually come as deployed, if you are using custom a kubernetes or a non-deployed structure, you must deploy to the metric server.
```
kubectl get pods --all-namespaces | grep -i "metric"
```
kube-system   metrics-server-5bb577dbd8-7f58c           1/1     Running   7          23h

## Metric Server Installation

For this, download the components.yaml file on the master.
```
wget https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```
and add the following line to line 132 of the file.
```
--kubelet-insecure-tls
```
The lines are going to seem exactly as below.
```
spec:
       containers:
       - args:
         - --kubelet-insecure-tls
         - --cert-dir=/tmp
         - --secure-port=4443
         - --kubelet-preferred-address-types=InternalIP,ExternalIP,Hostname
         - --kubelet-use-node-status-port
         image: k8s.gcr.io/metrics-server/metrics-server:v0.4.2
```
Now let's deploy the yaml file that we make changes on it.
```
kubectl apply -f components.yaml
```
Let's check whether everything is working properly.
```
kubectl get apiservices |grep "v1beta1.metrics.k8s.io"
```

v1beta1.metrics.k8s.io                 kube-system/metrics-server   True        21h
```
kubectl get apiservice v1beta1.metrics.k8s.io -o yaml
```
You are going to see a screen exactly like the output below.
```
apiVersion: apiregistration.k8s.io/v1
kind: APIService
metadata:
  annotations:
    kubectl.kubernetes.io/last-applied-configuration: |
      {"apiVersion":"apiregistration.k8s.io/v1","kind":"APIService","metadata":{"annotations":{},"labels":{"k8s-app":"metrics-server"},"name":"v1beta1.metrics.k8s.io"},"spec":{"group":"metrics.k8s.io","groupPriorityMinimum":100,"insecureSkipTLSVerify":true,"service":{"name":"metrics-server","namespace":"kube-system"},"version":"v1beta1","versionPriority":100}}
  creationTimestamp: "2021-02-17T15:50:26Z"
  labels:
    k8s-app: metrics-server
  name: v1beta1.metrics.k8s.io
  resourceVersion: "1767"
  uid: 6c1147ff-69da-454a-a003-296e3e9c7322
spec:
  group: metrics.k8s.io
  groupPriorityMinimum: 100
  insecureSkipTLSVerify: true
  service:
    name: metrics-server
    namespace: kube-system
    port: 443
  version: v1beta1
  versionPriority: 100
status:
  conditions:
  - lastTransitionTime: "2021-02-17T15:58:11Z"
    message: all checks passed
    reason: Passed
    status: "True"
    type: Available
```
If everything is fine, let's make a small change in our yaml file in Ant Media Server.
```
kubectl edit deployment ant-media-server
```
Edit and save the following lines under the container according to yourself.
```
        resources:
          requests:
            cpu: 1000m
```
What does 1000m mean: Kubernetes has a new metric called Millicores which is used to measure CPU usage. It is a CPU core divided into 1000 units (milli = 1000).

1000 = 1 core

Let's check the accuracy of the value we entered using the command below.
```
kubectl describe deployment/ant-media-server
```
Now that the deployment is running, we're going to create a Horizontal Pod Autoscaler for it. To create this, you are able to run the following command.
```
kubectl autoscale deployment ant-media-server --cpu-percent=60 --min=1 --max=10
```
In the above configuration, we set the CPU average as 60% and we set the pods as min 1 and maximum 10. A new pod will be created every time the CPU avarage passes 60%.

You can see the general situation in the following output.
```
root@k8s-master:~# kubectl get hpa
NAME               REFERENCE                     TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
ant-media-server   Deployment/ant-media-server   3%/60%   1         10         1          20h
```

New pods are going to be created when we start giving load and the cpu starts to go above 60%. When the cpu avarage value is below 60%, then the pods are going to be terminated according to the load.
```
root@k8s-master:~# kubectl get hpa
NAME               REFERENCE                     TARGETS   MINPODS   MAXPODS   REPLICAS   AGE
ant-media-server   Deployment/ant-media-server   52%/60%   1         10         4          20h
```
```
root@k8s-master:~# kubectl get pods
NAME                                READY   STATUS    RESTARTS   AGE
ant-media-server-7b9c6844b9-4dtwj   1/1     Running   0          42m
ant-media-server-7b9c6844b9-7b8hp   1/1     Running   0          19h
ant-media-server-7b9c6844b9-9rrwf   1/1     Running   0          18m
ant-media-server-7b9c6844b9-tdxhl   1/1     Running   0          47m
mongodb-9b99f5c-x8j5x               1/1     Running   0          20h
```

### Some of Commands:

It gives information about AutoScale.
`kubectl get hpa`

For tracking the load on the Nodes.
`kubctl top nodes`

```
root@k8s-master:~# kubectl top node
NAME         CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
k8s-node     111m         5%     717Mi           38%       
k8s-node-2   114m         5%     1265Mi          68%       
k8s-node-3   98m          4%     663Mi           35%       
k8s-node-4   102m         5%     666Mi           35%       
n8s-master   236m         11%    1091Mi          58%
```
