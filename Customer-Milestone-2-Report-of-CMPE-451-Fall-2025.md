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
(Discuss GitHub Projects, issue tracking, code review practices, branching strategy, communication tools, etc. Reflect on their effectiveness.)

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


