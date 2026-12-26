# Deployment & Observability

## Blue/Green & Scaling
- **CodeDeploy Strategy:** Canary 10% traffic for bake period, then 100%.
- **Rollback:** Automatic rollback on deployment failure or CloudWatch alarm (`5xx`, unhealthy hosts).
- **Capacity Providers:** `FARGATE` + `FARGATE_SPOT` for cost optimization.
- **Auto Scaling:** Target tracking auto scaling based on CPU utilization.

## Observability
- **CloudWatch:** Centralized logs, Container Insights, and target group alarms.
- **AWS X-Ray:** Each task includes an `xray-daemon` sidecar listening on `UDP 2000`, building an end-to-end service map (`ALB > orders > auth, notify`).
- **Stateless Design:** Sessions live in ElastiCache Redis so tasks can be replaced or scaled without dropping user sessions.
