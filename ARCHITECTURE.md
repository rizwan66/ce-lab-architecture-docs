# Architecture Documentation

## Week 2 Deployment — Node.js on EC2

---

## 1. High-Level Architecture

```
                          INTERNET
                             │
                        (Port 80/443)
                             │
                    ┌────────▼────────┐
                    │   AWS Security  │
                    │     Group       │
                    │  (web-server-sg)│
                    └────────┬────────┘
                             │
                    ┌────────▼────────────────────────────┐
                    │         EC2 Instance                 │
                    │    i-0842ad926bf16330e               │
                    │    t3.micro | Ubuntu 24.04           │
                    │    us-east-1c                        │
                    │                                      │
                    │  ┌──────────────────────────────┐   │
                    │  │   Nginx (Port 80)             │   │
                    │  │   Reverse Proxy               │   │
                    │  └──────────┬───────────────────┘   │
                    │             │ proxy_pass             │
                    │             │ localhost:8080         │
                    │  ┌──────────▼───────────────────┐   │
                    │  │   Node.js / Express (8080)   │   │
                    │  │   Managed by PM2              │   │
                    │  └──────────────────────────────┘   │
                    └─────────────────────────────────────┘
                             │
                    ┌────────▼────────┐
                    │   AWS VPC       │
                    │  vpc-00824d44   │
                    │  172.31.0.0/16  │
                    └─────────────────┘
```

---

## 2. Component Inventory

| Component | Type | Size | Purpose | Monthly Cost |
|-----------|------|------|---------|-------------|
| Web/App Server | EC2 | t3.micro | Run Nginx + Node.js | ~$7.60 |
| Root EBS Volume | gp2 | 8 GB | OS and application storage | ~$0.80 |
| Public IP (dynamic) | Elastic IP | N/A | Public internet access | $0.00* |
| VPC | Default VPC | N/A | Network isolation | $0.00 |
| Security Group | SG | N/A | Firewall rules | $0.00 |
| Data Transfer (est.) | Outbound | ~1 GB/mo | API responses | ~$0.09 |

> *Dynamic public IP is free while instance is running. An Elastic IP that is NOT attached costs $0.005/hr.

---

## 3. Network Architecture

### VPC Layout

```
VPC: vpc-00824d44c93540626
CIDR: 172.31.0.0/16 (default VPC)

  ┌─────────────────────────────────────┐
  │  Availability Zone: us-east-1c      │
  │                                     │
  │  ┌─────────────────────────────┐    │
  │  │  Default Public Subnet      │    │
  │  │  172.31.16.0/20             │    │
  │  │                             │    │
  │  │  EC2: 172.31.29.14 (priv)   │    │
  │  │       52.207.251.34 (pub)   │    │
  │  └─────────────────────────────┘    │
  └─────────────────────────────────────┘
```

### Traffic Flow

```
Client Request
     │
     ▼
Internet Gateway (AWS-managed)
     │
     ▼
Security Group: check inbound rules
  - Port 22:  SSH  (admin only)
  - Port 80:  HTTP (0.0.0.0/0)
     │
     ▼
EC2 Instance: 52.207.251.34
     │
     ▼
Nginx :80 (reverse proxy)
     │  proxy_pass http://localhost:8080
     ▼
Node.js Express :8080
     │
     ▼
JSON Response → Client
```

---

## 4. Software Stack

### Process Management

```
systemd
  └── pm2-ubuntu.service  (auto-start on reboot)
        └── PM2 Daemon
              └── myapp (app.js)
                    └── Node.js v18 / Express
```

### Nginx Configuration

- **Mode:** Reverse proxy (pass-through to port 8080)
- **Proxy headers set:**
  - `X-Real-IP` — client IP forwarding
  - `X-Forwarded-For` — proxy chain
  - `X-Forwarded-Proto` — original scheme
  - `Host` — original hostname
- **Security headers:**
  - `X-Frame-Options: SAMEORIGIN`
  - `X-Content-Type-Options: nosniff`
- **WebSocket support:** `Upgrade` and `Connection` headers proxied

### PM2 Configuration

| Setting | Value |
|---------|-------|
| App name | `myapp` |
| Mode | `fork` |
| Instances | `1` |
| Auto-restart | `true` |
| Max restarts | `10` |
| Restart delay | `4000ms` |
| Min uptime | `10s` |
| Max memory | `512M` |
| Startup | systemd (`pm2-ubuntu.service`) |

---

## 5. Instance Specifications

| Attribute | Value |
|-----------|-------|
| Instance ID | `i-0842ad926bf16330e` |
| Instance Type | `t3.micro` |
| vCPUs | 2 |
| RAM | 1 GB (914 MiB usable) |
| Storage | 8 GB gp2 EBS |
| Network | Up to 5 Gbps burst |
| AMI | Ubuntu 24.04.3 LTS |
| Region | `us-east-1` (N. Virginia) |
| AZ | `us-east-1c` |
| Public IP | `52.207.251.34` |
| Private IP | `172.31.29.14` |
| VPC | `vpc-00824d44c93540626` |

---

## 6. Deployment Architecture Decision Log

| Decision | Chosen Approach | Alternatives Considered | Rationale |
|----------|----------------|------------------------|-----------|
| Process manager | PM2 | systemd service, forever | PM2 offers clustering, log management, monitoring |
| Reverse proxy | Nginx | Apache, direct exposure | Nginx is lightweight, handles SSL termination, static files |
| Instance type | t3.micro | t2.micro, t3.small | Cost-effective for lab; burstable CPU |
| OS | Ubuntu 24.04 | Amazon Linux 2023, Debian | LTS, well-documented, familiar tooling |
| Deployment method | rsync + SSH | CodeDeploy, Ansible, Docker | Simple for single-instance lab deployment |
