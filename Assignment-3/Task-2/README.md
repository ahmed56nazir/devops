# Task 2 – Docker Compose to Kubernetes Using Kompose

## 1. Objective

The objective of this task is to convert a Docker Compose application into Kubernetes resources using Kompose, deploy the application on a Minikube cluster, scale the web service, and verify application access and service communication.

## 2. Application Overview

The application consists of two services:

- **Web:** A Flask web application running inside a Docker container.
- **Redis:** An in-memory data store used to maintain the application's visit counter.

Whenever a user accesses the web application, Redis increments the counter and returns the updated visit count.

## 3. Docker Compose Configuration

The application was configured using `compose.yaml`.

The configuration includes:

- Web image: `ahmed26nazir/compose-app:latest`
- Web port mapping: `8000:5000`
- Web restart policy: `always`
- Redis image: `redis:alpine`
- Redis port mapping: `6379:6379`

The web service uses a published Docker Hub image instead of building the image directly through Docker Compose.

## 4. Docker Image Build and Push

The Flask application image was built locally and pushed to Docker Hub.

**Docker Hub image:**

`ahmed26nazir/compose-app:latest`

This published image was used by the Kubernetes web Deployment.

## 5. Conversion Using Kompose

Kompose was used to convert the Docker Compose configuration into Kubernetes YAML manifests.

Command:

```bash
kompose convert -f ../compose.yaml
```

The following Kubernetes manifest files were generated:

- `web-deployment.yaml`
- `web-service.yaml`
- `redis-deployment.yaml`
- `redis-service.yaml`

These files define the Deployments and Services required to run the application in Kubernetes.

## 6. Kubernetes Deployment

The generated Kubernetes resources were deployed using:

```bash
kubectl apply -f .
```

The command created the web and Redis Deployments and their corresponding Services.

The resources were checked using:

```bash
kubectl get deployments
kubectl get services
kubectl get pods
```

## 7. Scaling the Web Deployment

The web Deployment was initially configured with one replica. It was scaled to three replicas using:

```bash
kubectl scale deployment web --replicas=3
```

The Deployment status was verified using:

```bash
kubectl get deployments
```

Pod distribution was checked using:

```bash
kubectl get pods -o wide
```

Three web Pods were running across the two-node Minikube cluster.

## 8. Service and Load-Balancing Verification

The web Service endpoints were checked using:

```bash
kubectl get endpoints web
```

The output showed three web Pod endpoints registered with the Service.

The application was accessed through Kubernetes port forwarding:

```bash
kubectl port-forward service/web 8080:8000
```

The application was opened in a browser at:

`http://localhost:8080`

Multiple requests were sent to test application responses:

```bash
for i in {1..10}; do curl -s http://localhost:8080; done
```

The application responded successfully, and the Redis visit counter increased across requests.

The three registered endpoints demonstrated that the Kubernetes Service had the web replicas available as backends.

## 9. Troubleshooting

### Issue: Web Pods Entered CrashLoopBackOff

**Problem:**

After scaling the web Deployment, the web Pods entered the `CrashLoopBackOff` state.

**Cause:**

Kubernetes automatically created an environment variable named `REDIS_PORT`, containing a TCP URL rather than a numeric port value. The application attempted to convert this value into an integer, resulting in a `ValueError`.

**Solution:**

The application code was modified to use a separate environment variable named `REDIS_SERVICE_PORT` for the Redis port.

The Docker image was rebuilt and pushed to Docker Hub. The Kubernetes Deployment was then restarted.

Commands:

```bash
kubectl rollout restart deployment web
kubectl rollout status deployment web
```

**Result:**

The updated web Pods started successfully and reached the `Running` state.

## 10. Docker Compose vs Kubernetes

| Docker Compose | Kubernetes |
|---|---|
| Runs containers using Compose services. | Runs containers inside Pods. |
| Uses a `compose.yaml` file. | Uses Kubernetes YAML manifests. |
| Scaling is managed through Compose. | Scaling is managed through Deployments. |
| Uses Docker networking. | Uses Kubernetes Services and cluster networking. |
| Uses restart policies for container recovery. | Uses controllers to maintain the desired number of Pods. |
| Suitable for simpler container environments. | Suitable for container orchestration and scalable applications. |

## 11. Conclusion

The Flask and Redis application was successfully converted from Docker Compose to Kubernetes using Kompose.

The generated Kubernetes resources were deployed on the Minikube cluster. The web application was scaled to three replicas, and its availability was verified through the Kubernetes Service.

The application was also tested through port forwarding and multiple HTTP requests. A CrashLoopBackOff issue was identified and resolved by correcting the Redis port environment variable.

This task demonstrated Docker Compose conversion, Docker image publishing, Kubernetes Deployments, Services, scaling, service endpoints, and troubleshooting.
