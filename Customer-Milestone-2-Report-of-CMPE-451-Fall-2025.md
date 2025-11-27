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
(Describe changes in workflow, communication, branching strategy, review cycles, etc.)

### 6.2 Planned Future Process Improvements
(Describe how you will improve team velocity, quality, and coordination.)

### 6.3 Plan to Complete the Project
(Describe remaining work and timeline toward final delivery.)

### 6.4 Links & Screenshots of Project Plan
- Link to GitHub Project board  
- Screenshots of planning board  
(Place images or links here.)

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

## 8. UX Design
### 8.1 Key Use Case Description
(Describe one concrete scenario in your smart-environment context.)

### 8.2 Analysis of Use Case
#### Accessibility
(How your UI/UX supports users with diverse abilities.)

#### Inclusivity
(How your design accommodates different backgrounds and contexts.)

#### Ethical Considerations
(Describe risks—e.g., surveillance, bias—and implemented mitigations.)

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
_(Each member creates a subsection sorted by surname.)_

### Member Name
**Responsibilities:**  
(General role in the team.)

**Main Contributions:**  
(Overall contributions delivered up to CM2.)

**Significant Issues:**  
- **Code-related (Top 3):**  
  1. Issue link + explanation  
  2.  
  3.

- **Non-code-related (Top 3):**  
  1. Issue link + explanation  
  2.  
  3.

**Pull Requests:**  
(List PRs created, merged, or reviewed; include links.)

**Conflicts & Resolutions:**  
(If any PR conflicts happened, summarize resolution.)

**Additional Information:**  
(Any other relevant contributions.)


