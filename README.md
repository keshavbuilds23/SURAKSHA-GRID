# SURAKSHA GRID (सुरक्षा ग्रिड)

### Offline-First Disaster Preparedness, Risk Intelligence & Response Coordination Platform

**WHYCODE4U Hackathon 2026**

[Overview](#overview) · [Features](#key-features) · [Architecture](#system-architecture) · [Workflow](#operational-workflow) · [Installation](#getting-started) · [Evaluation](#evaluation-guide)

---

> **Prototype & Simulation Disclaimer**
>
> Suraksha Grid is an engineering prototype developed for WHYCODE4U Hackathon 2026. Its disaster scenarios, geographic coordinates, incident reports and operational datasets are simulated, using representative scenarios inspired by the Brahmaputra River Basin in Assam.
>
> The platform is not connected to government emergency authorities, does not dispatch real emergency services, and does not provide operational flood forecasting or guaranteed evacuation guidance. It must not be used as a primary life-safety system during an actual disaster.

---

## 1. Overview

During large-scale disasters, particularly monsoon floods, damaged communication infrastructure can disconnect affected communities and field volunteers from emergency coordination teams.

Even when connectivity becomes available intermittently, response organizations may face another challenge: fragmented information, duplicate distress reports, unverified requests and limited visibility into available relief resources.

**Suraksha Grid addresses this coordination gap.**

It is an offline-first disaster response coordination platform designed to connect citizens, field volunteers, NGOs and response coordinators through a unified operational system.

The platform enables users to record incidents with or without internet connectivity, synchronize reports when connectivity becomes available, verify incoming information, prioritize incidents and coordinate the allocation of available relief resources.

Its core principle is simple:

**Technology should improve disaster response coordination while keeping critical operational decisions under human control.**

## 2. The Problem We Address

Disaster response operations frequently encounter five interconnected challenges:

- **Communication disruption:** Connectivity failures prevent affected communities and field teams from consistently communicating with response coordinators.
- **Fragmented reporting:** Incident information arrives through multiple channels, creating inconsistent and duplicated records.
- **Unverified information:** Coordinators must distinguish genuine distress reports from inaccurate, outdated or misleading information.
- **Resource visibility:** NGOs and relief organizations may lack a unified view of available equipment, supplies and operational capabilities.
- **Coordination inefficiency:** Without structured incident tracking and resource allocation, response operations become difficult to monitor and audit.

Suraksha Grid provides a structured coordination workflow to address these challenges.

## 3. Key Features

### 3.1 Offline-First Incident Reporting

- Record disaster incidents without an active internet connection.
- Capture hazard categories, landmarks, coordinates and affected population estimates.
- Store pending reports locally using IndexedDB.
- Synchronize queued reports when connectivity becomes available.
- Support fault-tolerant partial batch synchronization.

### 3.2 Incident Verification & Triage

- Incoming reports initially receive a `PENDING` verification status.
- Authorized coordinators can verify or reject submitted incidents.
- Server-side rules calculate operational severity.
- Coordinators can manually escalate severity with mandatory justification.
- Potential duplicate reports are identified for human review.
- Conflicting idempotency requests are rejected without overwriting original records.

### 3.3 NGO Network Management

- Register and manage partner NGO profiles.
- Maintain organizational dossiers and staging depot information.
- Track equipment inventory and operational capabilities.
- Conduct structured NGO verification through five audit criteria.
- Manage the transition of verified organizations from simulated to operational status.

### 3.4 Explainable NGO Recommendation Engine

Suraksha Grid includes a multi-criteria recommendation engine to help coordinators identify potentially suitable NGO partners for an incident.

The recommendation system evaluates:

- Organizational capabilities.
- Availability of relevant resources.
- Distance to staging depots.
- Operational verification status.
- Other configured matching criteria.

It provides composite scores and supporting explanations to help coordinators understand recommendations.

The system supports both simulated demonstration matching and operational-data-based matching modes.

Recommendations remain advisory and do not independently authorize deployments.

### 3.5 Resource Allocation & Inventory Management

- Monitor available relief resources.
- Allocate boats, medical rations and water purification kits.
- Prevent allocations to unverified incidents.
- Use atomic database transactions for allocation operations.
- Restore inventory for eligible undispatched cancellations.
- Require physical depot check-in before restoring resources from in-transit cancellations.

### 3.6 Incident Tracking & Auditability

- Maintain incident status histories.
- Record verification decisions and severity adjustments.
- Track resource allocation, cancellation and return events.
- Maintain an immutable operational event history.
- Provide coordinators with a traceable record of important decisions.

### 3.7 Interactive Disaster Map

- Display geographic incident information using MapLibre GL JS.
- Represent operational information through GeoJSON.
- Use public map tiles when online.
- Provide bundled geographic boundary data as a limited offline fallback.

The offline map fallback does not include a complete offline street-map tile repository.

---

## 4. Operational Workflow

Suraksha Grid follows a five-stage, human-supervised coordination process.

```text
  REPORT
    |
    v
  VERIFY
    |
    v
  PRIORITIZE
    |
    v
  ALLOCATE
    |
    v
  TRACK
```

**Stage 1 — Report**

Citizens and volunteers submit incident reports through the Progressive Web Application. Reports can be captured offline and stored locally.

**Stage 2 — Verify**

Incoming reports enter the system with a pending verification status. Authorized coordinators review the available information and determine whether an incident should be verified or rejected.

**Stage 3 — Prioritize**

The backend calculates operational severity using deterministic rules. Coordinators can manually escalate severity with a recorded justification. Potential duplicates are surfaced for human assessment rather than automatically merged.

**Stage 4 — Allocate**

Coordinators inspect available inventory and allocate resources to verified incidents. Database transactions maintain allocation consistency and prevent invalid inventory operations.

**Stage 5 — Track**

Incident updates, verification decisions and resource operations are recorded in an auditable event timeline until the incident reaches its final status.

---

## 5. System Architecture

Suraksha Grid uses a modular architecture built around a React frontend, a Node.js backend and a transactional SQLite database.

| Layer | Technology | Responsibility |
|---|---|---|
| Frontend | React 18, Vite, TypeScript | Responsive application interface |
| Mapping | MapLibre GL JS, GeoJSON | Geographic incident visualization |
| Offline storage | IndexedDB, idb | Local report persistence and synchronization |
| Backend | Node.js, Express | REST API and operational business logic |
| Validation | Zod | Request and data validation |
| Database | SQLite, better-sqlite3 | Transactional data persistence |
| Authentication | JWT, bcryptjs | Authentication and role-based access |
| Background capabilities | Service Worker | Offline caching and application support |

### Architecture Overview

```text
+--------------------------------------+
|           CLIENT APPLICATION         |
|                                      |
|  React + TypeScript + Vite           |
|                                      |
|  Incident Reporting                  |
|  Disaster Map                        |
|  NGO Network                         |
|  Coordinator Dashboard               |
|                                      |
+------------------+-------------------+
                   |
                   v
+--------------------------------------+
|          OFFLINE ENGINE              |
|                                      |
|  IndexedDB                           |
|  Local Report Queue                  |
|  Service Worker                      |
|  Partial Batch Synchronization       |
+------------------+-------------------+
                   |
             Connectivity
                   |
                   v
+--------------------------------------+
|             BACKEND API              |
|                                      |
|  Node.js + Express                   |
|                                      |
|  Authentication & RBAC               |
|  Incident Management                 |
|  Verification & Severity             |
|  NGO Management                      |
|  Recommendation Engine               |
|  Resource Allocation                 |
|  Audit Events                        |
+------------------+-------------------+
                   |
                   v
+--------------------------------------+
|            DATABASE                  |
|                                      |
|  SQLite                              |
|  Transactional Operations            |
|  WAL Mode                            |
|  Inventory Consistency               |
|  Incident Event History              |
+--------------------------------------+
```

### Backend API

The backend exposes a versioned REST API under:

`/api/v1`

It implements authentication, role-based access control, request validation, rate limiting and response-data redaction.

### Database & Consistency

SQLite is configured with:

- Write-Ahead Logging (WAL) mode.
- A database busy timeout of 5000 milliseconds.
- Transactional resource allocation.
- Referential integrity constraints.
- `ON DELETE RESTRICT` where required to protect operational records.

---

## 6. User Roles & Access Control

Suraksha Grid implements role-based access control.

| Role | Primary responsibilities |
|---|---|
| Public / Citizen | Submit incident reports and access permitted public information |
| Volunteer | Submit and synchronize field reports |
| Coordinator | Verify incidents, manage NGOs and coordinate resource allocation |
| Admin | Administrative management and privileged system operations |

Access to sensitive operational information is restricted according to authorization rules. Public responses use data-transfer-object redaction to prevent unnecessary exposure of citizen and contact information.

---

## 7. Artificial Intelligence Policy

AI is optional and non-essential to the core operational workflow.

If Gemini integration is enabled, its role is limited to advisory text-processing tasks such as:

- Suggesting standardized incident categories.
- Structuring unorganized incident descriptions.
- Assisting with non-critical text interpretation.

AI is not authorized to:

- Verify or reject incident reports.
- Independently change incident severity.
- Merge or dismiss duplicate reports.
- Allocate or cancel emergency resources.
- Invent survivor information, emergency contacts or casualty figures.

All critical operational decisions remain under authorized human supervision.

The application must remain functional without external AI services.

---

## 8. Technical Scope & Limitations

### What Suraksha Grid Provides

- Offline-capable incident reporting.
- Local report persistence and synchronization.
- Human-controlled incident verification.
- Deterministic severity assessment.
- NGO registration and capability management.
- Explainable NGO recommendations.
- Transactional resource allocation.
- Operational audit trails.
- Geographic incident visualization.

### What Suraksha Grid Does Not Provide

The following capabilities are outside the current prototype scope:

- Satellite imagery analysis or SAR-based flood detection.
- Predictive hydrological modelling or flood-depth forecasting.
- Automated safe-evacuation route generation.
- Complete offline street-level map tiles.
- Live GPS telemetry from physical rescue fleets.
- Direct integration with NDRF, SDRF, ASDMA or emergency helplines.
- Automated emergency dispatch.
- Autonomous AI-driven operational decisions.

These boundaries are intentional and distinguish implemented prototype capabilities from potential future development.

---

## 9. Getting Started

### Prerequisites

- Node.js v18.0.0 or later.
- npm.
- Git.

### 9.1 Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd SURAKSHA-GRID
```

### 9.2 Configure the Backend

```bash
cd backend
npm install
```

Create your local environment configuration:

```bash
cp .env.example .env
```

Configure the required environment variables, including development authentication settings.

Provision the coordinator account and demo data:

```bash
npm run provision:coordinator
npm run seed:demo
```

Start the backend:

```bash
npm run dev
```

Backend development server:

`http://localhost:5000`

### 9.3 Configure the Frontend

Open a second terminal in the repository root:

```bash
npm install
npm run dev
```

Frontend development server:

`http://localhost:5173`

### 9.4 Environment & Credential Security

- Never commit `.env` files.
- Never publish actual coordinator passwords or JWT secrets.
- Use unique, locally configured development credentials.
- Use secure secrets and appropriate deployment configurations outside local development.
- Rotate any credentials that have previously been exposed publicly.

---

## 10. Evaluation Guide

The following workflow is intended for hackathon judges and local prototype evaluation.

1. Start the backend and frontend.
2. Open `http://localhost:5173`.
3. Explore the application in Public Mode.
4. Sign in using the coordinator credentials provisioned locally through the backend setup process.
5. Open the Incident Triage section.
6. Inspect incoming reports and verify or reject them.
7. Review incident severity and potential duplicate suggestions.
8. Open the NGO Network section.
9. Register and inspect partner NGO profiles.
10. Review NGO verification criteria and operational capabilities.
11. Test the NGO recommendation engine.
12. Inspect resource availability and test eligible allocation and cancellation operations.
13. Review incident event histories and audit records.
14. Test offline report creation and synchronization by temporarily disconnecting network access.

All evaluation scenarios and seeded operational data are simulated.

---

## 11. Testing & Quality Assurance

The project includes automated backend tests and validation procedures for its core workflows.

### Backend Integration Tests

```bash
cd backend
npm test
```

### Backend Type Checking

```bash
npm run typecheck
```

### Frontend Production Build

```bash
cd ..
npm run build
```

The reported test suite covers authentication, authorization, NGO management and recommendation workflows. Test results should be verified against the current repository before claiming a specific passing-test count.

---

## 12. Project Documentation

Detailed technical documentation is maintained in the `docs/` directory.

| Document | Description |
|---|---|
| `docs/PROJECT_BRIEF.md` | Project objectives and overview |
| `docs/PROBLEM_ANALYSIS.md` | Problem context and disaster-response challenges |
| `docs/FEATURE_SCOPE.md` | Implemented features and exclusions |
| `docs/architecture/SYSTEM_ARCHITECTURE.md` | Architecture and data flows |
| `docs/architecture/DATABASE_SCHEMA.md` | Database structure and constraints |
| `docs/architecture/API_CONTRACT.md` | REST API specifications |
| `docs/architecture/TECH_STACK.md` | Technology choices and trade-offs |
| `docs/ngo/NGO_NETWORK_MODEL.md` | NGO network and capability model |
| `docs/recommendations/RECOMMENDATION_ENGINE.md` | Recommendation methodology |
| `docs/security/SECURITY_CHECKLIST.md` | Security and authorization controls |
| `docs/preparedness/PREPAREDNESS_PROGRAMME.md` | Preparedness programme |
| `docs/development/TESTING_CHECKLIST.md` | Testing and offline validation |
| `docs/presentation/DEMO_SCRIPT.md` | Demonstration walkthrough |
| `docs/presentation/PITCH_STRUCTURE.md` | Presentation structure |

---

## 13. Future Development

Potential directions for future development include:

- Integration with verified public disaster and weather data sources.
- More comprehensive offline geographic datasets.
- Improved NGO capability and availability synchronization.
- Multi-district operational coordination.
- Additional accessibility and multilingual support.
- Secure integration with authorized disaster management systems.
- Enhanced analytics for disaster preparedness and response planning.

These are proposed development directions, not claims about current functionality.

---

## 14. License

This project is distributed under the MIT License. See the [`LICENSE`](LICENSE) file for details.

---

## 15. Vision

**Disaster response should not depend on perfectly functioning communication networks or fragmented organizational coordination.**

Suraksha Grid aims to build a connected, resilient and accountable coordination ecosystem that helps communities, volunteers, NGOs and response teams work together more effectively.

**One Network. Better Coordination. Stronger Communities.**

---

*Developed for WHYCODE4U Hackathon 2026.*
