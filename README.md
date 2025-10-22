# 🚀 Monitoring Kubernetes Pods with OpenTelemetry and SigNoz

This project demonstrates how to monitor a **Kubernetes cluster** using **OpenTelemetry Collector** and **SigNoz**.  
It collects Kubernetes pod metrics, visualizes them in dashboards, and sends Slack alerts when pods remain in a **Pending** state for more than **5 minutes**.

---

## 🧩 Features

- Collect Kubernetes metrics using **OpenTelemetry Collector**
- Visualize cluster and pod data in **SigNoz Dashboards**
- Trigger **Slack alerts** for pods stuck in a Pending state
- Uses **OTel Metrics** (not Prometheus)