# Kubernetes 3-Tier Application

A hands-on Kubernetes project that deploys a simple three-tier application using Minikube.

The application consists of a frontend, backend, and MySQL database running inside Kubernetes.

## Architecture

```text
                         User
                          |
                          | HTTP
                          v
                  Frontend NodePort
                          |
                          v
                    Frontend Nginx
                       3 replicas
                          |
                          | /api
                          v
                 Backend ClusterIP
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
          Backend     Backend     Backend
            Pod         Pod         Pod
              \           |           /
               +----------+----------+
                          |
                          v
                    MySQL Service
                          |
              +-----------+-----------+
              |           |           |
              v           v           v
           mysql-0     mysql-1     mysql-2
              |           |           |
             PVC         PVC         PVC
```

## Project Structure

```text
test/
│
├── frontend/
│   ├── Dockerfile
│   ├── index.html
│   └── nginx.conf
│
├── mysql.yml
├── mysql-service.yml
├── backend.yml
├── backend-service.yml
├── frontend.yml
├── configmap.yml
├── secret.example.yml
└── README.md
```

## Technologies

* Kubernetes
* Minikube
* Docker
* Nginx
* MySQL
* YAML
* Linux

## Kubernetes Concepts Practiced

### Workloads

* Pods
* Deployments
* ReplicaSets
* StatefulSets
* Rolling updates

### Networking

* ClusterIP Services
* NodePort Services
* Kubernetes DNS / service discovery
* Service selectors

### Configuration

* ConfigMaps
* Secrets
* Environment variables

### Storage

* PersistentVolumes (PV)
* PersistentVolumeClaims (PVC)
* StorageClasses
* Dynamic provisioning
* StatefulSet `volumeClaimTemplates`
* Volume mounts

## Application Architecture

### Frontend

The frontend uses a custom Nginx Docker image.

The image contains:

```text
frontend/
├── Dockerfile
├── index.html
└── nginx.conf
```

Nginx serves the HTML frontend and acts as a reverse proxy for backend requests.

Example:

```nginx
location /api {
    proxy_pass http://test-backend-service:5000;
}
```

The frontend is exposed outside the Kubernetes cluster using a NodePort Service.

### Backend

The backend runs as a Kubernetes Deployment with three replicas.

It is exposed using a ClusterIP Service:

```text
test-backend-service:5000
```

The backend is not directly exposed to the user.

The frontend communicates with the backend through the internal Kubernetes Service.

### MySQL

MySQL runs as a StatefulSet with three replicas.

Each StatefulSet Pod receives its own PersistentVolumeClaim through `volumeClaimTemplates`.

```text
mysql-0 → PVC → PV
mysql-1 → PVC → PV
mysql-2 → PVC → PV
```

The database is accessed internally through a ClusterIP Service.

## Request Flow

The user only accesses the frontend:

```text
Browser
   |
   | HTTP
   v
Frontend NodePort
   |
   v
Frontend Nginx
   |
   | /api
   v
Backend ClusterIP
   |
   +---- Backend Pod
   +---- Backend Pod
   +---- Backend Pod
```

The backend and database remain internal to the Kubernetes cluster.

## Storage Flow

The MySQL StatefulSet uses `volumeClaimTemplates`:

```text
StatefulSet
     |
     +---- mysql-0 → PVC → PV
     |
     +---- mysql-1 → PVC → PV
     |
     +---- mysql-2 → PVC → PV
```

The Minikube `standard` StorageClass dynamically provisions the PersistentVolumes.

## Configuration

The application uses:

* ConfigMap for non-sensitive configuration
* Secret for sensitive values

The Secret file containing real credentials should not be committed to GitHub.

Use `secret.example.yml` as a template instead.

## Running the Project

Start Minikube:

```bash
minikube start
```

Check the cluster:

```bash
kubectl get nodes
```

Apply the configuration:

```bash
kubectl apply -f configmap.yml
kubectl apply -f secret.yml
```

Deploy MySQL:

```bash
kubectl apply -f mysql.yml
kubectl apply -f mysql-service.yml
```

Deploy the backend:

```bash
kubectl apply -f backend.yml
kubectl apply -f backend-service.yml
```

Deploy the frontend:

```bash
kubectl apply -f frontend.yml
```

Check the Pods:

```bash
kubectl get pods
```

Check Services:

```bash
kubectl get svc
```

Check persistent storage:

```bash
kubectl get pvc
kubectl get pv
```

## Accessing the Application

Get the Minikube IP:

```bash
minikube ip
```

Then access the frontend through the NodePort:

```text
http://<minikube-ip>:30080
```

The frontend can then communicate with the backend through:

```text
test-backend-service:5000
```

## Troubleshooting

During development, several real Kubernetes issues were encountered and resolved.

### ImagePullBackOff

The custom frontend image was not initially available to the Minikube node.

The image was loaded into Minikube:

```bash
minikube image load my-frontend:latest
```

The Deployment uses:

```yaml
imagePullPolicy: Never
```

for the locally loaded image.

### CrashLoopBackOff

Containers were investigated using:

```bash
kubectl logs <pod>
```

and:

```bash
kubectl describe pod <pod>
```

### Kubernetes DNS

The frontend initially attempted to connect to:

```text
backend-service
```

while the actual Kubernetes Service was:

```text
test-backend-service
```

After correcting the Nginx configuration, the frontend was able to communicate with the backend through Kubernetes service discovery.

## Useful Commands

View Pods belonging to the frontend:

```bash
kubectl get pods -l app=frontend
```

View Pods belonging to the backend:

```bash
kubectl get pods -l app=backend
```

View a Deployment:

```bash
kubectl get deployment
```

View ReplicaSets:

```bash
kubectl get rs
```

View StatefulSets:

```bash
kubectl get statefulset
```

View Services:

```bash
kubectl get svc
```

View backend endpoints:

```bash
kubectl get endpoints test-backend-service
```

Restart a Deployment:

```bash
kubectl rollout restart deployment test-frontend
```

View logs:

```bash
kubectl logs <pod-name>
```

## Learning Outcomes

This project helped demonstrate how Kubernetes resources work together to deploy a multi-tier application.

Key relationships practiced:

```text
Deployment
    ↓
ReplicaSet
    ↓
Pods
```

```text
StatefulSet
    ↓
Pods
    ↓
PVCs
    ↓
Persistent Storage
```

```text
Service
    ↓
Selector
    ↓
Pods
```

The project also demonstrated the difference between:

* NodePort for external access
* ClusterIP for internal communication
* Deployment for stateless workloads
* StatefulSet for stateful workloads
* PVC/PV for persistent storage

## Future Improvements

Possible future improvements include:

* Kubernetes Ingress
* Liveness and readiness probes
* Resource requests and limits
* Horizontal Pod Autoscaler
* Prometheus and Grafana monitoring
* Centralized logging
* TLS/HTTPS
* CI/CD pipeline
* Deployment to AWS EKS

## Author

Tauqeer Ali

Hands-on Kubernetes and DevOps learning project.
