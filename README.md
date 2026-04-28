# TaskForge — Student Automation Assistant

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Course](https://img.shields.io/badge/course-Software%20Engineering%20Methods-blue)

## Overview

TaskForge is a personal automation assistant designed for busy students and builders who manage school, work, and daily life. It helps organize tasks automatically by connecting to a user's email and calendar — but the user always stays in control. Risky actions require explicit approval, and every action is recorded in an audit log for transparency and trust.

This repository contains the project website and all supporting documentation developed throughout the Software Engineering Methods course.

## Live Site

The project site is hosted at: `https://your-username.github.io/taskforge`

## Repository Structure

```
/
├── README.md
├── index.html
├── about.html
├── contact.html
├── style.css
└── /docs
    ├── srs.md
    ├── architecture.md
    ├── design.md
    ├── test-strategy.md
    ├── test-cases.md
    ├── test-traceability.md
    ├── ci-cd-workflow.md
    ├── build-deploy-guide.md
    └── /images
        └── ci-cd-diagram.png
```

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3 |
| Hosting | GitHub Pages |
| CI/CD | GitHub Actions |
| Validation | HTMLHint, Stylelint |
| Testing | Playwright |

## Core Features

- Suggests calendar events from important emails
- Turns messages into reminders
- Organizes schedules and to-dos
- Learns from past actions to improve suggestions
- No actions without user permission
- Risky actions require explicit approval
- Every action recorded in an audit log

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- No installation required — this is a static website

### Running Locally

```bash
git clone https://github.com/your-username/taskforge.git
cd taskforge
open index.html
```

Or use a local server for best results:

```bash
npx serve .
```

Then visit `http://localhost:3000` in your browser.

### Running Validation & Tests

```bash
npm install
npx htmlhint "**/*.html"
npx stylelint "**/*.css"
npx playwright test
```

## Documentation

All project documentation is in the [`/docs`](./docs) folder:

| Document | Description |
|---|---|
| [SRS](./docs/srs.md) | Software Requirements Specification |
| [Architecture](./docs/architecture.md) | System architecture and layer breakdown |
| [Design](./docs/design.md) | UI/UX and visual design decisions |
| [Test Strategy](./docs/test-strategy.md) | Overall approach to testing |
| [Test Cases](./docs/test-cases.md) | Detailed test cases with steps and expected results |
| [Test Traceability](./docs/test-traceability.md) | Matrix linking requirements to tests |
| [CI/CD Workflow](./docs/ci-cd-workflow.md) | Conceptual CI/CD pipeline design |
| [Build & Deploy Guide](./docs/build-deploy-guide.md) | How to build and deploy the project |

## Reflection

> **How does CI/CD improve software quality and team productivity compared to traditional manual deployment processes?**
>
> CI/CD dramatically improves both software quality and team productivity by automating the repetitive, error-prone steps that characterize traditional manual deployments. In a manual workflow, developers must remember to run tests, manually package builds, and carefully execute deployment steps — all of which introduce human error and inconsistency, especially under deadline pressure. CI/CD pipelines enforce a standardized process on every commit: code is automatically linted, tested, built, and deployed to staging or production without manual intervention. This means bugs are caught immediately at the source rather than discovered late in a release cycle, reducing the cost of fixes. Teams also benefit from faster feedback loops — a developer knows within minutes whether their changes broke anything, rather than waiting for a scheduled integration window. The result is more frequent, confident releases, less time spent on coordination overhead, and a culture where shipping small incremental improvements becomes the norm rather than a high-stakes event.

## Author

**Ritchie Jara** — Software Engineering Methods, 2026

## License

MIT © 2026 Ritchie Jara
