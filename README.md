# 🌐 System Engineering & DevOps — Web Infrastructure Design

> A series of progressively complex web infrastructure architectures, from a single server to a fully scaled, secured, and monitored multi-server setup — designed as part of the Holberton School curriculum.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Linux](https://img.shields.io/badge/OS-Linux%2FUbuntu-FCC624?logo=linux&logoColor=black)
![Nginx](https://img.shields.io/badge/Web%20Server-Nginx-009639?logo=nginx&logoColor=white)
![HAProxy](https://img.shields.io/badge/Load%20Balancer-HAProxy-lightgrey)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql&logoColor=white)
![Holberton School](https://img.shields.io/badge/Holberton-School-red)

---

## 📋 Table of Contents

- [Project Overview](#-project-overview)
- [Infrastructure Designs](#-infrastructure-designs)
- [Technologies](#-technologies)
- [Key Concepts](#-key-concepts)
- [Project Structure](#-project-structure)
- [Branch Strategy](#-branch-strategy)
- [Contributing](#-contributing)
- [Author](#-author)

---

## 🎯 Project Overview

This project covers **web infrastructure design** — the art of architecting reliable, scalable, and secure server setups. Rather than writing code, the focus is on system thinking: how components (web servers, load balancers, databases, firewalls, monitoring agents) fit together, and what happens when any single one fails.

Each design answers questions like:
- What is the role of each component?
- What are the single points of failure (SPOF)?
- How does the system handle downtime during maintenance?
- How does it scale under high traffic?

---

## 🏗 Infrastructure Designs

### 0 — Simple Web Stack

**[View Diagram →](https://imgur.com/tRAg5Vd)**

A single-server architecture hosting a full LAMP-style stack:

```
User → DNS (foobar.com → 8.8.8.8)
     → Server (Nginx → App server → MySQL)
```

| Component | Role |
|---|---|
| DNS | Resolves `www.foobar.com` to the server IP via an A record |
| Nginx | Web server — handles HTTP requests, serves static files, proxies to app |
| Application server | Executes the application code |
| MySQL | Stores and retrieves application data |
| Server | The single physical/virtual machine hosting everything |

**Issues with this design:** Single Point of Failure (SPOF), downtime during maintenance, no horizontal scaling.

---

### 1 — Distributed Web Infrastructure

**[View Diagram →](https://imgur.com/Qn7nHsC)**

A three-server setup with a load balancer, two web/app servers, and a primary-replica database cluster:

```
User → HAProxy (load balancer, Round-Robin)
     → Web/App Server 1
     → Web/App Server 2
          ↓
     MySQL Primary ← → MySQL Replica
```

| Component | Role |
|---|---|
| HAProxy | Distributes traffic between servers using Round-Robin algorithm |
| Web Server 1 & 2 | Redundant Nginx + app server pairs (Active-Active setup) |
| MySQL Primary | Handles all write operations |
| MySQL Replica | Replicates from Primary; handles read operations |

**Issues with this design:** HAProxy is still a SPOF; no HTTPS; no monitoring.

---

### 2 — Secured and Monitored Web Infrastructure

**[View Diagram →](https://imgur.com/FvA0q1Q)**

Extends design 1 with security and observability layers:

```
User → Firewall 1
     → HAProxy (SSL termination)
     → Firewall 2 → Web Server 1 (+ monitoring agent)
     → Firewall 3 → Web Server 2 (+ monitoring agent)
                          ↓
                    MySQL Primary (+ monitoring agent)
                    MySQL Replica
```

| Component | Role |
|---|---|
| 3× Firewalls | Network-level access control at each layer |
| SSL Certificate | Encrypts traffic between user and load balancer (HTTPS) |
| 3× Monitoring clients | Collect metrics and logs; send to Sumologic or equivalent |

**Why HTTPS?** Encrypts data in transit — protects against eavesdropping and man-in-the-middle attacks.

**What monitoring collects:** QPS (queries per second), CPU/memory usage, error rates, response times.

**Issues with this design:** SSL terminated at the load balancer (traffic between LB and servers is unencrypted); only one MySQL Primary accepts writes; all components on each server share resources.

---

### 3 — Scale Up

**[View Diagram →](https://imgur.com/oJmrlNL)**

Component separation for maximum scalability and resilience:

```
User → HAProxy Cluster (Primary + Secondary, no SPOF)
     → Dedicated Web Server (Nginx only)
     → Dedicated App Server (application code only)
     → Dedicated Database Server (MySQL only)
```

| Change from Design 2 | Reason |
|---|---|
| HAProxy cluster (2 nodes) | Eliminates the load balancer as SPOF |
| Web server separated from app server | Each can scale independently |
| App server separated from DB server | DB can be tuned/sized independently |

**Why split components?** Each tier can be scaled horizontally and tuned for its specific workload without affecting the others.

---

## 🛠 Technologies

| Technology | Role |
|---|---|
| **Nginx** | Web server — HTTP handling, static file serving, reverse proxying |
| **HAProxy** | Load balancer — traffic distribution, SSL termination, health checks |
| **MySQL** | Relational database — Primary/Replica replication |
| **Linux/Ubuntu** | Base operating system for all servers |
| **SSL/TLS** | Encryption of client-to-server traffic |
| **Firewalls** | Network access control |
| **Monitoring agents** | Metrics collection (Sumologic, Datadog, etc.) |

---

## 🔑 Key Concepts

**SPOF (Single Point of Failure)** — any component whose failure brings down the whole system. Eliminated by adding redundancy (active-active or active-passive pairs).

**Active-Active vs Active-Passive**
- *Active-Active*: Both servers handle traffic simultaneously (better throughput).
- *Active-Passive*: One server is live, the other is on standby (simpler failover).

**Primary-Replica (Master-Slave) Database**
- Primary accepts reads and writes.
- Replica replicates from Primary asynchronously and handles reads only.
- Application must direct writes to Primary and can direct reads to either.

**SSL Termination at the load balancer** — convenient but means internal traffic is unencrypted. End-to-end encryption requires SSL on each server too.

---

## 📂 Project Structure

```
holbertonschool-system_engineering-devops/
│
└── web_infrastructure_design/
    ├── 0-simple_web_stack              # Imgur link to diagram
    ├── 1-distributed_web_infrastructure
    ├── 2-secured_and_monitored_web_infrastructure
    ├── 3-scale_up
    └── README.md
```

---

## 🌿 Branch Strategy

| Branch | Purpose |
|---|---|
| `main` | Stable, reviewed designs |
| `develop` | Work-in-progress diagrams |
| `testing` | Peer review and feedback |

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/new-design`)
3. Commit with a clear message (`git commit -m 'feat: add CDN layer to design 3'`)
4. Push and open a Pull Request to `develop`

---

## 📝 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Maxime Regnier**  
Holberton School Student — France  
GitHub: [@Maxime-Regnier](https://github.com/Maxime-Regnier)  
LinkedIn: [maxime-régnier](https://www.linkedin.com/in/maxime-régnier/)

---

**Built with ❤️ at Holberton School France**
