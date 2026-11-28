
## Table of Content
```table-of-contents
```

---

### 1) Why we use Config Maps and Secrets

A pod is **disposable.** Meaning it keep being created and destroyed. 

So if we want to store some variable or constant value,...like say a password, we cant really store it in pod since the next new pod will not have it

Instaed we use **Config Maps and Secrets**

- Consider ConfigMap and secrets as Github "Secrets and Variables"

- ConfigMap are used for non senstivie values

- Secrets are well..used for sensitive values

- You create a configmap.yaml and secret.yaml and write the value or constant variable you want in there.

- Then apply them before referencing the name of configymap and secret in deploy.yaml

- In that way, the value or variables we want inside our pods, the deployment will inject them when it making new pods by using the configmap and secrets yaml file at run time


---


### 2) Sample  file of ConfigMap.yaml

```fish

apiVersion: v1
kind: ConfigMap
metadata:
  name: test-config
  namespace: practice-ns
data:
  APP_MODE: "lab"
  LOG_LEVEL: "Debugging"
  DB_HOST: "postgres-svc"
    
```

- kind: is set to ConfigMap

- **name**: we name our configmap. We be using this name in deploy.yaml so it know where to pull variable from which configmap

- data: is where we define our variable that we want in our pods at run time

Here a section of deploy.yaml and how it will look refrencing it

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
          env: ## IMPORTANT START HERE
            - name: APP_MODE
              valueFrom:
                configMapKeyRef:
                  name: test-config
                  key: APP_MODE
          envFrom:
            - configMapRef:
                name: test-config
          volumeMounts:
            - name: config-vol
              mountPath: /etc/test-config
      volumes:
        - name: config-vol
          configMap:
            name: test-config
```

- we refrence our config map at ```yaml valueFrom: configmapKeyRef: name:test-config key: APP_MODE 

- **volumes**: are just to store our configmap in a desired directory inside the pod

Then just 
``
```fish

kubectl apply -f configmap.yaml
kubectl apply -f deploy.yaml
kubectl get pods -n practice-ns

```

applying configmap always generate new pods with config values integrated from deployment.

---

