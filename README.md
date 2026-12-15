# Deploying Prometheus, Loki, OpenTelemetry, Tempo, Alloy & Grafana on Kubernetes (Killercoda)

This guide documents the end-to-end deployment of a full observability stack (**Prometheus**, **Loki**, **Tempo**, **Grafana Alloy**, **OpenTelemetry Collector**, and **Grafana**) on a Kubernetes cluster in **Killercoda**, along with a simulated Python API (`error_mimic_api.py`) generating HTTP traffic, logs, and distributed traces, and Grafana Alerting integrated with Microsoft Teams.

---

## Architecture & Repository Overview

* **Repository:** `https://github.com/saichander2311/Prometheus-Loki-alloy-Otel-tempo-Grafana-K8s.git`
* **Namespace:** `monitoring`
* **Components Deployed:**
  * **Prometheus:** Metrics collection and PromQL querying (`prometheus-community/prometheus`)
  * **Loki:** Log aggregation and LogQL querying (`grafana/loki`)
  * **Tempo:** Distributed tracing backend and TraceQL querying (`grafana/tempo`)
  * **Grafana Alloy:** Telemetry and Kubernetes pod log collector (`grafana/alloy`)
  * **OpenTelemetry Collector:** OTLP trace receiver and exporter to Tempo (`open-telemetry/opentelemetry-collector`)
  * **Grafana:** Unified visualization, exploration, and alerting UI (`grafana/grafana`)

<img width="940" height="398" alt="image" src="https://github.com/user-attachments/assets/09357e51-eb03-4fc8-a823-fa2d69bf2b5f" />

---

## Step 1: Verify the Killercoda Kubernetes Cluster

Launch your Killercoda Kubernetes playground and confirm that the control-plane and worker nodes are in the `Ready` state:

```bash
kubectl get nodes
```

<img width="831" height="106" alt="image" src="https://github.com/user-attachments/assets/0c6fc06b-d7c1-4dd1-8bc0-272d74297f2b" />

---

## Step 2: Clone the Configuration Repository

Clone the repository containing the Helm values files and the Python trace/traffic generator script:

```bash
git clone https://github.com/saichander2311/Prometheus-Loki-alloy-Otel-tempo-Grafana-K8s.git
cd Prometheus-Loki-alloy-Otel-tempo-Grafana-K8s/
ls
```

<img width="940" height="141" alt="image" src="https://github.com/user-attachments/assets/f7494596-80ea-4215-bfbc-2c44c36169e9" />

<img width="940" height="159" alt="image" src="https://github.com/user-attachments/assets/33aaf643-00ac-4163-911e-d395f31d3a6c" />

---

## Step 3: Install Helm

Download and run the official Helm 3 installation script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

<img width="940" height="218" alt="image" src="https://github.com/user-attachments/assets/fbe2f9d6-8222-4e32-9a25-93f8313d1432" />

---

## Step 4: Add and Update Helm Repositories

Register the `prometheus-community`, `grafana`, and `open-telemetry` Helm repositories and fetch the latest chart indexes:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

<img width="940" height="201" alt="image" src="https://github.com/user-attachments/assets/ac9054f6-44bd-4d19-a93d-8348bdec56d1" />

Verify the configured Helm repositories:

```bash
helm repo list
```

<img width="940" height="118" alt="image" src="https://github.com/user-attachments/assets/d1ffa723-58c6-4726-af0b-8f127794a986" />

---

## Step 5: Create the `monitoring` Namespace

Create a dedicated Kubernetes namespace for all observability components:

```bash
kubectl create namespace monitoring
kubectl get ns
```

<img width="940" height="245" alt="image" src="https://github.com/user-attachments/assets/a5b08e96-ad29-48f7-a2cf-eca6d8bc2b67" />

---

## Step 6: Deploy the Observability Stack via Helm

Install each component into the `monitoring` namespace using its corresponding custom values file from the repository.

### 6.1 Install Prometheus

```bash
helm upgrade --install prometheus prometheus-community/prometheus   --namespace monitoring   --values Prometheus-values.yaml
```

<img width="940" height="449" alt="image" src="https://github.com/user-attachments/assets/cac0e64b-fa0d-459f-89a6-69d7c356e9cb" />

### 6.2 Install Loki

```bash
helm upgrade --install loki grafana/loki   --namespace monitoring   --values Loki-values.yaml
```

<img width="940" height="515" alt="image" src="https://github.com/user-attachments/assets/4c12e9b5-9e82-4ed7-8c10-44eef191b356" />

### 6.3 Install Tempo

```bash
helm upgrade --install tempo grafana/tempo   --namespace monitoring   --values Tempo-values.yaml
```

<img width="940" height="150" alt="image" src="https://github.com/user-attachments/assets/ff70c64f-4e04-41f2-9c37-469d387bf859" />

### 6.4 Install Grafana

```bash
helm upgrade --install grafana grafana/grafana   --namespace monitoring   --values Grafana-values.yaml
```

<img width="940" height="446" alt="image" src="https://github.com/user-attachments/assets/aa25298f-e56d-48cb-9cba-274d3e924110" />

Retrieve the auto-generated Grafana `admin` password:

