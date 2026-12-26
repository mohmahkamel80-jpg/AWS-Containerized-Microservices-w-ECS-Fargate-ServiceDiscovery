# Request & Deployment Flow

## Request Flow
1. **Ingress:** A client calls the Application Load Balancer (ALB) in the public subnets (`:80` / `:443`).
2. **Path-Based Routing:** ALB listener rules forward `/api/auth*`, `/api/orders*`, and `/api/notifications*` to their respective blue/green target groups.
3. **Service Discovery:** The Orders service resolves `auth.shop.local` via AWS Cloud Map (private DNS namespace, A records, TTL 10 s) and calls a healthy task IP directly.
4. **Shared Session Cache:** Auth stores the user session in ElastiCache Redis (TLS + AUTH token); every stateless Orders task reads it there.

## Deployment Flow (CI/CD: Build Once, Deploy Blue/Green)
5. **Build & Scan:** Pushing to `main` on GitHub triggers CodePipeline via a CodeStar connection. CodeBuild runs Docker build + tests, pushes images to 3 private ECR repositories (scan on push), and emits `appspec.yaml`.
6. **Deploy Handoff:** CodePipeline passes the `appspec` and task definition artifact to CodeDeploy (one deploy action per service).
7. **Canary Traffic Shift:** CodeDeploy launches a green task set and shifts ALB traffic (canary 10% then 100%).
8. **Auto-Rollback:** If a CloudWatch alarm (target group 5xx or unhealthy hosts) fires during the shift, CodeDeploy automatically rolls traffic back to the blue task set.
