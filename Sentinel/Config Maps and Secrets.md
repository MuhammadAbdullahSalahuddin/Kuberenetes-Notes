
## Table of Content
```table-of-contents
```

---

### 1) Why we use Config Maps and Secrets

A pod is **disposable.** Meaning it keep being created and destroyed. 

That why things like storage and database arent stored in pod file system (since that will just get erased after some time.)

Instaed we use **Config Maps and Secrets**

- **Config Map**:  Lives in namespace, **ConfigMaps** are used to store non sensitive configuration data like nginx conf. 
- **Secrets**: They hold the senstive data, usually for database and password

### 2) Sample  file of ConfigMap.yaml

```fish

apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
  namespace: practice-ns
data:
  APP_MODE: "lab"
  LOG_LEVEL: "info"
  greeting.txt: |
    Hello from a ConfigMap file
    second line
    
    
```


- `apiVersion: v1`: core object again.
- `data:` holds key/value pairs. Values are always strings, so quote numbers and booleans (`"true"`, `"8080"`).
- `greeting.txt: |` is a key whose value is a multi-line block (`|` keeps line breaks). This is how you store a whole config file.

Then just 
``
```fish

kubectl apply -f configmap.yaml
kubectl get configmap -n practice-ns
kubectl describe configmap app-config -n practice-ns


```