# Cost Analysis

## Week 2 Deployment — AWS Cost Breakdown

> Pricing based on **us-east-1 (N. Virginia)** on-demand rates as of Q1 2026.
> All prices in USD.

---

## 1. Current Monthly Cost

| Service | Resource | Unit Price | Usage | Monthly Cost |
|---------|----------|-----------|-------|-------------|
| EC2 | t3.micro (On-Demand) | $0.0104/hr | 730 hrs | **$7.59** |
| EBS | gp2, 8 GB | $0.10/GB-mo | 8 GB | **$0.80** |
| Data Transfer | Outbound to internet | $0.09/GB | ~1 GB est. | **$0.09** |
| Public IP | Dynamic (attached) | $0.00 | Running | **$0.00** |
| VPC | Default | $0.00 | — | **$0.00** |
| Security Group | — | $0.00 | — | **$0.00** |
| **Total** | | | | **~$8.48/mo** |

> **Note:** The instance may be covered under AWS Free Tier (750 hrs/mo of t2.micro or t3.micro for 12 months for new accounts), bringing the effective cost to **$0** during the free tier period.

---

## 2. Annual Cost Projection

| Scenario | Monthly | Annual |
|----------|---------|--------|
| Free tier (first 12 months) | $0.89* | ~$10.68 |
| Post free tier (on-demand) | $8.48 | ~$101.76 |
| Reserved Instance (1-yr, no upfront) | $4.89 | ~$58.68 |
| Reserved Instance (1-yr, all upfront) | ~$4.10 | ~$49.20 |

> *Only EBS + data transfer during free tier.

---

## 3. Cost Breakdown by Category

```
Monthly Cost Distribution (~$8.48 total)
─────────────────────────────────────────

EC2 Compute    ████████████████████  $7.59  (89.5%)
EBS Storage    ██                    $0.80  ( 9.4%)
Data Transfer  ▌                     $0.09  ( 1.1%)
```

---

## 4. Optimization Opportunities

### Option A: Reserved Instance (Immediate Savings)

| Commitment | Upfront | Monthly | Annual Savings vs On-Demand |
|-----------|---------|---------|----------------------------|
| On-Demand (baseline) | $0 | $7.59 | — |
| 1-yr No Upfront | $0 | $4.89 | **35% / ~$32.40/yr** |
| 1-yr Partial Upfront | ~$29 | $3.65 | **52% / ~$53/yr** |
| 1-yr All Upfront | ~$44 | $3.67 (amort.) | **52% / ~$53/yr** |
| 3-yr All Upfront | ~$87 | $2.42 (amort.) | **68% / ~$69/yr** |

### Option B: Savings Plans

AWS Compute Savings Plans offer up to **66% savings** vs on-demand with more flexibility than Reserved Instances (applies across instance families and regions).

### Option C: Right-Sizing

Current usage with `t3.micro` (1 GB RAM, 2 vCPU):
- Memory used: ~417 MB / 914 MB (45%)
- This is appropriate sizing for the workload. No downsizing possible (t3.nano has 512 MB — tight).

### Option D: Scheduled Shutdown (Lab/Dev Only)

If this instance is only needed during business hours (e.g., 8am–6pm weekdays):

| Schedule | Running Hours/Month | Monthly Cost |
|----------|-------------------|-------------|
| 24/7 (current) | 730 hrs | $7.59 |
| Business hours only | ~230 hrs | $2.39 |
| **Savings** | | **~$5.20/mo (68%)** |

Use AWS Instance Scheduler or a Lambda cron to automate.

---

## 5. Cost at Scale

If the application needed to scale to handle production traffic:

| Architecture | Monthly Cost | Notes |
|-------------|-------------|-------|
| Single t3.micro (current) | $8.48 | No HA, no redundancy |
| t3.small (2 GB RAM) | $15.18 | More headroom |
| t3.micro + ALB | $24.48 | Load balancer adds ~$16/mo |
| 2x t3.micro + ALB (HA) | $32.07 | Multi-AZ high availability |
| ECS Fargate (0.25 vCPU / 0.5 GB) | ~$9.20 | Serverless containers, no EC2 mgmt |
| App Runner | ~$7.50 | Fully managed, auto-scale to zero |

---

## 6. Cost Monitoring Recommendations

| Action | Tool | Purpose |
|--------|------|---------|
| Set billing alarm | AWS Budgets | Alert when spend > $10/mo |
| View cost breakdown | AWS Cost Explorer | Identify top cost drivers |
| Enable Cost Allocation Tags | AWS Billing | Tag resources with `Project: bootcamp-week2` |
| Review Trusted Advisor | AWS Support | Get free right-sizing recommendations |
