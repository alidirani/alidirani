# Ali Dirani

**DevOps / Platform Engineer** · AWS · Terraform · Kubernetes · CI/CD · DevSecOps · Beirut, remote (UTC+2)

I build secure, automated AWS platforms, cut the bill while I'm at it, and run AI agents in production with real guardrails.

- I lead DevOps at an AI trading startup. Its whole platform is code: **7 environments, about 12 independently released services**.
- I cut its AWS compute bill by **about $10k a year** with Graviton, Spot and right-sizing, and kept prod off Spot on purpose.
- I built its release pipelines, its security scanning, and an **AI ops agent** that triages alerts but can't push to `main`.

## Open-source work

Each repo is a generic, tested version of tooling I've built or run in production. Every one has CI with tests and linters.

| Repo | What it is |
| --- | --- |
| [terraform-aws-ecs-platform](https://github.com/alidirani/terraform-aws-ecs-platform) | VPC, ALB and ECS on EC2 and Fargate, Graviton and Spot, GitHub OIDC deploy roles. Terraform with mocked `terraform test` |
| [ecs-deploy-pipeline](https://github.com/alidirani/ecs-deploy-pipeline) | GitHub Actions: build → blocking Trivy scan → deploy by digest → verify what's running → automatic rollback |
| [eks-gitops-platform](https://github.com/alidirani/eks-gitops-platform) | EKS with Karpenter, Istio, External Secrets and Argo CD; a merge is a deploy, with promotion checks |
| [aws-cost-audit](https://github.com/alidirani/aws-cost-audit) | A read-only scan that finds AWS waste and prices each finding in $/month, with a sample report |
| [secure-ai-agent-ops](https://github.com/alidirani/secure-ai-agent-ops) | Running an AI ops agent without handing it the keys: a GitHub gateway, rulesets, read-only IAM, a threat model |
| [security-scan-box](https://github.com/alidirani/security-scan-box) | Weekly attack-surface, TLS and OWASP ZAP scans, with only value-free summaries leaving the box |
| [cloudwatch-alerter](https://github.com/alidirani/cloudwatch-alerter) | A Go service that turns CloudWatch metrics and probes into grouped Slack and email alerts |
| [terraform-datadog-aws-monitors](https://github.com/alidirani/terraform-datadog-aws-monitors) | Tuned Datadog monitors, synthetics and security alerts for AWS, as Terraform, with a runbook |

I also built and run **[OctoPlus](https://octoplusapp.com)**, a SaaS I shipped end to end: FastAPI, PostgreSQL and Next.js, encryption at rest, release on tag, and tested backups.

## What I work with

**AWS** (ECS, EKS, Lambda, Aurora, RDS Proxy, SQS, ElastiCache, CloudFront, WAF, GuardDuty, IAM Identity Center) · **Terraform** · **Kubernetes** (Helm, Kustomize, Argo CD, Karpenter, Istio) · **GitHub Actions** (OIDC, reusable workflows) · **Security** (Trivy, Semgrep, OWASP ZAP, MobSF, GitHub rulesets) · **Observability** (Datadog, Prometheus, Grafana, Loki) · **Go, Python, Bash** · **AI operations** (agents in Slack and GitHub, Claude Code, self-hosted LLMs)

AWS Certified SysOps Administrator – Associate · AWS Certified Cloud Practitioner

## Work with me

I take on fixed-price projects: AWS cost reviews, CI/CD to AWS, Terraform for new or existing accounts, and security hardening.

[Website](https://alidirani.github.io) · [LinkedIn](https://www.linkedin.com/in/ali-dirani98) · [alialdiranieng@gmail.com](mailto:alialdiranieng@gmail.com)
