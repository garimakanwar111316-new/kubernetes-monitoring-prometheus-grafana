\# 🚀 Kubernetes Monitoring with Prometheus \& Grafana



\## 📌 Project Overview



This project demonstrates how to set up a complete \*\*monitoring stack on Kubernetes\*\* using \*\*Prometheus\*\* and \*\*Grafana\*\*. It enables real-time collection, storage, and visualization of system and application metrics.



\---



\## 🎯 Key Features



\* Real-time monitoring of Kubernetes cluster

\* Metrics collection using Prometheus

\* Visualization using Grafana dashboards

\* Easy deployment using Helm charts

\* Scalable and production-like setup



\---



\## 🛠️ Tech Stack



\* Kubernetes (Minikube)

\* Prometheus

\* Grafana

\* Helm



\---



\## 📂 Project Structure



```bash

monitoring-project/

│

├── README.md

└── screenshots/

```



\---



\## ⚙️ Setup Instructions



\### 1️⃣ Start Minikube



```bash

minikube start

```



\---



\### 2️⃣ Create Namespace



```bash

kubectl create namespace monitoring

```



\---



\### 3️⃣ Add Helm Repositories



```bash

helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

helm repo add grafana https://grafana.github.io/helm-charts

helm repo update

```



\---



\### 4️⃣ Install Prometheus



```bash

helm install prometheus prometheus-community/prometheus -n monitoring

```



\---



\### 5️⃣ Install Grafana



```bash

helm install grafana grafana/grafana -n monitoring

```



\---



\### 6️⃣ Access Grafana Dashboard



```bash

kubectl port-forward svc/grafana 3000:80 -n monitoring

```



Open in browser:

👉 http://localhost:3000



\---



\## 🔑 Login Credentials



\* Username: `admin`

\* Password: Retrieved using:



```bash

kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}"

```



(Decode base64 if required)



\---



\## 🔗 Configure Prometheus in Grafana



\* Go to \*\*Settings → Data Sources\*\*

\* Add \*\*Prometheus\*\*

\* URL:



```bash

http://prometheus-server.monitoring.svc.cluster.local

```



\---



\## 📊 Dashboard Setup



\* Go to \*\*Dashboards → Import\*\*

\* Enter Dashboard ID:



```bash

1860

```



\* Select Prometheus data source

\* Import dashboard



\---



\## 📸 Screenshots



(Add your screenshots here)



\---



\## 📈 Learning Outcomes



\* Kubernetes monitoring concepts

\* Metrics collection using Prometheus

\* Data visualization with Grafana

\* Helm-based deployments

\* Observability fundamentals



\---



\## 🚀 Future Improvements



\* Add Alertmanager for alerts

\* Integrate with Slack/Email notifications

\* Monitor application-level metrics

\* Deploy on cloud Kubernetes (EKS/GKE)



\---



\## 👩‍💻 Author



\*\*Garima Kanwar\*\*

DevOps | Cloud Enthusiast



\* 📧 \[garimakanwar111316@gmail.com](mailto:garimakanwar111316@gmail.com)

\* 📱 8306951378



\---



\## ⭐ Support



If you found this project helpful, give it a ⭐ on GitHub!



