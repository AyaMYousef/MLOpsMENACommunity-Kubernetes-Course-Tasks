# Task 3 – Kubernetes Web Application with MySQL Replication

## Overview

This task deploys a containerized web application on a multi-node Kubernetes cluster. It builds on the previous task by introducing a Calico-enabled cluster, Helm-based deployment, role-based access control (RBAC), persistent storage, MySQL replication, and Kubernetes NetworkPolicies.

The application uses a MySQL primary instance for write operations and two read replicas for read operations.

## Architecture

![Architecture](images/architecture.png)

### Main components

- **Kubernetes:** Three-node Minikube cluster using the Docker driver.
- **CNI:** Calico for pod networking and NetworkPolicy enforcement.
- **Web application:** Python application deployed with two replicas.
- **Database:** One MySQL primary and two MySQL read replicas.
- **Storage:** PersistentVolume and PersistentVolumeClaim for MySQL data.
- **Ingress:** Kubernetes Ingress configuration for application access.
- **Helm:** Application and infrastructure resources packaged in a Helm chart.
- **Security:** RBAC, Kubernetes Secrets, and NetworkPolicies.

## Environment

| Component | Configuration |
|---|---|
| Operating system | macOS – Apple Silicon |
| Kubernetes | v1.37.0 |
| Minikube | v1.39.0 |
| Container driver | Docker |
| Cluster profile | `task3-calico` |
| Cluster nodes | 3 |
| CNI | Calico |
| Namespace | `webapp-stack` |
| Deployment method | Helm |

The cluster uses the context:

```bash
dev-user@k8s-lab-calico
```

## Project Structure

```text
Task-3/
├── README.md
├── images/
│   └── architecture.png
├── backups/
│   ├── webapp-backup.sql
│   └── webapp-backup-calico.sql
├── webapp/
│   ├── Dockerfile
│   └── app/
│       ├── main.py
│       ├── requirements.txt
│       └── static/
├── mysql/
│   ├── Dockerfile
│   ├── conf/
│   │   └── replication.cnf
│   ├── initdb/
│   │   └── 01-setup.sh
│   └── schema/
│       └── schema.sql
├── webapp-stack/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── ingress.yaml
│       ├── mysql-read.yaml
│       ├── mysql-secret.yaml
│       ├── mysql.yaml
│       ├── network-policy.yaml
│       ├── storage.yaml
│       ├── webapp-config.yaml
│       └── webapp.yaml
├── dev-user-csr.yaml
├── ingress.yaml
├── mysql-read.yaml
├── mysql-secret.yaml
├── mysql.yaml
├── network-policy.yaml
├── rbac.yaml
├── storage.yaml
├── webapp-config.yaml
└── webapp.yaml
```

## Implementation

### 1. Cluster Setup and Networking

Created a three-node Minikube cluster using the Docker driver and configured Calico as the Container Network Interface (CNI).

The cluster contains:

- One control-plane node.
- Two worker nodes.
- Calico node agents.
- Calico Kubernetes controllers.

The cluster was verified with:

```bash
kubectl get nodes
kubectl get pods -n kube-system
```

### 2. Container Images

Built the application and MySQL container images locally:

- `webapp-api:task3`
- `webapp-mysql:task3`

Loaded both images into the Minikube cluster.

### 3. Persistent Storage

Configured a PersistentVolume and PersistentVolumeClaim for MySQL.

The persistent volume uses node affinity to associate the local storage with the selected worker node.

Verified the storage resources using:

```bash
kubectl get pv
kubectl get pvc -n webapp-stack
```

### 4. MySQL Primary and Read Replicas

Deployed:

- One MySQL primary for database writes.
- Two MySQL read replicas for database reads.

The replicas use MySQL replication with GTID auto-positioning.

Replication status can be checked with:

```bash
kubectl exec -n webapp-stack deploy/mysql-read -- \
  mysql -uroot -p -e "SHOW REPLICA STATUS\G"
```

The important fields include:

