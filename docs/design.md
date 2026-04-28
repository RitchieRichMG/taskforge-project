# Design Document

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## 1. Design Goals

The design of TaskForge is guided by three principles:

1. **Clarity over cleverness.** Students are already stressed. Every screen should be immediately understandable without requiring explanation.
2. **Trust through transparency.** The system shows what it's doing and why. Actions are surfaced before they happen, not after.
3. **Low friction for safe actions, deliberate friction for risky ones.** Browsing suggestions should be effortless. Approving an irreversible action should feel like a conscious decision.

---

## 2. Visual Design

### 2.1 Color Palette

| Role | Color | Hex | Usage |
|---|---|---|---|
| Background | Deep navy | `#0b0f1a` | Page background |
| Surface | Dark card | `#131929` | Cards, navigation bar |
| Border | Subtle | `#1e2a3a` | Card borders, dividers |
| Primary accent | Electric blue | `#3b82f6` | CTAs, active nav link, links |
| Secondary accent | Soft teal | `#0ea5e9` | Badges, highlights |
| Body text | Light | `#e2e8f0` | Paragraphs, labels |
| Muted text | Gray-blue | `#8b9ab3` | Helper text, metadata |
| Success | Green | `#10b981` | Confirmation states |
| Warning | Amber | `#f59e0b` | Approval prompts |

**Rationale:** A dark palette was chosen because it reduces eye strain during late-night study sessions   a common scenario for the target user. The blue accent creates a sense of reliability and technology without feeling corporate.

### 2.2 Typography

| Role | Font | Size | Weight |
|---|---|---|---|
| Page headings (h1) | System sans-serif | 2.5rem | 700 |
| Section headings (h2) | System sans-serif | 1.4rem | 600 |
| Body text | System sans-serif | 1rem | 400 |
| Small / helper text | System sans-serif | 0.85rem | 400 |
| Navigation | System sans-serif | 0.9rem | 500 |

**Font stack used:** `'Segoe UI', -apple-system, BlinkMacSystemFont, Arial, sans-serif`

**Rationale:** System fonts were chosen deliberately   they load instantly (no network request), look native on every platform, and are already optimized for readability on each operating system.

### 2.3 Spacing and Layout

- Base spacing unit: `8px`
- Cards use `24px` internal padding
- Grid uses `auto-fill` with a minimum column width of `280px`
- Maximum content width: `1100px`, centered with `margin: auto`
- Mobile breakpoint: `600px`   grid collapses to single column

---

## 3. Component Design

### 3.1 Navigation Bar (Top Bar)

The navigation bar is fixed to the top of every page. It contains the TaskForge brand name with subtitle and three navigation links: Home, About, Contact. The active page link is highlighted with the primary blue color and a bottom border indicator.

**Design decision:** Keeping navigation minimal (three links only) ensures users are never overwhelmed. Every page of the current site is reachable in one click from anywhere.

### 3.2 Hero Card

Each page opens with a full-width hero card containing a kicker label (small category tag), a large heading, and a brief paragraph. The Home page hero also includes a badge row and two call-to-action buttons.

**Design decision:** The kicker label (e.g., "Software Engineering Methods project") immediately contextualizes the page for visitors who land directly from a link, without requiring them to read the entire page.

### 3.3 Content Cards

Information is organized into cards arranged in a CSS Grid. Cards have a dark background, subtle border, and 24px padding. Some cards span the full width of the grid (`.card.wide`) for content that benefits from more horizontal space, such as the architecture table and the simple flow timeline.

**Design decision:** Cards create natural visual groupings without requiring heavy use of headings and subheadings. This makes the page scannable   a student can identify the section they need at a glance.

### 3.4 Timeline / Step Flow

The "Simple Flow" section on the homepage uses a horizontal timeline of four steps. Each step has a bold label and a one-sentence description. On mobile, the steps stack vertically.

**Design decision:** Showing the user flow as a numbered sequence (Connect → Suggest → Approve → Execute) reinforces the core safety message: nothing happens automatically. Users can see exactly where their approval fits in the process.

### 3.5 Architecture Table

The About page contains a structured HTML table with three columns: Layer, What it does, Why it matters. The table uses consistent padding and alternating row styles for readability.

**Design decision:** A table was chosen over a card grid for the architecture section because the information is comparative   readers naturally want to scan across columns, not down individual items.

### 3.6 Contact Form

The Contact page contains a basic feedback form with name, email, and message fields, plus a submit button. A helper text note explains the form is a demo in the current phase.

**Design decision:** Including a form   even a non-functional mockup   demonstrates the intended UX for user feedback collection and serves as a placeholder for a future backend integration.

### 3.7 Badges

The homepage hero section includes four small badge pills displaying the core values of the system. Badges use a dark background with a blue border and light text.

**Design decision:** Badges communicate key attributes at a glance without requiring the user to read paragraphs. They are particularly effective for communicating safety properties to users who are evaluating whether to trust the system.

---

## 4. Page-by-Page Design Summary

### index.html   Home

- Purpose: Introduce TaskForge, establish trust, and direct visitors to learn more
- Key sections: Hero (tagline + badges + CTAs), Feature cards, Safety rules, Simple Flow, Progress & Next Steps
- Primary CTA: "See how it works" → links to about.html

### about.html   Architecture & About

- Purpose: Explain the technical design in accessible language for both technical and non-technical readers
- Key sections: Hero (architecture summary), Core goal, Layers table, Risks, Mitigations, Idempotency example
- Audience: Students, instructors, and future contributors evaluating the system design

### contact.html   Feedback

- Purpose: Collect user feedback and demonstrate the planned feedback flow
- Key sections: Hero, Contact form with name/email/message fields
- Current state: Demo form (no backend connection)

---

## 5. Accessibility Design Decisions

- All navigation landmarks use `aria-label` attributes to distinguish them (e.g., `aria-label="Main navigation"`)
- The logo/icon element uses `aria-hidden="true"` since it is decorative and conveys no information
- All form inputs have associated `<label>` elements (wrapped labels, not `for`/`id` pairing)
- The architecture table uses a `<thead>` and `aria-label` attribute for screen reader context
- Color is not used as the sole means of conveying information   active state uses both color and a visual border

---

## 6. Design Decisions Not Yet Implemented (Future Phase)

- Dark/light mode toggle
- Animated suggestion cards showing the approve/reject interaction
- Live audit log table with timestamps and action types
- Mobile-optimized approval modal with large touch targets
- Onboarding flow for connecting Gmail and Google Calendar accounts

---

*Last updated: April 28, 2026*
