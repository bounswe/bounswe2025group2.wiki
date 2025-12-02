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
We will implement a tiered test strategy:
- Unit tests: for isolated modules (run locally & in CI).
- Integration tests: verify API <-> DB interactions and major endpoints.
- E2E acceptance tests (Playwright): simulate real user scenarios across UI and backend.
- Manual exploratory tests: UX and accessibility checks before final demo.

Test artifacts will be stored under tests/{unit,integration,acceptance}. A test matrix (tests/acceptance/matrix.csv) will map user stories to test cases.

### Acceptance Criteria Framework
Each requirement/user story will have acceptance criteria in the "Given/When/Then" format. Cross-cutting criteria:
- Build passes and tests for critical flows are green.
- Protected endpoints return 401/403 on bad credentials.
- Core UI flows are responsive and accessible (no critical axe violations).
- Documentation exists for each public API endpoint.

### Test Cases

| Test ID | Requirement | User Story/Scenario | Acceptance Criteria | Test Steps | Expected Result |
|---------|-------------|---------------------|---------------------|------------|-----------------|
| AT-001 | REQ-001 | As a user, I want to sign up and log in so that I can access protected features | Given a valid signup form, When submitted, Then account created and login works | 1. Navigate to signup<br>2. Submit valid data<br>3. Login with created user | Signup returns 201; login returns token; user redirected to feed |
| AT-002 | REQ-002 | As a logged-in user, I want to create, edit, and delete a post so I can manage my content | Given logged in, When I create/edit/delete, Then the resource is created/updated/deleted and permission enforced | 1. Login<br>2. Create post<br>3. Edit post<br>4. Delete post | Create returns 201 and post visible; edit returns 200 with updates; delete returns 204 and removal |
| AT-003 | REQ-003 | As a user, I want to search posts so I can find relevant content | Given posts exist, When I search, Then results include matching posts and UI shows "no results" state appropriately | 1. Create posts with keywords<br>2. Execute search<br>3. Check results | Search returns expected items ordered by relevance/time |
| AT-004 | REQ-005 | As a mobile user, I want the main pages to render correctly on small screens | Given the app on 320px width, When I navigate feed/profile, Then layout is usable and controls accessible | 1. Set viewport to 320x800<br>2. Open feed/profile | No overflow, buttons reachable, readable text |
| AT-005 | REQ-008 | As a user with keyboard only, I want to navigate main flows | Given focusable elements, When using Tab, Then navigation order is logical and controls operable | 1. Use keyboard to tab through main page | Focus order logical, actionable items reachable |

### Stakeholder Validation
- Regular demos to instructor and stakeholders at end of each sprint.
- Run acceptance test suite before demos and present results.
- Collect stakeholder sign-off on acceptance criteria for high-priority stories.

### Testing Schedule
- Sprint A (2025-12-02 — 2025-12-09): implement and run integration tests for core flows; author E2E skeleton.
- Sprint B (2025-12-10 — 2025-12-16): complete E2E acceptance tests; integrate into CI and run full acceptance suite.
- Final rehearsal/demo: two days before delivery (target: 2025-12-14 if final delivery 2025-12-16).

---

## 3. Current Compliance Status

### Standards Overview
Applicable standards:
- Code style and quality: ESLint/Prettier conventions
- Testing standards: minimum coverage for critical modules
- Security: OWASP Top 10 mitigations and dependency audits
- Accessibility: WCAG 2.1 AA basics
- API: OpenAPI specification for endpoints
- CI/CD best practices: lint/test gating

### Compliance Assessment

#### Standard 1: Code Quality (ESLint / Prettier)
- **Current Status:** ☐ Fully Compliant / ☑ Partially Compliant / ☐ Non-Compliant  
- **Compliant Areas:** Configs exist, most files formatted.  
- **Compliance Gaps:** Some files fail lint; pre-commit hooks not enforced for all contributors.  
- **Action Plan:**  
  - **Gap:** Lint failures and inconsistent formatting.  
  - **Action:** Fix lint errors, add pre-commit hooks and CI lint job.  
  - **Timeline:** Sprint A (complete by 2025-12-09)  
  - **Owner:** @memberC

#### Standard 2: Security (OWASP Top 10)
- **Current Status:** ☐ Fully Compliant / ☑ Partially Compliant / ☐ Non-Compliant  
- **Compliant Areas:** Passwords hashed; some input validation.  
- **Compliance Gaps:** CSRF handling, token expiry/refresh, sanitization gaps, dependency vulnerabilities.  
- **Action Plan:**  
  - **Gap:** Missing token refresh/expiry, incomplete sanitization.  
  - **Action:** Implement token expiry/refresh flows, add input sanitization and validation, run npm/pip audits and fix high/critical results.  
  - **Timeline:** Sprint A (start) → Sprint B (complete)  
  - **Owner:** @Ayhan-coder

#### Standard 3: Accessibility (WCAG 2.1 AA basics)
- **Current Status:** ☐ Fully Compliant / ☑ Partially Compliant / ☐ Non-Compliant  
- **Compliant Areas:** Semantic HTML present in some components.  
- **Compliance Gaps:** Color contrast issues, missing ARIA on complex widgets, keyboard navigation gaps.  
- **Action Plan:**  
  - **Gap:** Color contrast and ARIA missing in some screens.  
  - **Action:** Run axe checks, remediate critical violations, update components with ARIA and focus management.  
  - **Timeline:** Sprint B (2025-12-10 — 2025-12-16)  
  - **Owner:** @memberD

#### Standard 4: API Documentation (OpenAPI)
- **Current Status:** ☐ Fully Compliant / ☑ Partially Compliant / ☐ Non-Compliant  
- **Compliant Areas:** README contains some endpoint notes.  
- **Compliance Gaps:** No full OpenAPI spec with examples.  
- **Action Plan:** Produce and publish OpenAPI spec in docs/ and link from README.  
  - **Timeline:** Sprint A (complete by 2025-12-09)  
  - **Owner:** @memberE

### Compliance Verification Plan
- Create a compliance checklist in the wiki and link issues to each item.
- Add CI jobs to run lint, tests, dependency audit, and axe accessibility scans.
- Require at least one approval and passing CI for merges to main.
- Final compliance pass: run all automated checks and manual verification 48 hours before delivery.

### Compliance Checklist
- [ ] Code style enforced in CI
- [ ] Unit + integration tests covering critical modules
- [ ] E2E acceptance tests implemented
- [ ] No high/critical vulnerabilities in dependency audit
- [ ] Accessibility critical violations resolved
- [ ] OpenAPI documentation published
- [ ] Privacy note added to docs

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