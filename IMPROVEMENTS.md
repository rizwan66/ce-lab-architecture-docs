# Proposed Improvements

## Week 2 Deployment — Infrastructure Enhancement Plan

---

## Improvement 1: Add HTTPS with TLS/SSL (Let's Encrypt)

### Problem
All traffic is currently served over plain HTTP. Credentials, tokens, or any data in transit are unencrypted. Modern browsers mark HTTP sites as "Not Secure."

### Proposed Solution
Add a **custom domain** and configure **Let's Encrypt free TLS certificates** via Certbot.

**Implementation steps:**
1. Register or point a domain (e.g., `app.example.com`) to `52.207.251.34`
2. Open port 443 in the Security Group
3. Install Certbot:
   ```bash
   sudo apt install certbot python3-certbot-nginx -y
   sudo certbot --nginx -d app.example.com
   ```
4. Certbot auto-configures Nginx for HTTPS and sets up auto-renewal
5. Add HTTP → HTTPS redirect in Nginx config:
   ```nginx
   server {
       listen 80;
       return 301 https://$host$request_uri;
   }
   ```

**After this improvement:**
```
Client ──HTTPS:443──► Security Group ──► Nginx (TLS termination) ──► Node.js :8080
```

### Impact

| Metric | Before | After |
|--------|--------|-------|
| Data-in-transit encryption | None | TLS 1.2/1.3 |
| Browser security warning | "Not Secure" | Padlock |
| Security compliance | Fail | Pass |
| Additional cost | — | $0 (Let's Encrypt is free) |

---

## Improvement 2: Add High Availability with Multi-AZ + Load Balancer

### Problem
The current single-instance architecture has a **single point of failure**:
- If `us-east-1c` has an outage, the app goes down
- Instance maintenance or reboot causes downtime
- No auto-scaling under high load

### Proposed Solution
Deploy across **two Availability Zones** behind an **Application Load Balancer (ALB)**.

```
                    Internet
                        │
               ┌────────▼────────┐
               │   ALB :443/80   │
               │  (Multi-AZ)     │
               └──────┬──────────┘
              ┌───────┴───────┐
              │               │
    ┌─────────▼────┐  ┌───────▼──────┐
    │  EC2 t3.micro│  │  EC2 t3.micro│
    │  us-east-1c  │  │  us-east-1a  │
    │  Nginx+Node  │  │  Nginx+Node  │
    └──────────────┘  └──────────────┘
```

**Implementation steps:**
1. Create AMI from current instance
2. Launch second instance in `us-east-1a` from the AMI
3. Create an ALB with a Target Group containing both instances
4. Configure ALB health checks on `/health`
5. Update Security Groups — EC2s only accept traffic from ALB SG
6. Point domain to ALB DNS name

### Impact

| Metric | Before | After |
|--------|--------|-------|
| Availability | ~99.5% (single AZ) | ~99.99% (multi-AZ) |
| Single point of failure | Yes | No |
| Zero-downtime deploys | No | Yes (rolling) |
| Auto-scaling | No | Yes (with ASG) |
| Additional monthly cost | $0 | ~+$19 (ALB + 2nd EC2) |

---

## Improvement 3: Automate Deployments with CI/CD Pipeline

### Problem
Current deployment requires manual steps:
- SSH into the server
- `git pull` or `rsync` files
- `npm install`
- `pm2 restart myapp`

This is error-prone, not repeatable, and has no rollback capability.

### Proposed Solution
Implement a **GitHub Actions CI/CD pipeline** that automatically deploys on push to `main`.

**Pipeline design:**
```
Developer pushes to main
        │
        ▼
GitHub Actions triggered
  ├── 1. Install dependencies
  ├── 2. Run tests (npm test)
  ├── 3. Security audit (npm audit)
  └── 4. Deploy to EC2 via SSH
            ├── rsync new files
            ├── npm install --production
            └── pm2 reload myapp (zero-downtime)
```

**`.github/workflows/deploy.yml` (skeleton):**
```yaml
name: Deploy to EC2

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run tests
        run: npm ci && npm test
      - name: Deploy via SSH
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          username: ubuntu
          key: ${{ secrets.EC2_SSH_KEY }}
          script: |
            cd ~/app
            git pull origin main
            npm install --production
            pm2 reload myapp
```

**EC2 SSH key stored as GitHub Actions secret** (`EC2_SSH_KEY`).

### Impact

| Metric | Before | After |
|--------|--------|-------|
| Deploy time | ~5 min manual | ~2 min automated |
| Human error risk | High | Low |
| Test enforcement | Optional | Mandatory (blocks bad deploys) |
| Rollback capability | Manual | `git revert` + re-push |
| Deploy audit trail | None | GitHub Actions log |
| Additional cost | — | $0 (GitHub Actions free tier) |

---

## Summary

| # | Improvement | Effort | Cost Impact | Priority |
|---|-------------|--------|-------------|----------|
| 1 | HTTPS / TLS with Let's Encrypt | Low (1–2 hrs) | $0 | **High** — security critical |
| 2 | Multi-AZ + Load Balancer | Medium (4–6 hrs) | +$19/mo | Medium — needed for production |
| 3 | GitHub Actions CI/CD | Low (2–3 hrs) | $0 | **High** — eliminates manual errors |

**Recommended order:** Improvement 3 → 1 → 2

Start with CI/CD (no cost, high safety impact), then secure with HTTPS, then scale with HA architecture when traffic demands it.
