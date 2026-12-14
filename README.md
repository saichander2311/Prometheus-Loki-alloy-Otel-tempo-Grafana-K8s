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

![GitHub Repository Overview](images/01-github-repo.png)

---

## Step 1: Verify the Killercoda Kubernetes Cluster

Launch your Killercoda Kubernetes playground and confirm that the control-plane and worker nodes are in the `Ready` state:

```bash
kubectl get nodes
```

![Check Kubernetes Nodes](images/02-kubectl-get-nodes.png)

---

## Step 2: Clone the Configuration Repository

Clone the repository containing the Helm values files and the Python trace/traffic generator script:

```bash
git clone https://github.com/saichander2311/Prometheus-Loki-alloy-Otel-tempo-Grafana-K8s.git
cd Prometheus-Loki-alloy-Otel-tempo-Grafana-K8s/
ls
```

![Clone Repository](images/03-git-clone-repo.png)

![List Repository Files](images/04-list-repo-files.png)

---

## Step 3: Install Helm

Download and run the official Helm 3 installation script:

```bash
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

![Install Helm](images/05-install-helm.png)

---

## Step 4: Add and Update Helm Repositories

Register the `prometheus-community`, `grafana`, and `open-telemetry` Helm repositories and fetch the latest chart indexes:

```bash
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts
helm repo add open-telemetry https://open-telemetry.github.io/opentelemetry-helm-charts
helm repo update
```

![Add and Update Helm Repos](images/06-helm-repo-add-update.png)

Verify the configured Helm repositories:

```bash
helm repo list
```

![Verify Helm Repo List](images/07-helm-repo-list.png)

---

## Step 5: Create the `monitoring` Namespace

Create a dedicated Kubernetes namespace for all observability components:

```bash
kubectl create namespace monitoring
kubectl get ns
```

![Create Monitoring Namespace](images/08-create-namespace.png)

---

## Step 6: Deploy the Observability Stack via Helm

Install each component into the `monitoring` namespace using its corresponding custom values file from the repository.

### 6.1 Install Prometheus

```bash
helm upgrade --install prometheus prometheus-community/prometheus   --namespace monitoring   --values Prometheus-values.yaml
```

![Install Prometheus](images/09-install-prometheus.png)

### 6.2 Install Loki

```bash
helm upgrade --install loki grafana/loki   --namespace monitoring   --values Loki-values.yaml
```

![Install Loki](images/10-install-loki.png)

### 6.3 Install Tempo

```bash
helm upgrade --install tempo grafana/tempo   --namespace monitoring   --values Tempo-values.yaml
```

![Install Tempo](images/11-install-tempo.png)

### 6.4 Install Grafana

```bash
helm upgrade --install grafana grafana/grafana   --namespace monitoring   --values Grafana-values.yaml
```

![Install Grafana](images/12-install-grafana.png)

Retrieve the auto-generated Grafana `admin` password:

```bash
kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode ; echo
```

### 6.5 Install Grafana Alloy

```bash
helm upgrade --install alloy grafana/alloy   --namespace monitoring   --values Alloy-values.yaml
```

![Install Grafana Alloy](images/13-install-alloy.png)

### 6.6 Install OpenTelemetry Collector

```bash
helm upgrade --install otel-collector open-telemetry/opentelemetry-collector   --namespace monitoring   --values Otel-values.yaml
```

![Install OpenTelemetry Collector](images/14-install-otel-collector.png)

---

## Step 7: Verify All Pods Are Running

Wait until every pod in the `monitoring` namespace reaches the `Running` state:

```bash
kubectl get pods -n monitoring
```

![Verify Running Pods](images/15-kubectl-get-pods.png)

---

## Step 8: Port-Forward Grafana and OpenTelemetry Collector

Expose **Grafana** on port `3000` across all interfaces (`0.0.0.0`) so Killercoda's Traffic/Ports proxy can reach it, and forward the **OpenTelemetry Collector** OTLP HTTP receiver on port `4318`:

```bash
nohup kubectl port-forward --address 0.0.0.0 -n monitoring svc/grafana 3000:80 > /dev/null 2>&1 &
nohup kubectl port-forward --address 0.0.0.0 -n monitoring svc/otel-collector-opentelemetry-collector 4318:4318 > /dev/null 2>&1 &
```

![Port-Forward Grafana and OTel Collector](images/16-port-forward-services.png)

---

## Step 9: Run the Python Application to Generate Traces & Logs

Run `error_mimic_api.py` to simulate requests to `/api/health`, `/api/orders`, and `/api/payments` (including `500` and `502` error responses) and export OTLP traces to the OpenTelemetry Collector:

```bash
OTEL_EXPORTER_OTLP_TRACES_ENDPOINT="http://localhost:4318/v1/traces" python3 error_mimic_api.py
```

*(Note: If `error_mimic_api.py` has already been updated in the repository with `http://localhost:4318/v1/traces` as the default fallback, you can simply run `python3 error_mimic_api.py`.)*

