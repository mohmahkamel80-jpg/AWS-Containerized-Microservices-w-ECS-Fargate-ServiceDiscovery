# Security & IAM Design

- **Execution Role (`ecsTaskExecutionRole`):** Used by the ECS agent to pull images from ECR, emit logs to CloudWatch, and read **only** that service's secrets from Secrets Manager.
- **Task Role (`ecsTaskRole`):** Used by the application container itself — scoped to **X-Ray write only**.
- **Secrets Injection:** DB credentials, Redis AUTH token, API keys, and internal API key are injected at container startup using `secrets.valueFrom` in the task definition (never hardcoded in images or env vars).
- **Network Isolation:** All Fargate tasks, RDS PostgreSQL, and ElastiCache Redis reside in private subnets. Security groups allow port `:3000` only from the ALB and from other tasks.
- **Internal API Protection:** `/internal/*` endpoints are **not** routed by the ALB and require an internal key header.
- **ECR Scanning:** All 3 private repositories have vulnerability scanning enabled on push.
