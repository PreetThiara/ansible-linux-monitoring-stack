# Ansible Linux Monitoring Stack

Automated deployment of a Linux monitoring solution using **Ansible**, **Prometheus**, and **Prometheus Node Exporter**.

This project provisions multiple Rocky Linux servers, generates Linux health reports, deploys Prometheus Node Exporter, installs Prometheus, configures monitoring targets, and validates the deployment through the Prometheus web interface.

---

# Project Overview

This project demonstrates how Ansible can automate the deployment and configuration of a complete Linux monitoring stack across multiple Rocky Linux servers.

The project includes:

- Automated Linux health reporting
- Dynamic report generation using Jinja2
- Multi-host configuration management
- Automated deployment of Prometheus Node Exporter
- Automated installation of Prometheus
- systemd service management
- Centralized metrics collection
- Monitoring verification through the Prometheus Web UI

---

# Lab Environment

| Host | Role | IP Address |
|------|------|------------|
| Client | Ansible Controller & Prometheus Server | 10.0.3.10 |
| Server1 | Managed Rocky Linux Server | 10.0.3.11 |
| Server2 | Managed Rocky Linux Server | 10.0.3.12 |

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
- Linux Networking
- Rocky Linux

---

# Repository Structure

```text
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
├── vars/
│
└── README.md
```

---

# Architecture

```text
                    +--------------------------------+
                    |       Client                   |
                    |--------------------------------|
                    |  Ansible Controller            |
                    |  Prometheus Server             |
                    |  10.0.3.10                     |
                    +---------------+----------------+
                                    |
                   -----------------------------------
                   |                                 |
                   |                                 |
        +-----------------------+        +-----------------------+
        |      Server1          |        |      Server2          |
        |-----------------------|        |-----------------------|
        |  Node Exporter        |        |  Node Exporter        |
        |  10.0.3.11            |        |  10.0.3.12            |
        +-----------------------+        +-----------------------+

Prometheus scrapes metrics from both managed Linux servers.
```

---

# 1. Configure Ansible

Configured the Ansible control node by creating an `ansible.cfg` file that defines the inventory location, remote user, privilege escalation settings, and common Ansible defaults.

### Screenshot

![Ansible Configuration](01-ansible-config.png)

---

# 2. Configure Inventory

Created an inventory containing both managed Linux servers and grouped them under a single inventory group for centralized management.

### Screenshot

![Inventory Graph](02-inventory-graph.png)

---

# 3. Generate Linux Health Reports

Created an Ansible playbook that collects important system information from each managed Linux server including:

- Hostname
- Operating System
- Kernel Version
- IPv4 Address
- Uptime
- Load Average
- Memory Usage
- Root Filesystem Usage
- Failed systemd Services

The collected information is rendered into a formatted report using a Jinja2 template.

### Health Report Playbook

![Health Report Playbook](03-health-report-playbook.png)

### Jinja2 Template

![Health Report Template](04-health-report-template.png)

### Successful Playbook Execution

![Playbook Success](05-playbook-success.png)

### Generated Health Report

![Generated Health Report](06-generated-health-report.png)

---

# 4. Deploy Prometheus Node Exporter

The deployment was completed in three stages:

1. Prepare the Linux servers
2. Install the Node Exporter binary
3. Configure the systemd service

## Prepare Linux Servers

Installed required packages and created a dedicated `node_exporter` service account.

### Playbook

![Prepare Node Exporter](08-node-exporter-playbook.png)

### Successful Execution

![Preparation Success](09-node-exporter-playbook-success.png)

## Install Node Exporter Binary

Downloaded the latest Prometheus Node Exporter release directly from GitHub and copied the binary into `/usr/local/bin`.

### Playbook

![Binary Installation Playbook](08-install-node-exporter-binary-playbook.png)

### Successful Installation

![Binary Installed](09-node-exporter-binary-installed.png)

### Verify User

![Node Exporter User](10-node-exporter-user-created.png)

### Verify Version

![Node Exporter Version](10-node-exporter-version.png)

