# Lab 8: Requirements Review & Acceptance Planning

**Report Date:** 2025-12-02  
**Team Name:** Group 2  
**Project:** CMPE352/451 Group 2 project (repo: bounswe/bounswe2025group2)

## 1. Revisit Requirements

### Current Status
The project has a working backend and frontend with core models and many endpoints implemented. Authentication (signup/login) exists in a basic form. Frontend screens for main flows are present but have responsiveness and error-state gaps. Unit tests exist for some modules; integration and E2E tests are incomplete. CI workflows are present but need additional jobs (coverage, lint gating, E2E). Documentation (README) is available; API docs and privacy notes are incomplete. Accessibility and security checks have started but require remediation.

### Requirements Coverage
Below is the prioritized list of main requirements and their current implementation status.

| Requirement ID | Description | Status | Priority |
|----------------|-------------|--------|----------|
| REQ-001 | Authentication: signup, login, logout, password reset, session management | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-002 | Core content features: create/edit/delete posts, like, comment, view feed | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-003 | Search & filter posts; basic ranking/sorting | ☐ Complete / ☑ In Progress / ☐ Not Started | Medium |
| REQ-004 | API documentation (OpenAPI/Swagger) for public endpoints | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-005 | Frontend responsive layouts (mobile/tablet/desktop) and error states | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-006 | Test automation: unit, integration, E2E acceptance tests | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-007 | CI: lint, tests, build, E2E job | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-008 | Accessibility (WCAG AA basic) and basic OWASP mitigations | ☐ Complete / ☑ In Progress / ☐ Not Started | High |
| REQ-009 | Documentation: user guide & developer setup notes | ☐ Complete / ☑ In Progress / ☐ Not Started | Medium |
| REQ-010 | Advanced features (analytics, extended roles) | ☐ Complete / ☐ In Progress / ☑ Not Started | Low |

### Requirements for Final Delivery
For final delivery we will include:
- REQ-001 through REQ-009 (core auth, content features, search, docs, testing, CI, accessibility, security).
- REQ-010 will be deferred as future work (explicitly documented).

### Outstanding Requirements
List of requirements not yet fully implemented or needing polish before final delivery:
- Complete role-based access controls and session hardening (REQ-001).
- Finish and stabilize core endpoints and add missing integration tests (REQ-002, REQ-003).
- Complete OpenAPI/Swagger docs with examples (REQ-004).
- Fix frontend responsiveness across breakpoints and add robust empty/error states (REQ-005).
- Implement E2E acceptance tests and integrate into CI (REQ-006, REQ-007).
- Resolve accessibility issues identified by automated scans (REQ-008).
- Add privacy short statement and developer onboarding docs (REQ-009).

#### Implementation Plan
For each outstanding requirement the plan is listed below.

- **Requirement:** REQ-001 — Authentication (roles & session hardening)  
  - **Current Gap:** Only basic signup/login exists; no password-reset flow, incomplete token/session expiry and role enforcement.  
  - **Action Items:** Implement password reset flow (email mock for tests), enforce token expiry and refresh, add role checks on protected endpoints, add more auth integration tests.  
  - **Timeline:** Sprint A (2025-12-02 — 2025-12-09)  
  - **Assigned To:** @Ayhan-coder (owner), reviewer: @memberB

- **Requirement:** REQ-002 — Core content flows (stability & tests)  
  - **Current Gap:** Some endpoints missing or unstable; UI lacks error states for create/edit/delete.  
  - **Action Items:** Complete missing endpoints, add integration tests for create/edit/delete and permission checks, add UI validation and global error banner.  
  - **Timeline:** Sprint A (2025-12-02 — 2025-12-09)  
  - **Assigned To:** @memberB

- **Requirement:** REQ-006/007 — Test automation & CI E2E integration  
  - **Current Gap:** E2E not implemented; CI lacks E2E job and coverage gating.  
  - **Action Items:** Create Playwright test suite skeleton, author core E2E test cases (auth/post/search), add CI job to run E2E on main/merge, enforce lint in PRs.  
  - **Timeline:** Sprint B (2025-12-10 — 2025-12-16)  
  - **Assigned To:** @memberC

- **Requirement:** REQ-005 — Frontend responsiveness & UX polish  
  - **Current Gap:** Layout issues on small viewports; missing empty/error states.  
  - **Action Items:** Fix CSS and layout for breakpoints, standardize spacing/typography, implement empty state components, add keyboard accessibility fixes.  
  - **Timeline:** Sprint A & B (start Sprint A)  
  - **Assigned To:** @memberD

- **Requirement:** REQ-004 — API docs  
  - **Current Gap:** Partial docs in README; no OpenAPI spec.  
  - **Action Items:** Produce OpenAPI spec, add examples and publish in repo/docs, add short usage examples to README.  
  - **Timeline:** Sprint A (2025-12-02 — 2025-12-09)  
  - **Assigned To:** @memberE