```bash
kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

### 6.5 Install Grafana Alloy

```bash
helm upgrade --install alloy grafana/alloy   --namespace monitoring   --values Alloy-values.yaml
```

<img width="940" height="175" alt="image" src="https://github.com/user-attachments/assets/38c5f562-8845-4311-9c97-9c18e8d7a892" />

### 6.6 Install OpenTelemetry Collector

```bash
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector   --namespace monitoring   --values Otel-values.yaml
```

<img width="940" height="161" alt="image" src="https://github.com/user-attachments/assets/26e590c8-b809-477d-81de-051ccd31e1e5" />

---

## Step 7: Verify All Pods Are Running

Wait until every pod in the `monitoring` namespace reaches the `Running` state:

```bash
kubectl get pods -n monitoring
```

<img width="940" height="230" alt="image" src="https://github.com/user-attachments/assets/f93a0dbc-65ba-4277-ab13-e96a1f18fe7f" />

---

## Step 8: Port-Forward Grafana and OpenTelemetry Collector

Expose **Grafana** on port `3000` across all interfaces (`0.0.0.0`) so Killercoda's Traffic/Ports proxy can reach it, and forward the **OpenTelemetry Collector** OTLP HTTP receiver on port `4318`:

```bash
nohup kubectl port-forward --address 0.0.0.0 -n monitoring svc/grafana 3000:80 > /dev/null 2>&1 &
nohup kubectl port-forward --address 0.0.0.0 -n monitoring svc/otel-collector-opentelemetry-collector 4318:4318 > /dev/null 2>&1 &
```

<img width="940" height="92" alt="image" src="https://github.com/user-attachments/assets/cd41a257-2d2e-4b92-8f51-4b6acee59125" />

---

## Step 9: Run the Python Application to Generate Traces & Logs

Run `error_mimic_api.py` to simulate requests to `/api/health`, `/api/orders`, and `/api/payments` (including `500` and `502` error responses) and export OTLP traces to the OpenTelemetry Collector:

```bash
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://localhost:4318/v1/traces" python3 error_mimic_api.py
```

*(Note: If `error_mimic_api.py` has already been updated in the repository with `http://localhost:4318/v1/traces` as the default fallback, you can simply run `python3 error_mimic_api.py`.)*

Confirm that each log line outputs `"exported": true` along with a 32-character `trace_id`:

<img width="940" height="324" alt="image" src="https://github.com/user-attachments/assets/2d69d604-4748-4885-9c66-311bf9ba424f" />

---

## Step 10: Access Grafana via Killercoda Traffic / Ports

1. Click the **hamburger menu (`☰`)** in the top-right corner of Killercoda and select **Traffic / Ports**.

<img width="940" height="368" alt="image" src="https://github.com/user-attachments/assets/59269bf7-1e86-4e54-9131-477520290011" />

2. Under **Custom Ports**, enter **`3000`** and click **Access**.

<img width="940" height="420" alt="image" src="https://github.com/user-attachments/assets/f1735df7-93df-486e-a0c1-cb88fd06af94" />

3. Log in to Grafana using username **`admin`** and the password retrieved in Step 6.4.

<img width="940" height="417" alt="image" src="https://github.com/user-attachments/assets/d138b956-fec5-4a1d-9bbd-8c15e1c5b7fd" />

*(Reference: Complete terminal command history from the Killercoda session)*

<img width="940" height="613" alt="image" src="https://github.com/user-attachments/assets/4033d48e-25ed-4e28-87e3-18ddb6b2da17" />

---

## Step 11: Query Metrics, Logs, and Traces in Grafana Explore

### 11.1 Query Metrics with PromQL (Prometheus)

1. Navigate to **Explore** -> select **Prometheus** as the data source.
2. Run the query `up` to verify active scrape targets across the Kubernetes nodes and services.

<img width="940" height="439" alt="image" src="https://github.com/user-attachments/assets/344370b3-eb50-4644-ac5e-d4ff91558c63" />

### 11.2 Query Logs with LogQL (Loki)

1. Switch the data source to **Loki**.
2. Run `{namespace="monitoring"}` to view aggregated logs collected by Grafana Alloy.

<img width="940" height="441" alt="image" src="https://github.com/user-attachments/assets/42f7bdd3-6512-405c-91d2-8318ec796ff2" />

### 11.3 Query Distributed Traces with TraceQL (Tempo)

1. Switch the data source to **Tempo** and select the **TraceQL** query tab.
2. Run `{ resource.service.name = "api-gateway-sim" }` to inspect incoming traces, durations, and HTTP route spans from `error_mimic_api.py`.

<img width="940" height="447" alt="image" src="https://github.com/user-attachments/assets/a67c8116-faf0-44c5-a0e9-3f388874c7fc" />

---

## Step 12: Configure Grafana Alerting & Microsoft Teams Webhook

1. Navigate to **Alerting -> Contact points** in the left sidebar.

<img width="940" height="358" alt="image" src="https://github.com/user-attachments/assets/092c5ad1-f985-4e20-a90d-c2360b459b7f" />

2. Click **+ Create contact point**, enter a **Name** (e.g., `touch`), select **Microsoft Teams** under **Integration**, and paste your Teams incoming webhook/workflow **URL**.

<img width="940" height="441" alt="image" src="https://github.com/user-attachments/assets/bcb0db7b-ad48-4b63-8f28-5c5f8148081b" />

3. Click **Test** and then **Send test notification** to verify webhook delivery.

<img width="940" height="440" alt="image" src="https://github.com/user-attachments/assets/83291faf-b22f-4906-b4c1-58a60420fd98" />

4. Confirm the banner displays **`Test notification sent successfully`** and verify the alert card arrives in your Microsoft Teams channel.

<img width="940" height="443" alt="image" src="https://github.com/user-attachments/assets/04d0d6da-f2e9-4b80-aaf3-e2956f451c9b" />

<img width="940" height="648" alt="image" src="https://github.com/user-attachments/assets/6bfabb41-63ca-44a4-a4bd-ced7c89f3691" />
