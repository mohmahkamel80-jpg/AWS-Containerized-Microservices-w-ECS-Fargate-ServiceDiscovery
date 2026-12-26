# Architecture Diagram

Copy your `architecture_2.png` image into this folder and rename it to `architecture.png` so it renders automatically in the root `README.md`.

## Mermaid Mirror (GitHub Native)
```mermaid
flowchart LR
    User([Users / Browser]) -->|1| ALB[Application Load Balancer]
    ALB -->|2 /api/auth*| Auth[Auth Service - Fargate :3000]
    ALB -->|2 /api/orders*| Orders[Orders Service - Fargate :3000]
    ALB -->|2 /api/notifications*| Notif[Notifications Service - Fargate :3000]

    Orders -->|3 DNS lookup| CM[AWS Cloud Map: shop.local]
    CM -->|A record| Auth
    CM -->|A record| Notif

    Auth -->|4 Session| Redis[(ElastiCache Redis)]
    Orders --> Redis
    Auth --> RDS[(RDS PostgreSQL)]
    Orders --> RDS
    Notif --> RDS

    SM[Secrets Manager] -.->|GetSecretValue| Auth
    SM -.->|GetSecretValue| Orders
    SM -.->|GetSecretValue| Notif

    Auth -.->|UDP 2000| XRay[AWS X-Ray]
    Orders -.->|UDP 2000| XRay
    Notif -.->|UDP 2000| XRay
```
