# Restaurant Web App – Cloud Re‑Architecture

**Tech stack:** Django, PostgreSQL/MySQL on Amazon RDS, AWS Elastic Beanstalk (Docker on AL2023), AWS CodePipeline/CodeBuild, Amazon S3 (+ optional CloudFront), Amazon ECR, CloudWatch.

---

## 1) Executive Overview
This document turns a traditional single‑server Django restaurant app into a scalable, secure, and low‑ops platform on AWS. You'll containerize the app, deploy it on Elastic Beanstalk (EB) using Docker, move the database to Amazon RDS with read replicas for scale, wire a CI/CD pipeline for zero‑touch deploys, and add observability, backups, and security hardening.

## 2) Reference Architecture (High Level)

```
Users ─▶ Route 53 (DNS) ─▶ ALB (Elastic Beanstalk)
│
├─▶ EC2 (EB Auto Scaling) ──▶ Docker container (Gunicorn+Django)
│   └─▶ Sidecar/agent (logs, metrics)
│
├─▶ Static/Media: Amazon S3 (optional CloudFront CDN)
│
└─▶ Database: Amazon RDS (primary)
     └─▶ RDS Read Replicas (read‑only scale)

CI/CD: GitHub/CodeCommit ─▶ CodePipeline ─▶ CodeBuild (build+tests+image) ─▶ ECR ─▶ EB Deploy
Secrets: Secrets Manager / SSM Parameter Store → exposed to app via EB env vars
Logs & Metrics: CloudWatch Logs, Metrics, Alarms; EB Enhanced Health
Backups: RDS automated backups + snapshots; S3 versioning + lifecycle
```

Blue/Green & Immutability (At a glance): Deploy new version to green → smoke tests → CNAME swap → traffic moves instantly. Use immutable updates or rolling with batches for in‑place changes.

---

## 3) Folder Structure (Monorepo example)
```
restaurant-app/
├─ app/ # Django project root
│  ├─ restaurant/ # Django project package (settings, wsgi)
│  ├─ menus/ # Example app
│  ├─ orders/ # Example app
│  ├─ customers/ # Example app
│  ├─ manage.py
│  └─ requirements/ # Split reqs
│     ├─ base.txt
│     ├─ prod.txt
│     └─ dev.txt
├─ docker/ # Container artifacts
│  ├─ Dockerfile
│  └─ gunicorn.conf.py
├─ eb/ # Elastic Beanstalk configuration
│  ├─ Dockerrun.aws.json # (if single remote image) or use Dockerfile build
│  ├─ .ebextensions/ # AL2 (legacy) configs – still useful
│  │  ├─ 01_packages.config
│  │  ├─ 02_nginx_proxy.config
│  │  └─ 90_migrations.config
│  └─ .platform/ # AL2/AL2023 hooks (preferred)
│     ├─ hooks/
│     │  ├─ prebuild/10_collectstatic.sh
│     │  ├─ predeploy/20_migrate.sh
│     │  └─ postdeploy/30_warmup.sh
│     └─ nginx/conf.d/00_proxy.conf
├─ deploy/ # CI/CD definitions
│  ├─ buildspec.yml # CodeBuild
│  ├─ pipeline.json # CodePipeline (or IaC)
│  └─ cdk/ or terraform/ # Infra as Code (optional)
├─ scripts/ # Local helpers (fmt, lint, db tasks)
├─ tests/
└─ README.md
```

---

## 4) Containerization (Docker)
### Example Dockerfile (AL2023 base, slim & secure)
```dockerfile
FROM public.ecr.aws/docker/library/python:3.12-alpine
RUN apk add --no-cache build-base libpq-dev postgresql-client
WORKDIR /srv/app
COPY app/requirements/base.txt requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
COPY app/ ./
RUN adduser -D web && chown -R web:web /srv/app
USER web
ENV GUNICORN_CMD_ARGS="--bind 0.0.0.0:8000 --workers 3 --timeout 60 --accesslogfile -"
CMD ["gunicorn", "restaurant.wsgi:application"]
```

### Gunicorn example (`docker/gunicorn.conf.py`)
```python
workers = 3  # or 2 * CPU + 1
threads = 2
keepalive = 75
max_requests = 1000
max_requests_jitter = 100
```