- `Replica_IO_Running`
- `Replica_SQL_Running`
- `Seconds_Behind_Source`
- `Last_IO_Error`
- `Last_SQL_Error`

### 5. Backup and Restore

Created a database backup from the previous task and retained the original backup file.

For restoring into the new cluster, created a separate SQL file with the old GTID and binary-log control statements removed. This avoids importing the previous cluster's GTID state into the new replication environment.

Backup files:

```text
backups/
├── webapp-backup.sql
└── webapp-backup-calico.sql
```

Restored the database into the new MySQL primary:

```bash
kubectl exec -i -n webapp-stack deploy/mysql-write -- \
  mysql -uroot -p < backups/webapp-backup-calico.sql
```

The restored database was queried on the primary. The next verification step is confirming that the restored records are visible on both read replicas.

### 6. Web Application

Deployed two application replicas.

The application separates database operations:

- Write operations connect to `mysql-write`.
- Read operations connect to `mysql-read`.

Available application endpoints include:

| Endpoint | Purpose |
|---|---|
| `/health` | Application health check |
| `/api/info` | Application and database configuration |
| `/api/messages` | Retrieve messages from the read database |

### 7. RBAC

Created a Kubernetes user named `dev-user` using a Certificate Signing Request (CSR).

Configured permissions through:

- Role
- RoleBinding
- ClusterRole
- ClusterRoleBinding

The user is associated with the `webapp-devs` group and has namespace-level application permissions and the configured PersistentVolume management permissions.

The user identity can be checked using:

```bash
kubectl auth whoami --context=dev-user@k8s-lab-calico
```

### 8. NetworkPolicy

Created a NetworkPolicy named `mysql-allow-app`.

The policy allows MySQL ingress traffic on TCP port `3306` from:

- Web application pods.
- MySQL pods, allowing replication traffic.

Other pods in the namespace should not be able to connect to MySQL unless explicitly permitted by another policy.

NetworkPolicy enforcement must be verified with both an authorized application connection and an unauthorized test pod.

### 9. Helm Deployment

Packaged the application resources into the `webapp-stack` Helm chart.

Validated and deployed the chart:

```bash
helm lint ./webapp-stack

helm upgrade --install webapp ./webapp-stack \
  --namespace webapp-stack \
  --create-namespace
```

Check the deployment:

```bash
helm list -n webapp-stack

kubectl get all -n webapp-stack
```


## Screenshots

This section provides visual evidence of the Kubernetes deployment, infrastructure configuration, security controls, and application resources.

### 1. Kubernetes Cluster and Calico Networking

![Kubernetes Cluster and Calico](images/screenshots/01-cluster-calico.png)

Three-node Minikube cluster with Calico networking components running.

### 2. Helm Deployment and Workloads

![Helm Deployment and Workloads](images/screenshots/02-helm-deployments.png)

Helm release and Kubernetes workloads, including the web application, MySQL primary, and read replicas.

### 3. Persistent Storage

![Persistent Volume and Claim](images/screenshots/03-persistent-storage.png)

PersistentVolume and PersistentVolumeClaim status, showing successful storage binding.

### 4. RBAC Configuration

![RBAC Permissions](images/screenshots/04-rbac-permissions.png)

Authenticated developer identity, namespace-level permissions, and restricted cluster-level access.

### 5. NetworkPolicy

![MySQL NetworkPolicy](images/screenshots/05-network-policy.png)

MySQL ingress policy allowing TCP traffic on port 3306 from authorized application and MySQL pods.

### 6. Application Services

![Application Services](images/screenshots/06-application-services.png)

Kubernetes Services and running web application replicas.

### Screenshot Directory

```text
images/
├── architecture.png
└── screenshots/
    ├── 01-cluster-calico.png
    ├── 02-helm-deployments.png
    ├── 03-persistent-storage.png
    ├── 04-rbac-permissions.png
    ├── 05-network-policy.png
    └── 06-application-services.png
```

*Note: Screenshots are stored in the repository and displayed directly in this README using relative image paths.*



