# Azure-Monitor

Azure Monitor – Complete Project (Architecture, Deployment & Hands-On Lab)

> **End-to-End Azure Monitoring Implementation using Azure Monitor, Log Analytics, VM Insights, Alerts, and Dashboards**

This project demonstrates how to **design, deploy, and validate a production-ready monitoring solution in Azure** using:

* Azure Monitor
* Log Analytics Workspace
* Azure Monitor Agent
* VM Insights
* Metric Alerts
* Action Groups
* Custom Dashboards

Deployment options include:

* Azure CLI
* Terraform
* Bicep
* Automated scripts

---

# 🎯 Learning Objectives (Session Outcome)

After completing this lab, learners will be able to:

✔ Understand **Azure Monitor architecture**
✔ Deploy **Log Analytics Workspace**
✔ Install **Azure Monitor Agent (AMA)**
✔ Enable **VM Insights monitoring**
✔ Configure **metric alerts and action groups**
✔ Visualize monitoring data with **Dashboards**
✔ Perform **alert testing and validation**

---

# 🏗 Azure Monitor Architecture

```mermaid
flowchart TD

VM[Azure Virtual Machine] --> AMA[Azure Monitor Agent]
AMA --> LAW[Log Analytics Workspace]

LAW --> AZMON[Azure Monitor]

AZMON --> ALERTS[Metric Alerts]
AZMON --> INSIGHTS[VM Insights]
AZMON --> DASH[Azure Dashboard]

VM --> VNET[Virtual Network]
VM --> NSG[Network Security Group]
VM --> PIP[Public IP]

ALERTS --> AG[Action Group]
AG --> EMAIL[Email Notification]
```

---

# 🧠 Azure Monitor Components (Conceptual Overview)

| Component                     | Description                 | Purpose                                       |
| ----------------------------- | --------------------------- | --------------------------------------------- |
| **Azure Monitor**             | Central monitoring platform | Collects metrics, logs, and telemetry         |
| **Log Analytics Workspace**   | Centralized log storage     | Query logs using Kusto (KQL)                  |
| **Azure Monitor Agent (AMA)** | Data collection agent       | Sends logs and metrics to Azure               |
| **VM Insights**               | VM monitoring solution      | Performance monitoring and dependency mapping |
| **Metric Alerts**             | Threshold based alerts      | Detect performance issues                     |
| **Action Groups**             | Notification system         | Email / SMS / webhook alerts                  |
| **Azure Dashboards**          | Visualization layer         | Monitor performance in real time              |

---

# 📊 Metrics Collected

| Metric Category | Examples                |
| --------------- | ----------------------- |
| CPU             | Percentage CPU          |
| Memory          | Available Memory Bytes  |
| Disk            | Disk Read/Write Ops     |
| Network         | Network In / Out        |
| Availability    | VM Availability         |
| System Logs     | Syslog / Windows Events |

---

---

# 1️⃣ Introduction to Azure Monitoring

Explain **monitoring layers in Azure**.

### Monitoring Types

| Type                      | Tool                    |
| ------------------------- | ----------------------- |
| Infrastructure Monitoring | Azure Monitor           |
| Log Analytics             | Log Analytics Workspace |
| Application Monitoring    | Application Insights    |
| VM Monitoring             | VM Insights             |
| Security Monitoring       | Microsoft Defender      |

---

# 2️⃣ Azure Monitor Data Types

| Data Type       | Example           |
| --------------- | ----------------- |
| Metrics         | CPU %, Disk IO    |
| Logs            | System logs       |
| Activity Logs   | Resource changes  |
| Diagnostic Logs | Service telemetry |

---

# 3️⃣ Prerequisites

Ensure the following tools are installed.

```
Azure CLI
Terraform (optional)
SSH Keys
Azure Subscription
```

Login to Azure:

```bash
az login
```

Set subscription:

```bash
az account set --subscription <SUBSCRIPTION_ID>
```

---

# 4️⃣ Create Resource Group

```bash
az group create \
--name monitor \
--location eastus
```

Verify:

```bash
az group show --name monitor
```

---

# 5️⃣ Create Log Analytics Workspace