---

## 5) Elastic Beanstalk (EB) – App & Environment
**Platform:** Docker on AL2023 (single container). EB provisions ALB + Auto Scaling + EC2 and wires health checks.

**Environment Settings (key points):**
- Instance type: start with t3.small / t3.medium.
- Capacity: min=2, max=Auto (scale by CPU or ALB 5XX/latency).
- Load balancer: ALB; stickiness off unless sessions require it.
- Health: Enhanced Health on; health check path `/health/`.
- VPC: public subnets for ALB, private subnets for EC2; NAT for egress.
- Logs: enable streaming to CloudWatch Logs.
- Env vars: inject DB URL, secret key, cache URL, email creds via Secrets integration.
- Hooks & Tasks (migrations/static) use `.platform/hooks/` instead of heavy `.ebextensions`.

**Sample hook (predeploy migration):**
```bash
#!/bin/bash
set -euo pipefail
source /var/app/venv/*/bin/activate || true
python manage.py migrate --noinput
```

---

## 6) Database: Amazon RDS (+ Read Replicas)
- Engine: PostgreSQL or MySQL.
- Connectivity: same VPC, private subnets, SG only from EB instances.
- Backups: automated backups (≥7 days), daily snapshot window.
- Read Replicas: create 1+ read replicas; route read‑only queries/reporting to them.
- Failover: Multi‑AZ for primary; promote a replica when needed.

**Django DATABASES (illustrative):**
```python
DATABASES = {
 "default": dj_database_url.config(env="DATABASE_URL", conn_max_age=600, ssl_require=True),
 "replica": dj_database_url.parse(os.getenv("REPLICA_DATABASE_URL", ""))
}
DATABASE_ROUTERS = ["restaurant.dbrouters.ReadReplicaRouter"]
```

---

## 7) Static & Media: S3 (+ optional CloudFront)
- Install `django-storages[boto3]` and configure `STATICFILES_STORAGE` and `DEFAULT_FILE_STORAGE` to S3.
- Run collectstatic during build/deploy. Optionally add CloudFront for global caching.

**Sample settings:**
```python
INSTALLED_APPS += ["storages"]
AWS_STORAGE_BUCKET_NAME = os.getenv("AWS_STORAGE_BUCKET")
STATICFILES_STORAGE = "storages.backends.s3boto3.S3Boto3Storage"
DEFAULT_FILE_STORAGE = "storages.backends.s3boto3.S3Boto3Storage"
STATIC_URL = f"https://{AWS_STORAGE_BUCKET_NAME}.s3.amazonaws.com/static/"
MEDIA_URL  = f"https://{AWS_STORAGE_BUCKET_NAME}.s3.amazonaws.com/media/"
```

---

## 8) CI/CD with CodePipeline + CodeBuild
**Flow:** Source → Build (tests & linters, Docker build, push to ECR) → EB Deploy (green env) → smoke tests → CNAME swap.

**Example `buildspec.yml`:**
```yaml
version: 0.2
phases:
  install:
    runtime-versions:
      python: 3.12
  pre_build:
    commands:
      - pip install -r app/requirements/base.txt -r app/requirements/prod.txt
      - pytest -q
      - aws ecr get-login-password | docker login --username AWS --password-stdin $AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com
  build:
    commands:
      - IMAGE_URI=$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com/restaurant:$CODEBUILD_RESOLVED_SOURCE_VERSION
      - docker build -t $IMAGE_URI -f docker/Dockerfile .
      - docker push $IMAGE_URI
  post_build:
    commands:
      - printf '{"ImageURI":"%s"}' "$IMAGE_URI" > imagedefinitions.json
artifacts:
  files:
    - imagedefinitions.json
    - eb/Dockerrun.aws.json
```

---

## 9) Secrets & Config
Use Secrets Manager or SSM Parameter Store for `SECRET_KEY`, DB credentials, API keys. Inject as environment variables in EB. Rotate secrets and refresh EB env after rotation.

---

## 10) Observability (Logs, Metrics, Alerts)
- CloudWatch Logs: stream Nginx/Gunicorn/app logs.
- Metrics/Alarms: CPU, memory (CW agent), ALB 4xx/5xx, latency, EB health.
- Tracing: AWS X-Ray or OpenTelemetry exporter (optional).
- Dashboards: CloudWatch dashboards per environment.

