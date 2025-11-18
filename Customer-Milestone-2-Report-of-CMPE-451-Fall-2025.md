### 🚨 Critical Missing Sections for Milestone 2

According to the CMPE 451 Milestone 2 requirements, you are completely missing the following three major sections in this draft. You **must** add these to the Wiki report:

1.  **Planning and Team Process**
      * You have "Evaluation of Tools," but you need a subsection explicitly showing your **Project Plan** for the rest of the semester.
      * **Requirement:** "Link to a detailed project plan... Take screenshots of your GitHub Projects board."
2.  **Utilized Standards**
      * **Requirement:** Document W3C standards (e.g., WCAG 2.1, Activity Streams). You need to list the standard, link to the PR where it was implemented, and explain *how* it fulfills the standard.
3.  **UX Design**
      * **Requirement:** Describe a Key Use Case and analyze it for Accessibility, Inclusivity, and Ethical Considerations.
4.  **Testing**
      * **Requirement:** A section detailing Unit, Integration, E2E, and UI/UX tests with reasoning for why those tests were chosen.

-----

### ⚠️ "Copy-Paste" Errors to Fix (Ctrl+F these\!)

You have reused your Milestone 1 report text, which is fine as a base, but you left in references to the wrong milestone. **You will lose points if these remain.**

  * **The Pre-Release Link:**
      * *Current:* `.../releases/tag/customer-milestone-1...`
      * *Fix:* Change this to your new tag: `customer-milestone-2_cmpe451-fall2025`.
  * **Ali Ayhan Günder's Section:**
      * *Current:* "Actively participated in **Customer Milestone 1**..."
      * *Fix:* Change to "**Customer Milestone 2**".
  * **Alperen Akyol's Section:**
      * *Current:* "Actively participated in **Customer Milestone 1**..."
      * *Fix:* Change to "**Customer Milestone 2**".
  * **Doran Pamukçu's Section:**
      * *Current:* "Creating the template for **customer milestone 1 report**"
      * *Fix:* Change to "**customer milestone 2 report**".
  * **Milestone Review / Impact:**
      * *Current:* "At the beginning of the semester..."
      * *Fix:* Ensure the narrative focuses on what happened *between* Milestone 1 and Milestone 2 (the last 3-4 weeks), not just the beginning of the semester.

-----

### 🛠️ Formatting & Content Refinements

#### 1\. The Deliverables Table

In your first table, the **Pre-release Software** description says:

> "Containerized and deployed version of the software with demo-ready features"
> **Add this specifically:** "Includes Dockerized Mobile Build and Web Compose setup." (This emphasizes you met the new hard requirement).

#### 2\. Requirements Status Tables

Your tables are good, but for **Milestone 2**, you should explicitly state if a feature is **"Deployed"**.

  * *Current:* "✅ Completed"
  * *Suggestion:* "✅ Completed & Deployed" (The prompt states: *completed means... implemented, tested, documented, and deployed*).

#### 3\. Individual Contributions

  * **Sorting:** Your sorting is correct (Akdoğan -\> Yüksel).
  * **Content:** The content is excellent. It lists specific PR numbers and separates code/non-code. **Do not change this format; it is perfect.**

-----

### 📝 Suggested Structure for the Missing Sections

Here is a template to fill the gaps in your report. You can insert this right before the "Individual Contributions" section.

```markdown
## Utilized Standards
| Standard | Description | Implementation Link |
| :--- | :--- | :--- |
| **WCAG 2.1 (Accessibility)** | Ensured color contrast ratios and alt-text for screen readers on the Forum page. | [PR #403](link) |
| **W3C Activity Streams** | Implemented JSON-LD format for user posts to ensure interoperability. | [Issue #378](link) |

## UX Design
### Key Use Case: The "Newcomer" Experience
**Scenario:** A visually impaired user ("Ahmet") registers to find a specific rehabilitation exercise challenge.
* **Accessibility:** We used semantic HTML and ARIA labels so Ahmet's screen reader correctly announces the "Join Challenge" button.
* **Inclusivity:** The challenge difficulty filters allow Ahmet to find "Low Impact" exercises suitable for his rehabilitation.
* **Ethical Considerations:** We minimized data collection during onboarding to preserve Ahmet's privacy, asking only for essential health metrics.

## Testing
* **Unit Tests:** We wrote Jest tests for the *Goal Calculation Algorithm* because this is a complex logic point that fails silently.
* **Integration Tests:** We tested the *Notification-to-Forum Deep Link* to ensure the mobile app correctly opens the specific web view when tapped.
* **UI/UX Tests:** We conducted manual testing on the Android Emulator to verify that the new "Top Bar" notification icon is reachable with a thumb-sweep gesture.
