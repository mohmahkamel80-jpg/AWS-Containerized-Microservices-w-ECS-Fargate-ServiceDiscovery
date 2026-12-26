# Containerized Microservices on ECS Fargate with Service Discovery

Auth, Orders, and Notifications migrated from a monolithic Node.js application into three microservices running on **Amazon ECS Fargate**, fronted by a single **Application Load Balancer (ALB)**, discovered internally through **AWS Cloud Map**, with runtime secrets from **AWS Secrets Manager**, shared sessions in **ElastiCache Redis**, distributed tracing via **AWS X-Ray**, and **CodePipeline + CodeDeploy** blue/green deployments.

![Architecture Overview](architecture/architecture.png)

> **Note:** Save your attached `architecture_2.png` into `diagrams/architecture.png` before pushing to GitHub so it renders directly at the top of this README.

## Architecture Highlights
- **Compute:** Amazon ECS Fargate cluster using `FARGATE` and `FARGATE_SPOT` capacity providers in private subnets (`awsvpc` mode) inside VPC `10.0.0.0/16` (2 Availability Zones, `us-east-1`).
- **Routing:** Single ALB in public subnets with `:80`/`:443` path-based rules forwarding `/api/auth*`, `/api/orders*`, and `/api/notifications*` to blue/green target groups.
- **Service Discovery:** AWS Cloud Map private DNS namespace (`shop.local`, A records, TTL 10 s). Orders resolves `auth.shop.local` and calls a task IP directly.
- **Data & State:** Stateless containers store shared sessions in **ElastiCache Redis** (TLS + AUTH token) and persistent data in **RDS PostgreSQL** (schema per service).
- **Secrets Management:** **AWS Secrets Manager** holds DB creds, Redis token, API keys, and internal key, injected at task start via `valueFrom` (`GetSecretValue`).
- **Observability:** **AWS X-Ray** daemon sidecar (`UDP 2000`) for traces and service map (`ALB -> orders -> auth, notify`) plus **CloudWatch** logs, Container Insights, and 5xx / unhealthy host alarms.
- **CI/CD:** **GitHub (CodeStar connection)** → **CodePipeline** → **CodeBuild** (Docker build, tests, push to 3 private **ECR** repos with scan-on-push) → **CodeDeploy** (ECS blue/green canary 10% then 100%, automatic rollback on alarm).

## Request & Deployment Flow
1. A client calls the ALB; one load balancer fronts all three services.
2. Path rules forward `/api/auth*`, `/api/orders*`, `/api/notifications*`.
3. Orders resolves `auth.shop.local` through Cloud Map and calls a task IP.
4. Auth stores the session in Redis; every Orders task reads it there.
5. CodeBuild builds the images and pushes them to ECR (scan on push).
6. CodePipeline passes `appspec` + task definition to CodeDeploy.
7. CodeDeploy starts a green task set and shifts ALB traffic (canary).
8. A CloudWatch alarm during the shift triggers automatic rollback.

## Repository Contents
- `diagrams/` — Placement guide for `architecture.png` and Mermaid mirror.
- `docs/` — Detailed notes on request/deployment flow, Security & IAM, and Observability.
- `ecs/` — Sample Fargate task definitions (with X-Ray sidecar and `secrets.valueFrom`) for Auth, Orders, and Notifications.
- `cicd/` — `buildspec.yml` and CodeDeploy `appspec-*.yaml` templates for blue/green deployments.
- `policies/` — Least-privilege IAM Execution Role and Task Role (X-Ray write only) JSON policies.

## Security & IAM Summary
| Component | Configuration |
| :--- | :--- |
| **Execution Role** | ECR pull, CloudWatch logs, and **only** that task's secrets |
| **Task Role** | X-Ray write only |
| **Secrets Manager** | DB creds, Redis token, API keys, internal key |
| **Injection** | Task definition `secrets: valueFrom` |
| **Security Groups** | Port `:3000` from the ALB and from tasks |
| **Subnets** | Tasks, RDS, and Redis are in private subnets |
| **ECR** | 3 private repositories, vulnerability scan on push |
| **Internal API** | `/internal/*` not routed by ALB, protected by key header |

## License

MIT, see [LICENSE](LICENSE).
