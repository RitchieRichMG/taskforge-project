# Test Traceability Matrix

**Project:** TaskForge   Student Automation Assistant  
**Author:** Ritchie Jara  
**Version:** 1.0  
**Date:** April 28, 2026

---

## Purpose

This document maps each requirement from the Software Requirements Specification (SRS) to the test cases that verify it. This ensures every requirement is covered by at least one test, and makes it easy to identify which tests need to be re-run if a particular requirement changes.

---

## Requirements → Test Cases Matrix

| Requirement ID | Requirement Summary | Test Case(s) | Coverage |
|---|---|---|---|
| FR-01 | Homepage displays correctly with all required sections | TC-01, TC-02, TC-03 | ✅ Covered |
| FR-02 | About page displays architecture table, risks, and mitigations | TC-07, TC-08 | ✅ Covered |
| FR-03 | Contact page displays feedback form with all required fields | TC-09, TC-10 | ✅ Covered |
| FR-04 | All pages share consistent navigation bar with active state | TC-04, TC-05, TC-06, TC-15 | ✅ Covered |
| FR-05 | Layout is responsive down to 375px with no horizontal scroll | TC-14 | ✅ Covered |
| FR-06 | Site meets WCAG 2.1 Level AA basic accessibility requirements | TC-13 | ✅ Covered |
| NFR-02 | HTML and CSS follow standards and are free of errors | TC-11, TC-12 | ✅ Covered |

---

## Test Cases → Requirements Matrix

| Test Case ID | Test Summary | Requirement(s) Covered |
|---|---|---|
| TC-01 | Homepage loads, correct title and heading | FR-01 |
| TC-02 | Hero section badges and CTA buttons present | FR-01 |
| TC-03 | Simple flow   all four steps present | FR-01 |
| TC-04 | Navigation from Home to About works | FR-04 |
| TC-05 | Navigation from Home to Contact works | FR-04 |
| TC-06 | Navigation bar present on all three pages | FR-04 |
| TC-07 | Architecture table has five layers with correct names | FR-02 |
| TC-08 | Risks and mitigations sections contain minimum required items | FR-02 |
| TC-09 | Contact form contains all required fields | FR-03 |
| TC-10 | Contact form shows demo/non-functional helper note | FR-03 |
| TC-11 | HTMLHint reports zero errors across all HTML files | NFR-02 |
| TC-12 | Stylelint reports zero errors in style.css | NFR-02 |
| TC-13 | axe-core reports no critical accessibility violations | FR-06 |
| TC-14 | No horizontal scroll at 375px viewport | FR-05 |
| TC-15 | Footer with copyright text present on all pages | FR-04 |

---

## Coverage Analysis

| Metric | Value |
|---|---|
| Total requirements | 7 (5 functional + 2 non-functional) |
| Requirements with at least one test | 7 |
| Requirements with no test coverage | 0 |
| Total test cases | 15 |
| Automated test cases | 13 (TC-01 to TC-13, TC-15) |
| Manual test cases | 1 (TC-14) |
| Coverage percentage | **100%** |

All requirements defined in the SRS are covered by at least one test case. No gaps in coverage exist for the current phase scope.

---

## Out-of-Scope Requirements (Future Phase)

The following requirements are documented in the SRS as future scope and do not have test cases in this phase. They will be added to this matrix when implemented.

| Future Requirement | Description |
|---|---|
| OAuth authentication | Google login and account linking |
| Email parsing | Detecting and interpreting email content |
| Calendar API integration | Creating events via Google Calendar API |
| Audit log | Recording and displaying action history |
| Worker idempotency | Preventing duplicate task execution |
| Form submission backend | Real contact form with data persistence |

---

## Change Impact Guide

Use this table to quickly identify which tests must be re-run or updated when a specific file or feature changes.

| If you change... | Re-run these tests |
|---|---|
| `index.html` | TC-01, TC-02, TC-03, TC-04, TC-05, TC-06, TC-11, TC-13, TC-14, TC-15 |
| `about.html` | TC-06, TC-07, TC-08, TC-11, TC-13, TC-14, TC-15 |
| `contact.html` | TC-06, TC-09, TC-10, TC-11, TC-13, TC-14, TC-15 |
| `style.css` | TC-12, TC-14 |
| Any navigation element | TC-04, TC-05, TC-06 |
| Any form element | TC-09, TC-10 |

---

*Last updated: April 28, 2026*
