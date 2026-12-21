# AI-Assisted Cricket Batting Assessment & Sports Development Ecosystem

An AI-powered cricket platform that analyses player-recorded
net-practice videos, supports coach-validated batting assessments, and
turns approved findings into practical development recommendations. It
also connects players, coaches, academies and local businesses through
sporting products, resale, repair services and events.

**Frontend:** React + TypeScript\
**Backend:** Java 21 + Spring Boot distributed microservices\
**AI:** Python-based computer-vision and assessment services\
**Status:** MCA major project --- under development

------------------------------------------------------------------------

## Why I am building this

A player can practise regularly and still struggle to understand *what*
needs improvement and *how* to improve it. Video analysis can provide
useful evidence, but an automated score alone may not be reliable or
meaningful to a player.

This project aims to connect video-based analysis with coach
verification and practical next steps. It is designed not only to assess
batting technique, but also to support the wider development ecosystem
around the player.

The goal is to turn an uploaded practice video into a coach-reviewed
assessment and, where possible, a useful development plan.

## How the platform works

1.  **Explore:** Visitors can browse the public homepage, sports
    marketplace, resale and repair listings, and sporting events.
2.  **Sign in:** Users register or log in. The platform supports Player,
    Coach, Seller and Admin roles; an account may have more than one
    role according to its permissions.
3.  **Upload:** A player uploads a mobile-recorded batting or
    net-practice video and provides the required consent.
4.  **Analyse the video:** The Video Intelligence service processes the
    footage, identifies deliveries and extracts observable information
    such as shot type, batting phase and pose or movement features.
5.  **Assess technique:** A separate Technique Assessment service
    evaluates the extracted evidence against a coach-defined rubric and
    generates a preliminary report.
6.  **Coach review:** A coach checks the findings and supporting
    evidence. The coach can approve the report, correct it and approve
    the revised version, or return it for rework.
7.  **Publish:** Only a coach-approved report is made available to the
    player.
8.  **Discuss (optional):** The player can request a discussion with the
    coach. If the required consent is given, AI can summarise the
    discussion into player needs and coach recommendations.
9.  **Recommend:** The recommendation system uses the approved
    assessment report. The discussion summary is optional and provides
    additional context when available.
10. **Support development:** Recommendations can include practice
    priorities, learning resources, equipment, resale items, repair
    services, camps, trials and tournaments.

## The development ecosystem

The recommendation system is a core part of the project. Its purpose is
to help answer: **What should this stakeholder work on next, and what
resources or opportunities could help?**

  -----------------------------------------------------------------------
  Stakeholder                         Possible development support
  ----------------------------------- -----------------------------------
  **Player**                          Practice priorities,
                                      skill-development actions, learning
                                      resources, suitable equipment,
                                      repair services and sporting
                                      opportunities.

  **Coach**                           Coaching priorities, recurring
                                      development themes across
                                      associated players, and relevant
                                      learning resources.

  **Academy**                         De-identified, group-level insights
                                      that may help identify training,
                                      facility, equipment or programme
                                      needs.

  **Seller / local business**         De-identified demand trends that
                                      may indicate opportunities for new
                                      products, resale inventory or
                                      repair services.
  -----------------------------------------------------------------------

### Recommendation flow

-   Start with the player's coach-approved assessment.
-   Add a discussion summary only when a discussion has taken place and
    the required consent is available.
-   Identify development needs from supported findings; do not turn
    uncertain or unassessable observations into definite faults.
-   Route recommendations to the relevant stakeholder.
-   Generate practical actions and match them with available listings or
    events using relevant information such as category, availability,
    location, date and eligibility.
-   Record whether a recommendation is acknowledged, dismissed or
    completed so that its usefulness can be evaluated.

The system must not expose an individual player's video, assessment
report or discussion summary to sellers. Seller and local-business
insights should be based on appropriately de-identified aggregate
demand.

------------------------------------------------------------------------

## System architecture

The platform uses a distributed microservices approach to separate
user-facing business workflows from video and assessment workloads.

-   **React + TypeScript frontend:** Provides the interface for video
    upload, dashboards, coach review, reports, marketplace browsing and
    recommendations.
-   **Spring Boot backend services:** Manage accounts, permissions,
    submissions, report lifecycle, coach review, marketplace and event
    workflows, and recommendation orchestration.
-   **Python AI services:** Handle video intelligence and technique
    assessment as separate processing responsibilities.
-   **Data and infrastructure:** Store application records and video
    assets, and support asynchronous or background processing where
    required by the implementation.

### High-level architecture

