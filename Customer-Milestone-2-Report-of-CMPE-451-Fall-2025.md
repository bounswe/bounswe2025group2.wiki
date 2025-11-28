# Customer Milestone 2 Report
_CMPE 451 – Fall 2025_

---

## 1. Summary of Customer Feedback and Reflections


#### **Customer Feedback**

- **Glossary as a Domain-Specific Feature Was Successful (but needs deeper content):**  
  The instructor appreciated the addition of the fitness glossary, noting it as a valid domain-specific element. However, she emphasized that the content should go beyond simple definitions. For example, the glossary explains *what periodization is* but does not explain *what happens if users do not periodize their training*. She expects more practical, consequence-oriented explanations.

- **Glossary Currently Feels Static:**  
  The glossary is fixed and cannot be updated by users. The instructor suggested making it more adaptable rather than purely static.

- **Current Glossary Interaction Flow Is Unintuitive:**  
  During the demo, encountering a glossary term in chat required leaving the chat and manually searching the term. She found this workflow unintuitive and disruptive.

- **Chat Lacks User Search and Direct Start Options:**  
  The chat system currently forces users to scroll through a full user list to find someone. The instructor pointed out this is inefficient and highlighted the need for a proper search mechanism and a quicker way to initiate conversation (e.g., starting a chat directly from a user’s profile).

- **Goal Mechanism Needs Predefined Units:**  
  Goal units are currently entered as free text, which creates inconsistent inputs. The instructor recommended providing predefined units (km, minutes, kg, reps, etc.) while still allowing custom entries.

- **Optional: Nutrition Reference Page:**  
  She suggested adding nutritional values for common foods as a reference section. This was optional and not emphasized as a core requirement.

---

### **Team Reflections**


### 1. Glossary Feature
- **Integration With Other Features:**  
  We realized that the glossary currently feels disconnected from the rest of the system. To make it more intuitive, we plan to:
  - Detect glossary terms in chat/forum messages and allow users to click them for quick access.
  - Show hover/tap previews of definitions when terms appear in other modules.
  - Add an option for users to use glossary terms when they are posting-chatting etc.

- **Making It Dynamic & Improving Content:**  
  The glossary is static and its definitions are limited. We want to:
  - Allow coach-type users to create, edit, or remove glossary items.
  - Enrich entries with deeper context (e.g., not only “What is periodization?” but also “What happens if training is not periodized?”).

### 2. Chat User Search & Navigation
- **Improving Chat Accessibility:**  
  Currently, users must manually scroll through a long list to start a conversation, which is not ideal. To improve this, we can:
  - Add a **“Start Chat”** button directly on each user’s profile.
  - Add a **search bar** on the chat page to quickly find users.

### 3. Goal Mechanism Units
- **Enhancing Unit Input Usability:**  
  At the moment, users type units manually, which risks inconsistencies. We plan to:
  - Introduce **predefined unit options** for common use cases.
  - Keep the free-text option for unusual or domain-specific units.

### 4. Optional Features
- The instructor proposed adding a page containing **nutrition values** of various foods for reference. As a team, we currently do not prioritize this, but it can be reconsidered if time allows.


---




## 2. List and Status of All Project Deliverables
(Provide a bullet list/table of all deliverables: features, documents, tests, deployments, etc.)

| Deliverable | Description | Status (Not Started / In Progress / Completed) |
|-------------|-------------|-----------------------------------------------|
| Example | Example | In Progress |

---

## 3. Evaluation of Deliverable Status & Impact on Project Plan (Reflection)
(Reflect on what is behind schedule, ahead, or changed. Explain impacts on scope, timeline, and priorities.)

---

## 4. Evaluation of Tools & Processes Used for Team Project Management

The team successfully utilized GitHub as the central hub for project management, code quality, and collaboration, establishing a structured workflow that links planning directly to implementation.

