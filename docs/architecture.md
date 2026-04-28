# Architecture Document

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## 1. Overview

TaskForge is designed as a layered web application. Each layer has a single, clearly defined responsibility   this makes the system easier to secure, test, and scale independently. The guiding principle of the architecture is: **the user stays in control, and no consequential action happens without their knowledge.**

The current implementation is a static website (HTML/CSS) that communicates the architecture concept. The layers described below represent the planned full-system design.

---

## 2. System Layers

```
┌─────────────────────────────────────────────┐
│           Client (Web / Mobile)             │  ← User-facing interface
├─────────────────────────────────────────────┤
│              API Gateway                    │  ← Auth, routing, rate limits
├─────────────────────────────────────────────┤
│     Orchestrator + Policy Engine            │  ← Workflows + permission checks
├─────────────────────────────────────────────┤
│          Queue + Worker Pool                │  ← Background task execution
├─────────────────────────────────────────────┤
│     Data Layer + Security Services          │  ← Storage, secrets, audit log
└─────────────────────────────────────────────┘
```

### Layer 1   Client (Web / Mobile)

**What it does:** This is the interface the student sees and interacts with. It handles login, account linking, displaying suggested actions, and showing the audit log. Crucially, this is where the user approves or rejects any suggested action before anything happens.

**Technology (planned):** React (web), React Native (mobile)  
**Current state:** Static HTML/CSS site demonstrating the concept

**Key design decisions:**
- Suggestions are displayed before any action is taken
- Risky or irreversible actions show an explicit approval prompt
- The interface is intentionally simple to reduce cognitive load for busy students

---

### Layer 2   API Gateway

**What it does:** Acts as the front door for all requests from the client. Verifies that the user is authenticated before passing requests deeper into the system, routes requests to the correct service, and enforces rate limits to prevent abuse.

**Technology (planned):** Node.js + Express, or a managed API gateway (AWS API Gateway / Kong)

**Key design decisions:**
- All unauthenticated requests are rejected at this layer before reaching business logic
- Rate limiting prevents runaway loops or malicious scripts from overloading the system
- Routing is centralized here so individual services don't need to know about each other

---

### Layer 3   Orchestrator + Policy Engine

**What it does:** The Orchestrator coordinates multi-step workflows (e.g., "read email → parse intent → generate suggestion → wait for approval → create calendar event"). The Policy Engine sits alongside it and checks every proposed action against the user's permission settings before the Orchestrator proceeds.

**Technology (planned):** Node.js services, with a rule-based policy engine

**Key design decisions:**
- The Orchestrator and Policy Engine are intentionally separate components   combining them would create a single large component that's hard to test and change
- The Policy Engine can be updated to change permission rules without touching workflow logic
- If the Policy Engine rejects an action, the Orchestrator stops immediately and notifies the user

---

### Layer 4   Queue + Worker Pool

**What it does:** Longer-running tasks (fetching emails, calling the Google Calendar API, sending notifications) are pushed onto a queue instead of being run synchronously. Worker processes pick up jobs from the queue and execute them in the background, keeping the user interface fast and responsive.

**Technology (planned):** Redis (queue), Node.js workers

**Key design decisions:**
- Workers are stateless   they read job parameters from the queue and don't hold state between jobs
- Every job has a unique task ID stored in the database; before executing, a worker checks whether this task has already been completed (idempotency check) to prevent duplicate calendar events or emails
- Failed jobs are retried with exponential backoff up to three times before being marked as failed and logged

---

### Layer 5   Data Layer + Security Services

**What it does:** Handles all persistent storage, credential management, and the audit log.

| Component | Technology (planned) | Purpose |
|---|---|---|
| Primary database | PostgreSQL | User data, task records, suggestion history |
| Cache | Redis | Session data, job queue |
| Secrets manager | AWS Secrets Manager / Vault | OAuth tokens, API keys |
| Audit log | Append-only PostgreSQL table | Permanent record of every action |

**Key design decisions:**
- OAuth tokens are never stored in the application code or environment variables   only in the secrets manager
- The audit log is append-only: records can never be edited or deleted, only added
- Database access is restricted to the minimum required permissions per service (least-privilege principle)

---

## 3. Key Architecture Decisions & Rationale

### Decision 1: Layered Architecture over Monolith

A layered architecture was chosen over a single monolithic application because each layer can be tested, secured, and scaled independently. For example, if the worker pool needs to handle more tasks during busy periods, only that layer needs to scale   the client and API gateway remain unchanged.

### Decision 2: Suggestions Before Actions

TaskForge never automatically performs an action   it always shows a suggestion first. This was an explicit architectural decision driven by the core value of user control. Technically this means the Orchestrator creates a "pending suggestion" record before doing anything, and waits for a client-side approval event before proceeding.

### Decision 3: Idempotent Workers

Because workers can fail and retry, there is a risk of executing the same action twice (e.g., creating two identical calendar events). The solution is to assign every task a unique ID at creation time, store its status in the database, and have each worker check the status before executing. This is called idempotency and is a standard pattern in distributed systems.

---

## 4. Identified Risks and Mitigations

| Risk | Description | Mitigation |
|---|---|---|
| Over-privileged API access | Connecting to Gmail with full read/write access creates a large attack surface | Use least-permission OAuth scopes   request only the specific permissions needed (e.g., read-only for emails, create-only for calendar events) |
| Orchestrator doing too much | If the Orchestrator handles workflows AND policy checks AND task execution, it becomes fragile and hard to test | Split into three separate components: Orchestrator, Policy Engine, Workers |
| Duplicate actions from worker retries | A worker that fails midway and retries could create two calendar events or send the same reminder twice | Unique task IDs + status tracking (idempotency)   workers check status before executing |
| Audit log tampering | If action records can be edited, trust is undermined | Append-only log with no update or delete permissions granted to any application service |

---

## 5. Architecture Diagram (Current Phase)

The current static site demonstrates the architecture concept through the layered table on the About page (`about.html`). A full interactive architecture diagram is planned for a future phase.

See also: [ci-cd-diagram.png](./images/ci-cd-diagram.png) for the CI/CD pipeline architecture.

---

*Last updated: April 28, 2026*
