# ce-lab-architecture-docs

> **Week 2 Deployment Lab** — Architecture Documentation
> Cloud Engineering Bootcamp | Region: `us-east-1` | Deployed: February 2026

---

## Overview

This repository documents the production deployment of a Node.js Express application on AWS EC2 as part of the Cloud Engineering Bootcamp Week 2 lab.

The application serves a REST API with health-check capabilities, running behind Nginx as a reverse proxy, managed by PM2 for process reliability and auto-restart.

---

## Quick Reference

| Item | Value |
|------|-------|
| Public IP | `52.207.251.34` |
| Instance ID | `i-0842ad926bf16330e` |
| Instance Type | `t3.micro` |
| Region / AZ | `us-east-1` / `us-east-1c` |
| OS | Ubuntu 24.04.3 LTS |
| Application Port | `8080` (internal) / `80` (public) |
| Live URL | http://52.207.251.34 |
| Health Endpoint | http://52.207.251.34/health |

---

## Repository Contents

| File | Description |
|------|-------------|
| [README.md](README.md) | This overview |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Full architecture documentation |
| [architecture-diagram.png](architecture-diagram.png) | Visual architecture diagram |
| [SECURITY.md](SECURITY.md) | Security group rules and hardening |
| [COSTS.md](COSTS.md) | Monthly cost breakdown and optimization |
| [IMPROVEMENTS.md](IMPROVEMENTS.md) | Proposed infrastructure improvements |

---

## Application Endpoints

```
GET /         → Returns app info (message, hostname, uptime, environment)
GET /health   → Returns health status and timestamp
```

**Sample response — `GET /`:**
```json
{
  "message": "Week 2 Deployment Lab",
  "hostname": "ip-172-31-29-14",
  "uptime": 36.45,
  "environment": "production"
}
```

---

## Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | Node.js | 18.20.8 |
| Framework | Express | 4.18.2 |
| Process Manager | PM2 | 6.0.14 |
| Reverse Proxy | Nginx | 1.24.0 |
| OS | Ubuntu | 24.04.3 LTS |
| Cloud | AWS EC2 | t3.micro |
