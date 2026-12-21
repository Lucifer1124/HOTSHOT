# AI-Assisted Cricket Batting Assessment & Sports Development Ecosystem

An AI-powered cricket platform that analyses player-recorded net-practice videos, supports coach-validated batting assessment, and turns approved findings into practical development recommendations. The platform also connects players and coaches with relevant sporting products, resale equipment, repair services, and events.

The system is designed around a **React + TypeScript frontend**, **Spring Boot distributed microservices**, and **Python-based AI services**.

> **Project status:** Under development. Features, services, model choices, setup commands, and deployment details in this README should be kept aligned with the code currently present in the repository. Do not treat proposed or planned components as completed implementation.

---

## Contents

- [Project Overview](#project-overview)
- [Key Objectives](#key-objectives)
- [Core Workflow](#core-workflow)
- [Development Recommendation Ecosystem](#development-recommendation-ecosystem)
- [System Architecture](#system-architecture)
- [Technology Stack](#technology-stack)
- [Main Functional Modules](#main-functional-modules)
- [Repository Structure](#repository-structure)
- [Diagrams and Documentation](#diagrams-and-documentation)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Research and Evaluation Methodology](#research-and-evaluation-methodology)
- [Privacy and Responsible Use](#privacy-and-responsible-use)
- [Development Roadmap](#development-roadmap)
- [Contributing](#contributing)
- [License](#license)

## Project Overview

The project combines two connected capabilities:

1. **Cricket batting assessment:** When a player chooses to upload a mobile-recorded net-practice session, the first AI stage extracts structured numeric and categorical evidence. A Gemini-powered report-generation step turns that complete feature output into a human-readable, structured report. The second AI stage consumes that report and the associated feature data to perform rubric-based technique assessment. A coach reviews and approves or corrects the resulting draft before it is published.
2. **Sports development ecosystem:** The recommendation system can use a coach-approved assessment and an optional consent-based coach–player discussion summary. It can also work independently from video analysis using permitted player feedback, reviews, preferences, coaching feedback, and platform interactions. Recommendations can connect users with learning resources, products, resale equipment, repair services, and sporting opportunities.

The platform supports four account roles: **Player, Coach, Seller, and Admin**. An account may hold more than one role, subject to the application's permission rules. Public visitors can browse permitted homepage, marketplace, and event information without signing in. **Video analysis is optional:** users can use the platform's other services and connect with a coach without uploading a video.

## Key Objectives

- Analyse batting videos recorded in real net-practice conditions rather than relying only on curated broadcast footage.
- Identify deliveries, shot categories, batting phases, and observable pose or movement evidence.
- Attach timestamps, confidence information, and evidence references to assessment findings.
- Avoid presenting uncertain or invisible features as definite technical faults.
- Keep a qualified coach in the assessment and report-approval process.
- Convert approved findings into clear, prioritised development actions.
- Generate separate recommendations for players, coaches, academy affiliations, and local businesses.
- Match development needs with relevant marketplace listings and sporting events.
- Preserve player privacy through consent, access controls, and de-identified aggregate signals.

## Core Workflow

The platform has a video-assessment path and a separate no-video development path. The second path remains available even when a player never uploads a video.

1. **Browse and account access:** A visitor explores the public homepage, marketplace, resale, repair services, and events. A user registers or logs in to access role-specific functions.
2. **Use the platform without video:** A player can browse opportunities and products, submit feedback or reviews, update preferences, and discover or connect with a coach. Marketplace, event, account, and coaching workflows do not depend on video analysis.
3. **Optional video submission:** When a player chooses to request a batting assessment, they upload a mobile-recorded batting or net-practice video and provide the required processing consent. The submission is checked for supported format, metadata, and basic video quality.
4. **AI Service 1 — Video Intelligence:** The first AI stage processes the video, identifies relevant deliveries, and extracts structured numeric and categorical output such as measurements, shot/phase labels, pose or motion features, timestamps, confidence values, and evidence references where observable. It does not by itself produce the final human-readable assessment.
5. **Gemini report generation:** The complete structured feature output is passed through a controlled backend integration to the external Gemini API. Gemini produces a human-readable report in the expected structured format. The response is schema-validated and linked to the source analysis, feature version, and prompt/model configuration. The raw measurements remain available; they are not replaced by the LLM's wording.
6. **AI Service 2 — Technique Assessment:** The second AI stage consumes the Gemini-generated report together with the associated structured feature data. It evaluates the evidence against a versioned, coach-defined batting rubric and generates a preliminary technique assessment. This stage depends on the preceding Video Intelligence and report-generation stages; it is not an independent video-analysis workflow.
7. **Coach verification:** The coach reviews the preliminary assessment and its supporting evidence. The coach may approve it unchanged, approve it with corrections, or return it for rework. The report is not published to the player until it is approved.
8. **Final report:** The approved or corrected report is versioned and made available to the player, with its relevant evidence and assessment context.
9. **Optional discussion:** The player may request a discussion with the coach independently of the video workflow. If the required consent for transcription or summarisation is provided, the discussion can be summarised into the player's needs and the coach's recommendations.
10. **Recommendations from assessment (optional input):** If a coach-approved assessment exists, it can inform player development recommendations. A consented discussion summary can add context but is not mandatory.
11. **Recommendations without video:** The recommendation system can also be triggered by permitted player feedback, reviews, preferences, coach feedback, and platform interactions. It can generate non-video-based recommendations without an assessment report or upload.
12. **Ecosystem matching and role-specific outputs:** Recommendations can be matched with available products, resale items, repair services, learning resources, trials, camps, and tournaments. Outputs are scoped to the relevant stakeholder and the data that stakeholder is authorised to see.

If an AI or external dependency is temporarily unavailable, the affected video assessment is kept in a pending/retry or clearly marked fallback state. The rest of the platform remains usable; a failed video pipeline must not block marketplace, events, feedback, or coach-connection functionality.

## Development Recommendation Ecosystem

The recommendation layer is a core part of the project, not just a marketplace feature. Its purpose is to answer: **what should this stakeholder work on next, and which resources or opportunities could support that action?**

### Two ways to generate recommendations

**Path A — Assessment-informed recommendations**

When the player has completed the video workflow, the recommendation engine can use the coach-approved report. A discussion summary may be added when a discussion has taken place and the required consent is available. The assessment is useful context, but it is not a prerequisite for the recommendation service to operate.

**Path B — Feedback-driven recommendations (no video required)**

The recommendation engine can also use permitted information such as player-submitted feedback, preferences, product or service reviews, coach feedback, saved interests, and relevant platform interactions. This path must not invent batting-technique faults. It can instead recommend relevant coaching connections, learning resources, equipment, repair services, events, or other actions supported by those signals.

Both paths can operate separately or contribute permitted context to the same recommendation request. The engine must record which source types were used so recommendations remain explainable.

### Player development

Uses whichever permitted player context is available:

- A coach-approved assessment and, when available and consented to, the discussion summary.
- Player-submitted feedback, preferences, reviews, saved interests, and relevant platform interactions, even when no video assessment exists.
- Phase-specific practice priorities only when supported by an approved assessment or qualified coach input.
- Suggested learning material, coaching resources, suitable equipment, resale equipment, repair services, trials, camps, tournaments, and other relevant opportunities.

### Coach development

Uses permitted feedback and recurring, appropriately scoped development themes from associated players to suggest coaching priorities, learning resources, and areas where further support may be useful. Access to an individual player's assessment remains permission-controlled.

### Academy-affiliation development

Uses de-identified cohort-level patterns to identify possible needs relating to training programmes, facilities, equipment, coaching resources, and camps. The model does not require a separate Academy domain class; affiliation is represented through the relevant account or group context.

### Seller and local-business opportunities

Uses de-identified aggregate demand categories to indicate possible opportunities for new products, resale inventory, or repair services. Sellers do **not** receive individual player videos, reports, discussion summaries, private feedback, or identifiable recommendation histories.

### Recommendation approach

The initial design is intended to be transparent and data-light:

1. Accept an assessment report when one exists, but do not require a video or report for every recommendation request.
2. Accept only feedback, review, preference, and interaction data that the user has permitted the platform to use for that purpose.
3. Extract development needs only from approved findings, qualified coach input, or explicit user feedback. Do not convert an unsupported signal into a definite technique fault.
4. Exclude low-confidence or not-assessable assessment findings from definite technique recommendations.
5. Route needs to the appropriate stakeholder scope and enforce role-based access before returning results.
6. Generate candidate actions using explicit rubric-to-action rules and feedback-to-action rules.
7. Rank available resources and listings using relevant context such as category, availability, location, date, venue, and eligibility when those fields exist.
8. Store each action with its target scope, source context, title, description, rationale, priority, and status.
9. Record acknowledgement or dismissal as feedback for evaluation; do not automatically retrain a production model from individual interactions.

Collaborative filtering is not assumed at the initial stage because reliable user–item interaction history may be limited.

## System Architecture

The system uses Spring Boot services for transactional business workflows and Python services for the compute-intensive video pipeline. The video pipeline is **sequential and dependent**: Video Intelligence produces structured measurements; a Gemini integration converts that output into a structured, human-readable report; Technique Assessment consumes the report and its associated feature data. The recommendation engine is a separate capability with two independent input routes: assessment-informed context when available, and feedback-driven context that does not require a video.

### High-level architecture

```mermaid
flowchart TB
    subgraph CLIENTS[Client applications]
        PLAYER[Player]
        COACH[Coach]
        SELLER[Seller]
        ADMIN[Admin]
        WEB[React + TypeScript PWA]
        PLAYER --> WEB
        COACH --> WEB
        SELLER --> WEB
        ADMIN --> WEB
    end

    WEB -->|HTTPS / REST / WebSocket| NGINX[Nginx reverse proxy / TLS edge]
    NGINX -->|Forwarded application traffic| GW[Spring Cloud Gateway]

    subgraph BACKEND[Spring Boot business services]
        IAM[Identity, consent and access]
        VIDEO[Video intake and assessment orchestration]
        COACHING[Coach discovery, connection and review]
        FEEDBACK[Feedback, reviews and preferences]
        MARKET[Marketplace and resale]
        EVENTS[Events and opportunities]
        RECOMMENDER[Recommendation service]
        NOTIFY[Notification service]
    end

    GW --> IAM
    GW --> VIDEO
    GW --> COACHING
    GW --> FEEDBACK
    GW --> MARKET
    GW --> EVENTS
    GW --> RECOMMENDER

    VIDEO -->|Private upload reference| OBJECTS[(Private object storage)]
    VIDEO -->|DB transaction: workflow state + outbox row| PG
    PG --> OUTBOX[Outbox relay]
    OUTBOX -->|Publish after DB commit| KAFKA[(Apache Kafka)]

    subgraph AI_PIPELINE[Dependent AI assessment pipeline]
        VI[AI Service 1: Video Intelligence]
        LLMADAPTER[Gemini report adapter / orchestration component]
        GEMINI[External Gemini API]
        TA[AI Service 2: Technique Assessment]
        LLMADAPTER <-->|HTTPS request / structured response| GEMINI
    end

    KAFKA -->|analysis.requested| VI
    VI -->|video.features.extracted| KAFKA
    KAFKA -->|video.features.extracted| LLMADAPTER
    LLMADAPTER -->|assessment.context.ready| KAFKA
    KAFKA -->|assessment.context.ready| TA
    TA -->|technique.assessment.completed| KAFKA
    KAFKA -->|Assessment draft ready| COACHING

    COACHING -->|coach.review.updated: approved report| KAFKA
    KAFKA -->|Approved assessment context| RECOMMENDER
    FEEDBACK -->|recommendation.context.updated| KAFKA
    KAFKA -->|Feedback / reviews / preferences| RECOMMENDER
    COACHING -->|Optional consented discussion summary| RECOMMENDER
    MARKET -->|Listing catalogue context| RECOMMENDER
    EVENTS -->|Event catalogue context| RECOMMENDER
    RECOMMENDER -->|Role-aware actions and matches| WEB

    subgraph DATA[Persistence and infrastructure]
        PG[(PostgreSQL: application records, workflow state, outbox / inbox)]
        REDIS[(Redis: distributed rate limits and cache)]
    end
    IAM --> PG
    VIDEO --> PG
    COACHING --> PG
    FEEDBACK --> PG
    MARKET --> PG
    EVENTS --> PG
    RECOMMENDER --> PG
    NOTIFY --> PG
    GW <-->|Rate-limit counters| REDIS
    BACKEND -.->|Cache-aside reads / invalidation| REDIS
```

*Figure: Logical target architecture. The Gemini report adapter is an integration component in the assessment workflow; it does not need to be deployed as a third standalone AI model service. Keep the diagram aligned with the actual implementation as services are built.*

### Video and AI dependency flow

1. The video-intake workflow stores the uploaded video in private object storage and records its metadata and processing state in PostgreSQL.
2. The assessment orchestrator writes an `analysis.requested` event through a transactional outbox. The event carries identifiers and a secure object reference, not the video binary itself.
3. **AI Service 1 — Video Intelligence** consumes the event and performs video preprocessing, delivery/shot/phase analysis, pose or motion extraction, and confidence estimation. Its output is a versioned structured feature payload with numeric values, labels, timestamps, confidence values, and evidence references.
4. The Gemini report adapter sends the complete relevant structured feature payload to the external Gemini API. It requests a constrained report structure, validates the returned fields, and records model/prompt version and source-analysis identifiers. Gemini explains the supplied evidence; it must not invent measurements or replace the original numeric data. If a session exceeds provider request or context limits, process it in traceable delivery/phase batches and consolidate the outputs; do not silently truncate the feature payload.
5. The adapter publishes an `assessment.context.ready` event containing the validated human-readable report and a reference to the original feature payload.
6. **AI Service 2 — Technique Assessment** consumes that context. It uses the Gemini-generated report together with the original structured measurements to evaluate the coach-defined rubric and generate the preliminary assessment for coach review.
7. The coach reviews the draft, evidence and confidence information. Only the coach-approved report is published to the player and made available as assessment context for recommendations.

The Gemini API call is an external dependency. Do not expose its API key in the frontend. Send the minimum necessary data, use only consented footage-derived information, and apply the project's privacy and retention policy to request and response logs.

### Independent no-video workflow

A player does not need to submit a video to use the platform. The following functions remain available through their Spring Boot APIs:

- Account, profile, consent and role-management functions.
- Coach discovery, connection requests, messaging or session booking, subject to the implemented features.
- Player feedback, reviews, preferences and saved interests.
- Marketplace browsing, seller listings, resale, and repair-service discovery.
- Event, camp, tournament and trial discovery or registration.
- Feedback-driven recommendations based on permitted non-video signals.

The recommendation service must therefore accept either (a) an approved assessment context, (b) permitted non-video feedback/context, or (c) both. It must not block recommendation generation merely because the video pipeline has not been started or has failed.

### API gateway and service boundaries

- **Nginx:** Internet-facing reverse proxy and TLS termination. It can also apply coarse connection and request-size protections.
- **Spring Cloud Gateway:** Application routing, gateway filters, authentication-token validation or propagation, and the chosen distributed rate-limiting mechanism. Avoid configuring two competing rate-limit systems for the same routes without a defined reason.
- **Spring Boot services:** Own business validation, permissions, transactional state changes, and service APIs. A gateway check does not replace resource-level authorisation inside the services.
- **Python AI services:** Consume asynchronous work and publish result events. Heavy video processing should not keep a browser request open until the full AI pipeline finishes.

### Kafka event design, consumer groups and reliability

Kafka carries background workflow events; it is not the permanent source of truth for application records. PostgreSQL holds business state, while Kafka transports events between processing stages.

**Suggested event topics** (final names should match the implementation):

| Topic | Producer → consumer purpose |
|---|---|
| `analysis.requested` | Assessment orchestrator → Video Intelligence |
| `video.features.extracted` | Video Intelligence → Gemini report adapter |
| `assessment.context.ready` | Gemini report adapter → Technique Assessment |
| `technique.assessment.completed` | Technique Assessment → coach-review workflow |
| `coach.review.updated` | Coach-review workflow → report/recommendation/notification subscribers |
| `recommendation.context.updated` | Feedback, preferences or approved report events → Recommendation service |
| `notification.requested` | Business services → notification worker |

**Event envelope:** Every event should include a unique `eventId`, `eventType`, `schemaVersion`, `occurredAt`, `aggregateId`, `correlationId`, `causationId`, producer identity, and a payload. Use `submissionId` or `analysisRunId` as the partition key for the video pipeline so events for the same analysis are ordered within a partition. Use an appropriate stable aggregate key for other workflows.

**Consumer groups:** Give each logical subscriber its own consumer group, for example `video-intelligence`, `gemini-report-adapter`, `technique-assessment`, `coach-review`, `recommendations`, and `notifications`. Multiple instances of the same service share that service's group for parallel processing. Separate services that each need to receive the same event must use separate groups; otherwise Kafka distributes records between them rather than broadcasting a copy to each service.

**Delivery, idempotency and ordering:** Design for at-least-once delivery. Producers should use a transactional outbox so a business-state change and its outgoing event are committed together. Consumers should use an inbox/deduplication record with a unique constraint on `(consumerName, eventId)` and commit processing state before acknowledging the Kafka record. Make state transitions safe to repeat. Use a durable internal idempotency key such as `analysisRunId + featureVersion + promptVersion` for report-generation jobs. This prevents duplicate report persistence, but a timeout around an external Gemini request can still make it uncertain whether the provider processed the request; do not claim exactly-once execution or assume the provider supports idempotency unless its API contract confirms it.

**Retries and dead-letter queues:** Retry transient failures with bounded exponential backoff and jitter. Separate retryable errors (temporary network failure, rate limit, service unavailable) from permanent errors (invalid payload, unsupported schema, invalid video). After the configured retry limit, route the event to a stage-specific dead-letter topic (DLQ) with its event ID, original topic/partition/offset, failure class, attempt count, timestamp, and a safe payload reference. Do not copy raw videos, credentials, or unnecessary personal data into DLQ records. Provide monitored, authorised replay after the underlying problem is fixed; do not replay poison messages blindly.

**Kafka failure behaviour:** If Kafka is unavailable, the outbox record remains in PostgreSQL and the relay retries publication when the broker recovers. If a consumer is down, Kafka retains unacknowledged records according to topic retention and the consumer resumes from its committed offset. Monitor consumer lag, retry volume, DLQ growth, and outbox age.

### Redis: rate limiting and caching

Use Redis for fast, temporary coordination—not as the authoritative database for users, assessments, orders, or reports.

- **Distributed rate limiting:** Use one primary Redis-backed token-bucket implementation at the gateway (for example, the configured Spring Cloud Gateway Redis rate limiter or Bucket4j backed by Redis). Apply different limits by route and identity, such as IP for anonymous requests and account/user ID for authenticated requests. Protect login, registration, password recovery, upload initiation, and expensive report-generation routes more strictly. Return HTTP `429` with a suitable retry indication when a limit is exceeded. Avoid stacking multiple independent limiters on the same endpoint unless the combined policy is intentional.
- **Cache-aside:** Cache suitable read-heavy data such as public event/catalogue pages, public listing metadata, reference data, and carefully scoped dashboard summaries. Read from Redis first; on a miss, read PostgreSQL and populate the cache with a bounded TTL. Invalidate or update relevant keys after successful writes. Use clear key namespaces and avoid caching private video content, secrets, or unrestricted personal reports.
- **Redis fallback:** If Redis is unavailable, cache reads can fall back to PostgreSQL with connection-pool protection and monitoring. For rate limiting, use a conservative local emergency limit for lower-risk read routes; sensitive authentication and high-cost write routes should fail closed or return a controlled temporary-unavailable response rather than silently bypassing protection. A per-instance local limiter is only a degraded fallback, not a replacement for the shared distributed limit.
- **Idempotency:** Keep durable consumer deduplication and workflow state in PostgreSQL. A Redis TTL key can be an optimisation, but it must not be the only protection against duplicate financial, order, or assessment side effects.

### PostgreSQL indexing and persistence

PostgreSQL is the durable source of truth for accounts, permissions, submissions, processing states, coach reviews, reports, feedback, listings, events, recommendations, and outbox/inbox records. Keep ownership clear: services should use their documented persistence boundary rather than writing directly into another service's tables.

Index according to actual query patterns, not by adding an index to every column. Candidate examples (only apply them when the corresponding tables and queries exist) include:

- A unique index on normalised account email for login and account lookup.
- Composite indexes on submissions such as `(player_id, created_at DESC)` for player history and `(status, created_at)` for pending-work queues.
- A unique constraint or index on `(analysis_run_id, delivery_index)` for delivery-level analysis records.
- Review queues indexed by coach, status and update time, such as `(coach_id, status, updated_at)`.
- Listings indexed by status/category and creation time; event discovery indexed by status, start date and location fields actually used by filters.
- Recommendations indexed by target account, status and priority/creation time for dashboard queries.
- Unique indexes for inbox event deduplication and any required idempotency key.

Use `EXPLAIN (ANALYZE, BUFFERS)` and query monitoring to verify that an index improves the real workload. Add GIN indexes for JSONB or full-text search only where those fields are queried in that way. Indexes increase storage and write cost, so avoid speculative or duplicate indexes.

### Failure handling and fallback paths

| Failure or condition | Expected behaviour |
|---|---|
| Player does not upload a video | Skip the video pipeline. Account, coach connection, feedback, marketplace, events, and feedback-driven recommendations remain available. |
| Video Intelligence is temporarily unavailable | Keep the analysis job pending; retry asynchronously. Do not fabricate features or send incomplete evidence to the next stage. |
| Gemini API times out, rate-limits, or returns invalid structure | Retry transient errors with backoff and validate the schema. After the retry limit, generate a clearly labelled deterministic/template report from the available structured measurements or leave the job in a manual-review/retry state. Never present a fallback narrative as Gemini output. |
| Technique Assessment is unavailable | Retain the validated assessment context and retry. Do not publish an unassessed draft as a coach-approved report. |
| Coach review is delayed | Keep the report in a pending-review state. The player can continue using unrelated platform features. |
| Kafka broker is unavailable | Retain events in the PostgreSQL outbox and publish when Kafka recovers. |
| Redis is unavailable | Use controlled database fallback for cache reads and conservative/closed rate-limit fallback according to route sensitivity. |
| PostgreSQL is unavailable | Do not acknowledge a transaction as successful when durable state was not committed. Return a controlled service error and retry only operations that are safe to retry. |

A fallback must preserve provenance and status. Every assessment should make clear whether it used the full AI pipeline, a deterministic fallback, or manual coach input.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, TypeScript, Vite, PWA capabilities |
| Frontend state and routing | Redux Toolkit, React Router |
| API communication and UI | Axios, Tailwind CSS |
| Edge and API gateway | Nginx, Spring Cloud Gateway |
| Backend | Java 21, Spring Boot distributed services |
| Backend security and persistence | Spring Security, JWT, Spring Data JPA / Hibernate |
| Event-driven processing | Apache Kafka, transactional outbox and idempotent consumers |
| Cache and distributed rate limiting | Redis; one configured Redis-backed gateway rate limiter |
| AI Service 1 | Python-based video intelligence and feature extraction |
| LLM integration | External Gemini API through a secured backend adapter |
| AI Service 2 | Python-based technique assessment using the Gemini report and structured feature data |
| Video processing | OpenCV / FFmpeg, subject to the implemented pipeline |
| Detection, tracking and pose | Selected detector, tracker, and pose-estimation models; record exact versions in experiment documentation |
| Database | PostgreSQL with query-driven indexes and service-owned persistence boundaries |
| Media storage | Private object storage for videos and large evidence artefacts |
| Deployment | Docker / Docker Compose; cloud services according to deployment configuration |

> This table describes the target architecture. Keep only tools that are actually used in the current codebase, and document exact versions, model names, checkpoints, and configuration values in the relevant service README. Gemini is an external API dependency, not a locally hosted AI model.

## Main Functional Modules

| Module | Responsibility |
|---|---|
| User and access management | Registration, authentication, account profile, consent, role assignment, and permissions |
| Video intake and orchestration | Optional video submission, metadata validation, private storage reference, processing state, and event publication |
| Video intelligence | Video validation, frame processing, delivery segmentation, shot recognition, phase localisation, and observable pose/motion extraction |
| Gemini report adapter | Send structured feature output to Gemini, validate the structured human-readable report, and preserve source/model/prompt provenance |
| Technique assessment | Consume the Gemini report with its associated feature data, apply the versioned rubric, and produce a preliminary assessment |
| Coach review | Independent review, approval, correction, rework, and report versioning |
| Report management | Evidence-linked report history and publication of coach-approved reports |
| Coaching connection and discussion | Coach discovery/connection and optional consent-based discussion summary; available without video upload |
| Feedback and preference management | Capture user reviews, feedback, preferences, saved interests, and permitted interaction signals |
| Recommendation engine | Assessment-informed and feedback-driven need extraction, role-aware routing, action generation, contextual ranking, and feedback capture |
| Marketplace | New products, resale listings, and repair-service listings |
| Events and opportunities | Trials, camps, tournaments, and other sporting opportunities |
| Event-driven infrastructure | Kafka topics, consumer groups, outbox/inbox records, retry handling, and dead-letter queues |
| Cache and rate limiting | Redis-backed route protection and cache-aside reads |
| Administration | Account, content, workflow, and platform-level management according to authorised permissions |

## Repository Structure

The following is a suggested monorepo structure. Adjust directory names to match the actual repository; do not create empty modules just to match this example.

```text
project-root/
├── frontend/                  # React + TypeScript application
├── backend/                   # Spring Boot microservices or service modules
│   ├── identity-service/
│   ├── assessment-orchestrator/ # Workflow, Kafka events and Gemini adapter
│   ├── coach-service/          # Coach connection and review workflows
│   ├── feedback-service/       # Reviews, preferences and user feedback
│   ├── marketplace-service/
│   ├── event-service/
│   └── recommendation-service/ # Assessment + no-video feedback paths
├── ai-services/
│   ├── video-intelligence/    # Numeric/categorical feature extraction
│   └── technique-assessment/  # Consumes Gemini report + feature data
├── docs/
│   ├── diagrams/
│   ├── research/
│   └── API/
├── deployment/               # Docker and deployment configuration
├── .env.example
└── README.md
```

## Diagrams and Documentation

Keep diagrams in a dedicated folder so that they remain organised and can be reused in reports and presentations.

### Recommended diagram files

```text
docs/
└── diagrams/
    ├── system-architecture.png
    ├── use-case-diagram.png
    ├── class-diagram-page-1.png
    ├── class-diagram-page-2.png
    ├── sequence-diagram-1.png
    ├── sequence-diagram-2.png
    ├── sequence-diagram-3.png
    ├── activity-diagram-page-1.png
    └── activity-diagram-page-2.png
```

Export diagrams from the diagramming tool as PNG or SVG and place the exported files in `docs/diagrams/`. Then embed them in this README using relative paths:

```markdown
## System Architecture
![System Architecture](docs/diagrams/system-architecture.png)

## Class Diagram
![Class Diagram - Page 1](docs/diagrams/class-diagram-page-1.png)
![Class Diagram - Page 2](docs/diagrams/class-diagram-page-2.png)

## Sequence Diagrams
![Sequence Diagram - Video Assessment](docs/diagrams/sequence-diagram-1.png)
![Sequence Diagram - Coach Review](docs/diagrams/sequence-diagram-2.png)
![Sequence Diagram - Recommendations](docs/diagrams/sequence-diagram-3.png)

## Activity Diagrams
![Activity Diagram - Assessment Workflow](docs/diagrams/activity-diagram-page-1.png)
![Activity Diagram - Development Workflow](docs/diagrams/activity-diagram-page-2.png)
```

GitHub also renders Mermaid diagrams directly from Markdown code blocks, as shown in the architecture section above. For detailed UML diagrams, exported PNG/SVG images are usually easier to lay out and inspect. You can also commit the original editable `.drawio`, `.puml`, or `.pptx` source files alongside the exported images.

**Important:** The image path is relative to the repository root. File names and folder names are case-sensitive on GitHub. Commit the image files as well as the README; adding only the Markdown reference will display a broken image.

## Getting Started

The exact commands depend on the repository's folder names and service entry points. The following is a general local-development sequence.

### Prerequisites

- Git
- Node.js and npm
- Java 21 and Maven (or the Maven Wrapper included in the service)
- Python 3.x and pip
- PostgreSQL
- Redis, only if required by the configured services
- Docker and Docker Compose, if using containerised local development

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 2. Configure environment variables

Create local environment files from the provided examples, if available:

```bash
cp .env.example .env
```

Set the required database connection, authentication secret, storage configuration, AI-service endpoints, and other service-specific values. Never commit real secrets or credentials.

### 3. Start infrastructure

Start PostgreSQL, Redis, object storage emulation, or other dependencies using the repository's Docker Compose configuration, if one is provided:

```bash
docker compose up -d
```

### 4. Start backend services

Open the relevant Spring Boot service directories and use the configured Maven Wrapper or Maven command. For example:

```bash
./mvnw spring-boot:run
```

Run the command separately for each service that is part of the local configuration. Use the ports and service names defined in the project configuration.

### 5. Start AI services

For each Python service, create and activate a virtual environment, install its pinned dependencies, and run its configured application entry point. Example:

```bash
python -m venv .venv

# Windows PowerShell
.venv\Scripts\Activate.ps1

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
```

Start the service using the actual entry point and command documented in that service's folder.

### 6. Start the frontend

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite. Ensure the frontend API configuration points to the backend services running in your environment.

## Configuration

Provide an `.env.example` containing variable names and safe placeholders only. Actual variable names must match the application configuration. Typical configuration categories include:

| Category | Example placeholder |
|---|---|
| Database | `DATABASE_URL`, `DATABASE_USERNAME`, `DATABASE_PASSWORD` |
| Authentication | `JWT_SECRET` |
| Object storage | `OBJECT_STORAGE_ENDPOINT`, `OBJECT_STORAGE_BUCKET`, access credentials |
| AI services | `VIDEO_INTELLIGENCE_URL`, `TECHNIQUE_ASSESSMENT_URL` |
| Gemini API | `GEMINI_API_KEY`, model/configuration settings (server-side only) |
| Kafka | Bootstrap servers, consumer group IDs, topic names, retry/DLQ settings |
| Redis | Connection settings and route-specific rate-limit/cache configuration |
| Frontend | API base URL and public application settings |

Do not place real passwords, API keys, private video links, tokens, or personal data in Git.

## Research and Evaluation Methodology

The research evaluates both batting assessment and recommendation quality. These are related system components, but their results must be reported separately.

### Video assessment evaluation

- Use public cricket datasets only after verifying annotation definitions, licence conditions, and permitted use.
- Collect target-domain net-practice footage with informed consent and appropriate institutional approval.
- Use at least two qualified coaches to independently annotate a selected subset using a common rubric.
- Keep player and session groups intact when creating training, validation, and test splits.
- Evaluate player-held-out, session-held-out, and camera-view-held-out generalisation where the sample size permits.
- Report shot classification using macro-F1 and per-class metrics; phase localisation using temporal IoU and boundary error; rubric agreement using an appropriate agreement statistic; and confidence using calibration, coverage, and selective-risk measures.
- Report coach–coach agreement separately from AI–coach agreement.

### Recommendation evaluation

Evaluate recommendation quality independently through stakeholder review. Relevant dimensions include:

- Relevance to the approved finding or permitted aggregate need.
- Practicality and actionability of the suggested next step.
- Clarity of the explanation and rationale.
- Suitability of matched products, services, and events.
- Privacy appropriateness for the receiving role.
- Ranking quality, such as Precision@K or NDCG@K, when valid relevance labels are available.
- Catalogue and recommendation coverage.
- A paired comparison of player recommendations generated from (a) the approved report alone and (b) the approved report plus the consented discussion summary.

A recommendation being acknowledged or clicked does not by itself demonstrate skill improvement, academy growth, or business growth. Such outcomes require a separate longitudinal study.

## Privacy and Responsible Use

- Obtain informed consent before collecting or processing player videos and discussion records.
- Apply appropriate institutional review and additional guardian safeguards when participants are minors.
- Restrict access to raw videos and identifiable assessment records.
- Define retention, deletion, and withdrawal procedures.
- Keep evidence references traceable while protecting participant identity.
- Do not share individual player reports, videos, or discussion summaries with sellers or businesses.
- Use de-identified aggregate signals for coach, academy, and local-business outputs, subject to a pre-defined minimum cohort size and suppression policy.
- Do not turn low-confidence or unassessable observations into definitive technique faults.
- Treat recommendations as decision support; the coach remains responsible for interpreting training advice.
- Verify third-party dataset licences and permissions before training, redistribution, or commercial use.

## Development Roadmap

The following roadmap is a high-level guide. Update the checkboxes as implementation progresses.

- [ ] Complete account registration, authentication, and role-based access.
- [ ] Complete consent-based video upload and storage.
- [ ] Implement video validation and delivery-level processing.
- [ ] Implement shot classification, batting-phase localisation, and pose/motion extraction.
- [ ] Define and version the coach assessment rubric.
- [ ] Generate structured numeric and categorical output from Video Intelligence.
- [ ] Integrate Gemini report generation with schema validation, provenance, retry, and fallback handling.
- [ ] Implement Technique Assessment using the Gemini report and its associated feature data.
- [ ] Implement coach approval, correction, rework, and report versioning.
- [ ] Publish approved reports to players.
- [ ] Implement optional consent-based coach–player discussion summarisation.
- [ ] Implement assessment-informed and no-video feedback-driven recommendation paths.
- [ ] Keep coach discovery/connection, marketplace, and event workflows usable without video upload.
- [ ] Integrate marketplace, resale, repair-service, and event matching.
- [ ] Add Kafka outbox/inbox idempotency, bounded retries, DLQs, and replay procedures.
- [ ] Add Redis-backed rate limiting, cache fallback, and query-driven PostgreSQL indexes.
- [ ] Implement de-identified aggregation and privacy suppression for stakeholder insights.
- [ ] Complete coach and stakeholder evaluation.
- [ ] Run player-, session-, and camera-view-aware experiments and document results.
- [ ] Complete deployment, monitoring, security, and documentation.

## Contributing

Contributions should follow the existing service boundaries and coding conventions. Before submitting a change:

1. Keep API contracts and service responsibilities documented.
2. Do not commit credentials, personal data, or consented player videos.
3. Add or update tests for changed behaviour.
4. Update the relevant service README and diagrams when architecture or workflows change.
5. Record model versions, configuration, and dataset provenance for AI-related changes.

## License

Add the project's selected licence here before making the repository public. Until a licence is added, do not assume that the source code is granted for reuse. Third-party datasets and models remain subject to their own licences and terms.