### Verify Binary Permissions

![Node Exporter Permissions](11-node-exporter-permissions.png)

## Configure systemd Service

Configured Node Exporter to automatically start using systemd.

### Service Playbook

![Node Exporter Service Playbook](12-configure-node-exporter-service-playbook.png)

### Successful Deployment

![Node Exporter Service Success](13-node-exporter-service-playbook-success.png)

### Running Service

![Running Service](14-node-exporter-running.png)

### Metrics Endpoint Verification

Verified that Node Exporter exposes metrics on TCP port **9100**.

![Node Exporter Metrics](15-node-exporter-metrics.png)

---

# 5. Install Prometheus

Installed Prometheus on the Ansible control node to collect and store metrics from both managed Linux servers.

The installation playbook performs the following tasks:

- Create the Prometheus service account
- Create the required configuration and data directories
- Download the latest Prometheus release
- Extract the archive
- Install the Prometheus binaries

### Installation Playbook

![Install Prometheus Playbook](16-install-prometheus-playbook.png)

### Successful Installation

![Prometheus Install Success](17-prometheus-install-success.png)

### Verify Installation

Verified both the Prometheus server and `promtool` binaries.

![Prometheus Version](18-prometheus-version-verification.png)

---

# 6. Configure Prometheus

Created a configuration file that instructs Prometheus to scrape metrics from both managed Linux servers.

Configured the deployment to:

- Create `prometheus.yml`
- Configure scrape targets
- Create a systemd service
- Reload systemd
- Enable Prometheus at boot
- Start the Prometheus service

### Configuration Playbook

![Configure Prometheus](19-configure-prometheus-playbook.png)

### Running Service

Verified that the Prometheus service is active and running.

![Prometheus Service](20-prometheus-service-running.png)

---

# 7. Verify Monitoring

Opened the Prometheus web interface and confirmed that both Node Exporter targets were successfully scraped.

Both managed Linux servers reported an **UP** status, confirming successful communication between Prometheus and each monitored host.

### Final Verification

![Prometheus Targets](21-prometheus-targets-up.png)

---

# Skills Demonstrated

This project demonstrates experience with:

- Linux Administration
- Infrastructure Automation
- Configuration Management
- Ansible
- YAML
- Jinja2 Templates
- Prometheus
- Prometheus Node Exporter
- systemd
- Linux Networking
- SSH
- Service Deployment
- Monitoring
- Infrastructure Troubleshooting
- Multi-host Automation

---

# What I Learned

Throughout this project I encountered several real-world issues that required troubleshooting before achieving a successful deployment.

Some of the problems solved included:

- Incorrect GitHub release URLs
- File ownership and permissions
- systemd service configuration
- Prometheus scrape target configuration
- Firewall rules preventing metric collection
- Network connectivity between monitored hosts
- Binary installation paths
- Service startup troubleshooting

Working through these issues reinforced the importance of methodically troubleshooting Linux infrastructure deployments rather than relying solely on documentation.

---

# Future Improvements

Possible enhancements include:

- Refactor the playbooks into reusable Ansible Roles
- Move inline configuration into reusable Jinja2 templates
- Deploy Grafana for visualization
- Configure Alertmanager for notifications
- Automate firewall configuration with Ansible
- Add TLS support for Prometheus
- Deploy exporters using Ansible Roles
- Integrate the project into a CI/CD pipeline using GitHub Actions

---

# Key Takeaways

This project demonstrates how Ansible can automate the deployment of a centralized Linux monitoring solution across multiple servers.

Using infrastructure as code, the environment provisions monitoring software, configures services, generates Linux health reports, and validates the deployment through Prometheus.

The project highlights practical skills in Linux administration, automation, service management, monitoring, networking, and troubleshooting—technologies commonly used by Systems Administrators, Linux Administrators, Infrastructure Engineers, and DevOps teams.

---

## Author

**Pareetjot Thiara**

GitHub: https://github.com/PreetThiara

LinkedIn: https://www.linkedin.com/in/pareetjot-thiara/