### Instructor Feedback Integration
Instructor feedback from demos emphasized:
- Improve authentication flow clarity and robustness (error messages, password reset).
- Polish profile page and feed visual clarity.
- Increase test coverage and make CI reliable for demos.

We incorporated this by prioritizing auth hardening, UX polish for profile/feed, and acceptance tests for demo flows in the sprint plan. Demo rehearsal is scheduled two days before final delivery.

---

## 2. Acceptance Test Planning

### Testing Approach
Acceptance testing will focus on validating the system end-to-end against stakeholder requirements: correctness, usability, and readiness for deployment. Tests will be scenario-driven and executed by a combination of the development team (for automated checks) and representatives of the customer/stakeholders (for manual validation). We will use a mix of automated end-to-end tests (Cypress / Playwright for the TypeScript frontend + integration tests for the Python backend), API contract tests (Postman / pytest), and manual exploratory/usability tests to cover UI flow, edge-cases, and stakeholder preference checks.

Structure:
- Identify priority user journeys from Customer Milestone 2 (authentication, core CRUD flows, search/filtering, data upload/processing, and main integrations).
- Define acceptance criteria for each requirement (clear Given/When/Then).
- Implement automated test cases for regression and repeatable checks.
- Schedule stakeholder demo sessions and guided manual acceptance tests.
- Capture defects, triage and re-run acceptance tests after fixes until sign-off.

### Acceptance Criteria Framework
We will validate requirements against the following criteria categories:
- Functional correctness: The feature performs required actions and returns expected results for typical and boundary inputs.
- User experience: Key flows are intuitive and accessible; response times meet usability targets.
- Data integrity: Data created/updated/deleted through the UI/API remains consistent across services.
- Performance: Primary user journeys complete within acceptable time bounds (e.g., < 2s for UI responses under typical load).
- Security & privacy: Authentication, authorization, and user data handling follow agreed policies.
- Compatibility & resilience: App works on supported browsers/devices; recovers gracefully from backend failures.

Each requirement will have one or more measurable acceptance statements using Given/When/Then.

### Test Cases

| Test ID | Requirement | User Story/Scenario | Acceptance Criteria | Test Steps | Expected Result |
|---------|-------------|---------------------|---------------------|------------|-----------------|
| AT-001 | User Authentication | As a user, I want to log in so that I can access my dashboard | Given a registered user, When they submit correct credentials, Then they are redirected to their dashboard and a session is established | 1. Open login page<br>2. Enter registered email and password<br>3. Click Login | User is redirected to dashboard; auth token/session cookie present; user-specific data shown |
| AT-002 | User Registration | As a new user, I want to register so that I can create and manage content | Given valid registration details, When the user submits the signup form, Then the account is created and a verification/confirmation is shown | 1. Open signup page<br>2. Fill required fields with valid data<br>3. Submit form | Confirmation message shown; new user exists in user store; optionally verification email sent (or mock) |
| AT-003 | Create Resource / CRUD | As a user, I want to create a new resource so that I can store content in the system | Given an authenticated user, When they create a new resource with valid inputs, Then the resource is saved and visible in the listing | 1. Log in as a user<br>2. Navigate to Create Resource<br>3. Fill fields and submit | Resource appears in list with correct fields; persisted in backend (verify via API) |
| AT-004 | Search & Filter | As a user, I want to search and filter resources so that I can find relevant items quickly | Given multiple items exist, When the user applies search/filter terms, Then the listing updates to show matching results only | 1. Go to resources page with many items<br>2. Enter search term or apply filter<br>3. Submit search | Listing shows only items matching criteria; counts/labels updated accordingly |
| AT-005 | File Upload & Processing | As a user, I want to upload a data file so that it is processed and available in the system | Given a valid file, When the user uploads it, Then the system accepts the file, processes it (background job if applicable), and shows processed results | 1. Log in<br>2. Navigate to upload area<br>3. Upload valid file and confirm<br>4. Wait for processing or check status | Upload success message; processing status shown; processed data appears in UI or API confirms processing completion |
| AT-006 | Authorization Enforcement | As an admin and regular user, I want access controls enforced so that users cannot access unauthorized actions | Given a non-admin user, When they attempt an admin-only action, Then access is denied (403) | 1. Log in as normal user<br>2. Attempt to access admin-only route or action | Action blocked with appropriate error; no side effects performed |
| AT-007 | UI Responsiveness | As a user, I want the interface to be responsive so that I can use it on different screen sizes | Given supported screen sizes, When the pages are loaded, Then UI elements adjust and remain usable | 1. Open key pages on mobile, tablet, desktop viewports<br>2. Interact with core flows | Layout adapts; controls are accessible and usable on each viewport |
| AT-008 | API Contract | As an integrator, I want API endpoints to follow contract so that clients can rely on responses | Given the documented API, When requests are made with valid inputs, Then responses match schema and status codes | 1. Run API test suite against endpoints<br>2. Validate response schema and status codes | All endpoints return expected status and JSON schema; error codes and messages match contract |

