# Task 2: Docker Hub and Kubernetes Deployment with Kube-Eagle Monitoring

## 1. Introduction

The objective of this task is to upload a custom Docker image to Docker Hub, deploy the application on a Kubernetes cluster using Minikube, expose the application through NGINX Ingress, and configure Kubernetes monitoring using the Kube-Eagle Helm chart.

For this task, MailHog was used as the application. MailHog is an email testing tool that provides a web interface for viewing emails sent through its SMTP server.

## 2. Technologies Used

- Docker
- Docker Hub
- Kubernetes
- Minikube
- kubectl
- Helm
- NGINX Ingress Controller
- Metrics Server
- Kube-Eagle
- Ubuntu Linux

## 3. Docker Hub Image

The custom MailHog Docker image was uploaded to Docker Hub.

**Docker Hub Repository:**

https://hub.docker.com/r/ahmed26nazir/mailhog-custom

**Image name:**

```bash
ahmed26nazir/mailhog-custom:v1
```

### Docker Login

```bash
docker login -u ahmed26nazir
```

### Tag Docker Image

```bash
docker tag mailhog-custom:v1 ahmed26nazir/mailhog-custom:v1
```

### Push Image to Docker Hub

```bash
docker push ahmed26nazir/mailhog-custom:v1
```

The image was successfully uploaded to Docker Hub.

**Screenshot:** `01_DockerHub_Image_Push.png`

## 4. Kubernetes Cluster Setup

Minikube was used to create a local Kubernetes cluster.

### Start Minikube

```bash
minikube start
```

### Verify Cluster Nodes

```bash
kubectl get nodes
```

Both Minikube nodes were successfully started and reached the Ready state.

**Screenshot:** `02_Kubernetes_Nodes.png`

## 5. MailHog Kubernetes Deployment

A separate namespace named `task2` was created for the MailHog application.

### Create Namespace

```bash
kubectl create namespace task2
```

### Deployment Configuration

File: `kubernetes/deployment.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mailhog
  namespace: task2
spec:
  replicas: 1
  selector:
    matchLabels:
      app: mailhog
  template:
    metadata:
      labels:
        app: mailhog
    spec:
      containers:
        - name: mailhog
          image: ahmed26nazir/mailhog-custom:v1
          ports:
            - name: smtp
              containerPort: 1025
            - name: web
              containerPort: 8025
```

### Apply Deployment

```bash
kubectl apply -f project/task2/kubernetes/deployment.yaml
```

### Verify Deployment

```bash
kubectl get pods -n task2
```

The MailHog pod was successfully created and reached the Running state.

**Screenshot:** `03_MailHog_Deployment.png`

## 6. Kubernetes Service

A ClusterIP service was created to expose the MailHog pod internally within the Kubernetes cluster.

File: `kubernetes/service.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mailhog
  namespace: task2
spec:
  selector:
    app: mailhog
  ports:
    - name: smtp
      port: 1025
      targetPort: 1025
    - name: web
      port: 8025
      targetPort: 8025
  type: ClusterIP
```

### Apply Service

```bash
kubectl apply -f project/task2/kubernetes/service.yaml
```

### Verify Service

```bash
kubectl get svc -n task2
```

The service exposes:

| Port | Purpose |
|---|---|
| 1025 | SMTP |
| 8025 | Web Interface |

**Screenshot:** `04_MailHog_Service.png`

## 7. NGINX Ingress Configuration for MailHog

NGINX Ingress Controller was used to make the MailHog web interface accessible through a hostname.

File: `kubernetes/ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: mailhog
  namespace: task2
spec:
  ingressClassName: nginx
  rules:
    - host: mailhog.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: mailhog
                port:
                  number: 8025
```

### Apply Ingress

```bash
kubectl apply -f project/task2/kubernetes/ingress.yaml
```

### Configure Local Hostname

The following entry was added to `/etc/hosts`:

```text
192.168.49.2 mailhog.local
```

The application was accessed through:

```text
http://mailhog.local
```

The MailHog web interface loaded successfully through NGINX Ingress.

**Screenshot:** `05_MailHog_NGINX_Ingress.png`

## 8. Kubernetes Metrics Server

Metrics Server was installed to collect CPU and memory resource metrics from Kubernetes nodes and pods.

### Add Helm Repository

```bash
helm repo add metrics-server https://kubernetes-sigs.github.io/metrics-server/
```

### Update Helm Repositories

```bash
helm repo update
```

### Install Metrics Server

```bash
helm upgrade --install metrics-server metrics-server/metrics-server -n kube-system
```

### Resolve Kubelet TLS Verification Issue

Initially, Metrics Server could not verify the kubelet certificates on Minikube nodes.

The following argument was added for the local development cluster:

```bash
kubectl patch deployment metrics-server -n kube-system --type='json' -p='[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'
```

### Verify Metrics Server

```bash
kubectl rollout status deployment/metrics-server -n kube-system
```

### Display Node Resource Usage

```bash
kubectl top nodes
```

### Display Pod Resource Usage

```bash
kubectl top pods -A
```

Both commands successfully displayed CPU and memory usage.

**Screenshot:** `06_Helm_Metrics_Server_Installation.png`

