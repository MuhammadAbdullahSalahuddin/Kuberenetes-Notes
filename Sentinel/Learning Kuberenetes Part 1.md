
>[!note] Quick note on termonology
>**Pods**: Pods hold one or two container in a computer running docker. Smallest unit, meaning that kubernetes control operate at smallest on this level.
>
>
>**Nodes**: Node hold pods. Think of it computers or workstation running docker. You could have node a having 5 pods running, and node b having 6 pods running
>
>**Cluster:** Cluster is where everything is being managed. A cluster has control plane (the brain. The place where the script lies that tell how much pods we want, what service should they give etc).  Agents are called worker nodes in cluster which jobs is to run the pods. They get orders from control plane and then execute 

## Table of Content
 
```table-of-contents
```

##### 1) What is K3 and kubectl and k3d?

Simply put:

- **K3**: K8 is short for Kubernetes. K3 is kubernetes but running it at low scale as compared to EKS, GKS, and such. We will run a k3 cluster for learning kuberentes
- **k3d:** k3d run k3 cluster in a docker container. Allowing us to run kuberentes locally this way for this project. Creating and stopping cluster, we will use k3d command
- **kubectl** : is the cli utility to run kubernetes command using the k3 cluster


***

##### 2) How to start?

Well , I'm currently working on cachyos (arch btw), so.. 

###### Installing kubectl

```bash
sudo pacman -S --needed kubectl

```

###### Installing k3d

```bash
paru -S --needed k3d ## or yay -S --needed k3d
```

Must have docker service running. Must have 8GB Ram at least 



---


##### 3) Creating A k3 cluster

```bash
k3d cluster create <cluster name> --servers 1 --agents 0
kubectl cluster-info 
kubectl get pods -A
kubectl top nodes
```

basically this command create a k3 cluster with a name. The cluster will have a 
- Docker network
- k3 server container 
- a load balancer container
- temporary tool conatiner


---

##### 4) Creating a namespace

A namespace is a section in the kuberentes cluster.  We use namespace to define different section so we can name our pods easier, manage resource and for dns.

```bash
kubectl create namespace <namespace_name>
```

Above command create a namespace with the name we choose. We can then list our pods present in that namespace

```bash
kubectl get pods -n lab
```

We be using namespace to group our objects

---


##### 5) Deployment

Deployment are through how we employe changes in our pods. In kubernetes, we dont directly edit a pod to run a container or change it settings. We use a deploy.yaml file where we list how many pods we need, what service they be running etc. 

To apply a deployment file, we use the following command

```bash
kubectl apply -f deploy.yaml

```


A sample deployment file look like this:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  namespace: lab
spec:
  replicas: 2
  selector:
    matchLabels:
      app: hello
  template:
    metadata:
      labels:
        app: hello
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpine
```


Sometime we would want to watch our deployment file working on live to detect changes or for trouble shooting, therefore we can just:

```bash
kubectl get pods -n lab -w
```

Through kubectl, we can scale our deployment up and down through:

```bash
kubectl scale deploy <name set in deploy yaml file> --replicas=4 -n lab
```


---


##### 6) Learning about Service

To learn more about Service, read [[Learning Kubernetes Part 2.2#5) Service | Service]]

In kuberenetes, A Service is responsible for network related issues in a namespace and clusters. They are responsible for giving a pod it IP so that pod can be reached by the worker nod or reach by other pods in different namespace 



Pods are constantly being destroyed and each pod get new ip. So instead of pod talking to each other, they talk to namespace. Consider it a NAT or A proxy. 


Like Deployment, Service are also implemented by creating a yaml file (svc.yaml) and then implementing that file. 
``` bash
# How to create a sercice

kubectfl apply -f svc.yaml

# List the service, Endpoints is the live lsit of real pods IP ebhind it
kubectl get svc,endpoints -n lab
```

And that it for what learned so far in kubernetes. Rest is logs command for trouble shooting which we will get more accustomzed to
