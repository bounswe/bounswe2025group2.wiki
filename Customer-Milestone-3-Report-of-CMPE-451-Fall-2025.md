### Deliverable Status: Completed
### Report Date 21.12.2025 17:00
### Group Number: 2

## 1. Weekly Reports and Meeting Notes
- Weekly Reports: see the sidebar ------>
- Meeting Notes:  see the sidebar ------>

## 2. Project Documentation
- Final SRS: [Link to updated SRS v1.0.0]
- Final Design: [Link to updated UML Diagrams]
- API Documentation: [Link to Swagger/OpenAPI]
- Deployed Web App: [Link]
- Mobile Release: [Link to GitHub Release with .apk]

## 3. Project Review
- 1. Executive Summary
- 2. Project Status Summary:
- 3. Deliverable Status:
- 4. Final Release Notes:
- 5. Process Improvements:
- 6. Final Milestone Demo Reflections:
- 7. What Could Have Been Done Differently:

## 4. Progress Based on Teamwork

### 4.1. Team Contribution Summary
| Team Member | Contributions(Summary) | Major PRs | Major Issues |
|----------|----------|----------| --------- | 
| Ahmet Burak Çiçek | Implemented backend reporting mechanisms, improved frontend unit test coverage for profile and settings pages, fixed UI navigation issues, and contributed to documentation and project maintenance.  | [#704](https://github.com/bounswe/bounswe2025group2/pull/704) ,[#664](https://github.com/bounswe/bounswe2025group2/pull/664), [#661](https://github.com/bounswe/bounswe2025group2/pull/661), [#659](https://github.com/bounswe/bounswe2025group2/pull/659), [#658](https://github.com/bounswe/bounswe2025group2/pull/658) | [#650](https://github.com/bounswe/bounswe2025group2/issues/650), [#638](https://github.com/bounswe/bounswe2025group2/issues/638) , [#634](https://github.com/bounswe/bounswe2025group2/issues/634)|  
| Volkan Bora Seki | Redesigned the mobile home page, implemented mobile-web chat compatibility, added user mention and glossary features to chat, and managed demo scenario. | [#698](https://github.com/bounswe/bounswe2025group2/pull/698), [#693](https://github.com/bounswe/bounswe2025group2/pull/693), [#691](https://github.com/bounswe/bounswe2025group2/pull/691), [#682](https://github.com/bounswe/bounswe2025group2/pull/682), [#680](https://github.com/bounswe/bounswe2025group2/pull/680), [#676](https://github.com/bounswe/bounswe2025group2/pull/676) | [#707](https://github.com/bounswe/bounswe2025group2/pull/707),[#679](https://github.com/bounswe/bounswe2025group2/issues/679), [#690](https://github.com/bounswe/bounswe2025group2/issues/690) |
***

### 4.2 Status of Requirements
- Completed: [List Requirement IDs] 
- In progress: [List Requirement IDs]
- Not started: [List Requirement IDs]

### 4.3 API Endpoints
#### API Documentation
- [Link to your live API documentation]

### Sample Usage Scenarios

#### Scenario 1
- Endpoint: [Method] api/path
- Scenario Description : [Description]
- The request: 
```
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }' 
```
- The response
```
{
  "field": "value"
}
```

#### Scenario 2
- Endpoint: [Method] api/path
- Scenario Description : [Description]
- The request: 
```
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }' 
```
- The response
```
{
  "field": "value"
}
```

#### Scenario 3
- Endpoint: [Method] api/path
- Scenario Description : [Description]
- The request: 
```
curl -X POST "https://api.example.com/path" \
  -H "Authorization: Bearer token" \
  -H "Content-Type: application/json" \
  -d '{
    "field": "value"
  }' 
```
- The response
```
{
  "field": "value"
}
```

### 4.4 User Interface / User Experience

#### Artifacts 
- Link to frontend code : [Link]
- Screenshots: [Link]
   * [Link] & [Description]
   * [Link] & [Description]

#### UX & Accessibility Analysis (New Work Only)
- Accessibility & Inclusivity:
- Ethical Considerations:

### 4.5 Utilized Standards
- Compliance Summary

### Deep Dive (New Implementations)
- Standard
  * Evidence:
  * Reasoning:

### 4.6 Testing & Quality Assurance

#### Test Execution Reports
- Backend API: [Link to HTML Report](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/report.html) | [Link to XML](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/result.xml)
- Web App: [Link to HTML Report](https://github.com/bounswe/bounswe2025group2/tree/main/Web_Frontend/genfit_frontend/reports/html-report) | [Link to XML ](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/reports/vitest-report.xml)
- Mobile App: [Link to HTML Report] | [Link to XML]

#### New Test Evidence
- Integration Tests: [Integration Tests](https://github.com/bounswe/bounswe2025group2/tree/main/backend/genfit_django/api/tests)
- UI/UX and End-to-end (E2E) Tests: [End-to-end (E2E) tests](https://github.com/bounswe/bounswe2025group2/tree/main/Web_Frontend/genfit_frontend/e2e)
- Component Tests: 
[#1](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/settings/__tests__/SettingsPage.test.tsx),
[#2](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/profile/__tests__/ProfilePage.test.tsx),
[#3](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/notifications/__tests__/NotificationPage.test.tsx),
[#4](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/home/__tests__/HomePage.test.tsx),
[#5](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/contact/__tests__/ContactPage.test.tsx),
[#6](https://github.com/bounswe/bounswe2025group2/tree/main/mobile_frontend/src/unit_tests), 
[#7](https://github.com/bounswe/bounswe2025group2/tree/main/mobile_frontend/src/Pages/__tests__)

#### Impact Analysis
- Coverage: The test suite provides comprehensive coverage of newly introduced and previously critical functionality, including backend API interactions, user-generated content workflows, profile and settings management, and core navigation flows across web and mobile applications.
- Bug Detection: 
  * Integration and E2E tests uncovered edge cases in API validation and request handling, preventing invalid data submissions and inconsistent backend states.
  * UI and interaction tests identified state synchronization and rendering issues in both web and mobile interfaces, which were resolved to ensure consistent user experience.
- Readiness: Successful execution of backend, web, and mobile test suites—combined with passing regression tests—demonstrates that the system is functionally stable and well-integrated.

## 5. Individual Contributions
#### Ahmet Burak Çiçek - Web
- Responsibilities: Contributed to both frontend and backend development, with a focus on implementing core features, writing and improving unit and UI/UX tests, and maintaining project structure and quality.
- Main Contributions: Implemented the backend reporting mechanism, enhanced frontend unit test coverage for key pages, contributed to UI fixes, and supported project documentation and maintenance tasks.
- Significant Issues (Top 3 per category):
  - Code-Related: 
    * [#650](https://github.com/bounswe/bounswe2025group2/issues/650): Enhanced the unit tests for the Web Profile Page to improve coverage, reliability, and correctness of the component’s core functionalities.
    * [#638](https://github.com/bounswe/bounswe2025group2/issues/638): Created and added unit tests for the web settings page to ensure components render correctly, handle user interactions, and that business logic works as expected
    * [#634](https://github.com/bounswe/bounswe2025group2/issues/634): The backend reporting functionality for the Chat and Forum pages was implemented, including APIs for submitting and storing reports linked to the relevant users and content.
  - Non-Code-Related:
    * [#703](https://github.com/bounswe/bounswe2025group2/issues/703): Created a template for Customer Milestone 3 and add it to the wiki page.
    * [#662](https://github.com/bounswe/bounswe2025group2/issues/662): Deleted the old branches from the previous milestone.
    * [#706](https://github.com/bounswe/bounswe2025group2/issues/706): Add MIT License to the project
- Pull Requests:
   * [#704](https://github.com/bounswe/bounswe2025group2/pull/704): Established a unified JUnit XML and HTML reporting environment for Vitest and Django
   * [#664](https://github.com/bounswe/bounswe2025group2/pull/664): Fixed the non-standard order of items in the left-hand navigation sidebar for the GenFit application.
   * [#661](https://github.com/bounswe/bounswe2025group2/pull/661): Implemented comprehensive unit tests for the SettingsPage component to ensure the reliability of user preference management
   * [#659](https://github.com/bounswe/bounswe2025group2/pull/659):  Implemented the backend part of the user reporting system that allows users to report inappropriate content across the platform
   * [#658](https://github.com/bounswe/bounswe2025group2/pull/658):  Improved the unit test coverage for the ProfilePage.tsx component. New tests have been added to ensure robust behavior in key UI interactions and data rendering scenarios, particularly around profile editing and goal display.
- Additional Information: Actively participated in all lab sessions, contributed to team discussions and decision-making, and worked on both frontend and backend implementations throughout the milestone.
#### Volkan Bora Seki - Mobile
- Responsibilities: Focused on mobile application development, specifically enhancing user interface design, improving chat functionality, ensuring cross-platform compatibility, and leading the preparation of the project demo.
- Main Contributions: Redesigned the mobile home page, implemented user mentions and glossary features in chat, ensured mobile-web chat compatibility, managed project documentation, and prepared the entire demo scenario.
- Significant Issues (Top 3 per category):
  - Code-Related: 
    * [#692](https://github.com/bounswe/bounswe2025group2/issues/692): Added deadline type indicators to the mobile home page to provide users with clearer task timelines.
    * [#690](https://github.com/bounswe/bounswe2025group2/issues/690): Implemented user mention functionality on mobile to enhance communication within the chat system.
    * [#681](https://github.com/bounswe/bounswe2025group2/issues/681): Integrated a dedicated chat button into the mobile interface for easier accessibility.
  - Non-Code-Related:
    * [#707](https://github.com/bounswe/bounswe2025group2/issues/707): Authored the comprehensive demo scenario for Customer Milestone 3 and took a leading role in the live presentation.
    * [#642](https://github.com/bounswe/bounswe2025group2/issues/642): Managed and updated meeting notes to ensure team alignment.
- Pull Requests:
   * [#698](https://github.com/bounswe/bounswe2025group2/pull/698): Implemented the "send glossary" feature for technical term sharing.
   * [#693](https://github.com/bounswe/bounswe2025group2/pull/693): Enhanced the home page by adding deadline type visibility.
   * [#691](https://github.com/bounswe/bounswe2025group2/pull/691): Added user mention capabilities for the mobile chat.
   * [#682](https://github.com/bounswe/bounswe2025group2/pull/682): Added a chat button directly to the user profile.
   * [#680](https://github.com/bounswe/bounswe2025group2/pull/680): Delivered a comprehensive redesign of the Mobile Home Page.
   * [#676](https://github.com/bounswe/bounswe2025group2/pull/676): Updated and optimized the ChatDetail.tsx component.
- Additional Information: Actively participated in mobile development, played a crucial role in the milestone presentation by writing and executing the demo scenario, and ensured seamless feature integration.

## 6. Final Software Release & Setup
- Release Tag: customer-milestone-3_cmpe451-fall2025
- Live Deployment: [URL]
- README Instructions: [Link to README.md]
- Docker Setup: [Link to docker-compose.yml]
- Mobile APK: [Link to release asset]
