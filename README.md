![FreshEats demo — responsive recipe image grid](screenshots/fresheats-grid.png)

# FreshEats

Social recipe app with **food-only YOLO moderation** on upload.

**Beta is live:** [https://d1reqap9sj9n0b.cloudfront.net](https://d1reqap9sj9n0b.cloudfront.net)

No local Docker / Compose build is required — open the link above.

**Snapshot:** `v9.0.0` on `main` · signup capped at **5 users**

## Demo focus

Uploaded photos are moderated before publish:

- Food / dish photos can publish to the grid
- Non-food images are rejected with a clear **“Not a food image — …”** error
- On AWS, the client waits for the SQS → YOLO worker result before showing success or failure

## Tech stack

| Layer | Stack |
|-------|--------|
| Client | Expo / React Native / React Native Web, Expo Router, TypeScript |
| Auth | Amazon Cognito (JWT) |
| API | FastAPI, Uvicorn, Pydantic, boto3 |
| Moderation | YOLOv8 (Ultralytics), OpenCV, SQS worker |
| Rules | Business rules engine (`workers/app/rules/engine.py`) |
| Data | RDS PostgreSQL, ElastiCache Redis |
| Storage / CDN | S3, CloudFront (web + media) |
| Compute | EKS (`fresheats-api`, `fresheats-worker`), ALB, ECR |
| IaC / ops | Terraform, CloudWatch, AWS Budgets → SNS → cutoff Lambda |
| Local demo | Docker Compose (optional) |

## Business rules engine

After YOLO detection, the worker evaluates rules and takes the **strictest** outcome (`reject` > `manual_review` / `flag_for_review` > `approve` → `publish`).

| Rule | Purpose | On fail |
|------|---------|---------|
| `content_moderation` | Safety categories (explicit, violence, etc.) | Reject (≥0.9) or flag for review (≥0.5) |
| `food_detection` | **Food-only** — require edible/plated food labels | Reject with **“Not a food image — …”** |
| `user_trust` | Low-trust accounts | Flag for review |

`food_detection` rejects portraits without food, unrelated objects (phone, car, laptop, …), kitchen items alone, empty detections, or ambiguous non-food scenes. Outcomes map to recipe status: `published` · `rejected` · `pending_review`.

## Architecture

Live AWS beta (request + food-only moderation path):

```mermaid
flowchart TB
  User[User / Expo app]
  Cognito[Amazon Cognito]
  CF[CloudFront]
  ALB[Application Load Balancer]
  subgraph EKS[Amazon EKS]
    API[FastAPI API]
    Admin[Next.js admin]
    Worker[YOLO worker]
  end
  RDS[RDS PostgreSQL]
  Redis[ElastiCache Redis]
  S3[Amazon S3]
  SQS[Amazon SQS]
  CW[CloudWatch + Budgets]

  User --> CF
  User --> Cognito
  CF --> ALB
  ALB --> API
  ALB --> Admin
  Cognito --> API
  API --> RDS
  API --> Redis
  API --> S3
  API --> SQS
  API --> CW
  SQS --> Worker
  Worker --> S3
  Worker --> RDS
  Worker --> CW
  Admin --> API
  S3 --> CF
```

Upload gate: create recipe → presigned S3 PUT → confirm-upload → SQS → YOLO → publish or **Not a food image** reject.

## Docs

| Doc | What it’s for |
|-----|----------------|
| [docs/README.md](docs/README.md) | Full product & infrastructure **specification / roadmap** |
| [docs/AWS.md](docs/AWS.md) | Live AWS beta ops (EKS, Cognito, dashboards, cost guardrails) |
| [infrastructure/README.md](infrastructure/README.md) | Terraform / Kubernetes layout |
