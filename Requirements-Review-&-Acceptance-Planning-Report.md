# Lab 8: Requirements Review & Acceptance Planning
Repository: bounswe/bounswe2025group2  
Date: 2025-12-02  
Prepared by: Group 2

## Overview / Purpose
This report revisits our project requirements, lays out a plan to complete remaining implementation work, defines acceptance tests and criteria, assesses current compliance with standards, and documents UX feedback and improvements needed for final delivery. It incorporates instructor feedback from demo presentations and uses the milestone 2 report as a baseline.

---

## 1) Revisit Requirements — Current Status & Final Delivery Plan

### 1.1 Requirements Inventory (summary)
We group requirements into functional areas and cross-cutting (non-functional) requirements.

- Authentication & Authorization
- Core features (as defined in milestone 2): posting content, interacting with content (likes/comments), search/filter
- API endpoints (REST/GraphQL)
- Frontend UI flows: home, login, profile, content pages, responsive layout
- Persistence & backend services (database, migrations)
- CI/CD, automated tests, linting
- Documentation (README, API docs, user guide)
- Accessibility & security (basic OWASP mitigations)

### 1.2 Current implementation status (high level)
- Backend: core models and many endpoints implemented (work in TypeScript/Python). Partial test coverage.
- Frontend: most screens implemented in TypeScript; responsive issues remain on smaller viewports. Some components missing error states.
- Authentication: basic login and signup exist; role-based access and session hardening need completion.
- Tests: unit tests exist for some modules; integration and acceptance tests are incomplete.
- CI: workflows exist but need more jobs (e.g., coverage, lint step).
- Docs: README up to date; detailed API docs incomplete.
- Accessibility & security: preliminary checks; many gaps remain.

### 1.3 Which requirements will be covered for final delivery
For the final delivery we will ensure:
- All core functional requirements (posting, interacting, searching) are fully implemented and demoable.
- Authentication is complete and secure for the demo (signup/login, logout, basic role access).
- Primary API endpoints are documented and stable.
- Frontend UI flows are polished for desktop and mobile breakpoints.
- Automation: CI runs lint, unit tests, and build; acceptance tests are executable.
- Minimum accessibility (WCAG AA basic practices) and OWASP top issues addressed.

Requirements deprioritized for final delivery (to be noted as future work):
- Advanced analytics/dashboard features
- Extensive role-permission matrix beyond instructor-specified roles
- Full performance optimization for very large datasets

### 1.4 Plan to address remaining work
- Sprint plan (2 sprints of 1 week each before final delivery)
  - Sprint A (7 days): finish authentication flows, complete missing API endpoints, add integration tests for critical flows, fix major UI responsiveness bugs, update API docs.
  - Sprint B (7 days): acceptance test implementation, accessibility fixes, CI pipeline enhancement, final polish and demo rehearsal.
- Ownership: assign each requirement to a team member in the repo issues (e.g., @memberA handles auth; @memberB handles frontend polish).
- Definition of Done (DoD) for each requirement: code merged to main, automated tests passing, basic documentation added, reviewed by another member.

---

## 2) Acceptance Test Planning

### 2.1 Acceptance test goals
Validate that the system meets stakeholder expectations by exercising user-facing scenarios and critical backend flows. Tests will judge correctness, UX behavior, and robustness.

### 2.2 Acceptance test structure
- Level 1: Automated unit tests (developers run locally and CI) — verify small components and functions.
- Level 2: Integration tests — API endpoints and DB interplay.
- Level 3: End-to-end (E2E) acceptance tests — scripted scenarios simulating user behavior (Cypress or Playwright).
- Manual exploratory tests — for UX judgment and edge cases.

### 2.3 Acceptance criteria (Examples)
Each user story will have acceptance criteria expressed as pass/failable conditions.

Example: User story — "As a user, I can sign up, log in, and create a post."
Acceptance Criteria:
- Given a valid signup form, when the user submits, then account is created and email confirmation (stub/mock in tests) is sent.
- Given valid credentials, user can log in and receive a session token or cookie.
- Given a logged-in user, creating a post returns HTTP 201 with the created resource and the post appears in the user's feed.
- Tests must be automated for signup/login/post creation.

Example: Searching posts
- Search returns relevant results ordered by relevance/time.
- UI displays "no results" state when appropriate.

Cross-cutting acceptance criteria:
- Build and test pipeline passes on push to main.
- Code coverage for core modules >= X% (target: 70% for critical modules).
- No high or critical security vulnerabilities in dependency checks.

### 2.4 Acceptance test plan / test cases (sample)
We will create a formal test matrix in the repo (tests/acceptance/matrix.csv). Sample E2E test cases:
- TC1: Sign up -> Email mock confirmation -> Login -> Logout
- TC2: Create post -> Edit post -> Delete post (permission checks)
- TC3: Like and comment flows; real-time updates (where applicable)
- TC4: Search returned results for expected inputs and edge cases
- TC5: Responsiveness checks: main pages render correctly at 320, 768, 1024px widths
- TC6: API security: protected endpoints require token; invalid tokens return 401

### 2.5 Automation & scheduling
- Use Playwright or Cypress for E2E (team choice: Playwright due to cross-browser support).
- CI jobs:
  - lint
  - unit tests
  - integration tests
  - E2E tests (run on merge to main or nightly)
- Acceptance tests to be executed at least once on the main branch before final delivery; ideally they will be run on each pull request for critical flows.

---

