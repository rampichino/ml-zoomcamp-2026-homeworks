## Question 1  Run the model locally

```bash
cd cohorts/2026/homework/05-deployment
docker build -t zoomcamp-model:2026-hw10 .
docker run --rm -p 9696:9696 zoomcamp-model:2026-hw10
```

```bash
python q6_test.py
```

```
{'conversion_probability': 0.769799, 'conversion': True}
```

## Question 2  Tool versions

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

## Question 4  Default service type

```bash
kubectl get services --context kind-mlzoomcamp-2026
```

```
NAME         TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
kubernetes   ClusterIP   10.96.0.1    <none>        443/TCP   36s
```

## Question 5  Load the local image into kind

```bash
kind load docker-image zoomcamp-model:2026-hw10 --name mlzoomcamp-2026
```

## Question 6  Deployment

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

## Question 7  Service

```bash
kubectl apply -f service.yaml --context kind-mlzoomcamp-2026
kubectl get service subscription --context kind-mlzoomcamp-2026
```

```
NAME           TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
subscription   ClusterIP   10.96.89.167   <none>        80/TCP    12s
```

```bash
kubectl port-forward service/subscription 9696:80 --context kind-mlzoomcamp-2026
python ../05-deployment/q6_test.py
```

```
{'conversion_probability': 0.769799, 'conversion': True}
```

## Question 8  HorizontalPodAutoscaler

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