## 9. Kube-Eagle Monitoring Installation

Kube-Eagle was installed using its Helm chart to monitor Kubernetes node and pod resource usage.

### Add Kube-Eagle Helm Repository

```bash
helm repo add kube-eagle https://raw.githubusercontent.com/cloudworkz/kube-eagle-helm-chart/master
```

### Update Helm Repositories

```bash
helm repo update
```

### Search Available Kube-Eagle Chart

```bash
helm search repo kube-eagle
```

The following chart was found:

- Chart: `kube-eagle/kube-eagle`
- Chart Version: `2.0.0`
- Application Version: `1.1.4`

### Install Kube-Eagle

```bash
helm install kube-eagle kube-eagle/kube-eagle -n monitoring --create-namespace
```

The Helm release was successfully deployed in the `monitoring` namespace.

### Handle Image Pull Timeout

Initially, the Kube-Eagle container image download timed out because of network connectivity limitations.

The image was manually pulled inside the Minikube node:

```bash
minikube ssh -- sudo crictl pull quay.io/google-cloud-tools/kube-eagle:1.1.4
```

After downloading the image, the Kubernetes pod successfully started.

### Verify Kube-Eagle Pod

```bash
kubectl get pods -n monitoring
```

The Kube-Eagle pod reached the `Running` state with `1/1` containers ready.

**Screenshot:** `07_Kube_Eagle_Pod_Service.png`

## 10. Kube-Eagle Service

The Helm chart automatically created a Kubernetes ClusterIP service.

The service was verified using:

```bash
kubectl get svc -n monitoring
```

Service details:

| Property | Value |
|---|---|
| Service Name | kube-eagle |
| Namespace | monitoring |
| Type | ClusterIP |
| Port | 8080 |

## 11. NGINX Ingress for Kube-Eagle

An additional Ingress resource was created to expose Kube-Eagle through the existing NGINX Ingress Controller.

File: `kubernetes/kube-eagle-ingress.yaml`

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: kube-eagle
  namespace: monitoring
spec:
  ingressClassName: nginx
  rules:
    - host: kube-eagle.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: kube-eagle
                port:
                  number: 8080
```

### Apply Ingress

```bash
kubectl apply -f project/task2/kubernetes/kube-eagle-ingress.yaml
```

### Configure Local Hostname

The following entry was added to `/etc/hosts`:

```text
192.168.49.2 kube-eagle.local
```

**Screenshot:** `08_Kube_Eagle_NGINX_Ingress.png`

## 12. Kube-Eagle Verification

Kube-Eagle was tested through the browser using the NGINX Ingress hostname.

### Health Endpoint

URL:

```text
http://kube-eagle.local/health
```

Response:

```text
Ok
```

This confirmed that Kube-Eagle was running and its health endpoint was accessible.

**Screenshot:** `10_Kube_Eagle_Health.png`

### Metrics Endpoint

URL:

```text
http://kube-eagle.local/metrics
```

The endpoint successfully displayed monitoring metrics in Prometheus exposition format, including:

- Node CPU and memory information.
- Pod resource usage.
- Container resource requests and limits.
- Kubernetes resource information.

**Screenshot:** `09_Kube_Eagle_Metrics.png`

## 13. Final Verification Commands

The following commands can be used to verify the deployment:

```bash
kubectl get nodes
```

```bash
kubectl get pods -n task2
```

```bash
kubectl get svc -n task2
```

```bash
kubectl get ingress -n task2
```

```bash
kubectl get pods -n monitoring
```

```bash
kubectl get svc -n monitoring
```

```bash
kubectl get ingress -n monitoring
```

```bash
helm list -n monitoring
```

```bash
kubectl top nodes
```

```bash
kubectl top pods -A
```

## 14. Project Structure

```text
task2/
│
├── README.md
│
├── kubernetes/
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingress.yaml
│   └── kube-eagle-ingress.yaml
│
└── screenshots/
    ├── 01_DockerHub_Image_Push.png
    ├── 02_Kubernetes_Nodes.png
    ├── 03_MailHog_Deployment.png
    ├── 04_MailHog_Service.png
    ├── 05_MailHog_NGINX_Ingress.png
    ├── 06_Helm_Metrics_Server_Installation.png
    ├── 07_Kube_Eagle_Pod_Service.png
    ├── 08_Kube_Eagle_NGINX_Ingress.png
    ├── 09_Kube_Eagle_Metrics.png
    └── 10_Kube_Eagle_Health.png
```

## 15. Conclusion

In this task, a custom MailHog Docker image was uploaded to Docker Hub and deployed on a local Kubernetes cluster using Minikube.

A Kubernetes Deployment and ClusterIP Service were created to manage and expose the application internally. NGINX Ingress was configured to provide browser access through a local hostname.

For monitoring, Metrics Server was installed and verified to collect node and pod resource usage. Kube-Eagle was subsequently deployed using Helm and exposed through NGINX Ingress.

Both the Kube-Eagle health endpoint and metrics endpoint were successfully tested through the browser.

This task provided practical experience with Docker image distribution, Kubernetes deployments, services, ingress configuration, Helm package management, and Kubernetes resource monitoring.
