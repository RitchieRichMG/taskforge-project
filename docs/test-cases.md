# Test Cases

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## Overview

This document lists all test cases for the TaskForge static website. Each test case includes a unique ID, the requirement it covers, preconditions, test steps, expected results, and pass/fail status.

Test cases are organized by page and feature area.

---

## TC-01: Homepage Loads Successfully

| Field | Detail |
|---|---|
| **Test ID** | TC-01 |
| **Requirement** | FR-01 |
| **Feature** | Homepage display |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** The project files are served locally or hosted on GitHub Pages.

**Steps:**
1. Open a browser and navigate to `index.html`
2. Observe the page title in the browser tab
3. Observe the main heading on the page

**Expected Result:**
- Browser tab title reads "TaskForge - Student Automation Assistant"
- Page renders without errors
- Main heading "Less stress. More done." is visible

**Pass Criteria:** All three expected results are met.

---

## TC-02: Homepage Hero Section Content

| Field | Detail |
|---|---|
| **Test ID** | TC-02 |
| **Requirement** | FR-01 |
| **Feature** | Homepage hero section |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `index.html` is open in a browser.

**Steps:**
1. Locate the hero card section
2. Check for the kicker label
3. Check for all four badge labels
4. Check for two CTA buttons

**Expected Result:**
- Kicker label contains "Software Engineering Methods project"
- Four badges are visible: "User control first", "Approval for risky actions", "Audit log for trust", "Scales with workers"
- "See how it works" button is present and links to `about.html`
- "Send feedback" button is present and links to `contact.html`

**Pass Criteria:** All expected elements are present and links resolve correctly.

---

## TC-03: Homepage Simple Flow Section

| Field | Detail |
|---|---|
| **Test ID** | TC-03 |
| **Requirement** | FR-01 |
| **Feature** | Simple flow timeline |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `index.html` is open in a browser.

**Steps:**
1. Scroll to the "Simple flow" section
2. Count the number of steps displayed
3. Read each step label

**Expected Result:**
- Four steps are present
- Steps are labeled: "1) Connect accounts", "2) TaskForge suggests", "3) You approve", "4) Workers execute"

**Pass Criteria:** All four steps are present with correct labels.

---

## TC-04: Navigation   Home to About

| Field | Detail |
|---|---|
| **Test ID** | TC-04 |
| **Requirement** | FR-04 |
| **Feature** | Navigation |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `index.html` is open in a browser.

**Steps:**
1. Locate the navigation bar at the top of the page
2. Click the "About" link

**Expected Result:**
- Browser navigates to `about.html`
- Browser tab title reads "About - TaskForge Automation Assistant"
- "About" link in navigation has the active styling applied

**Pass Criteria:** Navigation occurs and active state is correct.

---

## TC-05: Navigation   Home to Contact

| Field | Detail |
|---|---|
| **Test ID** | TC-05 |
| **Requirement** | FR-04 |
| **Feature** | Navigation |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `index.html` is open in a browser.

**Steps:**
1. Locate the navigation bar
2. Click the "Contact" link

**Expected Result:**
- Browser navigates to `contact.html`
- Browser tab title reads "Contact - TaskForge Automation Assistant"
- "Contact" link has the active styling applied

**Pass Criteria:** Navigation occurs and active state is correct.

---

## TC-06: Navigation   All Pages Have Nav Bar

| Field | Detail |
|---|---|
| **Test ID** | TC-06 |
| **Requirement** | FR-04 |
| **Feature** | Navigation consistency |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** All three pages are accessible.

**Steps:**
1. Open `index.html`   confirm navigation bar is present with three links
2. Open `about.html`   confirm navigation bar is present with three links
3. Open `contact.html`   confirm navigation bar is present with three links

**Expected Result:**
- Each page has a nav bar containing links labeled "Home", "About", and "Contact"
- Each page correctly marks its own link as active

**Pass Criteria:** Navigation bar with correct links exists on all three pages.

---

## TC-07: About Page   Architecture Table

| Field | Detail |
|---|---|
| **Test ID** | TC-07 |
| **Requirement** | FR-02 |
| **Feature** | Architecture table |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `about.html` is open in a browser.

**Steps:**
1. Locate the "Layers (simple explanation)" section
2. Count the number of rows in the table body
3. Read the first column of each row

**Expected Result:**
- Table has a header row with three columns: Layer, What it does, Why it matters
- Table body contains exactly five rows
- Layer names are: "Client (Web/Mobile)", "API Gateway", "Orchestrator + Policy Engine", "Queue + Workers", "Data + Security"

**Pass Criteria:** All five rows are present with correct layer names.

---

## TC-08: About Page   Risks and Mitigations Sections

| Field | Detail |
|---|---|
| **Test ID** | TC-08 |
| **Requirement** | FR-02 |
| **Feature** | Architecture risks |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `about.html` is open in a browser.

**Steps:**
1. Locate the "Main risks found" card
2. Count list items
3. Locate the "Mitigations" card
4. Count list items

**Expected Result:**
- "Main risks found" section contains at least 3 items
- "Mitigations" section contains at least 4 items

**Pass Criteria:** Both sections contain the minimum number of required items.

---

## TC-09: Contact Page   Form Fields Present

| Field | Detail |
|---|---|
| **Test ID** | TC-09 |
| **Requirement** | FR-03 |
| **Feature** | Contact form |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `contact.html` is open in a browser.

