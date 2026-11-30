## Table of Content
```table-of-contents
title: 
style: nestedList # TOC style (nestedList|nestedOrderedList|inlineFirstLevel)
minLevel: 0 # Include headings from the specified level
maxLevel: 0 # Include headings up to the specified level
include: 
exclude: 
includeLinks: true # Make headings clickable
hideWhenEmpty: false # Hide TOC if no headings are found
debugInConsole: false # Print debug info in Obsidian console
```

### 1) Why use Probes:

Consider this:

- We may have pods that are running. But that doesnt mean the app in those pods or container are **not frozen or starting up**. 

- Because of this kuberentes only see pods are running and think "It all good". But traffic getting routed to these probes arent getting their service because "The pod is frozen...or just starting causing web page appear failed or not working". We cant have that can we?

- Probes are used to solve these. It answer different questions:

| Probe         | Question                          | If it fails                                          |
| ------------- | --------------------------------- | ---------------------------------------------------- |
| **Readiness** | "Can you take traffic right now?" | Pod removed from Service endpoints. **No restart.**  |
| **Liveness**  | "Are you still alive?"            | Container is **restarted**                           |
| **Startup**   | "Have you finished starting?"     | Holds off the other two. Used for slow-starting apps |

Because of this, probes allow us to have pods that are running and **functioning**, maintaing up time at all cost.

### 2) Sample file

We introuduce probes as a part of section in ```deploy.yaml```

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: practice
  namespace: practice-ns
spec:
  replicas: 2
  selector:
    matchLabels:
      app: practice
  template:
    metadata:
      labels:
        app: practice
    spec:
      containers:
        - name: web
          image: nginx:1.27-alpine
          ports:
            - containerPort: 80
          readinessProbe:    ## START FROM HERE AMIGO
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 3
            periodSeconds: 5
          livenessProbe:
            httpGet:
              path: /
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
 
```


Woah....alot to unpack here.

- readinessProbe: This is where we introduce probe mechanism into our deployment. It ask "Can you take traffic?"

- livenessProbe: ask "Are you alive?" . It describe method of checking and answering if pod is healthy or failure. 
	- httpGet: tell which protocol to use. Here it standard http
	- path and port: just listing out where to send request for the test "ping" on port 80 (http)

- initalDelaySecond: means how long to wait before deciding "Yeah the pod aint responding. It a failure". The deployment will use the above http method to check pod....and if they fail to respond back to that request in 3 second, the deployment consider it failed.

- periodSeconds: We dont want to check ony one time and foget. What if pod frozen later? period second setup routinely check. Here we set value 10 second...meaning every 10 sec, do the check

- failuerThreshold: Chance given to the pod before removing. If it fail enough time, remove it. We currenlty set it to 3 threshold.


Then run the usual:

```bash
kubectl apply -f deploy.yaml
kubectl get pods -n practice-ns
kubectl describe pod <pod-name> -n practice-ns
```

