# Task 6 – Services and Ingress

## Objective
Expose the Kubernetes application using ClusterIP, NodePort, and Ingress, and understand the request flow from browser to application Pods.

## 1. Kubernetes Resources

- Flask Deployment: `task6-web` (2 replicas)
- Redis Deployment: `redis` (1 replica)
- ClusterIP Service: `task6-clusterip` (Port 80)
- NodePort Service: `task6-nodeport` (Port 30086)
- Redis Service: `redis` (Port 6379)
- Ingress: `task6-ingress` (NGINX)

All application resources are deployed in the `task6` namespace.

## 2. Q30 – Expose Application

### ClusterIP
Provides internal access to the application.

```bash
kubectl apply -f clusterip-service.yaml
kubectl port-forward service/task6-clusterip 8082:80 -n task6
```

URL: `http://localhost:8082`

### NodePort
Exposes the application through the Minikube node.

```bash
kubectl apply -f nodeport-service.yaml
```

URL: `http://192.168.49.2:30086`

### Ingress
NGINX Ingress Controller was enabled and configured using `ingress.yaml`.

```bash
minikube addons enable ingress
kubectl apply -f ingress.yaml
```

The following entry was added to `/etc/hosts`:

```text
192.168.49.2 task6.local
```

URL: `http://task6.local:30985`

## 3. Q31 – Request Flow

The request flow is:

**Browser → NGINX Ingress → ClusterIP Service → Flask Pod**

1. Browser sends an HTTP request.
2. NGINX Ingress receives and matches the hostname and path.
3. Ingress forwards the request to `task6-clusterip`.
4. The Service routes traffic to one of the Flask Pods.
5. Flask communicates with Redis through the Redis Service.
6. The application returns the response to the browser.

## 4. Q32 – Testing and Validation

Resources were verified using:

```bash
kubectl get all -n task6
kubectl get ingress -n task6
kubectl describe ingress task6-ingress -n task6
kubectl get pods -n ingress-nginx
```

**Results:**
- Both Flask Pods were Running.
- Redis Pod was Running.
- Both application replicas were Available.
- ClusterIP and NodePort Services were active.
- Ingress successfully routed requests to both Flask Pods.
- Browser testing was successful through all three networking methods.

## 5. Troubleshooting

**Issue 1: Flask HTTP 500 error**

The application could not resolve Redis because the Redis Service was missing from the `task6` namespace.

**Solution:** Deployed Redis and created its ClusterIP Service.

**Issue 2: Ingress Controller initialization delay**

The controller initially remained in `ContainerCreating` because the admission Secret was unavailable and the controller image was being pulled.

**Solution:** The admission Secret became available, the image pull completed, and the controller reached Running status.

## 6. Conclusion

Successfully exposed and tested the Flask application using ClusterIP, NodePort, and NGINX Ingress. Verified Kubernetes resources and demonstrated hostname-based routing and application connectivity.

## 7. Screenshots

Screenshots of ClusterIP, NodePort, Ingress, and Kubernetes resource verification are included in the `screenshots/` directory.