**Steps:**
1. Navigate to `contact.html`
2. Locate the form element
3. Check for a name input field
4. Check for an email input field
5. Check for a message textarea
6. Check for a submit button

**Expected Result:**
- A form is present on the page
- Input field with `name="name"` exists
- Input field with `name="email"` and `type="email"` exists
- Textarea with `name="message"` exists
- Submit button with text "Submit" is present

**Pass Criteria:** All five form elements are present.

---

## TC-10: Contact Page   Demo Note Visible

| Field | Detail |
|---|---|
| **Test ID** | TC-10 |
| **Requirement** | FR-03 |
| **Feature** | Contact form helper text |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** `contact.html` is open in a browser.

**Steps:**
1. Locate the helper text below the message field
2. Read its content

**Expected Result:**
- A helper text element is visible indicating the form is a demo and does not submit to a backend

**Pass Criteria:** Helper text referencing demo/non-functional status is visible.

---

## TC-11: HTML Validation   All Pages

| Field | Detail |
|---|---|
| **Test ID** | TC-11 |
| **Requirement** | NFR-02 |
| **Feature** | HTML code quality |
| **Type** | Static Analysis |
| **Tool** | HTMLHint |

**Preconditions:** Node.js and HTMLHint are installed.

**Steps:**
1. Run `npx htmlhint "**/*.html"` from the project root
2. Review output for errors

**Expected Result:**
- Zero errors reported for `index.html`, `about.html`, and `contact.html`

**Pass Criteria:** HTMLHint exits with code 0 and reports no errors.

---

## TC-12: CSS Validation

| Field | Detail |
|---|---|
| **Test ID** | TC-12 |
| **Requirement** | NFR-02 |
| **Feature** | CSS code quality |
| **Type** | Static Analysis |
| **Tool** | Stylelint |

**Preconditions:** Node.js and Stylelint are installed.

**Steps:**
1. Run `npx stylelint "**/*.css"` from the project root
2. Review output for errors

**Expected Result:**
- Zero errors reported for `style.css`

**Pass Criteria:** Stylelint exits with code 0 and reports no errors.

---

## TC-13: Accessibility   No Critical Violations

| Field | Detail |
|---|---|
| **Test ID** | TC-13 |
| **Requirement** | FR-06 |
| **Feature** | Accessibility compliance |
| **Type** | Accessibility |
| **Tool** | axe-core via Playwright |

**Preconditions:** Playwright and axe-core are installed.

**Steps:**
1. Run the accessibility test suite against all three pages
2. Review results for critical and serious violations

**Expected Result:**
- Zero critical violations on any page
- Zero serious violations on any page

**Pass Criteria:** axe-core reports no critical or serious violations.

---

## TC-14: Mobile Responsiveness   No Horizontal Scroll

| Field | Detail |
|---|---|
| **Test ID** | TC-14 |
| **Requirement** | FR-05 |
| **Feature** | Responsive layout |
| **Type** | Manual |
| **Tool** | Browser DevTools |

**Preconditions:** Browser DevTools are open.

**Steps:**
1. Open `index.html` in a browser
2. Open DevTools and set the viewport width to 375px
3. Scroll the page and observe for horizontal scrollbar
4. Repeat for `about.html` and `contact.html`

**Expected Result:**
- No horizontal scrollbar appears on any page at 375px viewport width
- All content is visible and readable

**Pass Criteria:** No horizontal overflow on any of the three pages at 375px.

---

## TC-15: Footer Present on All Pages

| Field | Detail |
|---|---|
| **Test ID** | TC-15 |
| **Requirement** | FR-04 |
| **Feature** | Footer consistency |
| **Type** | Functional |
| **Tool** | Playwright |

**Preconditions:** All three pages are accessible.

**Steps:**
1. Open each page and scroll to the bottom
2. Confirm footer is present with copyright text

**Expected Result:**
- Footer containing "© 2026 Ritchie Jara" is present on all three pages

**Pass Criteria:** Footer with copyright text exists on all three pages.

---

## Test Summary

| ID | Feature | Type | Tool | Status |
|---|---|---|---|---|
| TC-01 | Homepage loads | Functional | Playwright | Planned |
| TC-02 | Hero section content | Functional | Playwright | Planned |
| TC-03 | Simple flow section | Functional | Playwright | Planned |
| TC-04 | Nav: Home → About | Functional | Playwright | Planned |
| TC-05 | Nav: Home → Contact | Functional | Playwright | Planned |
| TC-06 | Nav bar on all pages | Functional | Playwright | Planned |
| TC-07 | Architecture table | Functional | Playwright | Planned |
| TC-08 | Risks & mitigations | Functional | Playwright | Planned |
| TC-09 | Contact form fields | Functional | Playwright | Planned |
| TC-10 | Contact demo note | Functional | Playwright | Planned |
| TC-11 | HTML validation | Static Analysis | HTMLHint | Planned |
| TC-12 | CSS validation | Static Analysis | Stylelint | Planned |
| TC-13 | Accessibility | Accessibility | axe-core | Planned |
| TC-14 | Mobile responsiveness | Manual | Browser DevTools | Planned |
| TC-15 | Footer consistency | Functional | Playwright | Planned |

---

*Last updated: April 28, 2026*
