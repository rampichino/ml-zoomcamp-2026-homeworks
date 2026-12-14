# Homework 10 — Kubernetes

Deploying the lead-scoring model from Homework 5 to a local Kubernetes cluster with `kind`.

Homework: [cohorts/2026/homework/10-kubernetes](https://github.com/DataTalksClub/machine-learning-zoomcamp/tree/main/cohorts/2026/homework/10-kubernetes)

The manifests used are in this folder: [`deployment.yaml`](deployment.yaml), [`service.yaml`](service.yaml), [`hpa.yaml`](hpa.yaml).

## Question 1 — Run the model locally

Build the image from the Homework 5 folder and run it:

```bash
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

In another terminal:

```bash
python q6_test.py
```

```
{'conversion_probability': 0.769799, 'conversion': True}
```

**Answer: 0.770**

## Question 2 — Tool versions

```bash
kind --version
kubectl version --client
```

```
kind version 0.33.0
Client Version: v1.37.4
Kustomize Version: v5.8.1
```

## Creating the cluster

```bash
kind create cluster --name mlzoomcamp-2026
kubectl cluster-info --context kind-mlzoomcamp-2026
```

## Question 3 — Smallest deployable unit

A **Pod**: one or more containers sharing network and storage. Deployments manage Pods, Services route traffic to them, and Nodes are the machines they run on.

**Answer: Pod**

## Question 4 — Default service type

```bash
kubectl get services --context kind-mlzoomcamp-2026
```

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   36s
```

**Answer: ClusterIP**

## Question 5 — Load the local image into kind

kind nodes run as Docker containers and cannot see the host's images, so the image has to be loaded:

```bash
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

**Answer: `kind load docker-image`**

## Question 6 — Deployment

```bash
cd ../10-kubernetes
kubectl apply -f deployment.yaml --context kind-mlzoomcamp-2026
kubectl rollout status deployment/subscription --context kind-mlzoomcamp-2026
kubectl get pods --context kind-mlzoomcamp-2026
```

```
NAME                            READY   STATUS    RESTARTS   AGE
subscription-7c9c5d48f4-dpbwm   1/1     Running   0          19s
```

The container listens on the port uvicorn is started with in the Dockerfile (`--port 9696`), so `containerPort: 9696`.

**Answer: 9696**

## Question 7 — Service

```bash
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get service subscription --context kind-mlzoomcamp-2026
```

```
NAME           TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
subscription   ClusterIP   10.96.89.167   <none>        80/TCP    12s
```

The service's `selector` must match the Pod label set in the deployment template, `app: subscription`.

Testing through the service:

```bash
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
python ../05-deployment/q6_test.py
```

```
{'conversion_probability': 0.769799, 'conversion': True}
```

This is the same result as Question 1.

**Answer: `app: subscription`**

## Question 8 — HorizontalPodAutoscaler

The HPA needs metrics-server. On kind it has to skip kubelet TLS verification:

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
kubectl patch -n kube-system deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

kubectl apply -f hpa.yaml --context kind-mlzoomcamp-2026
kubectl get hpa subscription-hpa --context kind-mlzoomcamp-2026
```

```
NAME               REFERENCE                 TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
subscription-hpa   Deployment/subscription   cpu: 4%/20%   1         3         1          93s
```

`hpa.yaml` declares `minReplicas: 1` and `maxReplicas: 3`.

**Answer: 3**

## Question 9 — Reflection

Before this module I'd never thought about what happens before a pod is actually ready. Adding a simple /health check means Kubernetes waits until the model has loaded before sending it requests. It's a small thing, but I'll be doing it from now on.

## Cleanup

```bash
kind delete cluster --name mlzoomcamp-2026
```
