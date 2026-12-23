# Swag Labs (saucedemo.com) — Manual QA Portfolio Project

Manual functional and exploratory testing portfolio project covering the core e-commerce journey on **Swag Labs** (`https://www.saucedemo.com/`). The project is organized around 3 Epics across a 5-week schedule, pairing a Scrum workflow in Jira with structured test execution and defect tracking in Google Sheets & Jira, and exported snapshots in this repository.

## Application Under Test & Environment
- **Application URL:** `https://www.saucedemo.com/`
- **Browser:** Google Chrome (Desktop)
- **Operating System:** Windows 10
- **Test Personas:**
  - `standard_user` — Happy-path and baseline workflow verification
  - `problem_user` — Defect discovery (UI glitches, broken navigation, cart/badge issues, checkout defects)
- **Tracking & Documentation:** Jira (Epics, Stories, Defect Tracking) & Google Sheets (Test Cases, Bug Report)

## Scope & Test Types
- **In Scope:** Login and logout, product catalog, shopping cart, checkout
- **Out of Scope:** Performance and load testing, security testing, mobile app testing, payment processing
- **Test Types:** Functional testing, negative testing (invalid and empty inputs), exploratory testing

## Project Schedule & Epics
- **Week 1:** Exploration, test plan, Jira Epics and stories
- **Week 2:** Epic 1 test cases and execution (User Authentication & Session Management)
- **Week 3:** Epic 2 test cases and execution (Product Catalog, Sorting & Navigation)
- **Week 4:** Epic 3 test cases and execution (Shopping Cart & Checkout Workflow)
- **Week 5:** Bug reports and Jira ticket cleanup

## Defect Summary
- **Total Bugs Logged:** 7 (mirrored in the `BUG REPORT` tab of `bug-report.xlsx` and raised as Jira tickets with screenshots)
- **Key Areas Affected:** Inventory product images, Add/Remove cart toggles, product detail navigation (including a "Not Found" dead end), sorting dropdown, cart badge state, and checkout name-field overwrite/failure.

## Repository Structure
```text
saucedemo-manual-qa-portfolio/
├── README.md
├── test-plan/
│   └── Test Plan_ Swag Labs(saucedemo.pdf
├── test-cases/
│   └── test-cases.xlsx
├── bug-report/
│   ├── screenshot/
│   └── Bug Report.xlsx
└── jira-workflow/
    ├── bug-detail.jpg
    ├── bug-tracking.jpg
    └── epics-and-stories.jpg
```

**How to Review:** Start with `test-plan/test-plan.pdf` for scope and strategy, then inspect `test-cases/test-cases.xlsx`, `bug-report/bug-report.xlsx`, and the screenshots in `jira-workflow/`.
