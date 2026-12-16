# Sanskar

Design for a short-video platform that teaches good behaviour to children aged 3 to 8, with a companion app for parents. Written for the **AI for Bharat Hackathon** (AI for Learning and Developer Productivity track).

> **Status:** requirements and design only. This repository contains no application code.

- [Requirements](requirements.md)
- [Design document](design.md)

## Problem
Young children tune out direct correction, parents burn out repeating it, and generic video platforms give little personalisation or parental visibility.

## Proposed solution
- 30 to 90 second vertical stories with the child as the main character
- Values shown through actions instead of lectures
- A child app and a parent app, paired by QR code and synced in real time

## Proposed architecture

```mermaid
flowchart LR
  C[Child app<br/>React Native or Flutter] -->|events| I[AWS IoT Core]
  C --> CDN[CloudFront + S3<br/>video]
  I --> API[API Gateway + Lambda]
  P[Parent app] <-->|REST / WebSocket| API
  API --> AI[Personalize, Polly, Rekognition,<br/>SageMaker, Transcribe]
  API --> D[(DynamoDB)]
  API --> R[(RDS PostgreSQL)]
```

## Proposed data model
- **DynamoDB:** `Users`, `Videos`, `WatchEvents`, `Recommendations`
- **PostgreSQL:** `parent_accounts`, `child_profiles`, `behavioral_challenges`, `behavior_reports`, `campaigns`, `campaign_participations`, `device_pairings`

```mermaid
erDiagram
  PARENT ||--o{ CHILD : has
  CHILD }o--o{ CAMPAIGN : joins
  CHILD ||--o{ BEHAVIOR_REPORT : receives
  CHILD ||--|| DEVICE_PAIRING : uses
```

**Skills shown:** requirements analysis, system design, cloud architecture, child-data privacy planning.
