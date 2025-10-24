# Weekly Report: [10-20-AbdullahUmutHamzaogullari]

* **Name:** Abdullah Umut Hamzaogullari  
* **Date of Report:** 2025-10-26  
* **Reporting Period:** October 20, 2025 – October 26, 2025

---

## 1. Work Completed This Week

### Pull Requests / Mobile Implementation
* PR merged: https://github.com/bounswe/bounswe2025group2/pull/429 (addresses issue [#357](https://github.com/bounswe/bounswe2025group2/issues/357))
  - Implemented the new Profile page for the mobile app.
  - Features: view own profile, edit personal info (name, surname, bio, location, birth_date), upload/delete profile picture, view goals summary, view other users' public profiles (read-only).
  - Scoped Material 3 (Material You) theme for the page using `react-native-paper` and a Radix-based color palette (accent `#800000`) to modernize and improve accessibility while keeping backwards compatibility.
  - Server state and mutations with `@tanstack/react-query`; image selection with `react-native-image-picker`; CSRF via `@react-native-cookies/cookies`; native date picker via `@react-native-community/datetimepicker`.
  - Integrated Profile page with Goals so goals display and actions are synchronized.
  - Improved and debugged profile picture upload and deletion flows.

#### API endpoints used
- GET /api/profile/
- GET /api/profile/other/<username>/
- GET /api/profile/picture/
- GET /api/profile/other/picture/<username>/
- GET /api/goals/
- PUT /api/profile/
- POST /api/profile/picture/upload/
- DELETE /api/profile/picture/delete/
- DELETE /api/goals/<goalId>/

#### Dependencies added/used
- `react-native-paper`
- `@tanstack/react-query`
- `react-native-image-picker`
- `@react-native-cookies/cookies`
- `@react-native-community/datetimepicker`

### Issues / Reviews / Requirements
* Added and assigned the mobile Profile task: [#357](https://github.com/bounswe/bounswe2025group2/issues/357).
* Co-wrote and moderated current requirements; led the project requirement review process: [#360](https://github.com/bounswe/bounswe2025group2/issues/360).
* Contributed to planning and strategy for the first two milestones: [#354](https://github.com/bounswe/bounswe2025group2/issues/354).
* Reviewed assigned issues and PRs related to CI/builds: [#353](https://github.com/bounswe/bounswe2025group2/issues/353).
* Reviewed Lab 3 report: [#373](https://github.com/bounswe/bounswe2025group2/issues/373).
* Assigned to write Terms of Use and Privacy Policy: [#374](https://github.com/bounswe/bounswe2025group2/issues/374), [#375](https://github.com/bounswe/bounswe2025group2/issues/375).
* Responsible for designing/implementing cookie consent: [#376](https://github.com/bounswe/bounswe2025group2/issues/376).

### Lab & Accessibility / Feature Proposals
* Proposed inclusivity features during lab:
  - "Coaches Will Indicate Specialities for Users with Special Needs" [#406]
  - "AI Coach Feature: Inclusive Customization for Users with Special Needs" [#409]
* Prepared and delivered the "Introduction" section of the Milestone #1 customer presentation; contributed to the Milestone #1 report.
* Participated in team meeting before the presentation and Mobile Team Meeting 3.
* Attended Lab 3 session and contributed to project improvement discussions.

---

## 2. Other Contributions & Notes
* Focused on accessibility and W3 recommendations for the new Profile page.
* Performed self-review and manual testing for profile flows; documentation updates remain to be added.
* Continued shaping milestone priorities with emphasis on mobile UX consistency and inclusivity.