### **Attention:** We have migrated our documentation to our new platform, Ant Media Resources. Please follow <a href="https://antmedia.io/docs/guides/clustering-and-scaling/Kubernetes/AMS-Kubernetes-Deployment/#kubernetes-ingress?utm_source=github&utm_medium=wiki">this link</a> for the latest and up-to-date documentation.
## Install HELM

Run the following commands.
```
wget -qO- https://get.helm.sh/helm-v3.5.2-linux-amd64.tar.gz | tar zxvf - 
cd linux-amd64/
./helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
./helm repo update
./helm install ingress-nginx ingress-nginx/ingress-nginx
```
Make sure everything is working correctly with the following command.

`kubectl get pods -n default | grep "ingress"`

Run the following commands

1. `kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-mongodb.yaml`
2. Edit the following yaml file according to MongoDB's ip address and run the create command.
   `kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-deployment.yaml`
4. `kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-hpa.yaml`
5. `kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-ingress.yaml`
6. `kubectl create -f https://raw.githubusercontent.com/ant-media/Scripts/master/kubernetes/ams-k8s-rtmp.yaml`

## To install an SSL certificate:

1. `kubectl create secret tls ${CERT_NAME} --key ${KEY_FILE} --cert ${CERT_FILE}`
2. `kubectl create secret tls antmedia-cert --key="ams.key" --cert="ams.crt"`

If everything is fine, the output of 'kubectl get ingress' will be as follows. So the ADRESS column must have appeared a Public IP address.
```
root@kubectl:~# kubectl get ingress
NAME               CLASS    HOSTS               ADDRESS       PORTS     AGE
ant-media-server   <none>   test.antmedia.io   146.59.2.42   80, 443   94m
```