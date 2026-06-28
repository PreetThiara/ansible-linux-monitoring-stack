# Ansible Linux Monitoring Stack

Automate the deployment of a Linux monitoring environment using **Ansible**, **Prometheus**, and **Prometheus Node Exporter**.

This project provisions multiple Rocky Linux servers, generates system health reports, deploys Prometheus Node Exporter, installs and configures Prometheus, and verifies that all monitored hosts are successfully scraped.

---

# Project Overview

This lab demonstrates how Ansible can automate common Linux administration and infrastructure tasks while deploying a centralized monitoring solution.

The project performs the following tasks:

- Configure an Ansible control node
- Manage multiple Rocky Linux servers
- Generate Linux health reports using Jinja2 templates
- Deploy Prometheus Node Exporter
- Configure Node Exporter as a systemd service
- Install Prometheus
- Configure Prometheus scrape targets
- Verify monitoring through the Prometheus web interface

---

# Lab Environment

| Host | Purpose | IP Address |
|------|----------|------------|
| Client | Ansible Control Node & Prometheus Server | 10.0.3.10 |
| Server1 | Managed Linux Host | 10.0.3.11 |
| Server2 | Managed Linux Host | 10.0.3.12 |

Operating System:

- Rocky Linux 9

---

# Technologies Used

- Ansible
- YAML
- Jinja2
- Prometheus
- Prometheus Node Exporter
- systemd
- SSH
- Rocky Linux
- Linux Networking

---

# Repository Structure

```
ansible-linux-monitoring-stack/
│
├── ansible.cfg
├── inventory/
│   └── hosts.ini
│
├── playbooks/
│   ├── generate-health-report.yml
│   ├── install-node-exporter.yml
│   ├── install-node-exporter-binary.yml
│   ├── configure-node-exporter-service.yml
│   ├── install-prometheus.yml
│   └── configure-prometheus.yml
│
├── templates/
│   └── health_report.j2
│
└── screenshots/
```

---

# Architecture

```
                 +----------------------+
                 |   Client             |
                 |----------------------|
                 | Ansible Controller   |
                 | Prometheus Server    |
                 | 10.0.3.10            |
                 +----------+-----------+
                            |
            -------------------------------
            |                             |
            |                             |
+----------------------+      +----------------------+
|      Server1         |      |      Server2         |
|----------------------|      |----------------------|
| Node Exporter        |      | Node Exporter        |
| 10.0.3.11            |      | 10.0.3.12            |
+----------------------+      +----------------------+

Prometheus scrapes both servers on TCP port 9100.
```

---

# Project Workflow

## 1. Configure Ansible

Configured the Ansible control node with:

- Inventory
- SSH authentication
- Privilege escalation
- Host grouping

### Screenshot

![Ansible Configuration](screenshots/01-ansible-config.png)

---

## 2. Configure Inventory

Configured an inventory containing both managed Linux servers.

### Screenshot

![Inventory](screenshots/02-inventory-graph.png)

---

# Linux Health Report

Created an Ansible playbook that collects live system information including:

- Hostname
- Operating System
- Kernel Version
- IPv4 Address
- Uptime
- Load Average
- Memory Usage
- Root Filesystem Usage
- Failed systemd services

The information is rendered into a report using a Jinja2 template.

### Playbook

![Health Playbook](screenshots/03-health-report-playbook.png)

### Template

![Jinja Template](screenshots/04-health-report-template.png)

### Successful Execution

![Playbook Success](screenshots/05-playbook-success.png)

### Generated Report

![Generated Report](screenshots/06-generated-health-report.png)

---

# Deploy Node Exporter

Prepared each managed Linux server by:

- Installing required packages
- Creating a dedicated service account

### Playbook

![Node Exporter Preparation](screenshots/08-node-exporter-playbook.png)

### Successful Execution

![Preparation Success](screenshots/09-node-exporter-playbook-success.png)

---

# Install Node Exporter

Downloaded and installed the latest Prometheus Node Exporter binary.

### Playbook

![Binary Installation](screenshots/08-install-node-exporter-binary-playbook.png)

### Successful Installation

![Binary Installed](screenshots/09-node-exporter-binary-installed.png)

### Verify User

![Node Exporter User](screenshots/10-node-exporter-user-created.png)

### Verify Version

![Version](screenshots/10-node-exporter-version.png)

### Verify Permissions

![Permissions](screenshots/11-node-exporter-permissions.png)

---

# Configure Node Exporter Service

Configured Node Exporter as a systemd service.

The playbook:

- Creates the service file
- Reloads systemd
- Enables the service
- Starts the service automatically

### Playbook

![Node Exporter Service](screenshots/12-configure-node-exporter-service-playbook.png)

### Successful Execution

![Playbook Success](screenshots/13-node-exporter-service-playbook-success.png)

### Running Service

![Running Service](screenshots/14-node-exporter-running.png)

### Metrics Verification

Verified Node Exporter was exposing metrics over TCP port 9100.

![Metrics](screenshots/15-node-exporter-metrics.png)

---

# Install Prometheus

Installed Prometheus on the monitoring server.

The playbook performs the following tasks:

- Create Prometheus service account
- Create required directories
- Download Prometheus
- Extract archive
- Install Prometheus binaries

### Playbook

![Install Prometheus](screenshots/16-install-prometheus-playbook.png)

### Successful Installation

![Install Success](screenshots/17-prometheus-install-success.png)

### Version Verification

![Version](screenshots/18-prometheus-version-verification.png)

---

# Configure Prometheus

Configured Prometheus to scrape both managed Linux servers.

### Playbook

![Configure Prometheus](screenshots/19-configure-prometheus-playbook.png)

### Running Service

![Prometheus Running](screenshots/20-prometheus-service-running.png)

---

# Monitoring Verification

Prometheus successfully scrapes both managed Linux servers.

Both Node Exporter endpoints report an **UP** status.

### Final Verification

![Targets Up](screenshots/21-prometheus-targets-up.png)

---

# Skills Demonstrated

- Linux Administration
- Infrastructure Automation
- Ansible
- YAML
- Jinja2 Templates
- Prometheus
- Node Exporter
- systemd Service Management
- SSH
- Linux Networking
- Service Deployment
- Monitoring
- Troubleshooting
- Firewall Configuration

---

# Challenges Encountered

During this project I encountered and resolved several real-world issues including:

- DNS resolution problems
- Incorrect Node Exporter release URLs
- File ownership mismatches
- WinRM troubleshooting during earlier experimentation
- Firewall configuration preventing Prometheus from scraping metrics
- Prometheus configuration and service troubleshooting

Working through these issues reinforced the importance of systematic troubleshooting when automating infrastructure.

---

# Future Improvements

Potential enhancements include:

- Convert inline configuration into reusable Jinja2 templates
- Refactor playbooks into reusable Ansible roles
- Deploy Grafana dashboards
- Configure Alertmanager
- Add HTTPS support
- Automate firewall configuration
- Implement CI/CD validation with GitHub Actions

---

# Key Takeaways

This project demonstrates how Ansible can automate the deployment of a complete Linux monitoring stack across multiple servers. It combines configuration management, service deployment, health reporting, centralized monitoring, and troubleshooting into a practical infrastructure automation workflow.
