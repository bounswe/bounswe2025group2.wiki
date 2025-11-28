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

### 5.1 Requirement-by-Requirement Progress
(Provide a list/table; mark each requirement as: Not Started / In Progress / Completed.)

| Requirement ID | Description | Status |
|----------------|-------------|--------|
| R1 | Example | Completed |

(Completed = implemented + tested + documented + deployed.)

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

### 1. Key Use Case: Adaptive AI Coaching with Human-in-the-Loop Mentorship

**User**  
Selcuk, 38, recovering from a minor knee ligament injury, determined to stay active without risking re-injury.

**Journey**  
- Selcuk opens the app and goes straight to the **AI Coach** tab.  
- He types (or uses voice dictation):  
  > “I need a low-impact cardio routine that’s safe for a recovering knee injury.”  
- Within seconds, the AI Coach responds with a personalized, evidence-informed routine — featuring swimming, seated cycling, and gentle elliptical work — explicitly avoiding high-impact movements (jumping, running, lunges).  
  A clear disclaimer appears:  
  > “This is general guidance. For personalized medical advice, please consult a qualified professional.”  
- Following the suggestion, Selcuk taps “Find a Mentor” and is matched with **Fatih**, a certified rehabilitation specialist.  
- After a short video/text consultation, Fatih reviews and approves a modified version of the plan.  
- Selcuk saves the approved routine directly into his weekly **Goals** with one tap.

This seamless loop between AI suggestion and human validation exemplifies responsible health tech.

### 2. Mapping the Experience to Core Principles

#### Accessibility – Designed for Every Body and Every Ability
- **Dynamic Text Scaling**  
  Our reusable `CustomText.tsx` component (used in `MessageBubble.tsx`, `ChallengeCard.tsx`, etc.) fully respects iOS/Android system font settings. Users with low vision can increase text size up to 200%+ without layout breakage or horizontal scrolling.
- **Robust Contrast & Color Modes**  
  Leveraging `ThemeContext.tsx` and `theme.ts`, both Light and Dark modes achieve **WCAG AA compliance** (minimum 4.5:1 contrast) across all screens — including `AiChatDetail`, `ExerciseDetail`, and mentor profiles. Color-blind users benefit from patterns and icons that supplement hue-based indicators.
- **Generous Touch Targets**  
  All interactive elements (Bottom Navigation, chat send button, exercise cards) meet or exceed Apple/Google’s recommended **44×44 dp** minimum, supporting users with limited dexterity or tremor.

#### Inclusivity – Welcoming Users from All Walks of Life
- **Environment-Aware Theming**  
  Using device light sensors and user preference, the app automatically suggests Dark Mode during low-light workouts (e.g., early morning or evening sessions), reducing glare and eye strain.
- **No Assumptions About Fitness Level**  
  Unlike traditional apps that default to “intermediate” or “advanced” templates, our `AiChatContext` begins every conversation from a blank slate. Beginners, seniors, post-injury users, and adaptive athletes all receive recommendations calibrated to **their** declared ability and constraints — fostering belonging instead of intimidation.

#### Ethical Design – Safeguarding Users at Every Step

| Risk                                  | Mitigation Strategy                              | Implementation                                                                                   |
|---------------------------------------|--------------------------------------------------|--------------------------------------------------------------------------------------------------|
| **AI Hallucination Giving Unsafe Medical Advice** | Mandatory disclaimers + human-in-the-loop workflow | System prompts in `AiChatContext` force health-related responses to include “Consult a professional” warnings. Critical plans require mentor approval before being saved. |
| **Sensitive Health Data Exposure**    | End-to-end authentication & secure storage      | `AuthContext` enforces session authentication. Chat history and health data are fetched encrypted via `api.ts` and never persisted in plaintext on-device. |
| **Erosion of User Autonomy**          | Suggestions remain opt-in; no auto-enrollment    | AI can propose goals, but the user must explicitly confirm and customize them on the **Goals** screen — preserving agency and preventing over-reliance. |

By intentionally designing these safeguards into the architecture — not as afterthoughts — we ensure that powerful AI enhances, rather than replaces, human judgment and dignity.

**Conclusion**  
This use case demonstrates that exceptional UX in health and wellness isn’t just about beautiful interfaces — it’s about building trust through accessibility, genuine inclusivity, and uncompromising ethical integrity.

---

## 9. Testing
(Explain your test strategy, categories of tests, and reasoning.)

### 9.1 Unit Tests
- What components they cover
- Why those test cases were selected
- What failure points they validate

### 9.2 Integration Tests
- What service interactions they validate
- Why they matter for reliability

### 9.3 End-to-End (E2E) Tests
- Which workflows they cover
- Why they are critical

### 9.4 UI/UX Tests
- What user interface elements or flows are tested
- Why they were chosen

### 9.5 How the Test Suite Ensures Reliability
(Synthesize how all test types contribute to total system assurance.)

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



