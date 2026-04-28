# Test Strategy

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## 1. Purpose

This document describes the overall approach to testing for the TaskForge project. It defines what will be tested, how it will be tested, which tools will be used, and how testing fits into the CI/CD pipeline. The goal is to ensure that every page of the TaskForge website functions correctly, meets quality standards, and is accessible to all users   and that these properties are verified automatically on every code change.

---

## 2. Scope

### In Scope (Current Phase   Static Website)

- All three HTML pages: `index.html`, `about.html`, `contact.html`
- The shared stylesheet: `style.css`
- Navigation between pages
- Page structure, content accuracy, and required elements
- HTML standards compliance
- CSS standards compliance
- Basic accessibility requirements

### Out of Scope (Future Phase   Backend Integrations)

- Email parsing logic
- Calendar event creation
- OAuth authentication flow
- Worker queue job execution
- Audit log persistence
- API endpoint testing

---

## 3. Testing Levels

### 3.1 Static Analysis (Linting & Validation)

Static analysis tools inspect the source code without running the application. They catch errors in markup, styling, and structure before any browser even opens the file.

**Tools:**
- **HTMLHint**   validates HTML syntax, checks for missing attributes, duplicate IDs, and structural issues
- **Stylelint**   validates CSS syntax, checks for duplicate properties, invalid values, and style consistency

**When it runs:** On every `git push`, as the first step in the CI pipeline (Stage 4 in the CI/CD workflow).

**Pass criteria:** Zero errors reported by either tool.

---

### 3.2 Functional Testing (End-to-End)

Functional tests simulate a real user opening pages in a browser, clicking links, and verifying that the correct content appears. These tests confirm the site works as intended, not just that the code is valid.

**Tool:** **Playwright**   a headless browser testing framework that opens the site in a real Chromium, Firefox, or WebKit engine

**When it runs:** On every `git push`, as Stage 3 in the CI/CD pipeline, after the build step and before deployment.

**Pass criteria:** All test cases pass with no failures.

---

### 3.3 Accessibility Testing

Accessibility tests check that the site can be used by people relying on screen readers, keyboard navigation, or other assistive technologies. They also verify that color contrast meets WCAG 2.1 Level AA standards.

**Tool:** **axe-core** (integrated with Playwright)   runs automated accessibility checks against each page

**When it runs:** As part of the functional test suite.

**Pass criteria:** Zero critical or serious accessibility violations reported.

---

### 3.4 Manual Testing

Some aspects of quality cannot be fully automated and require human judgment. Manual testing is performed by the developer before any major release.

**Manual checks include:**
- Visual appearance on different screen sizes (mobile, tablet, desktop)
- Readability of text at various zoom levels
- Overall look and feel matching the design document
- Checking that the contact form behaves correctly when interacted with in a real browser

**When it runs:** Before merging significant visual changes, and before each course submission.

---

## 4. Test Environments

| Environment | Description | When Used |
|---|---|---|
| Local | Developer's machine, opened via `file://` or `npx serve` | During development |
| CI Runner | GitHub Actions Ubuntu virtual machine | On every push, automated |
| Staging | Netlify deploy preview (unique URL per PR) | For visual review before merging |
| Production | GitHub Pages live site | After approved merge to main |

---

## 5. Test Data

Since the current site is static and contains no user-generated data or database connections, all test data is hardcoded in the test files. Tests assert against known, fixed content in the HTML files (e.g., specific heading text, number of navigation links, presence of form fields).

---

## 6. Defect Management

When a test fails in CI:

1. GitHub Actions marks the pipeline run as failed (red ✗)
2. The developer receives an email notification
3. The failed step's log output is available in the GitHub Actions interface
4. No deployment occurs until the issue is fixed and the pipeline passes
5. The fix is committed, pushed, and the pipeline re-runs automatically

For issues discovered during manual testing, a GitHub Issue is created with a description, steps to reproduce, and expected vs. actual behavior before any fix is started.

---

## 7. Entry and Exit Criteria

### Entry Criteria (before testing begins on a change)
- Code has been committed to a branch or pull request
- All files are syntactically valid enough to open in a browser
- The CI pipeline has been triggered

### Exit Criteria (before merging/deploying)
- All static analysis checks pass (zero HTMLHint and Stylelint errors)
- All Playwright functional tests pass
- All axe-core accessibility checks pass
- Manual testing completed (for significant visual changes)
- Pull request reviewed and approved (for production deployments)

---

## 8. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| Developer (Ritchie Jara) | Write and maintain test cases; fix failing tests; perform manual testing |
| CI Pipeline (GitHub Actions) | Run static analysis, functional tests, and accessibility checks automatically on every push |
| Course Instructor | Review test documentation as part of project evaluation |

---

*Last updated: April 28, 2026*
