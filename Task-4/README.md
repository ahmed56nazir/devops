# Task 4 – Stateful Applications and Persistent Storage

## Objective
Deploy MySQL as a StatefulSet and phpMyAdmin as a Deployment.
Configure PersistentVolume (PV) and PersistentVolumeClaim (PVC)
to ensure database data persists after Pod deletion.

## 1. PersistentVolume and PersistentVolumeClaim

Created a 2Gi PersistentVolume named mysql-pv using hostPath storage.
Created a 2Gi PersistentVolumeClaim named mysql-pvc in namespace task4.

Both resources successfully reached the Bound state.

## 2. MySQL StatefulSet

Deployed MySQL 8.0 using a StatefulSet named mysql.

- Namespace: task4
- Replicas: 1
- Database: devopsdb
- Storage mount: /var/lib/mysql
- PVC: mysql-pvc

## 3. phpMyAdmin Deployment

Deployed phpMyAdmin 5.2 as a Deployment.

- Replicas: 1
- Service: NodePort
- NodePort: 30080
- MySQL host: mysql
- MySQL port: 3306

Accessed phpMyAdmin through local port forwarding.

## 4. Sample Database

Created database devopsdb and table students.

Inserted the following records:

| ID | Name  | Course       |
|----|-------|--------------|
| 1  | Ahmed | Cloud DevOps |
| 2  | Ali   | Kubernetes   |
| 3  | Sara  | Docker       |

## 5. Data Persistence Test

Deleted the MySQL Pod using:

kubectl delete pod mysql-0 -n task4

The StatefulSet automatically recreated the Pod.

After recreation, queried the students table again.
All three records were present.

This verified that database data persisted through Pod deletion.

## 6. PV-PVC Architecture

1. PersistentVolume provides the underlying storage.
2. PersistentVolumeClaim requests storage from the PV.
3. Kubernetes binds the PVC to the matching PV.
4. MySQL mounts the PVC at /var/lib/mysql.
5. Database files remain in persistent storage when the Pod is recreated.

## 7. Verification Commands

kubectl get pods -n task4
kubectl get pv,pvc -n task4
kubectl get all -n task4
kubectl exec -it mysql-0 -n task4 -- mysql -uroot -p

## Result

MySQL StatefulSet and phpMyAdmin Deployment were successfully
deployed. PV and PVC were Bound, and database records remained
available after MySQL Pod deletion and recreation.

Task 4 completed successfully.