### Stakeholder Validation
We will validate we’re building the right thing by:
- Running scheduled demo sessions at the end of major milestones (including Customer Milestone 2) where stakeholders follow specific acceptance scenarios.
- Providing a guided checklist derived from the acceptance criteria for stakeholders to verify during demos.
- Collecting explicit sign-off from the customer on completed acceptance criteria (a short acceptance form listing passed/failed test cases).
- Gathering qualitative feedback (usability notes, priority changes) during validation sessions and incorporating them as follow-up user stories or change requests.
- Using lightweight surveys or SUS-like questions after demos to capture stakeholder satisfaction.

### Testing Schedule
- Pre-demo automated run: Execute automated acceptance test suite (CI) 24–48 hours before stakeholder demo to catch regressions.
- Stakeholder demo & manual acceptance: During the scheduled milestone review (Customer Milestone 2 review window) — stakeholders execute prioritized manual test cases and provide sign-off or feedback.
- Post-demo fixes and re-test: Team addresses raised defects within the sprint; re-run acceptance tests and present results in a follow-up checkpoint (within 5 working days).
- Regression & release gating: Before each release to staging/production, run the full automated acceptance suite. Critical acceptance tests must pass for deployment.

---

## 3. Current Compliance Status

### Standards Overview

* Code style and quality: ESLint/Prettier conventions
* Testing standards: minimum coverage for critical modules
* Security: OWASP Top 10 mitigations and dependency audits
* Accessibility: WCAG 2.1 AA basics
* API: OpenAPI specification for endpoints
* CI/CD best practices: lint/test gating

### Compliance Assessment

---

#### Standard 1: Code Quality (ESLint / Prettier)

**📱 Frontend (Mobile/Web)**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

**⚙️ Backend**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

---

#### Standard 2: Security (OWASP Top 10)

**📱 Frontend (Mobile/Web)**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

**⚙️ Backend**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

---

#### Standard 3: Accessibility (WCAG 2.1 AA)

**📱 Frontend (Mobile/Web)**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

**⚙️ Backend**

* **Status:** ☐ N/A
* **Action Plan:**
* **Owner:**

---

#### Standard 4: API Documentation (OpenAPI)

**📱 Frontend (Mobile/Web)**

* **Status:** ☐ N/A
* **Action Plan:**
* **Owner:**

**⚙️ Backend**

* **Status:** ☐ Fully Compliant / ☐ Partially Compliant / ☐ Non-Compliant
* **Gaps:**
* **Action Plan:**
* **Owner:**

---

### Compliance Verification Plan

**Frontend Verification:**

* [ ] Lint + test checks in CI
* [ ] Automated accessibility scan
* [ ] Manual device accessibility check

**Backend Verification:**

* [ ] Dependency audit
* [ ] API integration tests
* [ ] DB migration tests

---

### Compliance Checklist (Joint)

| Item                              | Frontend | Backend |
| :-------------------------------- | :------- | :------ |
| Code style enforced in CI         | [ ]      | [ ]     |
| Unit + integration tests          | [ ]      | [ ]     |
| No high/critical vulnerabilities  | [ ]      | [ ]     |
| Accessibility violations resolved | [ ]      | N/A     |
| OpenAPI documentation             | [ ]      | [ ]     |
| Privacy note added                | [ ]      | [ ]     |

---

## 4. User Experience Assessment

### User Feedback Summary
Feedback from demo presentations and stakeholder reviews:
- Authentication flow needs clearer messaging and a password reset option.
- Profile page and feed layout require better spacing and clearer affordances.
- Mobile viewports have content overflow and some controls are hard to reach.
- Missing informative empty states and contextual help.

#### Positive Feedback
- Core features (posting, feed, basic interaction) are conceptually clear and mostly functional.
- Visual design has a coherent base; team uses consistent color palette.

#### Areas for Improvement
- Authentication UX and error messaging.
- Mobile responsiveness and touch target sizes.
- Empty/error states and onboarding for new users.
- Keyboard navigation and focus indicators.

### UX Issues Identified

| Issue ID | Description | Severity | User Impact | Source |
|----------|-------------|----------|-------------|--------|
| UX-001 | Authentication error messages unclear; missing password reset | High | Blocks users from recovering access | Demo / Instructor feedback |
| UX-002 | Feed/profile overflow on small screens; buttons overlap | High | Poor mobile usability | Demo / User testing |
| UX-003 | Missing empty and error states for lists and search | Medium | Confusing when no content present | Stakeholder feedback |
| UX-004 | Some interactive components lack keyboard support | Medium | Accessibility barrier for keyboard users | Accessibility scan / Demo |