```bash
az monitor log-analytics workspace create \
--resource-group monitor \
--workspace-name mylaw \
--location eastus \
--sku PerGB2018 \
--retention-time 30
```

Retrieve workspace ID:

```bash
az monitor log-analytics workspace show \
--resource-group monitor \
--workspace-name mylaw \
--query customerId -o tsv
```

---

# 6️⃣ Deploy Virtual Machine

```bash
az vm create \
--resource-group monitor \
--name monitor-vm \
--image Ubuntu2204 \
--size Standard_B2s \
--admin-username azureuser \
--ssh-key-values ~/.ssh/id_rsa.pub
```

Get VM IP:

```bash
az vm show \
--resource-group monitor \
--name monitor-vm \
--show-details \
--query publicIps -o tsv
```

---

# 7️⃣ Install Azure Monitor Agent (AMA)

```bash
az vm extension set \
--name OmsAgentForLinux \
--publisher Microsoft.EnterpriseCloud.Monitoring \
--resource-group monitor \
--vm-name monitor-vm \
--settings '{"workspaceId":"$WORKSPACE_ID"}' \
--protected-settings '{"workspaceKey":"$WORKSPACE_KEY"}'
```

Verify installation:

```bash
az vm extension list \
--resource-group monitor \
--vm-name monitor-vm
```

---

# 8️⃣ Create Action Group

```bash
az monitor action-group create \
--resource-group monitor \
--name monitor-action-group \
--short-name monitor \
--action email admin your-email@domain.com
```

---

# 9️⃣ Create Metric Alerts

### CPU Alert

```bash
az monitor metrics alert create \
--name cpu-high-alert \
--resource-group monitor \
--scopes $VM_ID \
--condition "avg 'Percentage CPU' > 80" \
--window-size 5m \
--evaluation-frequency 1m \
--severity 2
```

---

### Memory Alert

```bash
az monitor metrics alert create \
--name memory-low-alert \
--resource-group monitor \
--scopes $VM_ID \
--condition "avg 'Available Memory Bytes' < 1610612736"
```

---

### Network Alert

```bash
az monitor metrics alert create \
--name network-in-alert \
--resource-group monitor \
--scopes $VM_ID \
--condition "total 'Network In Total' > 104857600"
```

---

### VM Availability Alert

```bash
az monitor metrics alert create \
--name vm-availability-alert \
--resource-group monitor \
--scopes $VM_ID \
--condition "avg 'VmAvailabilityMetric' < 1"
```

---

# 🔬 Alert Testing

Connect to VM

```bash
ssh azureuser@VM_IP
```

Install stress tools

```bash
sudo apt update
sudo apt install stress-ng -y
```

Generate CPU load

```bash
stress-ng --cpu 2 --cpu-load 90 --timeout 300s
```

Check CPU usage

```
htop
```

Alerts will trigger within **5 minutes**.

---

# 📊 Log Analytics Queries (KQL)

### CPU Monitoring

```kusto
Perf
| where ObjectName == "Processor"
| summarize avg(CounterValue) by bin(TimeGenerated, 5m)
| render timechart
```

---

### Memory Monitoring

```kusto
Perf
| where ObjectName == "Memory"
| summarize avg(CounterValue) by bin(TimeGenerated, 5m)
```

---

### Disk Monitoring

```kusto
Perf
| where ObjectName == "LogicalDisk"
| summarize avg(CounterValue) by bin(TimeGenerated, 5m)
```

---

# 📊 Verification Steps

Check deployed resources:

```bash
az resource list --resource-group monitor -o table
```

Check alerts:

```bash
az monitor metrics alert list \
--resource-group monitor
```

Check metrics:

```bash
az monitor metrics list \
--resource $VM_ID \
--metric "Percentage CPU"
```

---

# 💰 Cost Optimization Tips

| Optimization           | Benefit               |
| ---------------------- | --------------------- |
| Reduce log retention   | Lower storage cost    |
| Use B-series VM        | Lower compute cost    |
| Filter logs            | Reduce ingestion cost |
| Disable unused metrics | Reduce telemetry      |

---

# 🧹 Cleanup

Delete resources:

```bash
az group delete \
--name monitor \
--yes --no-wait
```

---