Confirm that each log line outputs `"exported": true` along with a 32-character `trace_id`:

![Run Python Trace Generator](images/17-run-python-app.png)

---

## Step 10: Access Grafana via Killercoda Traffic / Ports

1. Click the **hamburger menu (`☰`)** in the top-right corner of Killercoda and select **Traffic / Ports**.

![Open Traffic Ports Menu](images/18-killercoda-traffic-menu.png)

2. Under **Custom Ports**, enter **`3000`** and click **Access**.

![Access Custom Port 3000](images/19-killercoda-port-3000.png)

3. Log in to Grafana using username **`admin`** and the password retrieved in Step 6.4.

![Grafana Login Screen](images/21-grafana-login.png)

*(Reference: Complete terminal command history from the Killercoda session)*

![Terminal Command History](images/20-terminal-history.png)

---

## Step 11: Query Metrics, Logs, and Traces in Grafana Explore

### 11.1 Query Metrics with PromQL (Prometheus)

1. Navigate to **Explore** -> select **Prometheus** as the data source.
2. Run the query `up` to verify active scrape targets across the Kubernetes nodes and services.

![Prometheus Metrics in Grafana](images/22-grafana-prometheus-up.png)

### 11.2 Query Logs with LogQL (Loki)

1. Switch the data source to **Loki**.
2. Run `{namespace="monitoring"}` to view aggregated logs collected by Grafana Alloy.

![Loki Logs in Grafana](images/23-grafana-loki-logs.png)

### 11.3 Query Distributed Traces with TraceQL (Tempo)

1. Switch the data source to **Tempo** and select the **TraceQL** query tab.
2. Run `{ resource.service.name = "api-gateway-sim" }` to inspect incoming traces, durations, and HTTP route spans from `error_mimic_api.py`.

![Tempo Traces in Grafana](images/24-grafana-tempo-traces.png)

---

## Step 12: Configure Grafana Alerting & Microsoft Teams Webhook

1. Navigate to **Alerting -> Contact points** in the left sidebar.

![Grafana Contact Points](images/25-grafana-contact-points.png)

2. Click **+ Create contact point**, enter a **Name** (e.g., `touch`), select **Microsoft Teams** under **Integration**, and paste your Teams incoming webhook/workflow **URL**.

![Create Microsoft Teams Contact Point](images/26-grafana-create-contact-point.png)

3. Click **Test** and then **Send test notification** to verify webhook delivery.

![Send Test Notification](images/27-grafana-test-notification-modal.png)

4. Confirm the banner displays **`Test notification sent successfully`** and verify the alert card arrives in your Microsoft Teams channel.

![Test Notification Sent Successfully](images/28-grafana-test-notification-success.png)

![Alert Received in Microsoft Teams](images/29-msteams-alert-received.png)
