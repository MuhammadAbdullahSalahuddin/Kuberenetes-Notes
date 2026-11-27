
>In this notes, we will see how we make different type of yaml file in kuberentes for deployment, pod and service

## Table of Content
```table-of-contents

```

--- 

### 1) YAML File

Yaml file are hiearachy style langauge. In yaml, we use space to show hiearchy and style of how things works, instead of using angle bracket **"<>"** or curly braces in other config style language.

In kubernetes, there are only 4 top level fileds that we are concerned, included in every kubernetes yaml file  

- apiVersion (which version of api we are using)
- kind (what the type is. We only have three type, Deployment, Pods, Service)
- metadata (used to give name and for idenity and namespace)
- spec (like how many pods we want to run or what service we want to run)


---

### 2) Pod
We already know what a pod is. If not, check this
[[Learning Kuberenetes Part 1#^eb8b25 | Pod Overview and Quicknote]]

Pod yaml is not necesserily useful file as it doesnt have a controller (an engine that make pods self replicating and maintain the desired no of pods we want running). It create a single pod. An example of such file is given


```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hello-pod
  namespace: practice-ns
  labels:
    app: hello
spec:
  containers:
    - name: web
      image: nginx:1.27-alpine
```


Pretty self explanatory for this. This listed:

- api version to be v1
- kind is Pod, letting kubernetes know this file is used to direct pods
- metadata gives all pods the name "hello-pod" and their [[Learning Kuberenetes Part 1#4) Creating a namespace | Namespace]]  
- specs tell what the docker in those pods name should be and what docker image they should use


---

### 3) Deployment

Deployment is concerned with how many pods we want to run, replica set etc. . In most practice we be using deploy.yaml to create pods, set their replicasSet (how many pods we want running at all time) and for deleting pods as well. An example yaml file contains the following:

```yaml 
apiVersion: apps/v1
kind: Deployment
metadata:
  name: hello
  namespace: practice-ns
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

We can see upfront that it similar to the pod.yaml. Only slight changes.

- replicas are used to tell how many pods we want running ideally. Based on that, kuberentes will try to maintain those number of pods


---

### 4) Namespace

namespace.yaml actually create the namespace folder which we then reference in deploy.yaml. Without a namespace.yaml, we cant create a namespace. A sample file is givne

```yaml 
apiVersion: v1
kind: Namespace
metadata:
  name: practice-ns

```

- this creates a namespace with the name "practice-ns"
- We will then reference this namespace in deploy.yaml which will save our pods and it config in that namespace.


---

### 5) Service

- A service is basically acts as a NAT and DHCP for pods. Pods are always being created and destroyed and hardcoding a pod IP isnt fruitful as such.

- Therefore we use service which gives IP to the pods and act as the router when other pods from different namespace want to talk to a pod

- Serive gives a group of pods:
	1. One stable virtual IP (Cluster IP)
	2. One dns name (practice-svc) for pods talking to eachother
	3. load balancing across all matching pods

A sample file of service.yaml look like this:
```
apiVersion: v1
kind: Service
metadata:
  name: practice-svc
  namespace: practice-ns
spec:
  type: ClusterIP
  selector:
    app: practice
  ports:
    - name: http
      port: 80
      targetPort: 80
      protocol: TCP
```

Then doing:
```bash
kubectl get svc -n practice-ns
kubectl get svc endpoints practice-ns
```

will show us that 
```fish

❯ kubectl get svc -n practice-ns
NAME           TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
practice-svc   ClusterIP   10.43.170.126   <none>        80/TCP    3h24m
~
❯ kubectl get endpoints practice-svc -n practice-ns
NAME           ENDPOINTS                     AGE
practice-svc   10.42.0.29:80,10.42.0.30:80   3h25m

```
which show us svc is working and the endpoint have been assigned IP by the Service.

#### Test )

- We will test how the load balancing of service works. 

- Currenlty we have two pods. Both using nginx to display web page. We will make one pod to display ``` echo "pod A"``` and the other pod to display ```echo "pod B"```

- Then we create a test pod which will send request in a loop to service and svc will distrubute the load between pod a and b, both of them displaying their message. This will show case kuberentes load balancing ability through service

Part 1: Make each pod Identify itsefl
```bash
kubectl exec -n practice-ns practice-57f47f9cd-8jgrb -- sh -c 'echo pod-A > /usr/share/nginx/html/index.html'

kubectl exec -n practice-ns practice-57f47f9cd-rxqc5 -- sh -c 'echo pod-B > /usr/share/nginx/html/index.html'
```

- kubectl exec will run the command
- --sh will enable bash to run with the latter being the command

Part 2: Make the call in loop. We will create a temp pod that will send the request to svc and see the result

```bash

kubectl run tmp -n practice-ns --rm -it --image=busybox:1.36 --restart=Never -- sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://practice-svc; done'

```

- "kubectl run tmp" will create  a temp pod, in namespace "practice-ns"
- --rm -it, means it be given interactive terminal, and then be removed when command end. The rest of text is the command and running a loop

We get an output like this:

```fish 

❯ kubectl run tmp -n practice-ns --rm -it --image=busybox:1.36 --restart=Never -- sh -c 'for i in 1 2 3 4 5 6; do wget -qO- http://practice-svc; done'
pod-B
pod-B
pod-A
pod-B
pod-B
pod-B
pod "tmp" deleted from practice-ns namespace


```

As seen in ouput, the load was distributed randomly between pod B and A when temp pod send request in loop.