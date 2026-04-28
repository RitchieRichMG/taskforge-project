# CI/CD Workflow   TaskForge

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## 1. Overview of CI/CD

### What is Continuous Integration (CI)?

Continuous Integration is the practice of automatically building and testing code every time a developer pushes a change to a shared repository. Instead of waiting until the end of a sprint to find out something is broken, CI catches problems immediately   right after the commit that caused them. For TaskForge, this means that every time a change is pushed to GitHub (whether it's a fix to `style.css`, a new section in `index.html`, or a new page), an automated process immediately checks that the code is valid and meets quality standards.

### What is Continuous Deployment/Delivery (CD)?

Continuous Delivery means that after code passes all checks, it is automatically prepared and ready to be deployed to a live environment   you just need to press a button. Continuous Deployment goes one step further: deployment happens automatically, with no manual step required at all. For TaskForge, CD would mean that once the HTML/CSS pages pass validation and quality checks, they are automatically published to a hosting platform like GitHub Pages or Netlify   so users always see the latest approved version of the site without the developer needing to manually upload files.

### Why CI/CD Matters for Modern Software Development

Without CI/CD, teams rely on manual processes: developers build and test on their own machines, manually copy files to a server, and hope nothing breaks. This approach is slow, inconsistent, and error-prone   especially as a project grows. CI/CD solves these problems by:

- **Catching bugs early.** Automated tests and validators run on every commit, so problems are found immediately rather than right before a deadline.
- **Removing human error from deployments.** Scripts and pipelines do the same steps every time, unlike humans who skip steps under pressure.
- **Speeding up delivery.** Developers can ship small, frequent changes with confidence instead of bundling everything into a risky big release.
- **Creating a safety net.** If a bad change slips through, pipelines can automatically roll back or prevent deployment until the issue is fixed.
- **Building trust.** Stakeholders can see green/red build status on every commit, making quality visible to the whole team.

For TaskForge   a student project that needs to demonstrate clear documentation and incremental commits   CI/CD enforces good habits and ensures the live site always reflects working, validated code.

---

## 2. Proposed Pipeline Stages

The following describes the full CI/CD pipeline that would be triggered each time a developer pushes code to the TaskForge GitHub repository.

```
Developer Commits
      │
      ▼
┌─────────────────────┐
│  Stage 1: Trigger   │  ← GitHub detects push to main or PR branch
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 2: Build     │  ← Install tools, assemble project
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 3: Test      │  ← Automated tests run
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 4: Quality   │  ← HTML/CSS validation, linting
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 5: Staging   │  ← Deploy to preview environment
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 6: Approval  │  ← Manual review (for production)
└─────────┬───────────┘
          │
          ▼
┌─────────────────────┐
│  Stage 7: Prod      │  ← Deploy to live site
└─────────────────────┘
```

---

### Stage 1   Developer Commits Code to GitHub

**What happens:** A developer working on TaskForge finishes a change   for example, updating the hero section in `index.html` or adding new card styles in `style.css`   and runs `git push origin main` (or opens a Pull Request). GitHub detects the new commit and immediately triggers the CI/CD pipeline defined in `.github/workflows/ci-cd.yml`.

**Key detail for TaskForge:** The pipeline would be configured to trigger on pushes to the `main` branch and on any open Pull Request, so both direct commits and proposed changes are automatically validated before they affect the live site.

---

### Stage 2   CI Pipeline Triggers and Project Builds

**What happens:** GitHub Actions spins up a fresh virtual machine (called a runner) and begins executing the workflow steps. For TaskForge   a static HTML/CSS site   the "build" step is lightweight: the runner checks out the code, installs any required validation tools (such as the HTML validator CLI or a CSS linter via npm), and assembles the project files into an output directory ready for deployment.

**Key detail for TaskForge:** Because there is no server-side code to compile, the build stage focuses on installing validation dependencies and confirming that all three HTML pages (`index.html`, `about.html`, `contact.html`) and `style.css` are present and structurally complete.

---

### Stage 3   Automated Tests Run

**What happens:** A suite of automated tests executes against the built project files. These tests check that the website functions as expected   links resolve correctly, required elements exist, the contact form fields are present, and navigation between pages works.

**Key detail for TaskForge:** Tests for a static site would use a tool like **Playwright** or **Cypress** to open the site in a headless browser and assert:
- The `<title>` tag on each page is correct.
- Navigation links (`Home`, `About`, `Contact`) are present on every page.
- The architecture table on `about.html` renders with the correct number of rows.
- The contact form on `contact.html` contains `name`, `email`, and `message` fields.
- No broken internal links exist between the three pages.

If any test fails, the pipeline stops here and the developer is notified immediately.

---

### Stage 4   Code Quality Checks Run

**What happens:** Static analysis tools scan the HTML and CSS for issues that tests might not catch: malformed tags, deprecated attributes, CSS syntax errors, missing `alt` text on images, or accessibility violations. This is separate from functional testing   it focuses on the quality and standards-compliance of the code itself.

**Key detail for TaskForge:** Two validators would run in parallel:
- **HTMLHint**   scans `index.html`, `about.html`, and `contact.html` for malformed markup, duplicate IDs, and missing `lang` attributes.
- **Stylelint**   scans `style.css` for duplicate properties, invalid values, and inconsistent formatting.

Any violation above a warning threshold fails the pipeline, preventing low-quality code from reaching the live site.

---

### Stage 5   Application Is Deployed to a Staging Environment

**What happens:** Once tests and quality checks pass, the pipeline automatically deploys the site to a staging (preview) environment   a temporary live URL that looks identical to the real site but is separate from it. This allows the developer and any reviewers to see the changes running in a real browser, on real hosting infrastructure, before they go live.

**Key detail for TaskForge:** Using **Netlify Deploy Previews**, GitHub Actions would upload the build output to a unique preview URL such as `https://deploy-preview-42--taskforge.netlify.app`. A link to this preview would be automatically posted as a comment on the Pull Request so it can be reviewed.

---

### Stage 6   Final Deployment to Production (After Approval)

**What happens:** For changes going to the live production site, a human reviewer (in a class context, the developer themselves or an instructor) must explicitly approve the deployment. GitHub Actions supports "Environment Protection Rules" that pause the pipeline at this step and require a named approver to click "Approve and Deploy" in the GitHub Actions interface before proceeding.

**Key detail for TaskForge:** This step mirrors TaskForge's own core design principle   *"risky actions require approval"*   and demonstrates that even the project's deployment process reflects the system's values. For day-to-day small fixes, this approval step could be skipped; for significant changes to the live site, it provides a safety checkpoint.

---

### Stage 7   Deployment to Production

**What happens:** After approval (or automatically for minor changes), the pipeline deploys the final validated build to the production hosting environment. The live site is updated, and GitHub records the deployment event in the repository's Deployments tab, creating a full audit trail of what was deployed, when, and by which pipeline run.

**Key detail for TaskForge:** The site would be hosted on **GitHub Pages** (free, integrated with the repository) or **Netlify**. The deployment step simply pushes the validated HTML/CSS files to the `gh-pages` branch or triggers a Netlify production deploy via their CLI. The previously working version is automatically kept as a rollback option.

---

## 3. Tools That Could Be Used

The following real tools would support each stage of the TaskForge CI/CD pipeline. These tools are not configured in this conceptual document but are identified here to show how the pipeline could be implemented.

| Stage | Tool(s) | Purpose |
|---|---|---|
| **Version Control** | **GitHub** | Hosts the repository; detects pushes and PRs to trigger the pipeline |
| **CI Pipeline** | **GitHub Actions** | Free, built into GitHub; runs the `.yml` workflow file on every commit |
| **Build Automation** | **npm** | Installs validation and testing dependencies defined in `package.json` |
| **HTML Validation** | **HTMLHint** | Scans HTML files for malformed markup and standards violations |
| **CSS Validation** | **Stylelint** | Scans `style.css` for syntax errors and bad practices |
| **Testing (Functional)** | **Playwright** | Headless browser testing   clicks links, checks page content, verifies form fields |
| **Accessibility** | **axe-core** | Checks for WCAG accessibility violations (alt text, contrast, ARIA) |
| **Staging Deploy** | **Netlify** | Hosts deploy previews per Pull Request at a unique URL |
| **Production Deploy** | **GitHub Pages** | Free static site hosting directly from the repository |
| **Notifications** | **GitHub (built-in)** | Emails the developer when a pipeline fails or a deployment completes |

> **Note:** None of these tools require any payment for a project of TaskForge's size. GitHub Actions provides 2,000 free minutes per month for public repositories, Netlify's free tier covers deploy previews, and GitHub Pages is free for public repos.

### Example GitHub Actions Workflow File (Conceptual)

The following shows what the `.github/workflows/ci-cd.yml` file would look like if this pipeline were fully implemented:

```yaml
name: TaskForge CI/CD Pipeline

on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Set up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'

      - name: Install dependencies
        run: npm install

      - name: Validate HTML
        run: npx htmlhint "**/*.html"

      - name: Lint CSS
        run: npx stylelint "**/*.css"

      - name: Run Playwright tests
        run: npx playwright test

  deploy-staging:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request'
    steps:
      - name: Deploy preview to Netlify
        run: netlify deploy --dir=. --alias=preview-${{ github.event.number }}

  deploy-production:
    needs: build-and-test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    environment:
      name: production
      url: https://your-username.github.io/taskforge
    steps:
      - name: Deploy to GitHub Pages
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: .
```

---

## Summary

This CI/CD workflow transforms TaskForge from a set of manually managed files into a professionally deployed web project. Every commit triggers automatic validation, testing, and a staging preview. Production deployments are gated behind passing checks and an optional approval step   reflecting TaskForge's own principle that consequential actions should require human confirmation. The result is a development process that is faster, more reliable, and more transparent than uploading files by hand.

---

*See also: [ci-cd-diagram.png](./images/ci-cd-diagram.png) for a visual overview of the pipeline.*