### UX Improvement Plan

#### Priority Improvements

1. **Issue:** UX-001 — Authentication clarity & password reset  
   - **Proposed Solution:** Add inline validation with clear messages; implement password reset flow (email mock) and success/failure states.  
   - **Expected Impact:** Reduced user frustration; smoother onboarding/recovery.  
   - **Timeline:** Sprint A (complete by 2025-12-09)  
   - **Assigned To:** @Ayhan-coder

2. **Issue:** UX-002 — Mobile layout fixes for feed/profile  
   - **Proposed Solution:** Adjust CSS breakpoints, increase spacing, ensure responsive grid and test at 320/375/768 widths. Add test cases for breakpoints.  
   - **Expected Impact:** Improved mobile usability and demo reliability.  
   - **Timeline:** Sprint A & B (start fixes in Sprint A, finalize in Sprint B)  
   - **Assigned To:** @memberD

3. **Issue:** UX-003 — Empty/error states  
   - **Proposed Solution:** Design and implement standardized empty-state components with CTAs and helpful copy. Add global error banner component.  
   - **Expected Impact:** Clearer UX when no data or when server errors occur.  
   - **Timeline:** Sprint A (2025-12-02 — 2025-12-09)  
   - **Assigned To:** @memberB

### UX Goals for Final Delivery
1. All primary user flows (signup/login, create post, search, profile edit) are usable and demonstrable within a 5–10 minute demo without developer intervention.
2. Mobile and desktop breakpoints render without layout overflow; touch targets and controls are reachable.
3. Authentication flows provide clear inline feedback and recovery options (password reset).

### UX Validation Plan
- Automated visual regression for key pages (optional quick check).
- Manual checklist for demo flows executed by a reviewer prior to demo.
- Run basic accessibility (axe) checks and manual keyboard navigation tests.
- Collect quick stakeholder acceptance after final rehearsal.

---

## 5. Summary and Next Steps

### Key Takeaways
- Core functionality is implemented but needs stability, tests, and polish for demo-ready final delivery.
- Authentication, CI/test automation, documentation, and accessibility are the highest-priority remaining items.
- Instructor feedback has been integrated by reprioritizing authentication robustness, UX polish for profile/feed, and creation of acceptance tests for demo flows.

### Action Items
| Priority | Action Item | Owner | Deadline | Status |
|----------|-------------|-------|----------|--------|
| High | Finish auth (password reset, token expiration, role checks) | @Ayhan-coder | 2025-12-09 | ☐ Not Started |
| High | Stabilize core endpoints + integration tests (posts, permissions) | @memberB | 2025-12-09 | ☐ Not Started |
| High | Implement E2E acceptance tests and integrate into CI | @memberC | 2025-12-16 | ☐ Not Started |
| High | Fix major mobile responsiveness issues | @memberD | 2025-12-09 → 2025-12-16 | ☐ Not Started |
| Medium | Publish OpenAPI docs with examples | @memberE | 2025-12-09 | ☐ Not Started |
| Medium | Run dependency audit and fix critical vulnerabilities | @Ayhan-coder | 2025-12-09 | ☐ Not Started |
| Medium | Accessibility remediation (axe critical items) | @memberD | 2025-12-16 | ☐ Not Started |

### Risk Assessment

| Risk | Impact | Likelihood | Mitigation Strategy |
|------|--------|------------|---------------------|
| Missing demo-ready authentication | High | Medium | Prioritize auth in Sprint A; demo rehearsal 48h before delivery |
| Flaky E2E tests delaying CI | Medium | Medium | Start E2E early, use fixtures/mocks, stabilize tests in Sprint B |
| Critical dependency vulnerability discovered late | High | Low-Medium | Run audits early, assign immediate fixes, freeze non-essential changes if needed |
| Time/resource constraints | High | Medium | De-scope non-critical features (REQ-010); focus on making core demoable |

### Timeline to Final Delivery
- Sprint A (Priority fixes): 2025-12-02 — 2025-12-09  
  - Tasks: Auth hardening, core endpoint stabilization, API docs, responsive UI fixes, unit/integration tests
- Sprint B (Acceptance & polish): 2025-12-10 — 2025-12-16  
  - Tasks: E2E tests, accessibility fixes, CI enhancements, final polish
- Demo Rehearsal: 2025-12-14 — 2025-12-15  
- Final Delivery / Demo: Target end of Sprint B (by 2025-12-16)

---

**Report Date:** 2025-12-02  
**Team Name:** Group 2  
**Project:** CMPE352/451 Group 2 project (bounswe/bounswe2025group2)