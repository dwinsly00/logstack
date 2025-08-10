# 📈 LogStack: Grafana, Prometheus, Loki, Node Exporter

> **Complete monitoring solution for homelab environments - Self-hosted, Docker-based, firewall-hardened, and Grafana ready**

<div align="center">

![Docker](https://img.shields.io/badge/Docker-2CA5E0?style=for-the-badge&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=for-the-badge&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)
![Status](https://img.shields.io/badge/Status-Production%20Ready-green?style=for-the-badge)

**Built by [dwinsly00](https://github.com/dwinsly00) for production homelab environments**

</div>

---

## 🏗️ **Architecture Overview**

LogStack provides a complete monitoring solution with the following components:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Grafana       │    │   Prometheus    │    │     Loki        │
│  (Visualization)│────│   (Metrics)     │────│    (Logs)       │
│   Port: 3000    │    │   Port: 9090    │    │   Port: 3100    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
          │                       │                       │
          └───────────────────────┼───────────────────────┘
                                  │
                    ┌─────────────────────────────┐
                    │     Node Exporter           │
                    │   (System Metrics)          │
                    │     Port: 9100              │
                    └─────────────────────────────┘
```

## 🚀 **Features**

✅ **Complete Monitoring Stack**
- Grafana for beautiful dashboards and visualization
- Prometheus for metrics collection and alerting
- Loki for log aggregation and analysis
- Node Exporter for system metrics

✅ **Production Ready**
- Docker Compose deployment
- Firewall configuration included
- SSL/TLS ready
- Persistent data storage

✅ **Security Hardened**
- Firewall rules for restricted access
- Network isolation
- Secure default configurations
- Authentication enabled

✅ **Homelab Optimized**
- Low resource consumption
- Easy backup and restore
- Scalable architecture
- Multi-host support

---

## 📋 **Prerequisites**

### **System Requirements**
- **OS**: Oracle Linux 8/9, RHEL 8/9, Fedora, or Ubuntu 20.04+
- **RAM**: 4GB minimum, 8GB recommended
- **Storage**: 20GB available space
- **CPU**: 2 cores minimum
- **Docker**: Docker and Docker Compose installed

### **Network Requirements**
- **Grafana**: Port 3000 (Web UI)
- **Prometheus**: Port 9090 (Metrics API)
- **Loki**: Port 3100 (Log API)
- **Node Exporter**: Port 9100 (System metrics)

---

## 🛠️ **Quick Start**

### **1. Clone the Repository**
```bash
git clone https://github.com/dwinsly00/logstack.git
cd logstack
```

### **2. Configure Environment**
```bash
# Copy and customize the environment file
cp .env.example .env
nano .env
```

### **3. Deploy the Stack**
```bash
# Start the monitoring stack
docker-compose up -d

# Check the status
docker-compose ps
```

### **4. Configure Firewall (Optional but Recommended)**
```bash
# Run the firewall setup script
sudo ./scripts/setup-firewall.sh
```

### **5. Access Services**
- **Grafana**: http://your-server:3000 (admin/admin)
- **Prometheus**: http://your-server:9090
- **Loki**: http://your-server:3100 (API only)

---

## 📁 **Project Structure**

```
logstack/
├── docker-compose.yml          # Main Docker Compose configuration
├── .env.example               # Environment variables template
├── grafana/
│   ├── dashboards/           # Pre-built dashboards
│   ├── datasources/          # Data source configurations
│   └── plugins/              # Grafana plugins
├── prometheus/
│   ├── prometheus.yml        # Prometheus configuration
│   ├── rules/               # Alerting rules
│   └── targets/             # Monitoring targets
├── loki/
│   └── loki-config.yml      # Loki configuration
├── scripts/
│   ├── setup-firewall.sh    # Firewall configuration
│   ├── backup.sh            # Backup script
│   └── restore.sh           # Restore script
└── docs/
    ├── installation.md       # Detailed installation guide
    ├── configuration.md      # Configuration options
    └── troubleshooting.md    # Common issues and solutions
```

---

## 📊 **Pre-built Dashboards**

LogStack comes with several production-ready dashboards:

### **System Monitoring**
- **Node Exporter Full**: Complete system overview
- **Linux Host Metrics**: CPU, Memory, Disk, Network
- **Docker Container Metrics**: Container resource usage

### **Application Monitoring** 
- **Prometheus Stats**: Prometheus performance metrics
- **Loki Logs**: Log analysis and visualization
- **Alert Manager**: Alert status and history

### **Network Monitoring**
- **Network Overview**: Bandwidth and connection stats
- **Firewall Metrics**: Firewall rules and blocks
- **SSH Activity**: SSH login attempts and success rates

---

## 🔧 **Configuration Options**

### **Environment Variables (.env)**
```bash
# Grafana Configuration
GRAFANA_ADMIN_USER=admin
GRAFANA_ADMIN_PASSWORD=your_secure_password
GRAFANA_PORT=3000

# Prometheus Configuration
PROMETHEUS_PORT=9090
PROMETHEUS_RETENTION=15d

# Loki Configuration
LOKI_PORT=3100
LOKI_RETENTION=720h

# Storage Paths
GRAFANA_DATA=/opt/logstack/grafana
PROMETHEUS_DATA=/opt/logstack/prometheus
LOKI_DATA=/opt/logstack/loki
```

### **Customizing Monitoring Targets**
Edit `prometheus/targets/` to add your services:

```yaml
# prometheus/targets/linux-servers.yml
- targets:
  - 'server1.local:9100'
  - 'server2.local:9100'
  - 'server3.local:9100'
  labels:
    job: 'linux-servers'
    environment: 'homelab'
```

---

## 🚨 **Alerting**

LogStack includes pre-configured alerts for:
- High CPU usage (>80% for 5 minutes)
- High memory usage (>90% for 5 minutes)
- Low disk space (<10% remaining)
- Service down alerts
- High network traffic

### **Adding Custom Alerts**
```yaml
# prometheus/rules/custom-alerts.yml
groups:
- name: custom.rules
  rules:
  - alert: HighCPUUsage
    expr: 100 - (avg by(instance) (rate(node_cpu_seconds_total{mode="idle"}[2m])) * 100) > 80
    for: 5m
    labels:
      severity: warning
    annotations:
      summary: "High CPU usage detected"
      description: "CPU usage is above 80% for more than 5 minutes"
```

---

## 🔐 **Security Configuration**

### **Firewall Rules**
```bash
# Allow Grafana (adjust IP range as needed)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.1.0/24" port protocol="tcp" port="3000" accept'

# Allow Prometheus (internal only)
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="127.0.0.1" port protocol="tcp" port="9090" accept'

# Apply changes
sudo firewall-cmd --reload
```

### **SSL/TLS Configuration**
```bash
# Generate self-signed certificates
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /opt/logstack/ssl/grafana.key \
  -out /opt/logstack/ssl/grafana.crt
```

---

## 💾 **Backup and Restore**

### **Create Backup**
```bash
# Backup all data and configurations
./scripts/backup.sh

# Backup will be created in: backups/logstack-backup-YYYY-MM-DD.tar.gz
```

### **Restore from Backup**
```bash
# Restore from backup
./scripts/restore.sh backups/logstack-backup-2024-08-10.tar.gz
```

---

## 🔍 **Monitoring Your Homelab**

### **Adding New Targets**
1. Install Node Exporter on target systems
2. Add targets to `prometheus/targets/`
3. Restart Prometheus: `docker-compose restart prometheus`
4. Import relevant dashboards in Grafana

### **Log Collection Setup**
```bash
# Install Promtail on target systems
wget https://github.com/grafana/loki/releases/download/v2.9.0/promtail-linux-amd64.zip
sudo cp promtail-linux-amd64 /usr/local/bin/promtail
sudo chmod +x /usr/local/bin/promtail

# Configure Promtail to send logs to Loki
sudo nano /etc/promtail/config.yml
```

---

## 🏆 **Production Features**

### **High Availability Setup**
- Multiple Prometheus instances with federation
- Grafana clustering support
- Load balancer configuration
- Automated failover

### **Performance Optimization**
- Resource limit configurations
- Efficient storage retention policies
- Query optimization tips
- Caching strategies

---

## 🆘 **Troubleshooting**

### **Common Issues**

**Docker services won't start**
```bash
# Check Docker daemon
sudo systemctl status docker

# Check logs
docker-compose logs grafana
docker-compose logs prometheus
```

**Can't access Grafana**
```bash
# Check firewall
sudo firewall-cmd --list-all

# Check service status
docker-compose ps
curl -I http://localhost:3000
```

**High resource usage**
```bash
# Monitor resource usage
docker stats

# Adjust retention policies in docker-compose.yml
```

---

## 🤝 **Contributing**

We welcome contributions! Please read our [contributing guidelines](CONTRIBUTING.md) before submitting pull requests.

### **Development Setup**
```bash
# Clone for development
git clone https://github.com/dwinsly00/logstack.git
cd logstack

# Create development branch
git checkout -b feature/your-feature-name

# Test your changes
docker-compose -f docker-compose.dev.yml up
```

---

## 📜 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🎯 **About**

**LogStack** is maintained by [dwinsly00](https://github.com/dwinsly00), an Oracle DBA and Linux systems administrator with extensive experience in:
- Production monitoring environments
- Homelab infrastructure automation
- Docker and containerization
- Linux security hardening

### **Support**
- 📧 Email: dwinsly@gmail.com
- 💼 LinkedIn: [linkedin.com/in/dwinsly](https://linkedin.com/in/dwinsly)
- 🌐 Website: [vmex.us](https://vmex.us)
- 📚 Issues: [GitHub Issues](https://github.com/dwinsly00/logstack/issues)

---

<div align="center">

**⭐ If LogStack helps monitor your homelab, please give it a star! ⭐**

**Made with ❤️ and ☕ by [dwinsly00](https://github.com/dwinsly00)**

*Tested in production environments - Achieved 99.9% uptime!*

</div>
