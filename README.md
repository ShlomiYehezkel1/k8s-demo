# Kubernetes Demo: Webapp + MongoDB

This repository contains a simple Kubernetes (K8s) demo that deploys a **MongoDB database** and a **Node.js web application**. The setup uses `ConfigMap` and `Secret` resources to manage environment variables and sensitive data.

---

## Overview

The demo includes:

1. **MongoDB Deployment and Service** (`mongo.yaml`)  
   - Deploys a single MongoDB instance using `mongo:5.0`.
   - Exposes MongoDB internally via a ClusterIP service.
   - Credentials are stored in a Kubernetes Secret.

2. **Web Application Deployment and Service** (`webapp.yaml`)  
   - Deploys a Node.js web application (custom Docker image `nanajanashia/k8s-demo-app:v1.0`).
   - Connects to MongoDB using environment variables from a Secret and ConfigMap.
   - Exposes the app externally via a NodePort service (`30100`).

3. **ConfigMap** (`mongo-config.yaml`)  
   - Stores the MongoDB service URL for the web app.

4. **Secret** (`mongo-secret.yaml`)  
   - Stores MongoDB credentials securely (base64 encoded).

---

## Terminal Commands and Output

### Check Docker version
```powershell
docker version
```
Output:
```
Client: Version 28.5.1
Server: Docker Desktop 4.48.0
...
```

### Start Minikube
```powershell
minikube start
```
Output:
```
😄  minikube v1.37.0 on Microsoft Windows 11 Pro
✨  Using Docker Desktop driver
🌟  Done! kubectl is now configured to use "minikube" cluster
```

### Apply ConfigMap and Secret
```powershell
kubectl apply -f .\mongo-config.yaml
kubectl apply -f .\mongo-secret.yaml
```
Output:
```
configmap/mongo-config created
secret/mongo-secret created
```

### Apply MongoDB and Webapp Deployments
```powershell
kubectl apply -f .\mongo.yaml
kubectl apply -f .\webapp.yaml
```
Output:
```
deployment.apps/mongo-deployment created
service/mongo-service created
deployment.apps/webapp-deployment created
service/webapp-service created
```

### Check all resources
```powershell
kubectl get all
```
Output (example):
```
NAME                                    READY   STATUS    RESTARTS   AGE
pod/mongo-deployment-d759fdc9f-zzf7f    1/1     Running   0          7m42s
pod/webapp-deployment-dbc5fd794-hvg4b   1/1     Running   0          7m23s

NAME                     TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)          AGE
service/mongo-service    ClusterIP   10.101.73.31     <none>        8080/TCP         7m42s
service/webapp-service   NodePort    10.105.131.251   <none>        3000:30100/TCP   7m23s
```

---

## How it Works

1. **Secrets** are used to store sensitive data (MongoDB username/password).  
2. **ConfigMap** is used to store configuration data (MongoDB service URL).  
3. **Deployments** create Pods for MongoDB and the web application.  
4. **Services** expose Pods internally (ClusterIP) or externally (NodePort).  
5. The web application connects to MongoDB using environment variables.

---

## Access the Webapp

If Minikube is running, open the app in a browser:
```powershell
minikube service webapp-service
```
Or use the NodePort:
```
http://<minikube-ip>:30100
```

