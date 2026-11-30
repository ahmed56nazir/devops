# Task 3 – Kubernetes Scheduling, Resources and Node Management

## 1. Deployment Configuration

Created a Kubernetes Deployment named `hello` with two replicas using the nginx:alpine image.

Configured:
- Deployment strategy: RollingUpdate
- Pod anti-affinity: Required
- Topology key: kubernetes.io/hostname

Initially, Kubernetes scheduled the two Pods on separate nodes.

## 2. Node Labeling and Scheduling

Labeled the worker node:

disktype=ssd

Created an updated deployment configuration by removing pod anti-affinity and adding a nodeSelector.

Both Pods were successfully scheduled on minikube-m02.

## 3. Node Resource Investigation

Inspected worker node resources using kubectl describe node.

Worker node:
- CPU capacity: 18 cores
- Memory capacity: Approximately 6.6 GiB
- Pod capacity: 110
- Status: Ready

## 4. Resource Requests and Limits

Configured the following container resources:

| Resource | Request | Limit |
|---|---|---|
| CPU | 100m | 250m |
| Memory | 64Mi | 128Mi |

Pod QoS Class: Burstable.

## 5. Node Drain and Recovery

Drained minikube-m02 using a selective Pod selector.

Both hello Pods were evicted, and Kubernetes automatically created replacement Pods.

The replacement Pods remained Pending because the worker node was cordoned and the deployment required the disktype=ssd label.

After running kubectl uncordon minikube-m02, both replacement Pods were successfully scheduled and reached Running status.

## 6. Conclusion

This task demonstrated Kubernetes deployment scheduling, pod anti-affinity, node labeling, node selectors, resource requests and limits, node draining, and automatic Pod recovery.
