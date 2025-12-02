# Lab 8: Requirements Review & Acceptance Planning

**Report Date:** 2025-12-02  
**Team Name:** Group 2  
**Project:** CMPE352/451 Group 2 project (repo: bounswe/bounswe2025group2)

## 1. Revisit Requirements


As we approach the final delivery, we reviewed our current progress and identified the remaining requirements that will be completed. Below is a summary of the requirements planned for the final submission, along with our approach for completing them.

#### Requirements Planned for Final Delivery

- **Preferred Sports Section in Mobile Profiles** (1.1.1.8)  
  We will extend the mobile user profile with a new “Preferred Sports” section. Backend support for storing preferences already exists, and the remaining work focuses on implementing the mobile UI and connecting it to the profile update flow. We do not need to extend web because it already supports it.

- **Bookmarking Functionality in the Forum** (1.1.3.3)  
  Bookmarking will allow users to save forum posts for later access. This will include UI additions to post detail and list screens, along with backend integration for storing and retrieving bookmarks. Also we wll add notification functionality for these bookmarks. Every time a comment is posted in a bookmarked thread we will receive a notification

- **Reporting Functionality & Report Processing Mechanism** (1.1.3.6)  
  Users will be able to report inappropriate or harmful content. The reporting UI will be added, and a review-processing mechanism will be implemented on the admin side of django to handle submitted reports. Glossary additions can be handled from here too but the discussions still continue.

- **Edit/Delete Own Posts on Mobile** (1.1.3.9)  
  Mobile users will be able to edit or delete their own forum posts. Backend operations already support this and web already has it; the remaining effort involves exposing these actions in the mobile UI and ensuring proper permission checks.

- **Disable Notification Button** (1.1.5.1)  
  A toggle option will be added to allow users to disable certain notifications. 

- **Challenge History in Mobile** 5(1.2.4.5)  
 We will make it possible for users to see inactive and completed challenges



All of the requirements above are planned for implementation and will be delivered in the final submission. Also we currently don't have glossary and unit test requirements before the final milestone. They will also be based on those requirements. We currently have the following problems with them:
- Mobil needs more unit tests
- Glossary is a static page right now. We will add some functionality to make additions for coaches
- We will add linking functionality between glossary and other parts of the app, primarily chat
- The Glossary implementation will be moved to backend properly

---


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

### Current Compliance Status (Web)

#### 1. W3C Web Content Accessibility Guidelines (WCAG) 2.1
*   **Status:** **Partially Compliant**
*   **Implemented:** The Web Frontend currently follows consistent and predictable navigation patterns.
*   **Gaps:** Full compatibility with assistive technologies (screen readers) and comprehensive text alternatives (`alt` text) for non-text content are currently pending implementation in the web views.

#### 2. W3C Internationalization (i18n)
*   **Status:** **Compliant**
*   **Implemented:** The Web Application fully supports UTF-8 encoding (verified in `index.html`) to handle diverse character sets.
*   **Future Scope:** Support for standard language tags (BCP 47), bidirectional scripts (RTL/LTR), and locale-appropriate currency formats will be addressed in later milestones.

#### 3. Privacy and Security Standards (GDPR/KVKK)
*   **Status:** **Partially Compliant**
*   **Implemented:** The Web platform supports the "right to be forgotten" (account deletion) and adheres to the principle of data minimization.
*   **Gaps:** Full HTTPS encryption for data in transit (between the web client and server) and strict Django cross-domain request blocking (CORS/CSRF) are identified as critical additions for the final delivery.

#### 4. W3C Activity Streams 2.0
*   **Status:** **Planned**
*   **Gaps:** The standardization of user activities (posts, challenges) into the Activity Streams 2.0 JSON-LD format is currently not implemented in the web client's data consumption layer and is scheduled for the next phase.


## 4. User Experience Assessment

### Feedback Received in MVP Demo

- (**UX**) Increase the number of **Goal Types** to offer users more choices.
- (**UX**) Add **user search** functionality on the chat page to make finding users easier.
- (**UX**) Link **glossary terms** to chat or forum content.
- (**UX**) Add **predefined target units** for goals (users can still enter custom units).

### UX Improvement Goals

- Add **bookmarking** for forum threads.
- Add a **“Chat with User”** button on user profiles.
- Add **thread search** capability.
- Add **AI chat formatting** (preferably Markdown).
- Add the ability to **disable notifications**.
- Add **more specific notification content** (e.g., include thread title).
- Improve the **Settings** page layout and usability.


---

## 5. Summary and Next Steps



---

**Report Date:** 2025-12-02  
**Team Name:** Group 2  
**Project:** CMPE352/451 Group 2 project (bounswe/bounswe2025group2)