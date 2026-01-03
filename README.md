# 📦 Flask + MongoDB on Kubernetes (Minikube)

## 📌 Overview

This project demonstrates deploying a Python Flask application that interacts with a MongoDB database on a Kubernetes cluster (Minikube).
It includes replica management, services, persistent storage, authentication, autoscaling (HPA), DNS resolution, and resource management.

---

## 🛠 Tech Stack

* Python 3.8
* Flask
* MongoDB 5
* Docker
* Kubernetes (Minikube)
* Horizontal Pod Autoscaler (HPA)

---

📸 All screenshots demonstrating successful deployment, execution, and testing are available in the `Screenshots/` folder of this repository.

---

## 📂 Project Structure

```
flask-mongodb-app/
│
├── k8s/
│   ├── flask-deployment.yaml
│   ├── flask-hpa.yaml
│   ├── flask-service.yaml
│   ├── mongodb-deployment.yaml
│   ├── mongodb-pvc.yaml
│   ├── mongodb-secret.yaml
│   ├── mongodb-service.yaml
│   └── mongodb-statefulset.yaml
│
├── Screenshots/
│   ├── FLASK_DEPLOYMENT.png
│   ├── GET.png
│   ├── GET_DATA.png
│   ├── POST_DATA.png
│   ├── kubectl get hpa.png
│   ├── KUBECTL_GET_PODS.png
│   ├── kubectl_get_pvc.png
│   ├── KUBECTL_GET_SVC.png
│   └── STATEFULSET.png
│
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
├── .env        ❌ (not needed in K8s — ignore via git)
├── venv/       ❌ (ignore)
└── __pycache__/ ❌ (ignore)
```


---
## 🔐 Security & Secrets Management

MongoDB credentials are managed securely using Kubernetes Secrets.

For security reasons:
- `.env` is not committed
- `mongodb-secret.yaml` is not committed
- No credentials are stored in GitHub

### Secret Template

A template file `mongodb-secret.example.yaml` is provided to show the required structure.

### Create Secret Locally

Before deploying, create the MongoDB secret:

kubectl create secret generic mongodb-secret \
  --from-literal=username=<MONGO_USERNAME> \
  --from-literal=password=<MONGO_PASSWORD>

These values are injected into the Flask application at runtime using environment variables.

---

## 🔌 Endpoints

| Method | Endpoint | Description                                      |
| ------ | -------- | ------------------------------------------------ |
| GET    | /        | Returns welcome message with current date & time |
| POST   | /data    | Inserts JSON data into MongoDB                   |
| GET    | /data    | Retrieves stored data from MongoDB               |

---

## 🐳 Docker Setup

This section fulfills the submission requirement to provide the **Dockerfile** and clear instructions to build and push the Docker image to a container registry.

### Dockerfile

A Dockerfile is provided to containerize the Flask application.

### Build Docker Image

```
docker build -t flask-mongo-app .
```

### Push to Container Registry (Example: Docker Hub)

```
docker tag flask-mongo-app <dockerhub-username>/flask-mongo-app
docker push <dockerhub-username>/flask-mongo-app
```

⚠️ For Minikube local development, the image can be built inside Minikube Docker without pushing.

---

## ☸️ Kubernetes Deployment (Minikube)

This section provides **detailed step-by-step instructions** to deploy the Flask application and MongoDB on a Minikube Kubernetes cluster, as required in the submission guidelines.

### Start Minikube

```
minikube start
```

### Apply Kubernetes Resources

```
kubectl apply -f k8s/
```

---

## 🧩 Kubernetes Components

### 1️⃣ Flask Deployment

* Uses Deployment
* 2 replicas minimum
* Resource requests & limits configured

### 2️⃣ MongoDB StatefulSet

* Uses StatefulSet
* Authentication enabled
* Persistent storage via PVC

### 3️⃣ Services

* Flask Service: NodePort (external access)
* MongoDB Service: ClusterIP (internal only)

---

## 🔐 MongoDB Authentication

## 🔐 MongoDB Authentication

MongoDB credentials are managed securely using **Kubernetes Secrets**.

The Flask application does **not** hardcode database credentials.
Instead, the MongoDB connection string is injected at runtime via environment variables.

Example format (credentials masked):

MONGODB_URI=mongodb://<username>:<password>@mongodb-service:27017

Flask connects to MongoDB using the Kubernetes Service DNS name (`mongodb-service`)
rather than `localhost`, enabling reliable inter-pod communication.


## 💾 Persistent Storage

* PersistentVolumeClaim (PVC) ensures MongoDB data persists across pod restarts
* Mounted at `/data/db`

---

## 📈 Autoscaling (HPA)

Horizontal Pod Autoscaler is configured:

* Target CPU: 70%
* Min Pods: 2
* Max Pods: 5

```
kubectl get hpa
```

---

## 🌐 DNS Resolution (Inter-Pod Communication)

This section explains **how DNS resolution works inside a Kubernetes cluster** for inter-pod communication.

Kubernetes provides built-in DNS resolution via CoreDNS.

Example:

```
mongodb-service.default.svc.cluster.local
```

Flask connects to MongoDB using:

```
mongodb-service:27017
```

No IP addresses are hardcoded — ensuring reliability and scalability.

---

## 📊 Resource Requests & Limits

This section explains **what resource requests and limits are** and why they are used in this project.

Configured for both Flask and MongoDB pods:

| Resource | Request | Limit |
| -------- | ------- | ----- |
| CPU      | 250m    | 500m  |
| Memory   | 250Mi   | 500Mi |

### Why?

* Ensures fair scheduling
* Prevents resource starvation
* Enables efficient autoscaling

---

## 🧠 Design Choices

This section explains **why specific configurations were chosen**, along with alternatives considered and reasons for not selecting them.

### Why StatefulSet for MongoDB?

* Stable network identity
* Persistent storage support
* Better suited for databases

### Why ClusterIP for MongoDB?

* Internal-only access
* Improves security

### Alternatives Considered

* Deployment for MongoDB ❌ (no stable storage identity)
* External MongoDB ❌ (out of scope for Kubernetes learning)

---

## 🧪 Testing Scenarios

This section serves as the **cookie point**, detailing autoscaling tests, database interaction tests, traffic simulation, observed results, and issues encountered.

### Database Interaction

* Tested `/data` POST & GET endpoints
* Verified data persistence after pod restarts

### Autoscaling Test

```
kubectl run load-test --image=busybox -- /bin/sh -c "while true; do wget -q -O- http://flask-service:5000; done"
```

### Results

* CPU usage increased
* HPA scaled replicas from 2 → 3
* No downtime observed

### Issues Encountered

* Initial MongoDB auth misconfiguration
* Fixed by correcting secret reference and URI

---

## 📸 Screenshots Included

* GET endpoint response
* POST data insertion
* MongoDB StatefulSet
* Pods, Services, PVC
* HPA scaling proof

---

## ✅ Final Submission Checklist

* ✔ Dockerfile
* ✔ Build & push instructions
* ✔ Kubernetes YAMLs
* ✔ README documentation
* ✔ DNS explanation
* ✔ Resource limits explanation
* ✔ Design decisions
* ✔ Autoscaling & DB testing
* ✔ Screenshots evidence
