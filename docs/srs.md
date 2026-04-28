# Software Requirements Specification (SRS)

**Project:** TaskForge — Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026  
**Course:** Software Engineering Methods

---

## 1. Introduction

### 1.1 Purpose

This document defines the functional and non-functional requirements for TaskForge, a web-based personal automation assistant for students. It serves as the authoritative reference for design, development, and testing throughout the project.

### 1.2 Project Scope

TaskForge is a web application that connects to a student's email and calendar accounts and suggests helpful automation actions — such as creating calendar events from emails or turning messages into reminders. The system never performs risky actions without explicit user approval, and every action is logged for transparency.

The current deliverable is a static website (HTML/CSS) that demonstrates the project concept, UI layout, and system architecture. A fully functional backend with live email/calendar integrations is planned for a future phase.

### 1.3 Intended Audience

- The developer (Ritchie Jara)
- Course instructor evaluating the project
- Any future contributors who may extend the system

### 1.4 Definitions

| Term | Definition |
|---|---|
| CI/CD | Continuous Integration / Continuous Deployment — automated build, test, and deploy pipeline |
| Audit Log | A permanent record of every action taken by the system |
| Suggestion | A proposed action shown to the user before anything happens |
| Approval | An explicit user click confirming a risky or irreversible action |
| Worker | A background process that executes longer tasks like email/calendar operations |
| Idempotency | The property that running an action multiple times has the same effect as running it once |

---

## 2. Overall Description

### 2.1 Product Perspective

TaskForge is a standalone web application. In its full form it integrates with third-party services (Gmail, Google Calendar) via OAuth. The current phase focuses on the informational website and documented system design.

### 2.2 Product Functions

- Display project overview and core value proposition to visitors
- Explain the system architecture in clear, accessible language
- Provide a contact/feedback form for user input
- Demonstrate planned automation workflows (connect → suggest → approve → execute)

### 2.3 User Classes

| User Class | Description |
|---|---|
| Student User | Primary user — connects accounts and reviews task suggestions |
| Site Visitor | Views the project website to understand what TaskForge does |
| Developer | Maintains and extends the codebase |
| Course Instructor | Evaluates documentation and project deliverables |

### 2.4 Assumptions and Dependencies

- Users have access to a modern web browser (Chrome, Firefox, Safari, Edge)
- The static site requires no server-side processing for the current phase
- Future integrations will require Google OAuth credentials

---

## 3. Functional Requirements

### FR-01: Homepage Display

**Description:** The system shall display a homepage (`index.html`) that communicates the project's purpose, key features, safety rules, and a simple user flow.

**Priority:** High  
**Status:** Implemented

**Acceptance Criteria:**
- Page renders correctly in Chrome, Firefox, and Safari
- Hero section displays tagline "Less stress. More done."
- Four badge labels are visible: User control first, Approval for risky actions, Audit log for trust, Scales with workers
- Navigation links to About and Contact pages work correctly
- Simple flow section shows all four steps (Connect, Suggest, Approve, Execute)

---

### FR-02: About / Architecture Page

**Description:** The system shall display an About page (`about.html`) that explains the system's layered architecture, identified risks, and mitigations.

**Priority:** High  
**Status:** Implemented

**Acceptance Criteria:**
- Architecture table renders with all five layers and descriptions
- Risks section lists at least three identified risks
- Mitigations section lists corresponding solutions
- "No duplicate actions" example is visible and explains the idempotency strategy

---

### FR-03: Contact / Feedback Form

**Description:** The system shall display a Contact page (`contact.html`) with a feedback form containing name, email, and message fields.

**Priority:** Medium  
**Status:** Implemented (mockup — form does not submit to a backend in current phase)

**Acceptance Criteria:**
- Form renders with `name`, `email`, and `message` input fields
- Submit button is visible and labeled "Submit"
- Helper text informs the user the form is a demo
- Page includes navigation back to Home and About

---

### FR-04: Consistent Navigation

**Description:** All pages shall share a consistent top navigation bar with links to Home, About, and Contact. The currently active page link shall be visually highlighted.

**Priority:** High  
**Status:** Implemented

**Acceptance Criteria:**
- Navigation bar appears on all three pages
- Active page link has the `.active` CSS class applied
- All navigation links resolve to the correct pages

---

### FR-05: Responsive Layout

**Description:** The site shall be readable and usable on screens ranging from 375px (mobile) to 1440px (desktop).

**Priority:** Medium  
**Status:** Implemented

**Acceptance Criteria:**
- No horizontal scrollbar on screens 375px wide or wider
- Card grid collapses to a single column on small screens
- Text remains legible at all tested screen sizes

---

### FR-06: Accessibility

**Description:** The site shall meet basic WCAG 2.1 Level AA accessibility requirements.

**Priority:** Medium  
**Status:** Partially Implemented

**Acceptance Criteria:**
- All navigation elements have `aria-label` attributes
- Decorative elements use `aria-hidden="true"`
- Color contrast ratio meets 4.5:1 minimum for body text
- Form inputs have associated `<label>` elements

---

## 4. Non-Functional Requirements

### NFR-01: Performance
The homepage shall load in under 2 seconds on a standard broadband connection. Since the site is static HTML/CSS with no JavaScript dependencies, this should be consistently achievable.

### NFR-02: Maintainability
All HTML and CSS shall be clearly structured and commented where logic is non-obvious. File names shall follow lowercase-hyphen convention (`index.html`, `style.css`).

### NFR-03: Portability
The site shall function correctly when opened directly from the file system (using `file://` protocol) as well as when served over HTTP.

### NFR-04: Security (Future Phase)
When backend integrations are added, OAuth tokens must be stored securely, all external API calls must use HTTPS, and the audit log must be append-only.

### NFR-05: Reliability (Future Phase)
Background workers must implement idempotent task execution using unique task IDs and status tracking to prevent duplicate actions in the event of retries.

---

## 5. Constraints

- Current phase is limited to static HTML/CSS — no JavaScript frameworks or backend
- Hosting is GitHub Pages (free tier), which only supports static files
- No real email or calendar integrations in the current phase
- All development is done by a single developer

---

## 6. Future Requirements (Out of Scope for Week 9)

- Google OAuth login and account linking
- Email parsing and suggestion generation
- Calendar event creation via Google Calendar API
- Audit log storage and display
- Background worker queue (e.g., using Redis or a task queue library)
- Real form submission via a backend endpoint

---

*Last updated: April 28, 2026*
