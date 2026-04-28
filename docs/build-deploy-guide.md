# Build and Deploy Guide

**Project:** TaskForge — Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## Overview

TaskForge is a static website built with HTML5 and CSS3. Because there is no server-side code or build compilation step, the "build" process for the current phase consists of validating the files and confirming they are ready for deployment. Deployment pushes the validated files to GitHub Pages, where they are served as a live website.

This guide covers everything needed to run the project locally, validate it, and deploy it to production.

---

## Prerequisites

| Tool | Version | Purpose |
|---|---|---|
| Git | Any recent version | Version control and pushing to GitHub |
| Node.js | v18 or higher | Running validation tools and tests |
| npm | v9 or higher | Installing dependencies |
| A modern browser | Chrome, Firefox, Safari, or Edge | Viewing and manually testing the site |

To check your installed versions:

```bash
git --version
node --version
npm --version
```

---

## 1. Clone the Repository

```bash
git clone https://github.com/your-username/taskforge.git
cd taskforge
```

---

## 2. Install Dependencies

```bash
npm install
```

This installs the validation and testing tools defined in `package.json`:
- `htmlhint` — HTML validator
- `stylelint` — CSS linter
- `playwright` — headless browser testing

---

## 3. Run the Site Locally

Since TaskForge is a static site, you have two options:

### Option A — Open directly (simplest)

```bash
open index.html
```

Or simply double-click `index.html` in your file explorer. The site will open using the `file://` protocol.

### Option B — Local development server (recommended)

A local server avoids potential issues with browser restrictions on the `file://` protocol:

```bash
npx serve .
```

Then open `http://localhost:3000` in your browser.

---

## 4. Validate the Code

Run these commands before committing or deploying.

### HTML Validation

```bash
npx htmlhint "**/*.html"
```

Expected output (if all files pass):

```
Scanned 3 files, no errors found.
```

### CSS Validation

```bash
npx stylelint "**/*.css"
```

Expected output (if all files pass): No output (Stylelint is silent on success).

---

## 5. Run Automated Tests

```bash
npx playwright test
```

This runs all test cases defined in the `/tests` folder against the site in a headless Chromium browser.

To see tests run in a visible browser window (useful for debugging):

```bash
npx playwright test --headed
```

To run a specific test file:

```bash
npx playwright test tests/homepage.spec.js
```

Expected output when all tests pass:

```
Running 15 tests using 1 worker
  15 passed (8.2s)
```

---

## 6. Deploy to GitHub Pages

### First-Time Setup

1. Go to your repository on GitHub.com
2. Click **Settings** → **Pages**
3. Under "Source", select **Deploy from a branch**
4. Select the `main` branch and `/ (root)` folder
5. Click **Save**

GitHub will provide a URL in the format: `https://your-username.github.io/taskforge`

### Deploying Updates

Every time you push to the `main` branch, GitHub Pages automatically redeploys:

```bash
git add .
git commit -m "describe what changed"
git push origin main
```

GitHub Pages typically updates within 1–2 minutes. You can monitor the deployment status under **Actions** in your repository.

---

## 7. Automated Deployment via GitHub Actions (CI/CD)

When the CI/CD pipeline is configured (see [ci-cd-workflow.md](./ci-cd-workflow.md)), deployment is handled automatically. The pipeline:

1. Triggers when code is pushed to `main`
2. Runs HTML and CSS validation
3. Runs Playwright tests
4. Deploys to GitHub Pages only if all checks pass

The workflow file lives at `.github/workflows/ci-cd.yml`. See the CI/CD Workflow document for the full conceptual configuration.

---

## 8. Verifying a Successful Deployment

After deploying, confirm the live site is working:

1. Visit `https://your-username.github.io/taskforge`
2. Confirm the homepage loads with the correct title and hero section
3. Click the About and Contact links and confirm they navigate correctly
4. Open the browser console (F12) and confirm there are no errors

---

## 9. Rolling Back a Deployment

If a bad change is deployed to production:

### Option A — Revert via Git

```bash
git revert HEAD
git push origin main
```

This creates a new commit that undoes the last change and triggers a redeployment.

### Option B — Reset to a specific commit

```bash
git log                          # find the commit hash you want to go back to
git reset --hard <commit-hash>
git push origin main --force
```

> **Warning:** Use `--force` with caution. Only use this on your own repository and when you are certain about the target commit.

---

## 10. Troubleshooting

| Problem | Likely Cause | Solution |
|---|---|---|
| GitHub Pages shows a 404 | Pages not enabled, or wrong branch/folder selected | Check Settings → Pages and confirm source is set to `main` / root |
| Site not updating after push | GitHub Pages cache | Wait 2 minutes, then hard-refresh the browser (Ctrl+Shift+R) |
| HTMLHint reports errors | Malformed HTML in one of the pages | Read the error output, fix the indicated line, and re-run |
| Stylelint reports errors | CSS syntax issue in `style.css` | Read the error output, fix the indicated property, and re-run |
| Playwright tests failing | Content changed without updating tests | Update the test file to match the new expected content |
| `npm install` fails | Wrong Node.js version | Run `node --version` and upgrade to v18 or higher if needed |

---

*Last updated: April 28, 2026*
