# 🚀 System Engineering & DevOps

> A comprehensive collection of system administration, infrastructure design, and DevOps projects. Built as part of the Holberton School curriculum, covering server management, scripting, containerization, and cloud infrastructure design.

![GitHub repo size](https://img.shields.io/github/repo-size/Maxime-Regnier/holbertonschool-system_engineering-devops)
![GitHub last commit](https://img.shields.io/github/last-commit/Maxime-Regnier/holbertonschool-system_engineering-devops)
![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Shell Script](https://img.shields.io/badge/Shell-Bash%2FZsh-4EAA25?logo=gnu-bash&logoColor=white)
![Linux](https://img.shields.io/badge/OS-Linux%2FUbuntu-FCC624?logo=linux&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Holberton School](https://img.shields.io/badge/Holberton-School-red)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Modules](#-modules)
- [Technologies](#-technologies)
- [Prerequisites](#-prerequisites)
- [Installation](#-installation)
- [Project Structure](#-project-structure)
- [Usage](#-usage)
- [Key Concepts](#-key-concepts)
- [Features](#-features)
- [Web Infrastructure Design](#-web-infrastructure-design)
- [Deployment Scenarios](#-deployment-scenarios)
- [Branch Strategy](#-branch-strategy)
- [Code Documentation](#-code-documentation)
- [Acknowledgements](#-acknowledgements)

---

## 🎯 Project Overview

**System Engineering & DevOps** is an advanced collection of projects demonstrating expertise in:

✅ Linux/Unix system administration  
✅ Shell scripting (Bash/Zsh) automation  
✅ Web server configuration (Nginx, Apache)  
✅ Load balancing and high availability  
✅ Database administration  
✅ Containerization with Docker  
✅ Infrastructure as Code (IaC)  
✅ Monitoring and logging  
✅ CI/CD pipeline design  
✅ Cloud deployment strategies  
✅ Security and hardening  
✅ Disaster recovery planning  

These projects bridge the gap between development and production, demonstrating full-stack infrastructure knowledge.

---

## 📂 Modules

| Module | Topics | Status |
|--------|--------|--------|
| **Shell/Bash Scripting** | Basic to advanced shell commands, scripting, automation | ✅ Complete |
| **Web Infrastructure** | Server setup, configuration, deployment architectures | ✅ Complete |
| **Configuration Management** | Server hardening, security, best practices | ✅ Complete |
| **Application Deployment** | Deployment strategies, zero-downtime updates | ✅ Complete |
| **System Monitoring** | Logging, monitoring, alerting setup | ✅ Complete |
| **Infrastructure Design** | Architecture diagrams, scaling, redundancy | ✅ Complete |

---

## 🛠 Technologies

### System & Server Management

| Technology | Purpose |
|-----------|---------|
| **Linux/Ubuntu** | Operating system |
| **Bash/Zsh** | Shell scripting |
| **Nginx** | Web server & reverse proxy |
| **Apache** | Web server |
| **HAProxy** | Load balancer |

### Containerization & Orchestration

| Technology | Purpose |
|-----------|---------|
| **Docker** | Container platform |
| **Docker Compose** | Multi-container orchestration |
| **Kubernetes** (optional) | Container orchestration |

### Monitoring & Logging

| Tool | Purpose |
|------|---------|
| **Uptime Robot** | Uptime monitoring |
| **New Relic** | Performance monitoring |
| **Prometheus** | Metrics collection |
| **ELK Stack** | Logging and analysis |

### Other Tools

| Tool | Purpose |
|------|---------|
| **Git** | Version control |
| **SSH** | Secure shell access |
| **SSL/TLS** | Encryption |
| **systemd** | Service management |

---

## ⚙️ Prerequisites

### System Requirements

- **OS**: Linux (Ubuntu 18.04+ recommended) or macOS with Linux tools
- **Bash**: 4.0 or higher
- **Docker**: 20.10+ (for containerization projects)
- **SSH**: Configured for remote access
- **Git**: Any recent version

### Verify Installation

```bash
# Check Linux version
uname -a
cat /etc/os-release

# Check Bash version
bash --version

# Check Docker
docker --version

# Check SSH
ssh -V

# Check Git
git --version
```

---

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Maxime-Regnier/holbertonschool-system_engineering-devops.git
cd holbertonschool-system_engineering-devops
```

### 2. Set Proper Permissions

```bash
# Make all shell scripts executable
chmod +x *.sh
chmod +x */*.sh
chmod +x */*/*.sh

# Verify permissions
ls -la *.sh
```

### 3. Explore the Structure

```bash
# See all modules
ls -la

# Navigate to a module
cd web_infrastructure_design
ls -la
```

### 4. Configure Environment (Optional)

```bash
# Create a configuration file for your environment
cat > config.env << EOF
HOSTNAME=$(hostname)
USERNAME=$(whoami)
DOMAIN_NAME="example.com"
EOF

# Source configuration
source config.env
```

---

## 📂 Project Structure

```
holbertonschool-system_engineering-devops/
│
├── 0x00-shell_basics/                  # Shell Fundamentals
│   ├── 0-current_working_directory     # pwd command
│   ├── 1-listit                        # ls command
│   ├── 2-bring_me_home                 # cd command
│   ├── 3-listfiles                     # ls with options
│   ├── 4-listmorefiles                 # ls with hidden files
│   ├── 5-listfilesdigitonly            # ls with numbers
│   ├── 6-firstdirectory                # mkdir command
│   └── ...
│
├── 0x01-shell_permissions/             # File Permissions & Ownership
│   ├── 0-iam_betty                     # su command
│   ├── 1-who_am_i                      # whoami command
│   ├── 2-groups                        # groups command
│   ├── 3-new_owner                     # chown command
│   ├── 4-empty                         # touch command
│   ├── 5-execute                       # chmod command
│   ├── 6-multiple_permissions          # chmod with numbers
│   └── ...
│
├── 0x02-shell_redirections/            # Input/Output & Redirections
│   ├── 0-hello_world                   # echo redirection
│   ├── 1-confused_smiley               # echo with special chars
│   ├── 2-hellofile                     # echo to file
│   ├── 3-twofiles                      # append to files
│   ├── 4-lastlines                     # tail command
│   ├── 5-firstlines                    # head command
│   ├── 6-third_line                    # sed command
│   └── ...
│
├── 0x03-shell_variables_expansions/    # Variables & Expansions
│   ├── 0-alias                         # alias command
│   ├── 1-hello_you                     # variable expansion
│   ├── 2-path                          # PATH variable
│   ├── 3-paths                         # which command
│   ├── 4-global_variables              # printenv command
│   ├── 5-local_variables               # set command
│   └── ...
│
├── 0x04-loops_conditions_parsing/      # Loops & Conditionals
│   ├── 1-for_best_school               # for loops
│   ├── 2-while_best_school             # while loops
│   ├── 3-until_best_school             # until loops
│   ├── 4-if_9                          # if statements
│   ├── 5-4_bad_luck_8_is_your_chance  # if/else
│   ├── 6-compare_numbers               # numeric comparison
│   └── ...
│
├── 0x05-processes_and_signals/         # Process Management
│   ├── 0-what-is-my-pid                # ps command
│   ├── 1-list_your_processes           # ps with options
│   ├── 2-show_your_bash_pid            # pgrep command
│   ├── 3-show_your_bash_pid_in_its_deepest_recursion_level # recursion
│   ├── 4-to_infinity_and_beyond        # infinite loop
│   ├── 5-dont_stop_me_now              # kill command
│   └── ...
│
├── web_infrastructure_design/          # Infrastructure Architecture
│   ├── 0-simple_web_stack              # Single server design
│   │   └── diagram.png                 # Architecture diagram
│   ├── 1-distributed_web_infrastructure # Load balancing
│   │   └── diagram.png
│   ├── 2-secured_and_monitored_web_infrastructure
│   │   └── diagram.png
│   ├── 3-scale_up                      # Horizontal scaling
│   │   └── diagram.png
│   ├── design_docstring                # Design documentation
│   └── README.md
│
├── web_stack_debugging_logs/           # Debugging & Logging
│   ├── 0-nginx_likes_logs              # Access logs analysis
│   ├── 1-nginx_process_user            # Process inspection
│   ├── 2-read_and_set_user_id          # User ID configuration
│   ├── 3-write_a_script_to_debug_nginx # Debug script
│   └── ...
│
├── configuration_management/           # Puppet/Configuration
│   ├── 0-create_a_file                 # Puppet basics
│   ├── 1-install_a_package             # Package management
│   ├── 2-execute_a_command             # Command execution
│   ├── 3-install_packages_from_gem     # Ruby gems
│   └── ...
│
├── .gitignore                          # Git ignore rules
└── README.md                           # This file
```

---

## 💡 Usage

### Running Shell Scripts

```bash
# Make script executable
chmod +x script.sh

# Execute script
./script.sh

# Or use bash directly
bash script.sh

# Run with specific shell
sh script.sh
```

### Example: Creating a Web Stack Script

```bash
#!/bin/bash

# Update system packages
sudo apt-get update
sudo apt-get upgrade -y

# Install web server
sudo apt-get install -y nginx

# Install database
sudo apt-get install -y mysql-server

# Start services
sudo systemctl start nginx
sudo systemctl start mysql

# Enable on boot
sudo systemctl enable nginx
sudo systemctl enable mysql

echo "Web stack deployed!"
```

### Infrastructure Setup Example

```bash
# 1. Configure Nginx as load balancer
sudo nano /etc/nginx/nginx.conf

# 2. Set up backend servers
upstream backend {
    server server1.example.com;
    server server2.example.com;
}

server {
    listen 80;
    location / {
        proxy_pass http://backend;
    }
}

# 3. Reload configuration
sudo nginx -s reload

# 4. Monitor status
sudo systemctl status nginx
```

### Docker Deployment

```bash
# Build Docker image
docker build -t my-app .

# Run container
docker run -d -p 80:8080 my-app

# View logs
docker logs -f container_id

# Stop container
docker stop container_id
```

---

## 🔑 Key Concepts

### Shell Scripting Best Practices

```bash
#!/bin/bash

# 1. Always use set -e for error handling
set -e

# 2. Define variables clearly
DOMAIN="example.com"
PORT=80
CONFIG="/etc/nginx/sites-available/$DOMAIN"

# 3. Add error checking
if [ ! -f "$CONFIG" ]; then
    echo "Error: Configuration file not found"
    exit 1
fi

# 4. Use functions for organization
function check_dependencies() {
    for cmd in nginx mysql ssh; do
        if ! command -v $cmd &> /dev/null; then
            echo "Error: $cmd is not installed"
            exit 1
        fi
    done
}

# 5. Add logging
function log() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1"
}

log "Starting deployment..."
check_dependencies
log "All dependencies satisfied"
```

### System Performance Monitoring

```bash
# Monitor CPU usage
top -b -n 1 | head -20

# Check disk space
df -h

# Monitor memory
free -h

# View network connections
netstat -tupln

# Check running processes
ps aux --sort=-%cpu | head -10

# Monitor real-time traffic
iftop

# View system logs
journalctl -xe
```

### Load Balancing Configuration

```bash
# HAProxy example
global
    maxconn 4096
    daemon

defaults
    mode http
    timeout connect 5000ms
    timeout client 50000ms
    timeout server 50000ms

frontend web
    bind *:80
    default_backend servers

backend servers
    balance roundrobin
    server server1 10.0.0.1:8080 check
    server server2 10.0.0.2:8080 check
    server server3 10.0.0.3:8080 check
```

---

## ✨ Features

### Shell Scripting
- ✅ File and directory navigation
- ✅ File permissions and ownership
- ✅ Input/output redirection
- ✅ Variables and expansions
- ✅ Loops and conditionals
- ✅ Process management
- ✅ Signal handling
- ✅ Error handling
- ✅ Functions and libraries
- ✅ Text processing

### Infrastructure Design
- ✅ Single server architecture
- ✅ Distributed web infrastructure
- ✅ Load balancing strategies
- ✅ Database replication
- ✅ Security considerations
- ✅ Monitoring setup
- ✅ Scalability planning
- ✅ Disaster recovery

### DevOps Practices
- ✅ Automated deployments
- ✅ Configuration management
- ✅ Container orchestration
- ✅ CI/CD pipelines
- ✅ Infrastructure as Code
- ✅ Logging and monitoring
- ✅ Performance optimization
- ✅ Security hardening

---

## 🏗️ Web Infrastructure Design

### Simple Web Stack (Single Server)

```
┌─────────────────────────────────┐
│         User/Client             │
└────────────┬────────────────────┘
             │ HTTP/HTTPS
             ▼
    ┌────────────────────┐
    │  Nginx Web Server  │
    │  - Port 80, 443    │
    │  - Static files    │
    │  - Reverse proxy   │
    └────────┬───────────┘
             │
             ▼
    ┌────────────────────┐
    │  Application       │
    │  - Node.js/Python  │
    │  - Port 8080       │
    └────────┬───────────┘
             │
             ▼
    ┌────────────────────┐
    │  MySQL Database    │
    │  - Data storage    │
    │  - Port 3306       │
    └────────────────────┘
```

### Distributed Infrastructure (Load Balanced)

```
        ┌───────────────────────┐
        │   Users/Clients       │
        └───────────┬───────────┘
                    │ HTTP/HTTPS
                    ▼
         ┌──────────────────────┐
         │   Load Balancer      │
         │   (HAProxy/Nginx)    │
         └──────────┬───────────┘
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
    ┌────────┐ ┌────────┐ ┌────────┐
    │ Web 1  │ │ Web 2  │ │ Web 3  │
    │Nginx   │ │Nginx   │ │Nginx   │
    └───┬────┘ └───┬────┘ └───┬────┘
        │          │          │
        └──────────┼──────────┘
                   │
            ┌──────▼──────┐
            │   Database  │
            │   Server    │
            └─────────────┘
```

---

## 🚀 Deployment Scenarios

### Zero-Downtime Deployment

```bash
#!/bin/bash

# 1. Deploy to server B while A is serving traffic
deploy_to_server "server_b"

# 2. Run health checks
health_check "server_b"

# 3. Switch traffic to server B
switch_traffic "server_b"

# 4. Update server A while it's idle
deploy_to_server "server_a"

# 5. Health check server A
health_check "server_a"

echo "Deployment complete with zero downtime!"
```

### Blue-Green Deployment

```bash
# Current (Blue) environment is live
# Prepare new (Green) environment

# 1. Deploy to Green
docker pull new_version
docker run -d --name green -p 8081:80 new_version

# 2. Test Green
curl http://localhost:8081/health

# 3. Switch traffic
update_load_balancer green

# 4. Keep Blue as rollback
docker keep blue

# 5. Monitor
monitor_metrics
```

---

## 🌿 Branch Strategy

| Branch | Purpose | Status |
|--------|---------|--------|
| `main` | Stable, production-ready scripts | Active |
| `develop` | Active development and testing | Development |
| `testing` | Infrastructure testing | Testing |

### Branching Workflow

```
main (production)
  ↑
  └─ develop (staging)
      ├─ feature/shell-scripts
      ├─ feature/infrastructure-design
      ├─ feature/deployment-scripts
      └─ feature/monitoring
```

---

## 📚 Code Documentation

### Shell Script Documentation

All shell scripts include proper documentation:

```bash
#!/bin/bash
#
# 0-simple_forward_http_redirection - Redirect HTTP to HTTPS
#
# Description:
#     This script configures Nginx to redirect all HTTP traffic (port 80)
#     to HTTPS (port 443) using permanent redirects (301).
#
# Usage:
#     ./0-simple_forward_http_redirection domain_name
#
# Arguments:
#     domain_name (str): The domain to configure (e.g., example.com)
#
# Returns:
#     0 on success, 1 on failure
#
# Example:
#     $ ./0-simple_forward_http_redirection example.com
#     Nginx configured for HTTP redirect
#

# Main script logic
main() {
    local domain_name=$1
    
    # Validation
    if [ -z "$domain_name" ]; then
        echo "Usage: $0 domain_name" >&2
        return 1
    fi
    
    # Implementation...
}

main "$@"
```

---

## 🧪 Testing Infrastructure

### Validation Scripts

```bash
#!/bin/bash

# Test web server is running
function test_web_server() {
    if curl -s http://localhost/health | grep -q "OK"; then
        echo "✓ Web server healthy"
        return 0
    else
        echo "✗ Web server unhealthy"
        return 1
    fi
}

# Test database connectivity
function test_database() {
    if mysqladmin ping -h "$DB_HOST" &> /dev/null; then
        echo "✓ Database responsive"
        return 0
    else
        echo "✗ Database unreachable"
        return 1
    fi
}

# Run all tests
function run_tests() {
    test_web_server && test_database && echo "All tests passed"
}

run_tests
```

---

## 🔒 Security Best Practices

### Hardening Checklist

- ✅ Disable root SSH login
- ✅ Configure firewall (UFW/iptables)
- ✅ Use SSH keys instead of passwords
- ✅ Enable HTTPS/SSL certificates
- ✅ Regular security updates
- ✅ Implement fail2ban for intrusion detection
- ✅ Use strong passwords and 2FA
- ✅ Regular backups
- ✅ Log and monitor access
- ✅ Keep software updated

### SSH Hardening Example

```bash
#!/bin/bash

# Disable root login
sed -i 's/^#PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

# Disable password authentication
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config

# Change default SSH port
sed -i 's/#Port 22/Port 2222/' /etc/ssh/sshd_config

# Restart SSH service
sudo systemctl restart ssh

echo "SSH hardening complete"
```

---

## 🤝 Contributing

Contributions are welcome! Follow this workflow:

1. Create a feature branch (`git checkout -b feature/YourFeature`)
2. Commit your changes (`git commit -m 'Add YourFeature'`)
3. Push to the branch (`git push origin feature/YourFeature`)
4. Open a Pull Request to `develop`

---

## 📝 License

This project is licensed under the **MIT License** - see the LICENSE file for details.

---

## 🙏 Acknowledgements

- **Holberton School** - Project requirements and curriculum
- **Linux Foundation** - Linux documentation and standards
- **Nginx Documentation** - Official Nginx guides
- **Docker Documentation** - Container best practices
- **GNU Bash Manual** - Shell scripting reference
- **DevOps Handbook** - DevOps principles and practices

---

## 👤 Author

**Maxime Regnier**  
Holberton School Student  
GitHub: [@Maxime-Regnier](https://github.com/Maxime-Regnier)

---

**Built with ❤️ at Holberton School France**