``` mermaid
flowchart TB
    U[Player / Coach / Seller / Admin] --> FE[React + TypeScript Frontend]
    FE --> BE[Spring Boot Microservices]

    BE --> AUTH[Identity and Role Management]
    BE --> SUB[Video Submission and Workflow]
    BE --> REVIEW[Coach Review and Reports]
    BE --> MARKET[Marketplace and Events]
    BE --> REC[Recommendation Orchestration]

    SUB --> VI[Python Video Intelligence Service]
    VI --> DATA[Delivery, Shot, Phase and Pose Evidence]
    DATA --> TA[Python Technique Assessment Service]
    TA --> DRAFT[Preliminary Assessment Report]
    DRAFT --> REVIEW
    REVIEW --> FINAL[Coach-Approved Assessment Report]

    FINAL --> REC
    DISC[Optional Consent-Based Discussion Summary] --> REC
    MARKET --> REC
    REC --> PLAN[Role-Aware Development Recommendations]
```

*Conceptual view: keep the service names and connections aligned with
the actual implementation as it evolves.*

## Diagrams and screenshots

The diagrams and screenshots should appear **directly inside this
README**, not as a list of external document links. To display them,
upload the image files into the repository and embed each image at the
relevant point using Markdown image syntax.

Create this folder structure:

``` text
docs/
└── images/
    ├── system-architecture.png
    ├── use-case-diagram.png
    ├── class-diagram-page-1.png
    ├── class-diagram-page-2.png
    ├── sequence-diagram-1.png
    ├── sequence-diagram-2.png
    ├── sequence-diagram-3.png
    ├── activity-diagram-page-1.png
    ├── activity-diagram-page-2.png
    ├── player-dashboard.png
    ├── video-upload.png
    ├── coach-review.png
    ├── assessment-report.png
    └── recommendations.png
```

Export the diagrams and application screenshots as PNG (or SVG where
suitable), place them in `docs/images/`, and use the following sections.
Replace the example filenames if your actual filenames differ.

### Architecture diagram

![System architecture](docs/images/Architecture-Diagram.png)

### Use-case diagram

![Use-case diagram](docs/images/Usecase-diagram.png)

### Class diagram

![Class diagram --- page 1](docs/images/Class-diagram-1.png)

![Class diagram --- page 2](docs/images/Class-diagram-2.png)

### Sequence diagrams

![Sequence diagram --- video
analysis](docs/images/Sequence-diagram-1.png)

![Sequence diagram --- coach review and
discussion](docs/images/Sequence-diagram-2.png)

![Sequence diagram ---
recommendations](docs/images/Sequence-diagram-3.png)

### Activity diagrams

![Activity diagram --- assessment
workflow](docs/images/Activity-diagram-1.png)

![Activity diagram --- development
ecosystem](docs/images/Activity-diagram-2.png)

### Application screenshots

Add screenshots as the relevant screens become available. A short
caption should explain what each screenshot demonstrates.

![Player dashboard](docs/images/player-dashboard.png)

*Player dashboard --- overview of the player's assessment and
development information.*

![Video upload screen](docs/images/video-upload.png)

*Video upload --- submitting a mobile-recorded batting session.*

![Coach review screen](docs/images/coach-review.png)

*Coach review --- verifying the AI-generated assessment before
publication.*

![Assessment report](docs/images/assessment-report.png)

*Assessment report --- coach-approved findings and evidence.*

![Development recommendations](docs/images/recommendations.png)

*Recommendations --- suggested development actions and relevant
ecosystem opportunities.*

**How to add a screenshot:** take the screenshot, save it as a PNG,
place it in `docs/images/`, and add a Markdown image line using the
exact filename. For example:

``` markdown
![Marketplace screen](docs/images/marketplace.png)
```

The image will render inside the README on GitHub. The path is a
repository-relative image reference; it does not send the reader to a
separate diagram page.

------------------------------------------------------------------------

## Technology stack and why I chose it

The technologies were selected to match the different workloads in the
project: an interactive frontend, transactional business workflows, and
compute-intensive video analysis.

  -----------------------------------------------------------------------
  Technology                          Why it is used in this project
  ----------------------------------- -----------------------------------
  **React**                           Component-based UI for dashboards,
                                      reports, upload flows and
                                      marketplace screens.

  **TypeScript**                      Adds static typing to frontend
                                      code, making API models and larger
                                      UI flows easier to maintain.

  **Vite**                            Provides a fast frontend
                                      development and build workflow.

  **Redux Toolkit**                   Manages shared client-side state
                                      where data is used across multiple
                                      screens.

  **React Router**                    Handles navigation between
                                      role-specific application views.

  **Axios**                           Provides a consistent way to
                                      communicate with backend APIs.

  **Tailwind CSS**                    Supports consistent, responsive UI
                                      styling without maintaining a large
                                      set of custom styles.

  **Java 21 + Spring Boot**           Provides a mature backend for
                                      business rules, REST APIs, security
                                      and service-level separation.

  **Spring Security + JWT**           Supports authenticated access and
                                      role-based authorisation.

  **Spring Data JPA / Hibernate**     Handles relational persistence and
                                      domain data access.

  **Python**                          Provides the computer-vision and
                                      machine-learning ecosystem needed
                                      for video processing and
                                      assessment.

  **OpenCV / FFmpeg**                 Supports video decoding, frame
                                      extraction and preprocessing where
                                      used by the pipeline.

  **PostgreSQL**                      Stores structured application data
                                      such as accounts, submissions,
                                      reviews, reports and
                                      recommendations.

  **Docker**                          Helps package services consistently
                                      and run the distributed components
                                      in development or deployment
                                      environments.
  -----------------------------------------------------------------------