---

## 11) Scaling & Performance
- EB Auto Scaling on CPUUtilization (target 50–60%).
- Horizontal scaling first; adjust Gunicorn workers accordingly.
- Add RDS read replicas for heavy read endpoints.
- Optional cache: ElastiCache/Redis for sessions and caching.

---

## 12) Security Hardening
- Private subnets for EC2 & RDS; only ALB public.
- Security groups least privilege; DB SG allows only EB instances.
- HTTPS only (ALB 443 with ACM cert). HTTP → HTTPS redirect.
- `DEBUG=False`, secure cookies, HSTS, CSRF, `ALLOWED_HOSTS`, strong `SECRET_KEY`.
- IAM roles with minimum permissions to S3/ECR/Secrets.
- S3: block public access; use presigned URLs when needed.
- Dependency scanning in CI (pip-audit, safety).

---

## 13) Deployment Strategies
- Blue/Green: deploy to green, run tests, swap CNAME.
- Immutable: EB creates new instances with new version and shifts traffic after health OK.
- Use platform hooks for maintenance tasks during deploy.

---

## 14) Runbooks (Operations)
- Rollback: re‑deploy previous EB app version or swap CNAME back to blue.
- Migrations: use predeploy hook; for risky schema changes, use 2‑step migrations (expand → code → contract).
- Backups/Restore: verify RDS backups; practice snapshot restore to staging.
- Log retention: CW Logs retention 30–90 days; S3 archive for long‑term.

---

## 15) Cost Controls
- Right‑size instances; scale to zero in dev.
- Share ALB across environments where appropriate.
- S3 lifecycle to IA/Glacier for old assets/logs.
- Use Graviton instances where compatible.

---

## 16) Example Environment Variables
```
DJANGO_SETTINGS_MODULE=restaurant.settings.prod
SECRET_KEY=... (from Secrets)
DATABASE_URL=postgres://user:pass@host:5432/db
REPLICA_DATABASE_URL=postgres://user:pass@replica:5432/db
AWS_STORAGE_BUCKET=my-restaurant-assets
ALLOWED_HOSTS=app.example.com
```

---

## 17) Minimal Health Endpoint
```python
# restaurant/health/views.py
from django.http import JsonResponse

def health(request):
    return JsonResponse({"status": "ok"})
```
Add route `/health/` for ALB/EB health checks.

---

## 18) Local Development
- Use `docker-compose` with services: web, db, redis, minio (S3-compatible).
- Use `.env` files (not committed) and `django-environ` for parity with production.

---

## 19) Optional Enhancements
- CDN: CloudFront in front of S3 and ALB.
- WAF: managed rules, rate limiting, IP reputation.
- Canary tests: synthetic checks post‑deploy.
- Feature flags: LaunchDarkly/Unleash for safer rollouts.

---

## 20) Quick Checklist
- [ ] Dockerized Django (Gunicorn)
- [ ] EB Docker platform (AL2023)
- [ ] RDS (Multi‑AZ) + Read Replicas
- [ ] S3 static/media (+CloudFront optional)
- [ ] CodePipeline/CodeBuild to ECR→EB
- [ ] Secrets Manager/SSM for secrets
- [ ] CloudWatch Logs/Metrics/Alarms
- [ ] HTTPS via ACM on ALB
- [ ] Blue/Green or Immutable deploys
- [ ] Auto Scaling tuned

---

## 21–30) Operational Guidance (summary)
- Operational Readiness Review (ORR) before major launches.
- Automate runbooks via AWS Systems Manager Automation.
- Version runbooks in VCS; perform dry runs.
- Use CloudWatch alarms to trigger automated runbooks.
- Use IaC quality tools (tfsec, checkov, cdk-nag).
- Periodic Well‑Architected reviews using AWS Well‑Architected Tool.
- Secrets hygiene: never hardcode; audit and rotate.
- Patch management via Systems Manager Patch Manager.
- Follow a runbook automation lifecycle: document → automate → test → roll out → monitor.
- Consider AWS App Runner as an alternative to Elastic Beanstalk for simplified container management.

---

*Prepared for: restaurant-app re‑architecture*