## 3) Current Compliance Status & Plan to Close Gaps

We track compliance across several common standards:

1. Code Quality & Style
   - Status: Partial. ESLint and Prettier configs present; some files do not pass lint.
   - Plan: Enforce lint in CI, fix remaining lint issues in Sprint A.

2. Test Coverage
   - Status: Low-to-medium; many core modules lack tests.
   - Plan: Prioritize tests for auth, posting, and search. Aim for 70% coverage on critical components.

3. Security (OWASP Top 10)
   - Status: Basic protections implemented; input validation and some auth hardening missing.
   - Plan: Run dependency audit (npm audit / pip-audit), implement token expiration, CSRF protections if needed, sanitize inputs, review password storage. Fix high/critical issues before final.

4. Accessibility (WCAG)
   - Status: Minimal checks done; some color contrast and keyboard navigation issues reported.
   - Plan: Implement semantic HTML, ARIA attributes where necessary, ensure focus order, check color contrast and fix failing items; run axe automated checks in CI.

5. API Documentation
   - Status: Partial; some endpoints documented in README.
   - Plan: Complete OpenAPI/Swagger documentation for all public endpoints and publish in repo; include usage examples.

6. CI/CD & Releases
   - Status: Basic CI present. No release pipeline or coverage gating.
   - Plan: Expand CI to run lint, tests, and E2E; create release checklist and tag process.

7. Data Privacy & Legal
   - Status: No explicit policy doc in repo.
   - Plan: Add a short privacy statement in docs (as required by project scope).

### Tracking
We will add a "Standards Compliance" checklist in the wiki and link relevant issues. Each compliance item will have a responsible owner and target completion sprint.

---

## 4) User Experience (UX) Assessment

### 4.1 Feedback gathered (from demos & stakeholders)
Based on demos and instructor feedback, the recurring themes were:
- Authentication UX needs clearer error messages and flows (e.g., password reset).
- Some UI screens feel cluttered and need better spacing and typography.
- Mobile responsiveness needs improvement for small screens.
- Missing informative empty and error states.
- Documentation walkthrough for first-time users needed for adoption.

(These are consolidated observations from recent demos; specifics from the instructor were: improve authentication error handling, ensure the profile page shows clear edit affordances, and fix content overflow on mobile screens.)

### 4.2 UX improvements needed
- Design: standardize spacing, typography scale, and button affordances across the app.
- Error and help text: provide contextual inline validation and clear global error banners for server issues.
- Empty states: create informative empty states with CTAs (e.g., "No posts yet — create first post").
- Mobile-first adjustments: ensure navigation and primary controls are reachable on small screens; optimize touch targets.
- Onboarding: brief modal or docs with a 1–2 step user onboarding to highlight main flows.

### 4.3 UX goals for final delivery
- Consistent visual language and accessible color contrast.
- Clear, testable authentication flow with helpful messages.
- Full responsive behavior for common breakpoints (mobile/tablet/desktop).
- All primary user flows demonstrable in a 5–10 minute demo without developer intervention.

---

## 5) Instructor Feedback — Integration into Plan
We incorporated the instructor's main points from demos into the sprint priorities:
- Prioritize authentication robustness and UI clarity.
- Improve test coverage and CI to ensure reliable demos.
- Polish profile and main feed screens for better visual clarity.

Actions taken:
- Re-prioritized tasks in remaining sprints so auth & responsiveness come first.
- Added acceptance tests specifically covering instructor-identified demo flows.
- Plan to run a full demo rehearsal two days before final delivery.

---

## 6) Risks & Mitigation
- Risk: Running out of time to implement all features.
  - Mitigation: Strict prioritization to ensure core functionality demoable; de-scope secondary features.
- Risk: E2E tests flakiness delaying CI.
  - Mitigation: Start E2E earlier, stabilize test data (use fixtures/mocks), run in headless CI runner.
- Risk: Security vulnerabilities discovered late.
  - Mitigation: Early dependency audits and automated checks; assign owner to fix critical issues immediately.

---

## 7) Deliverables & Next Steps (Action Items)
1. Publish this report to the project wiki as "Lab 8: Requirements Review & Acceptance Planning". (Planned: today)
2. Create issue tickets for each remaining requirement and acceptance test case; tag with priority and owner. (Sprint A start)
3. Implement Sprint A tasks (auth, critical endpoints, tests, UI responsiveness).
4. Implement Sprint B tasks (E2E tests, accessibility fixes, CI polish).
5. Run full acceptance test suite and rehearse demo.
6. Final delivery: merge to main, ensure CI green, deliver demo.

Suggested issue layout (examples):
- ISSUE: Finish authentication flows (owner: @X) — due: Sprint A end
- ISSUE: E2E tests — playbook: TC1..TC6 (owner: @Y)
- ISSUE: Accessibility fixes — run axe & remediate (owner: @Z)

---

## Appendix

### Acceptance Test Traceability (short)
Map high-priority user stories to test ids:
- Auth: TC-AUTH-01..03 (signup, login, logout, password reset)
- Posting: TC-POST-01..03 (create/edit/delete)
- Search: TC-SEARCH-01..02
- UI/Responsiveness: TC-RESP-01..03

### Metrics we will report prior to delivery
- Number of passing acceptance tests / total
- Test coverage % (unit + integration)
- Lint issues count (target: 0)
- Accessibility violations (target: 0 critical, minor allowed)
- Security audit summary (no high/critical vulnerabilities)

---
