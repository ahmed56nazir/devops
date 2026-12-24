# Task 7 — Kubernetes Troubleshooting

## Assignment Questions

**Q33:** Fix intentionally broken Kubernetes manifests.

**Q34:** Document the issue, diagnosis, and resolution with evidence.

## 1. Introduction

This task demonstrates troubleshooting and fixing intentionally introduced errors in Kubernetes manifests.

Since no specific broken manifests were supplied with the assignment, two controlled troubleshooting scenarios were created in a dedicated Kubernetes namespace named `task7`.

The scenarios demonstrate:

1. ImagePullBackOff caused by an invalid container image tag.
2. Service connectivity failure caused by an incorrect Service selector.

## 2. Environment

- Operating System: Ubuntu 26.04.1 LTS
- Container Platform: Docker
- Kubernetes Distribution: Minikube
- Kubernetes Nodes: 1 Control Plane and 1 Worker
- Namespace: task7
- Container Image: nginx:1.27

## 3. Scenario 1 — ImagePullBackOff

### 3.1 Problem

An intentionally incorrect image tag was specified in the Deployment manifest.

Broken configuration:

```yaml
image: nginx:invalid-task7-tag
```

The broken Deployment was applied using:

```bash
kubectl apply -f pod-broken.yaml
```

The Pod initially entered `ErrImagePull` and subsequently `ImagePullBackOff`.

### 3.2 Diagnosis

The following command was used to inspect the Pod:

```bash
kubectl describe pod -n task7 <pod-name>
```

The Events section showed:

```text
Failed to pull image "nginx:invalid-task7-tag"
docker.io/library/nginx:invalid-task7-tag: not found
Error: ImagePullBackOff
```

**Root Cause:** The specified image tag did not exist in Docker Hub. Kubernetes could not download the requested container image.

### 3.3 Resolution

The image reference was corrected:

```yaml
image: nginx:1.27
```

The corrected Deployment manifest was applied:

```bash
kubectl apply -f pod-fixed.yaml
```

### 3.4 Verification

```bash
kubectl get deployments,pods -n task7
```

```bash
kubectl rollout status deployment/broken-web -n task7
```

**Result:**

- Deployment became Ready.
- New Pod reached Running status.
- Container became Ready (1/1).
- Deployment rollout completed successfully.

## 4. Scenario 2 — Service Selector Mismatch

### 4.1 Problem

An intentionally incorrect selector was configured in the Service manifest.

Broken configuration:

```yaml
selector:
  app: wrong-web
```

However, the actual Deployment Pod had the label:

```yaml
app: broken-web
```

The Service was created successfully, but it had no endpoints.

### 4.2 Diagnosis

The following commands were used:

```bash
kubectl get pods -n task7 --show-labels
```

```bash
kubectl get svc -n task7
```

```bash
kubectl get endpoints broken-service -n task7
```

The endpoint output showed:

```text
NAME             ENDPOINTS
broken-service   <none>
```

**Root Cause:** The Service selector did not match the Pod label. Therefore, Kubernetes could not associate the Service with the running Pod.

### 4.3 Resolution

The Service selector was corrected:

```yaml
selector:
  app: broken-web
```

The corrected Service manifest was applied:

```bash
kubectl apply -f service-fixed.yaml
```

### 4.4 Verification

```bash
kubectl get endpoints broken-service -n task7
```

The corrected endpoint was:

```text
broken-service   10.244.1.15:80
```

The Service was now correctly associated with the NGINX Pod.

### 4.5 Connectivity Test

The Service was tested using port forwarding:

```bash
kubectl port-forward service/broken-service 8084:80 -n task7
```

The application was accessed through:

```text
http://localhost:8084
```

The browser successfully displayed the NGINX Welcome page.

**Result:** The Service successfully forwarded HTTP traffic to the NGINX container.

## 5. Final Kubernetes Status

Final verification command:

```bash
kubectl get all -n task7
```

Final observed state:

| Resource | Status |
|---|---|
| Deployment | 1/1 Ready |
| NGINX Pod | 1/1 Running |
| Service | ClusterIP |
| Service Endpoint | 10.244.1.15:80 |
| Pod Restarts | 0 |

## 6. Manifest Files

| File | Description |
|---|---|
| pod-broken.yaml | Deployment with intentionally invalid image tag |
| pod-fixed.yaml | Corrected Deployment using nginx:1.27 |
| service-broken.yaml | Service with intentionally incorrect selector |
| service-fixed.yaml | Corrected Service selector |

**Note:** The broken manifests are retained for demonstration and documentation. They should not be applied in the final working environment. The fixed manifests contain the corrected configurations.

## 7. Troubleshooting Summary

| Issue | Root Cause | Resolution |
|---|---|---|
| ImagePullBackOff | Invalid NGINX image tag | Changed image to nginx:1.27 |
| Service without endpoints | Incorrect Service selector | Changed selector to app: broken-web |

## 8. Conclusion

Both intentionally introduced Kubernetes configuration errors were successfully diagnosed and resolved.

The first scenario demonstrated container image troubleshooting using Pod status and Kubernetes events.

The second scenario demonstrated Service troubleshooting using Pod labels, Service selectors, and endpoint verification.

Finally, successful HTTP connectivity was verified through port forwarding, confirming that the corrected Kubernetes resources were functioning properly.

## 9. Screenshots

The following screenshots provide evidence of the troubleshooting process and final working state.

| Screenshot | Evidence |
|---|---|
| 01-task7-namespace.png | Task 7 namespace |
| 02-imagepullbackoff.png | ImagePullBackOff error |
| 03-image-error-events.png | Image pull failure events |
| 04-image-fix.png | Corrected image configuration |
| 05-deployment-running.png | Running Deployment |
| 06-service-no-endpoints.png | Service without endpoints |
| 07-service-selector-fix.png | Corrected Service selector |
| 08-service-endpoint.png | Service endpoint available |
| 09-nginx-browser.png | Successful NGINX browser test |
| 10-final-resources.png | Final Kubernetes resource status |

All screenshots are stored in the `screenshots/` directory.