Use only technologies that are present in the repository as implemented
dependencies. Add exact model names, versions and infrastructure choices
when they are finalised.

## Design decisions

-   **Separate video intelligence from technique assessment:** video
    processing extracts evidence; the assessment stage interprets that
    evidence against a rubric. This separation makes each stage easier
    to test and change.
-   **Keep coach verification in the workflow:** the AI output is
    preliminary. A coach must approve the report before it is published
    to the player.
-   **Make discussion optional:** the recommendation system must work
    from the approved report alone. A discussion summary adds context
    but is not a dependency.
-   **Use evidence and confidence:** findings should refer to observable
    evidence. Low-confidence or unavailable features should be marked as
    not assessable.
-   **Separate stakeholder views:** players, coaches, academies and
    sellers need different kinds of recommendations and should only
    receive information they are authorised to see.
-   **Avoid premature model training:** coach corrections and user
    feedback can be collected for later evaluation; they should not
    automatically retrain a live model.

## Research and evaluation direction

The research focus is the reliability and generalisation of
coach-validated, phase-specific batting assessment from player-recorded
net-practice videos, especially across unseen players, sessions and
camera views.

The evaluation should distinguish the tasks rather than report one broad
accuracy figure:

-   Shot classification: macro-F1 and class-wise results.
-   Batting-phase localisation: temporal IoU or an appropriate temporal
    detection metric.
-   Technique assessment: agreement with independent coach ratings using
    a metric suitable for the rating scale.
-   Coach consistency: inter-coach agreement on the labelled subset.
-   Generalisation: player-, session- and camera-view-separated
    evaluation where the dataset permits.
-   Recommendations: coach/player relevance ratings, actionability,
    ranking quality and the contribution of optional discussion
    summaries.

No performance value should be reported until it has been measured on
the actual implementation and documented evaluation split.

## Suggested repository structure

Adjust this structure to match the services that are actually
implemented.

``` text
project-root/
├── frontend/                  # React + TypeScript application
├── backend/                   # Spring Boot backend services
├── ai-services/
│   ├── video-intelligence/    # Video processing and feature extraction
│   └── technique-assessment/  # Rubric-based assessment
├── docs/
│   ├── images/                # Diagrams and application screenshots
│   └── research/              # Paper, datasets and experiment notes
├── deployment/                # Docker and deployment configuration
├── .env.example
└── README.md
```

## Project status and roadmap

This project is under development. The roadmap below describes intended
work; it should not be read as a claim that every feature is already
complete.

-   [ ] Complete account, role and permission workflows.
-   [ ] Complete consent-aware video submission and storage.
-   [ ] Implement and evaluate delivery segmentation and feature
    extraction.
-   [ ] Implement the rubric-based technique assessment pipeline.
-   [ ] Complete coach review, correction, versioning and report
    publication.
-   [ ] Add optional consent-based coaching discussion summaries.
-   [ ] Implement and evaluate role-aware development recommendations.
-   [ ] Integrate marketplace, resale, repair and event matching.
-   [ ] Add monitoring, deployment automation and security checks.
-   [ ] Evaluate the system with coach-labelled data and report measured
    results.

## Privacy and responsible use

-   Obtain appropriate consent before processing player videos or
    discussion recordings.
-   Apply role-based access controls to videos, reports and discussion
    summaries.
-   Do not expose individual player assessments to sellers or unrelated
    businesses.
-   Use de-identified and aggregated information for academy and
    business-level demand insights.
-   Treat AI output as decision support, not a replacement for a
    qualified coach.
-   Mark footage-dependent findings as uncertain or not assessable when
    evidence is insufficient.
-   Check dataset licences and obtain permission for any footage used in
    development or research.

## What this project demonstrates

This project brings together frontend engineering, backend service
design, AI-assisted video processing, human-in-the-loop assessment and
recommendation workflows. It is intended to demonstrate how these parts
can work as one product: not just identifying possible batting issues,
but helping stakeholders decide what to do next.

------------------------------------------------------------------------

**Built as an MCA major project.** The implementation, diagrams,
screenshots and evaluation results will be updated as development
progresses.