### GitHub Projects & Issue Tracking
The project employs a highly structured issue tracking system. Issues are not merely placeholders but serve as detailed specifications. For example, [Issue #612](https://github.com/bounswe/bounswe2025group2/issues/612) ("Mobile: Replace Alert.alert with Toast Notifications") includes explicit sections for **Tasks**, **Acceptance Criteria**, **Estimated Time**, and **Reviewer Assignment**. The use of labels such as `need review`, `priority: urgent`, and `type: implementation` allows for effective filtering and status tracking.

### Code Review Practices
Pull Requests (PRs) adhere to a rigorous template that ensures quality before merging. PRs like [#617](https://github.com/bounswe/bounswe2025group2/pull/617) and [#613](https://github.com/bounswe/bounswe2025group2/pull/613) provide comprehensive context, including "Changes Made," "Features," "Testing" procedures, and a "Checklist" for self-review. The history shows active reviewer assignment, ensuring that code is vetted by peers, although some hotfixes (e.g., [#614](https://github.com/bounswe/bounswe2025group2/pull/614), [#557](https://github.com/bounswe/bounswe2025group2/pull/557)) appear to be merged quickly to address urgent issues.

### Branching Strategy
The repository follows a clear naming convention for branches that categorizes work by type, such as `fix/` (e.g., `fix/erronous-response-status`), `hotfix` (e.g., `hotfix_like`), and descriptive feature branches (e.g., `unit_test_contact`). This strategy helps in isolating changes and maintaining a clean history on the `main` branch.

### CI/CD Enhancements
Continuous Integration and Deployment have been actively enhanced to support quality assurance. The presence of workflows like `.github/workflows/pr-check.yml` and `.github/workflows/deploy.yml` indicates automated checks are in place. Notably, commit [`7e1b41d`](https://github.com/bounswe/bounswe2025group2/commit/7e1b41d7) ("feat/add-frontend-test-and-configure-pipeline") marks a significant effort to integrate frontend testing directly into the pipeline, ensuring that new changes do not break existing functionality.

### Communication Tools
While external tools (e.g., Whatsapp) are used, the team effectively utilizes GitHub itself as a communication record. The detailed "Description" and "Technical Details" sections in PRs (e.g., [#599](https://github.com/bounswe/bounswe2025group2/pull/599) regarding chat features) serve as asynchronous documentation, allowing team members to understand complex implementations without needing real-time meetings.



---

## 5. Requirements Addressed in This Milestone
(List requirements delivered in CM2.)
* Mentor functionality implemented: 1.1.1.3. - 1.1.1.4.1. - 1.1.1.4.2. - 1.1.1.4.3. - 1.1.4.6. - 1.2.5.5.
* Navigation to profiles implementation completed: 1.1.3.10.
* Forum implemented on mobile: Entire 1.1.3. section
* Reporting implemented on Web: 1.1.3.6. - Entire 1.1.6. section
* Search function partially implemented: Entire 1.2.3. section

### 5.1 Requirement-by-Requirement Progress

<details><summary>1.1.1. Account and Profile Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.1.1.1. | ✅ Completed |
| 1.1.1.2. | ✅ Completed |
| 1.1.1.3. | ✅ Completed |
| 1.1.1.4.1. | ✅ Completed |
| 1.1.1.4.2. | ✅ Completed |
| 1.1.1.4.3. | ✅ Completed |
| 1.1.1.5. | ✅ Completed |
| 1.1.1.5.1. | ✅ Completed |
| 1.1.1.6. | ✅ Half-Completed, profile pictures doesn't have an alternative text. |
| 1.1.1.7. | ✅ Completed |
| 1.1.1.8. | ⚠️ Missing Feature |
| 1.1.1.9. | ⚠️ Missing Feature |
| 1.2.1.1. | ✅ Completed, lacks actual verification |

</blockquote></details>

<details><summary>1.1.2. Login and Registration Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.1.2.1. | ✅ Completed |
| 1.1.2.2. | ✅ Completed |
| 1.1.2.3. | ✅ Completed |
| 1.1.2.4. | ⚠️ Email confirmation functionality not implemented |
| 1.1.2.5. | ✅ Completed |
| 1.1.2.6. | ⚠️ Email confirmation functionality not implemented |

</blockquote></details>

<details><summary>1.1.3. Forum Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.1.3.1. | ✅ Completed |
| 1.1.3.2. | ✅ Completed |
| 1.1.3.3. | ⚠️ Missing Feature |
| 1.1.3.4. | ✅ Completed |
| 1.1.3.5. | ✅ Completed |
| 1.1.3.6. | ⚠️ Implemented in web but not implemented in mobile |
| 1.1.3.7. | ⚠️ Missing Feature |
| 1.1.3.8. | ⚠️ Missing Feature |
| 1.1.3.9. | ⚠️ Missing Feature |
| 1.1.3.10. | ✅ Completed |

</blockquote></details>

<details><summary>1.1.4. Goals & Rewards Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.1.4.1. | ✅ Completed |
| 1.1.4.2. | ✅ Completed, for all sub-requirements |
| 1.1.4.3. | ✅ Completed |
| 1.1.4.4. | ✅ Half-Completed, restarting isn't available |
| 1.1.4.5. | ✅ Completed |
| 1.1.4.6. | ✅ Completed |

</blockquote></details>

<details><summary>1.1.5. Notifications Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.1.5.1. | ⚠️ Missing feature |
| 1.1.5.2. | ✅ Completed |

</blockquote></details>

<details><summary>1.1.6. Support and Contact Requirements Status</summary><blockquote>
This part is implemented in web but not in mobile.

| Requirement code | Status |
|------------------|--------|
| 1.1.6.1. | ✅ Completed |
| 1.1.6.2. | ✅ Completed |

</blockquote></details>

<details><summary>1.2.2. Goals & Rewards Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.2.2.1. | ✅ Completed |
| 1.2.2.2. | ✅ Completed |

</blockquote></details>

<details><summary>1.2.3. Search & Interactive Directory Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.2.3.1. | ✅ Half-Implemented, only works for users on mobile, works for users, challanges, & goals on website |
| 1.2.3.2. | ✅ Completed |
| 1.2.3.3. | ⚠️ Missing feature, for all subsections |
| 1.2.3.4. | ⚠️ Missing feature |

</blockquote></details>

<details><summary>1.2.4. Challenges and Leaderboards Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.2.4.1. | ✅ Completed |
| 1.2.4.2. | ✅ Completed |
| 1.2.4.3. | ✅ Completed |
| 1.2.4.4. | ✅ Completed |
| 1.2.4.5. | ⚠️ Missing feature |
| 1.2.4.6. | ✅ Completed |
| 1.2.4.7. | ⚠️ Missing feature |
| 1.2.4.8. | ✅ Completed |
| 1.2.4.9. | ✅ Completed |

</blockquote></details>

<details><summary>1.2.5. Notifications Requirements Status</summary><blockquote>

| Requirement code | Status |
|------------------|--------|
| 1.2.5.1. | ✅ Completed |
| 1.2.5.2. | ⚠️ Missing feature |
| 1.2.5.3. | ✅ Completed |
| 1.2.5.4. | ✅ Completed |
| 1.2.5.5. | ✅ Completed |
| 1.2.5.6. | ⚠️ Missing feature, sending e-mails is not an option without 3rd party providers |
| 1.2.5.7. | ⚠️ Missing feature |

</blockquote></details>
---


## 6. Planning and Team Process

### 6.1 Process Changes Since Milestone 1

Since Milestone 1, we have refined our development and planning processes to address previous shortcomings and improve overall efficiency:

*   **Balanced Feature Focus:** We shifted from a social-dominant approach to a balanced mix of social and domain-specific fitness features (e.g., Mentor-Mentee system, AI-generated goals) to better align with the core value proposition.
*   **Iterative Integration:** We adopted a more iterative workflow with earlier integration testing. This helps us catch stability issues sooner, rather than waiting for a final "merge week."
*   **Scenario-Based Demos:** We transitioned from feature-list demos to **scenario-based demos** (e.g., "Selcuk's Journey"). This ensures that development is driven by cohesive user stories rather than isolated tasks.
*   **Script-Driven Data:** We implemented a **Django shell script strategy** for generating mock data. This ensures our demo environment is reproducible, consistent, and rich with realistic context, addressing the "empty app" feel of previous iterations.

### 6.2 Planned Future Process Improvements

To further improve team velocity and quality for the final push, we plan to:

*   **Automated Frontend Testing:** We aim to increase frontend test coverage (targeting 40% for core functionality) and integrate these tests into our CI/CD pipeline to prevent regression.
*   **Stricter Code Review Cycles:** We will enforce a more rigorous checklist for PRs, specifically checking for mobile/web feature parity and UI consistency.

### 6.3 Plan to Complete the Project

Our plan to reach the final delivery involves prioritizing the remaining features and ensuring stability:

*   **Critical Remaining Features:**
    *   **Web:** Finalize the **Mentor** interface integration.
    *   **Mobile:** Complete the **Reporting System** and **Contact Page**.
    *   **Refinement:** Polishing the **Profile**, **Forum**, and **Home Page** navigations on mobile.
    *   *(Note: Search and Mentor functionalities have been implemented and are currently in the testing/refinement phase.)*
*   **Timeline Strategy:**
    *   We will continue our weekly sprint cadence, focusing first on feature parity between Web and Mobile.
    *   The final weeks will be dedicated to **End-to-End (E2E) testing** and UI/UX polishing to ensure a seamless "Smart Environment" experience.

### 6.4 Links & Screenshots of Project Plan

*   **GitHub Project Board:** [Link to GitHub Project Board](https://github.com/orgs/bounswe/projects/130)
*   **Detailed Plan & Screenshots:** [Project Plan Wiki Page](https://github.com/bounswe/bounswe2025group2/wiki/Project-Plan)
    *   *(Note: Please upload your screenshots to the 'Project-Plan' page in the wiki)*


---

## 7. Utilized Standards
(For each applied W3C standard, document the following.)

### 7.1 Standard #1
- **Standard Used:** (e.g., WCAG 2.1)
- **Link to Implementing Artifacts:** (issues, PRs)
- **Explanation:** How your implementation satisfies the standard.

### 7.2 Standard #2
(Same structure)

(Repeat as needed.)

---

# 8.UX Design: Accessibility, Inclusivity, and Ethical Responsibility in Practice

This section illustrates how the mobile frontend of our smart personal environment platform thoughtfully embodies the core principles of **accessibility**, **inclusivity**, and **ethical design** — not as checkboxes, but as foundational user experiences.

## UX Scenario

Selçuk is an 18-year-old who has just started studying at Boğaziçi University. He moved into a student apartment owned by Güney Koray, a kind middle-aged landlord. Selçuk dreams of starting fitness training during university and asks Koray for advice. Koray asks whether he registered for GenFit, the fitness community–guide application he mentioned the previous day. Selçuk remembers that he created an account earlier, opens the app, and begins exploring it.

When he enters the app, he sees the AI’s daily fitness motivation message. Excited, he checks the profile information he filled in before and immediately tries to create a goal: running 20 km after school. Before finalizing the goal, he notices the AI Suggestions box and taps it. The AI finds the goal unrealistic and warns him to choose a lower, more achievable goal. Although the advice makes sense, Selçuk finds the AI’s tone cold.

Selçuk then navigates to the Forum page, where he sees system-created inclusive entries. The *Senior Citizens* entry catches his attention and he humorously  thinks, “Koray abi must be a member of this commune.” He also notices the *Beginner Athletes* entry created by **jessicacoach85**, and infers that coaches can also create entries. As he reads through the posts, Selçuk wants more human support and asks Koray via direct message on Chat Page, how to get interaction with more people. 

Koray tells Selçuk about *mentor-mentee relationship* **jessicacoach85**, who helps him with age-appropriate exercises. He says that if Selçuk sends her a mentee request, she will likely help him as well. Selçuk searches her profile using the search bar and sends the request.  
From Jessica’s perspective, she accepts the request. After talking with Selçuk and seeing his enthusiasm for running, she sends him a monthly challenge called **Freshmen Getting Fresh Air**, a community event with progress entries and a leaderboard. She also assigns him a weekly running goal of 1 km per day, 7 km per week.

Motivated by the challenge and goal, Selçuk runs 4 km in one day. Jessica, as his mentor, can see this progress and tells him that completing the entire goal is not as important as consistent exercise. She also explains the importance of **periodization**.  
Back in Selçuk’s perspective, he realizes he does not know what periodization means. He goes to the Glossary, searches the term, and learns about it. Still not fully satisfied, he asks the AI Coach in the chat. The AI gives a useful answer, but its cold tone pushes him away. Selçuk goes to the settings and disables the AI.

---

## UX Reviews

### Accessibility
- Selçuk can navigate the app easily: onboarding, goal creation, forum browsing, chat, search, and glossary. The scenario implies straightforward navigation.  
- Features like visible AI suggestions, discoverable forum entries, and a functional search bar contribute to accessible interaction.  
- The Glossary provides accessible in-app learning support.  

### Inclusivity Review
- The scenario includes diverse users: a beginner (Selçuk), an older landlord (Koray), and a coach (Jessica). The app supports all of them without bias.  
- Forum entries include communities such as *Senior Citizens* and *Beginner Athletes*, showing inclusive group design.  
- The mentor–mentee structure allows users with different ages, fitness levels, and backgrounds to participate.  
- The AI suggestions can see and react according the profile information without any bias 

### Ethical Responsibility Review
- The AI prevents unsafe or unrealistic goals by warning Selçuk about the 20 km run. This shows responsible safety-oriented design. 
- In terms of conditions App guaranteed that the users' information never be sold to 3rd party companies. 
- Mentor–mentee interaction requires consent: Selçuk sends a request, Jessica chooses to accept.  
- Jessica assigns achievable goals and provides health-aligned advice, avoiding harmful pressure.  
- Selçuk always maintains control: he chooses to ask the AI, he chooses to disable it, and he chooses to rely more on human guidance.  
- The scenario shows no misuse of data or coercive behavior, aligning with ethical design principles.
---

## 9. Testing

Our test strategy is designed to ensure the stability, performance, and competitive integrity of the GenFit Challenge platform across both our Django/DRF backend and our React/Vite frontend. We strictly adhere to the Test Automation Pyramid model, which mandates that we prioritize fast, focused Unit Tests at the base and build confidence incrementally toward slower, high-value End-to-End Tests at the apex. This Shift-Left approach allows us to detect and resolve issues immediately upon introduction, minimizing costs and assuring system reliability before deployment.

Categories of Tests and Reasoning:

| **Category** | **Primary Focus** | **Tooling Used** | **Reasoning** |
|-------------|-------------------|------------------|---------------|
| **Unit** | Isolated functions, model methods, and custom hooks | Vitest (Frontend), Django/Python unittest (Backend) | Provides a fast feedback loop and high coverage for isolated logic, essential for validating scoring, utilities, and hook behavior. |
| **Integration** | Service interactions (API ↔ DB, Component ↔ API) | Django APITestCase (Backend), Vitest with mocked GFapi (Frontend) | Ensures communication contracts and multi-step business flows work correctly, such as voting operations and challenge creation. |
| **End-to-End (E2E)** | Full user workflows (frontend → backend → DB) | Planned: Playwright/Cypress | Verifies that critical user actions—like challenge submission and profile updates—function correctly across the entire stack. |
| **UI/UX** | Component accessibility, visual consistency, interaction behavior | React Testing Library (RTL) | Ensures responsive, accessible, and stable user experiences, validating how components appear and behave across typical user interactions. |


## 9.1 Unit Tests

Unit tests form the foundation of our test suite, focusing on testing the smallest, most isolated components of our codebase. Their speed and focused scope ensure maximum stability with minimum overhead.

**Backend Components Covered:**  
Unit tests cover all non-database-dependent logic within the Django application. This includes Utility Modules such as functions within `ip_location.py`, which are critical for platform security or regional content filtering. We also focus on isolated Model Methods and property decorators, such as the complex algorithms for calculating thread score or the internal logic of helper methods used by `Vote.create_or_update_vote`. Furthermore, isolated testing of Form/Serializer Validation ensures that user inputs meet all data integrity constraints before touching the business logic layers.

**Why Test Cases Were Selected and What Failure Points They Validate:**  
Test cases are selected to rigorously validate the fundamental building blocks of the platform. For the `ip_location` utility, we specifically test edge cases like malformed IP strings or empty inputs to prevent runtime exceptions and ensure the utility returns a safe, expected default. We validate against core failure points such as incorrect input validation, subtle business logic flaws in complex scoring or filtering calculations, and environmental edge cases like division by zero or processing empty data structures. This meticulous unit testing prevents cascading failures higher up the stack.

**Frontend Components Covered:**  
On the React side, we use `renderHook` with Vitest to test our Custom Hooks in complete isolation. This includes hooks managing global state or authentication status, such as `useIsAuthenticated` and data fetching abstractions like `useGoals`. This ensures our state management is predictable. We also test all Stateless UI Components (buttons, form inputs, simple navigation) to ensure their rendering outputs match expected props without relying on a full application context.

## 9.2 Integration Tests

Integration tests validate the interaction between two or more components or services, ensuring that data flows correctly and business logic spans component boundaries reliably.

**Backend Service Interactions Validated (Example: The Community/Vote API):**  
Our integration tests, primarily using Django's APITestCase, confirm the robustness of our API contracts. We focus on three critical layers:

**Client ↔ View/API Endpoint:**  
We validate that all endpoints are correctly routed and protected. We use methods like `self.client.force_authenticate` to ensure that only authorized users can access specific resources, testing for critical permission enforcement failures (e.g., ensuring a non-authenticated request returns 403 or 401).

**View ↔ Model/Database Interaction:**  
This is where we confirm successful transactions. For instance, in `VoteAPITests`, we validate that a successful POST request to the vote endpoint not only returns `HTTP_201_CREATED` but also correctly creates the Vote record and, crucially, updates the derived field on the parent object (`self.thread.like_count`) correctly. This ensures that community metrics remain accurate.

**Complex Cross-Service Logic:**  
For flows like `challenge_creation.py` and `runner.py`, we validate the chain of operations. An integration test here confirms that when a challenge is created, the necessary initial state is set in the database, and the external runner service can be successfully triggered and report back its status correctly.

**Frontend Service Interactions Validated:**  
On the frontend, integration tests validate the contract between a functional component and our `GFapi` wrapper. By mocking the API calls (`vi.mocked(GFapi.get)`), we ensure that components and pages (like the Profile page) correctly handle all phases of asynchronous data retrieval: displaying a loading state, successfully rendering the fetched data, and gracefully displaying error messages when the API contract is broken.

**Why They Matter for Reliability:**  
Integration tests are paramount because the majority of production system failures occur at the seams—where components meet. By testing the boundaries (API endpoints, database constraints, data serialization), we confirm that our crucial business workflows (voting, challenge submission, authentication) function robustly across the entire backend architecture.

## 9.3 End-to-End (E2E) Tests

E2E tests simulate actual user journeys across the entire platform stack—from the browser to the database and back. These are the final gatekeepers of the user experience and system reliability.

**Which Workflows They Cover (Critical User Journeys):**  
The E2E test suite is prioritized around the most critical user journeys, which directly impact retention and core platform functionality:

**User Onboarding and Profile Management:**  
We cover the full journey starting with a new user registering (via the logic in `auth.py`), logging in, navigating the dashboard, accessing their profile page, and successfully updating their personal details.

**Challenge Life Cycle (The Core Value):**  
A dedicated E2E flow confirms that a power user can successfully create a new challenge (`challenge_creation.py`), that the challenge becomes searchable (`search_challenges.py`), and that another simulated user can successfully attempt to run the challenge (validating `runner.py` execution) and receive an accurate final score.

**Community Engagement and Feedback Loop:**  
This workflow validates the social aspects: a user logs in, creates a new forum thread, successfully interacts with it (upvote/downvote using the `vote_api.py` logic), and then navigates to the notifications page to confirm that the system provided the appropriate, real-time feedback regarding the activity.

**Why They Are Critical:**  
E2E tests are essential because they validate the complete, integrated system. They are the only way to detect failures caused by environmental mismatches, configuration errors, or subtle integration gaps between the separate frontend and backend deployments. They provide the highest level of confidence that the deployed system will work as expected for the end-user.

## 9.4 UI/UX Tests

UI/UX tests leverage the capabilities of React Testing Library (RTL) to test the application from the user's perspective, focusing on interaction fidelity and accessibility.

**What User Interface Elements or Flows are Tested:**  
We focus on key visual and interaction flows:

**Page Rendering and Data Fidelity:**  
We ensure critical pages like profile and the contact forms load correctly. After simulating a successful API response, we assert that the correct user or form data is displayed (`await waitFor`), verifying data fidelity between the backend and the UI.

**Interaction Flows and Navigation:**  
We test user actions such as clicking a button (`user.click`) and confirm state changes, form errors, navigation (`mockNavigate`), or successful submissions to mocked APIs.

**Accessibility (A11Y):**  
By using RTL best practices—prioritizing queries by Role and LabelText—we ensure interactive elements are properly labeled, accessible, and navigable.

**Specific Feedback Flows:**  
We verify that notification messages appear and disappear correctly, are dismissible, and display content accurately.

**Why They Were Chosen:**  
These tests ensure a high-quality, predictable, and reliable user experience. Because RTL tests what the user sees and does—rather than internal implementation—they protect the UI from breakage during refactors.

## 9.5 How the Test Suite Ensures Reliability

The combined, layered test suite provides total system assurance by creating a comprehensive defense mechanism:

**High Code Quality and Competitive Integrity (Unit Tests):**  
Guarantees that individual components—especially core logic for scoring, authentication, and utilities—are correct and robust, preserving competitive fairness on the platform.

**Business Process Integrity and Data Consistency (Integration Tests):**  
Validates that multi-step operations (challenge creation, searching, voting) correctly interact with the database and return accurate HTTP responses, ensuring business consistency.

**Seamless User Experience and Full Stack Confidence (UI/UX & E2E Tests):**  
UI/UX tests ensure usability and responsiveness, while E2E tests confirm that frontend, backend, and database align to deliver mission-critical workflows without failures.

This comprehensive structure allows for quick identification of issues at the source (Unit/UI), robust validation of functionality (Integration), and full-system verification (E2E), ensuring long-term reliability for the GenFit Challenge Platform.


---

## 10. Individual Contributions
### Yusuf Akdoğan

**Responsibilities:**  
Backend development, mentor-mentee feature implementation and demo preparation.

**Main Contributions:**  
- Developed the backend and frontend functionality for the mentor-mentee mechanism.  
- Implemented unit tests for mentor-mentee relationships and associated goals.  
- Assisted in preparing Milestone 2 demo and report materials.  
- Participated in team meetings, planning discussions, and Acceptance Test Plan creation.

**Significant Issues:**  
- **Code-related (Top 3):**  
  1. [Mentor-Mentee Backend Issue](https://github.com/bounswe/bounswe2025group2/issues/455) – Implemented backend logic for mentor-mentee relationships.  
  2. [Mentor-Mentee Frontend Issue](https://github.com/bounswe/bounswe2025group2/issues/560) – Implemented frontend UI and integration for mentor-mentee system.  
  3. Unit Testing Commit [db0eafd](https://github.com/bounswe/bounswe2025group2/commit/db0eafd55288e176501fc2ec83291c40322cefbf) – Added unit tests for mentor-mentee features and goals.

- **Non-code-related (Top 3):**  
  1. [Meeting 6](https://github.com/bounswe/bounswe2025group2/wiki/Notes-for-Lab-5) – Participated in discussions to refine backend design.  
  2. [Lab 5 Acceptance Test Plan](https://github.com/bounswe/bounswe2025group2/wiki/Lab-5:-MVP-Implementation-&-Planning) – Wrote acceptence test plan part of the report
  3. [Lab 7 Milestone 2 Demo Preparation](https://github.com/bounswe/bounswe2025group2/wiki/Lab-7:-Milestone-2-Demo-Preparation) - [Relevant issue about report preparation](https://github.com/bounswe/bounswe2025group2/issues/622) – Contributed to demo story and report preparation.

**Pull Requests:**  
- [Mentor Backend PR](https://github.com/bounswe/bounswe2025group2/pull/549) – Implemented backend functionality.  
- [Mentor Web Frontend PR](https://github.com/bounswe/bounswe2025group2/pull/561) – Integrated frontend for mentor-mentee feature.  
- Reviewed PRs: [566](https://github.com/bounswe/bounswe2025group2/pull/566), [568](https://github.com/bounswe/bounswe2025group2/pull/568).

**Conflicts & Resolutions:**  
No major conflicts occurred. Minor merge adjustments were handled during PR reviews to ensure backend and frontend consistency.

**Additional Information:**  
- Relearned backend debugging techniques and improved understanding of project backend structure.  
- Supported team planning and feature discussion sessions, particularly regarding mentor-mentee feature.
- I did not open issues for my non-code related jobs since majority of them required very small amount of time or already exist in lab contributions

---

### Alperen Akyol

***Responsibilities:***
Responsible for implementing and reviewing key web frontend features, preparing and maintaining unit tests, supporting milestone demos, and acting as technical support for the team. Also involved in creating and managing GitHub issues, pull requests, and reviewing team contributions.

***Main contributions:***
Between Customer Milestone 1 and Customer Milestone 2, I focused on addressing feedback from Milestone 1, improving frontend functionality, and setting up the unit test environment. I worked on integrating AI-powered goal recommendations, enhancing the goal creation UI, and linking challenges within the chat. I also supported milestone demos with mock data, tested frontend features, and reviewed and merged pull requests to maintain code quality.

***Significant issues:***

Code-related:

 - [#457](https://github.com/bounswe/bounswe2025group2/issues/457)
 – Added AI recommendor box to the goal page.

 - [#533](https://github.com/bounswe/bounswe2025group2/issues/533)
 – Unit tests for ai goal recommendor.

 - [#485](https://github.com/bounswe/bounswe2025group2/issues/485)
 – Updated Chat with Goal/Challenge links for web implementation.

Non-code-related:

 - [#450](https://github.com/bounswe/bounswe2025group2/issues/450)
 – Reviewed communication plan to align team practices with project needs.

 - [#451](https://github.com/bounswe/bounswe2025group2/issues/451)
 – Created Git Development Policies page.

 - [#540](https://github.com/bounswe/bounswe2025group2/issues/540)
 – Defined roles and demo cases for Milestone 2.

***Pull requests:***

 - Reviewed and merged [#526](https://github.com/bounswe/bounswe2025group2/pull/526)
 – Initial Vitest configuration.

 - Worked on PR [#523](https://github.com/bounswe/bounswe2025group2/pull/523)
 – Backend test cleanup.

 - Worked on PR [#534](https://github.com/bounswe/bounswe2025group2/pull/534)
 – Add goal AI suggestion box.

 - Worked on and merged [#524](https://github.com/bounswe/bounswe2025group2/pull/524)
 – Feature/forum thread edit/delete.

 - Worked on PR [#570](https://github.com/bounswe/bounswe2025group2/pull/570)
 – Challenge linking.

Rebased the PR and [resolved](https://github.com/bounswe/bounswe2025group2/pull/524#issuecomment-3547087006) conflicts in the forum thread edit/delete migrations. Fixed related lint issues.

***Additional information:***

 - Prepared mock data for frontend demos.

 - Tested frontend functionality to ensure smooth Milestone 1 demo presentation.

 - Acted as technical support during MVP preparation.

 - Communicated directly with the instructor to clarify requests for domain-specific static pages, ensuring the team understood implementation priorities.

---



**Ali Ayhan Gunder**  
**Responsibilities:**  
Mobile frontend development (React Native/TypeScript), full implementation of mentor-mentee flows on mobile (requests, UI, goal integration), goal creation/editing functionality, forum and thread UI improvements and bug fixes, writing comprehensive unit tests for key mobile screens, and contributing to milestone reports, meeting notes, and documentation.

**Main Contributions:**  
- Delivered complete mobile mentor-mentee functionality including mentor requests, mentee management UI, and related navigation flows.  
- Implemented and fixed goal-setting/editing capabilities within the mentor-mentee context, resolving critical edge cases.  
- Resolved long-standing mobile forum and thread navigation bugs, significantly improving stability and user experience.  
- Established and expanded mobile unit testing coverage (home, settings, and forum screens) with multiple merged test suites.  
- Actively contributed to milestone documentation, authoring major sections of Lab 7 and Milestone 2 reports and maintaining project wiki pages.

**Significant Issues:**  
**Code-related (Top 3):**  
1. #498 – Mobile implementation of mentor-mentee functionality – Designed and delivered the complete mentor-mentee UI and interaction flows on mobile, landing multiple PRs.  
2. #582 – Fix mentor goal-setting edge cases – Resolved critical bugs preventing proper goal creation and editing in mentor-mentee relationships.  
3. #589 – Mobile forum hot-fix and UI improvements – Fixed thread loading, navigation, and rendering issues across forum screens.

**Non-code-related (Top 3):**  
1. #541 – Prepare Lab 7 Milestone Preparation Report – Authored the full lab milestone progress report.  
2. #621 – Write UX Design Review section for Customer Milestone 2 report – Currently drafting the comprehensive UX analysis (in progress).  
3. #494 & #480 – Lab 5 MVP planning and documentation – Contributed detailed mobile section summaries and planning documentation.

**Pull Requests:**  
**Created & Merged (recent):**  
- #591 – Mobile forum navigation & rendering fixes (merged 2025-11-25)  
- #586 – Mentor goal-setting fix (merged 2025-11-24)  
- #572 – Core mobile mentor-mentee implementation (merged 2025-11-24)  
- #571 – Final mentor UI polish and integration (merged 2025-11-23)  
- #569 – Mentor flow completion (merged 2025-11-23)  
- #551 – Mobile mentor adjustments post-backend changes (merged 2025-11-19)  
- #510 – Unit tests for Settings and Home screens (merged 2025-11-18)  
- #446 – Initial mobile forum implementation with navigation (merged 2025-11-02)  

**Reviewed / Significantly Contributed:**  
Reviewed and helped land several mobile-related PRs from teammates, provided early feedback on mentor-backend integration.

**Conflicts & Resolutions:**  
No major conflicts this milestone. Minor merge conflicts (mostly navigation and state management files) were resolved by pulling latest main, coordinating with the other mobile developer during reviews, and rebasing where needed. Some PRs required iterations (labeled “needs rework”), particularly around unit test coverage — ongoing refinement in open PR #520.

**Additional Information:**  
- Served as primary note-taker and documentation contributor across multiple labs and milestones.  
- Played an active role in Customer Milestone 2 demo preparation through report contributions and mobile feature readiness.  
- Significantly increased mobile test coverage: 40+ passing unit tests now cover core screens (home, settings, mentor flows); forum test suite in final review (PR #520).  
- Consistently participated in all team meetings, planning sessions, and mobile-backend sync discussions to ensure smooth feature integration.



---


### Abdullah Umut Hamzaoğulları

**Responsibilities:**
I contributed primarily to the mobile frontend development, with a focus on modernizing the entire mobile application UI to comply with Material Design 3 principles, implementing comprehensive navigation flows, and ensuring seamless user experience across all mobile screens. My responsibilities included redesigning key UI components, implementing clickable profile navigation throughout the app, migrating to HTTPS infrastructure, establishing unit testing practices, and ensuring visual consistency across the mobile platform.

**Main Contributions:**
- Led the **complete mobile UI modernization initiative**, implementing Material Design 3 principles across all mobile screens including TopBar, BottomBar, Home page, Profile page, and Forum components. 
- Implemented **comprehensive clickable profile navigation** across all major app sections (Home, Forum, Chat, Challenge pages), enabling seamless user profile discovery.
- Redesigned the **Home page** with modern thread cards, collapsible Exercise Library, sort filter functionality, and improved layout using React Native Paper components.
- Modernized the **Forum and Thread UI** with Material Design 3 compliant components, fixing vote persistence issues, implementing optimistic UI updates, and enhancing comment sections. 
- Migrated the **Profile page to HTTPS backend infrastructure** with enhanced CSRF protection and comprehensive error handling.
- Established **unit testing infrastructure** for React Native mobile app using Jest, creating comprehensive test coverage documentation.
- Implemented **Coach/User badge system** on profile pages with proper backend integration and Material Design 3 styling.
- Replaced all Alert. alert notifications with **react-native-toast-message** for consistent Material Design 3 notification experience.

**Significant Issues:**
- **Code-related:**
  1. [Modernize the mobile frontend UI to comply with Material Design 3 principles](https://github.com/bounswe/bounswe2025group2/issues/600) – Led the comprehensive mobile UI modernization effort, implementing Material Design 3 across all components including vote persistence fixes, comment section redesign, proper Paper components integration, and custom toast notifications.
  2. [Mobile: Home Page Complete Redesign](https://github.com/bounswe/bounswe2025group2/issues/606) – Completely rebuilt the Home page using React Native Paper with elevated thread cards, Avatar components, Chip labels, sort filter dropdown, and comments preview section with modern Material 3 design.
  3.  [Make profiles clickable on Forum Page (threads)](https://github.com/bounswe/bounswe2025group2/issues/492) – Implemented clickable navigation for all forum author names (thread creators and comment authors) throughout forum pages, extending far beyond the original scope to include comprehensive Material Design 3 forum redesign.

- **Non-code-related:**
  1. [Document personal contributions to Lab 5 report](https://github.com/bounswe/bounswe2025group2/issues/500) – Documented comprehensive contributions summary, action items, and follow-ups for mobile-related tasks in Lab 5 meeting notes.
  2. [Lab 7 Meeting Notes](https://github.com/bounswe/bounswe2025group2/issues/543) – Authored complete meeting notes for Lab 7, documenting milestone planning discussions and MVP delivery coordination.
  3. [Milestone 2 Demo Planning & Report](https://github.com/bounswe/bounswe2025group2/wiki/Lab-7:-Milestone-2-Demo-Preparation) – Contributed to milestone planning discussions and documented personal contributions to the Customer Milestone 2 report. 

**Pull Requests:**
- [Mobile App UI Modernization with Material 3 Design System](https://github.com/bounswe/bounswe2025group2/pull/613) – Comprehensive mobile UI modernization including TopBar, BottomBar, Home page redesign, collapsible Exercise Library, Profile page hero section, Mentorship section, and toast notifications.
- [Profile Page UI (Re)Modernization & Coach Badge Feature](https://github.com/bounswe/bounswe2025group2/pull/601) – Implemented coach badge detection, modernized mentorship section, and enhanced relationship action buttons with Material Design 3. 
- [Modernize Forum UI with Material Design 3](https://github.com/bounswe/bounswe2025group2/pull/565) – Complete forum redesign with clickable profiles, vote persistence fixes, elevated cards, redesigned comment sections, and custom toast notifications.
- [Made thread authors' profile pictures and commenters' names clickable](https://github.com/bounswe/bounswe2025group2/pull/527) – Implemented clickable profile navigation on mobile home page with proper TouchableOpacity components. 
- [Updated Profile page for HTTPS backend migration](https://github.com/bounswe/bounswe2025group2/pull/564) – Migrated to HTTPS infrastructure with enhanced CSRF protection, comprehensive unit tests, and detailed testing documentation. 
- [Made chat header username clickable](https://github.com/bounswe/bounswe2025group2/pull/590) – Added direct navigation to user profiles from chat conversations. 
- [Made profiles clickable on Challenge page](https://github.com/bounswe/bounswe2025group2/pull/603) – Implemented clickable coach and participant usernames on Challenge pages with consistent styling.

**Reviewed & Merged:**
- [Mobile forum fix](https://github.com/bounswe/bounswe2025group2/pull/591) by @Ayhan-coder
- [Sending chats done](https://github.com/bounswe/bounswe2025group2/pull/599) by @volkanBora123

**Conflicts & Resolutions:**
No major conflicts occurred during this milestone. Minor styling conflicts were resolved during the Material Design 3 integration, ensuring visual consistency across all mobile screens.  All PRs were successfully reviewed and merged with proper coordination with team members.

**Additional Information:**
I played a pivotal role in establishing mobile development best practices, including comprehensive unit testing setup with Jest and detailed testing documentation (TESTING_SETUP.md).  Successfully delivered 7 major PRs addressing 16 individual issues, with all 65 unit tests passing across 4 test suites. Actively participated in all weekly meetings, milestone planning discussions, and provided technical guidance to mobile team members.  The Material Design 3 modernization significantly improved the mobile app's visual consistency and user experience, contributing substantially to Milestone 2 deliverables. 

---

## Ahmet Burak Çiçek

### Responsibilities
I was primarily responsible for improving the reliability, testability, and maintainability of the web application. My tasks included implementing frontend and backend features, writing comprehensive unit tests, contributing to UI/UX improvements, coordinating reporting-related workflows, and ensuring API and page functionality remained consistent across milestones. I also maintained repository hygiene by deleting stale branches, revising outdated issues, and regularly participating in milestone planning.

---

### Main Contributions
For the Customer Milestone 2, my main contributions centered on:

- Developing both frontend and backend components for the Contact page and the reporting mechanism.  
- Implementing multiple UI/UX improvements such as layout fixes and interactive forum elements (clickable usernames).  
- Writing extensive unit tests for critical pages (profile, notifications, contact) to increase test coverage.  
- Identifying, opening, and resolving issues related to broken UI elements, unresponsive components, and API integrations (e.g., NutritionX).  
- Reviewing and improving pull requests from team members, ensuring consistency, code quality, and alignment with project architecture.  
- Actively participating in milestone demos, lab sessions, and discussions that shaped the project’s roadmap.

---

### Significant Issues

#### Code-related (Top 3)
1. **[#511](https://github.com/bounswe/bounswe2025group2/issues/511) – Implement back end part of the reporting mechanism**  
   Implemented the backend logic for the web Contact page, ensuring form submissions, API structure, and validation worked correctly.

2. **[#504](https://github.com/bounswe/bounswe2025group2/issues/505) – Implement front end part of reporting feature for web application**  
   Added a new reporting feature to both chat and profile pages, completing the frontend flow and integrating it with backend logic.

3. **[#476](https://github.com/bounswe/bounswe2025group2/issues/476) - Initial implementation of Contact page for web**
   Implemented the initial version of the web Contact page, creating the core layout and form structure to enable users to submit messages through the platform.

#### Non-code-related (Top 3)
1. **[#528](https://github.com/bounswe/bounswe2025group2/issues/538) – Revision of the SRS document**  
   Contributed major updates to the Software Requirements Specification, improving clarity and aligning it with current implementation.

2. **[#475](https://github.com/bounswe/bounswe2025group2/issues/475) – Delete branches from the previous milestone**  
   Cleaned up the repository by removing stale branches and checking the status of outdated issues and PRs.

3. **[#486](https://github.com/bounswe/bounswe2025group2/issues/486) – Add notes for Lab 5**  
   Prepared documentation and notes used during lab discussions to improve group coordination.

---

### Pull Requests (Created, Merged, or Reviewed)

#### Created
- **[#618](https://github.com/bounswe/bounswe2025group2/pull/618) – Unit tests for the contact page**  
- **[#619](https://github.com/bounswe/bounswe2025group2/pull/619) – Unit tests for the notifications page**  
- **[#620](https://github.com/bounswe/bounswe2025group2/pull/620) – Unit tests for the profile page**  
- **[#552](https://github.com/bounswe/bounswe2025group2/pull/552) – Backend implementation for the contact page**  
- **[#521](https://github.com/bounswe/bounswe2025group2/pull/521) – Modify `.info-actions` layout for improved alignment**  
- **[#531](https://github.com/bounswe/bounswe2025group2/pull/531) – Implement clickable usernames in forum**  
- **[#532](https://github.com/bounswe/bounswe2025group2/pull/532) – Fix “create first goal” button**  
- **[#474](https://github.com/bounswe/bounswe2025group2/pull/474) – Add preferred sports section to the profile page**  
- **[#477](https://github.com/bounswe/bounswe2025group2/pull/477) – Initial implementation of the Contact page (frontend)**  
- **[#504](https://github.com/bounswe/bounswe2025group2/pull/504) – Add new reporting functionality to chat and profile pages**

#### Reviewed or Significantly Contributed To
- **[#557](https://github.com/bounswe/bounswe2025group2/pull/557) – Add API prefix for contact URL**  
- **[#556](https://github.com/bounswe/bounswe2025group2/pull/556) – Update Nutrition UI and use new API**  
- **[#507](https://github.com/bounswe/bounswe2025group2/pull/507) – Implement new dashboard and daily AI suggestion** (reviewed and merged)

### Conflicts Encountered
Most PR conflicts arose due to parallel development on UI components and API endpoints (e.g., Contact page, reporting mechanism). Conflicts were resolved by:
- Re-aligning updated API endpoints across frontend and backend,
- Communicating changes early during lab sessions,
- Rebasing feature branches to ensure compatibility with newly merged components.

---

### Additional Information
- Participated actively in all weekly lab sessions, milestone demos, and roadmap discussions.  
- Took meeting notes for lab sessions when needed, improving team coordination.  
- Performed regular repository maintenance (closing outdated issues, reviewing stale PRs).  
- Researched unit testing strategies and tools to improve the testing workflow for the team.



---

### Doran Pamukçu

**Responsibilities:**
I contributed primarily to the front-end development of the web application, with a focus on enhancing user interaction through search, challenge management, and forum features. My responsibilities included implementing new UI components, integrating them with the backend, and ensuring a seamless user experience. I also expanded my scope to include backend unit testing and played a key role in preparing milestone documentation and compliance reports.

**Main Contributions:**
- Implemented the **Search Bar** for the web platform, allowing users to easily find content.
- Enhanced the **Challenge** system by adding difficulty levels.
- Implemented **thread deletion and editing** capabilities in the Forum module.
- Developed the functionality for **visiting other users' profiles**.
- Contributed to **backend quality assurance** by writing unit tests for the Forum module.
- Authored sections of the **Lab 5 MVP planning** and **Milestone 2 preparation report**.

**Significant Issues:**
- **Code-related:**
  1. [Search Bar | Web Implementation](https://github.com/bounswe/bounswe2025group2/issues/483) – Designed and implemented the search functionality for the web application.
  2. [Add thread deletion and editing](https://github.com/bounswe/bounswe2025group2/issues/456) – Implemented key forum management features for users.
  3. [Visiting Other People's profiles functionality](https://github.com/bounswe/bounswe2025group2/issues/482) – Implemented the UI and logic for viewing other user profiles.

- **Non-code-related:**
  1. [Fill in the milestone 2 preparation report requirement compliance part for web](https://github.com/bounswe/bounswe2025group2/issues/546) – Reviewed and documented web requirements compliance for the milestone.
  2. [Write the part 2 in Lab 5 MVP implementation and planning report](https://github.com/bounswe/bounswe2025group2/issues/494) – Authored sections of the MVP planning and implementation report.
  3. [Milestone 2 Demo Planning](https://github.com/bounswe/bounswe2025group2/wiki/Lab-7:-Milestone-2-Demo-Preparation) – Participated in defining the demo scenario and presentation flow.

**Pull Requests:**
- [Feature/web user search functionality](https://github.com/bounswe/bounswe2025group2/pull/519) – Added search capabilities for users on the web platform.
- [Feature/forum thread edit delete](https://github.com/bounswe/bounswe2025group2/pull/524) – Implemented editing and deletion for forum threads.
- [Adding difficulty to challenges](https://github.com/bounswe/bounswe2025group2/pull/512) – Implemented difficulty levels for challenges.
- [feat: Add comprehensive Forum API tests and fix permission issues](https://github.com/bounswe/bounswe2025group2/pull/566) – Added backend unit tests for the Forum API.

**Conflicts & Resolutions:**
No major conflicts occurred during this milestone. Minor merge conflicts were resolved during the integration of the forum and search features, ensuring code consistency across the frontend and backend.

**Additional Information:**
I continued to be an active team member, participating in all weekly meetings and contributing to high-level planning. My work on the milestone reports helped clarify our progress and remaining tasks for the team.


## Volkan Bora Seki

### Responsibilities
I was primarily responsible for the mobile front-end development of the GenFit application.  
My tasks included implementing features related to goals, challenges, notifications, and chat; ensuring seamless integration with backend APIs; improving UX consistency; and maintaining stable mobile interactions.  
Additionally, I contributed to multiple milestone documentation sections and supported the demo preparation by writing most of the scenario and acting in the demo.

---

### Main Contributions
- Implemented core mobile functionalities such as challenge sending, AI goal checking, goal safety warnings, notification handling, and chat link parsing.
- Strengthened the reliability of the mobile application by addressing critical issues related to goal creation, challenge flows, and notifications.
- Created domain-specific pages (Glossary, Information Page) for mobile to support MVP requirements.
- Authored the **UX, Accessibility, Inclusivity, Ethical Design Review** sections of the milestone report.
- Wrote most of the **demo scenario** and performed as the main presentation character (*Selçuk*).

---

### Significant Issues

#### Code-related (Top 3)
1. **Mobil Challenge Sent Chat**  
   Issue: https://github.com/bounswe/bounswe2025group2/issues/598  
   Implemented challenge sending flow inside the chat, enabling users to share active challenges directly from conversations.

2. **Domain Specific Information Page (Mobile)**  
   Issue: https://github.com/bounswe/bounswe2025group2/issues/545  
   Implemented the entire mobile page, integrated domain-specific content, and ensured consistent styling and navigation within the app.

3. **AI Suggestions on Goals Mobile**  
   Issue: https://github.com/bounswe/bounswe2025group2/issues/502  
   Added AI-powered suggestion generation for goal creation, integrating backend endpoints and improving user personalization.

#### Non-code-related (Top 3)
1. **Coach Fatih, Student Selçuk Scenario Issue**  
   Issue: https://github.com/bounswe/bounswe2025group2/issues/547  
   Wrote the scenario content for the Selçuk–Fatih narrative, which became  the demo storyline.

2. **LAB5 MVP Report – Lessons Learned & Mitigation Section**  
   Issue: https://github.com/bounswe/bounswe2025group2/issues/488  
   Authored the Lessons Learned & Mitigation section for the Lab 5 MVP milestone report.

3. **Milestone Report – UX, Accessibility, Inclusivity & Ethical Design Review**  
   Authored these four major analysis sections for the customer milestone documentation.

---

### Pull Requests (Created / Merged)
- **#602 – AI Check for Goals Mobile**  
  https://github.com/bounswe/bounswe2025group2/pull/602

- **#599 – Sending Chats Done**  
  https://github.com/bounswe/bounswe2025group2/pull/599

- **#592 – FixedNotifications**  
  https://github.com/bounswe/bounswe2025group2/pull/592

- **#584 – Warning Before Creating Goal**  
  https://github.com/bounswe/bounswe2025group2/pull/584

- **#577 – Ifixed Goals**  
  https://github.com/bounswe/bounswe2025group2/pull/577

- **#575 – Exercises Page Domain Specificc**  
  https://github.com/bounswe/bounswe2025group2/pull/575

- **#444 – Moved Notification Icon to Top Bar**  
  https://github.com/bounswe/bounswe2025group2/pull/444

- **#431 – Goals Notifications Added**  
  https://github.com/bounswe/bounswe2025group2/pull/431

---

### Pull Requests Reviewed (Milestone 2)
- **#603 – Make Profiles Clickable on Challenge Page**  
  https://github.com/bounswe/bounswe2025group2/pull/603

- **#596 – Challenges Fixed (CSRF)**  
  https://github.com/bounswe/bounswe2025group2/pull/596

- **#594 – Dockerize Mobile**  
  https://github.com/bounswe/bounswe2025group2/pull/594

- **#587 – Mobile Search Implementation**  
  https://github.com/bounswe/bounswe2025group2/pull/587

---

### Conflicts & Resolutions
No major conflicts were encountered.  
Minor merge conflicts (especially in notifications and goal-related files) were resolved by aligning API paths, updating fetch logic, and maintaining consistent UI behavior across mobile pages.

---

### Additional Information
- Wrote most of the demo scenario used in the MVP presentation.  
- Acted as **Selçuk**, the main character in the live customer demo.  
- Coordinated across teams to ensure mobile–backend compatibility and proper endpoint integration.


---



