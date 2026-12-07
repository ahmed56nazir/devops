# Task 5 — Kubernetes ConfigMaps and Secrets

## Overview

This task demonstrates how Kubernetes ConfigMaps and Secrets manage application configuration and sensitive information. Both resources are consumed by a Kubernetes Pod through environment variables and mounted volumes.

**Namespace:** `task5`  
**Pod:** `config-secret-pod`  
**ConfigMap:** `app-config`  
**Secret:** `app-secret`  
**Container Image:** `busybox:1.36`

## Question 26 — Create ConfigMap and Secret

### 1. ConfigMap

Created `configmap.yaml` containing four non-sensitive configuration values:

- `APP_NAME`
- `APP_ENV`
- `APP_VERSION`
- `WELCOME_MESSAGE`

Applied the manifest:

```bash
kubectl apply -f configmap.yaml
kubectl get configmap -n task5
kubectl describe configmap app-config -n task5
```

### 2. Secret

Created an Opaque Secret named `app-secret` containing:

- `DB_USER`
- `DB_PASSWORD`

Applied and verified the Secret:

```bash
kubectl apply -f secret.yaml
kubectl get secrets -n task5
kubectl describe secret app-secret -n task5
```

Secret values were not displayed during verification.

## Question 27 — Use ConfigMap and Secret

Created `app-pod.yaml` to consume both resources.

### Environment variables

Used `envFrom` with:

- `configMapRef`
- `secretRef`

Verified ConfigMap environment variables:

```bash
kubectl exec -n task5 config-secret-pod -- printenv APP_NAME APP_ENV APP_VERSION WELCOME_MESSAGE
```

Verified Secret environment variables without displaying their values:

```bash
kubectl exec -n task5 config-secret-pod -- sh -c 'test -n "$DB_USER" && test -n "$DB_PASSWORD" && echo "Both Secret environment variables are present."'
```

### Volume mounting

Mounted the ConfigMap at:

`/etc/config`

Mounted the Secret at:

`/etc/secrets`

Verification commands:

```bash
kubectl exec -n task5 config-secret-pod -- ls -l /etc/config
kubectl exec -n task5 config-secret-pod -- ls -l /etc/secrets
```

Both resources were successfully mounted as files inside the container.

## Question 28 — Update ConfigMap and Observe Behavior

Initially, `APP_VERSION` was set to `1.0`.

Updated the ConfigMap to:

- `APP_VERSION: "2.0"`
- `WELCOME_MESSAGE: "ConfigMap updated successfully"`

Applied the changes:

```bash
kubectl apply -f configmap.yaml
kubectl describe configmap app-config -n task5
```

### Observation 1: Mounted files update automatically

Checked the mounted files:

```bash
kubectl exec -n task5 config-secret-pod -- cat /etc/config/APP_VERSION
kubectl exec -n task5 config-secret-pod -- cat /etc/config/WELCOME_MESSAGE
```

**Result:** The mounted files reflected the updated values without restarting the Pod.

### Observation 2: Environment variables do not update automatically

Checked the existing environment variable:

```bash
kubectl exec -n task5 config-secret-pod -- printenv APP_VERSION
```

**Result:** The environment variable still showed `1.0`.

### Observation 3: Recreate the Pod

Deleted and recreated the Pod:

```bash
kubectl delete pod config-secret-pod -n task5
kubectl apply -f app-pod.yaml
kubectl get pods -n task5
```

Verified the environment variables:

```bash
kubectl exec -n task5 config-secret-pod -- printenv APP_VERSION WELCOME_MESSAGE
```

**Result:**

```text
2.0
ConfigMap updated successfully
```

This demonstrated that environment variables receive updated ConfigMap values when a new Pod is created.

## Question 29 — Compare ConfigMap and Secret

| Feature | ConfigMap | Secret |
|---|---|---|
| Purpose | Non-sensitive configuration | Sensitive information |
| Example | Application name and version | Database username and password |
| Environment variables | Supported | Supported |
| Volume mounting | Supported | Supported |
| Default representation | Plain text | Base64-encoded |
| Encryption at rest | Not enabled by default | Not enabled by default |
| Access control | Kubernetes RBAC | Kubernetes RBAC |

**Security note:** Base64 encoding is not encryption. Kubernetes Secrets should be protected through appropriate RBAC permissions and encryption at rest.

## Final Verification

Verified all Task 5 resources:

```bash
kubectl get all -n task5
kubectl get configmap,secrets,pods -n task5
```

Final results:

- ConfigMap `app-config`: Created successfully.
- Secret `app-secret`: Created successfully.
- Pod `config-secret-pod`: Running.
- Pod readiness: `1/1`.
- Pod restarts: `0`.

## Screenshots

The `screenshots/` directory contains 12 screenshots documenting:

1. ConfigMap creation.
2. Secret creation.
3. Pod deployment.
4. ConfigMap environment variables.
5. Secret environment variables.
6. ConfigMap volume mounting.
7. Secret volume mounting.
8. ConfigMap update.
9. Automatic mounted-file updates.
10. Environment variables retaining old values.
11. Pod recreation and updated environment variables.
12. Final resource verification.

## Conclusion

All requirements of Task 5 (Questions 26–29) were successfully implemented and verified.

This task demonstrated the creation, configuration, consumption, updating, and comparison of Kubernetes ConfigMaps and Secrets.
