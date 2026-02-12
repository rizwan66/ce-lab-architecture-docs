# Security Documentation

## Week 2 Deployment — Security Configuration

---

## 1. Security Group Rules

### Inbound Rules

| Rule # | Port | Protocol | Source | Purpose | Justification |
|--------|------|----------|--------|---------|---------------|
| 1 | 22 | TCP | `0.0.0.0/0` | SSH admin access | Required for remote administration. **Should be restricted to admin IP in production.** |
| 2 | 80 | TCP | `0.0.0.0/0` | HTTP web traffic | Public web application access |

> **Current Gap:** SSH (port 22) is open to all IPs (`0.0.0.0/0`). This is a lab configuration — in production, restrict to a known admin CIDR or use AWS Systems Manager Session Manager instead.

### Outbound Rules

| Rule # | Port | Protocol | Destination | Purpose |
|--------|------|----------|-------------|---------|
| 1 | All | All | `0.0.0.0/0` | Allow all outbound (default) |

> Standard AWS default. In hardened environments, restrict to specific destinations (apt repositories, npm registry, etc.).

---

## 2. Application-Level Security

### Nginx Security Headers

| Header | Value | Purpose |
|--------|-------|---------|
| `X-Frame-Options` | `SAMEORIGIN` | Prevents clickjacking by blocking cross-origin iframes |
| `X-Content-Type-Options` | `nosniff` | Prevents MIME-type sniffing attacks |

### Missing Headers (Recommended Additions)

| Header | Recommended Value | Purpose |
|--------|------------------|---------|
| `Strict-Transport-Security` | `max-age=31536000; includeSubDomains` | Enforces HTTPS (requires TLS first) |
| `Content-Security-Policy` | `default-src 'self'` | Restricts resource loading origins |
| `Referrer-Policy` | `no-referrer-when-downgrade` | Controls referrer information |
| `Permissions-Policy` | `geolocation=(), microphone=()` | Disables browser features |

---

## 3. OS-Level Security

### Current Configuration

| Item | Status | Notes |
|------|--------|-------|
| UFW Firewall | **Inactive** | OS-level firewall not enabled; relying on Security Group only |
| Unattended upgrades | Unknown | Should be configured for auto security patches |
| SSH key auth | Enabled | Password authentication disabled by default on Ubuntu EC2 |
| Root login | Disabled | SSH root login disabled by default |
| Swap | None | No swap configured; OOM risk under heavy load |

### SSH Hardening

SSH uses key-based authentication (`bootcamp-week2-key.pem`) — password authentication is disabled by default on Ubuntu EC2 AMIs. The SSH daemon configuration (`/etc/ssh/sshd_config`) should enforce:

```
PasswordAuthentication no
PermitRootLogin no
PubkeyAuthentication yes
```

---

## 4. Application Security

### Node.js / Express

| Check | Status | Notes |
|-------|--------|-------|
| No hardcoded secrets | Pass | No secrets in source code |
| Input validation | N/A | Read-only GET endpoints, no user input |
| Dependency audit | Pass | `npm audit` shows 0 vulnerabilities |
| Non-root process | Pass | PM2 runs as `ubuntu` user (UID 1000), not root |
| Environment isolation | Pass | `NODE_ENV=production` set |

---

## 5. Network Security

### Defense-in-Depth Layers

```
Layer 1: AWS Security Group (perimeter firewall)
   ↓ Allow: 22, 80
Layer 2: Nginx (reverse proxy — app not directly exposed)
   ↓ Internal: localhost:8080 only
Layer 3: Node.js / Express (application logic)
   ↓ Binds to 0.0.0.0:8080
Layer 4: OS user permissions (runs as ubuntu, not root)
```

### Ports Exposed

| Port | Exposed To | Service |
|------|-----------|---------|
| 22 | Internet (should restrict) | SSH |
| 80 | Internet | Nginx → Node.js |
| 8080 | localhost only | Node.js Express |

---

## 6. Threat Model

| Threat | Likelihood | Impact | Current Mitigation | Gap |
|--------|-----------|--------|-------------------|-----|
| SSH brute force | Medium | High | Key-only auth | Port 22 open to all |
| HTTP DDoS | Medium | High | None | No rate limiting |
| Privilege escalation | Low | High | Non-root app process | — |
| Dependency vulnerability | Medium | Medium | 0 known vulns | No auto-update |
| Data exposure | Low | Low | No sensitive data stored | — |
| Man-in-the-middle | Medium | Medium | None | No HTTPS/TLS |

---

## 7. Compliance Checklist

| Control | Status |
|---------|--------|
| Principle of least privilege (app user) | ✅ Pass |
| No root application execution | ✅ Pass |
| Key-based SSH authentication | ✅ Pass |
| Anti-clickjacking header | ✅ Pass |
| MIME-sniff prevention header | ✅ Pass |
| HTTPS / TLS encryption | ❌ Missing |
| SSH restricted to admin IPs | ❌ Open to all |
| OS firewall (UFW) enabled | ❌ Inactive |
| Security patch automation | ❌ Not configured |
| HTTP rate limiting | ❌ Not configured |
| Access logs monitored | ⚠️ Logs exist, no alerting |
