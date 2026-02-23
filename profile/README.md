# Consul

**Visa consultancy CRM platform** — streamlining agency operations for managing travellers, cases, documents, and visa applications.

Consul provides a multi-tenant platform where visa consultancy agencies manage their entire workflow: from traveller intake and document collection to case tracking and status updates. Travellers access a self-service portal via secure OTP-authenticated magic links to submit forms, upload documents, and track their application status.

## Architecture

```
                 consulapp.co
                      │
               ┌──────┴──────┐
               │    nginx     │  SSL termination + routing
               └──────┬──────┘
      ┌────────┬──────┼──────┬──────────┐
      ▼        ▼      ▼      ▼          ▼
  frontend  backend  canvas  landing  postgres
  React 18  Django   FastAPI  Static   PG 16
```

| Layer | Technology |
|-------|-----------|
| **Backend** | Django 5 + DRF, SimpleJWT, PostgreSQL 16 |
| **Frontend** | React 18 + TypeScript + Vite, Tailwind CSS + shadcn/ui |
| **Canvas** | FastAPI microservice — document image processing |
| **Infrastructure** | GCP, Docker Compose, nginx, GitHub Actions CI/CD |
| **Storage** | Google Cloud Storage with signed URLs |

## Repositories

| Repo | Description |
|------|-------------|
| [`backend`](https://github.com/Consul-App/backend) | Django API — auth, cases, documents, traveller portal |
| [`frontend`](https://github.com/Consul-App/frontend) | React SPA — staff dashboard & traveller portal |
| [`canvas`](https://github.com/Consul-App/canvas) | FastAPI — document image processing |
| [`landing`](https://github.com/Consul-App/landing) | Public landing page for consulapp.co |
| [`devops`](https://github.com/Consul-App/devops) | Infrastructure — Docker Compose, nginx, CI/CD, GCP |

---

<sub>[consulapp.co](https://consulapp.co)</sub>