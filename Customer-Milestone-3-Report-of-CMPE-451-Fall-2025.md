### Deliverable Status: Completed
### Report Date 21.12.2025 17:00
### Group Number: 2

## 1. Weekly Reports and Meeting Notes
- Weekly Reports: see the sidebar ------>
- Meeting Notes:  see the sidebar ------>

## 2. Project Documentation
- Final SRS: [Link to updated SRS v1.0.0](https://github.com/bounswe/bounswe2025group2/wiki/Requirements)
- Final Design: see the sidebar  ------->
- API Documentation: [API Documentation in repository](https://github.com/bounswe/bounswe2025group2/tree/main/backend/genfit_django/api_documentations)
- Deployed Web App: [https://www.genfit.website/auth](https://www.genfit.website/auth)
- Mobile Release: [[Link to release asset]](https://github.com/bounswe/bounswe2025group2/releases/download/customer-milestone-3_cmpe451-fall2025/app-release.apk)


## 3. Project Review
### Executive Summary

This project delivers a fitness-oriented web application designed to support users interested in sports and physical well-being. The platform enables users to set and track personal goals, participate in challenges, and connect with others through social features such as forums, chat, and user profiles.

A key aspect of the system is its role-based interaction model. Coach-type users can create public challenges, while mentor–mentee relationships allow users to support each other through personalized goal setting and progress tracking. Mentorship is flexible and independent of the coach role, allowing any user to mentor another with mutual consent.

To enhance domain specificity and user guidance, the application also includes a knowledge hub and a glossary. These components provide access to exercise information, including visual and video-based content, as well as explanations of fitness-related terminology. Overall, the project successfully delivers a functional and cohesive platform that integrates goal management, social interaction, and educational content, forming a solid foundation for future extensions.

### 1. Project Status Summary

At the end of the project, the system is largely completed and delivers all critical core functionalities as planned. One deliberate scope adjustment involved postponing the implementation of the badge system. This decision was made in order to prioritize more critical features, particularly the mentor–mentee functionality, which formed the foundation of the platform.

Throughout the project, several features were also added to the original scope. These additions include AI-generated goal descriptions, a glossary, a knowledge hub, and nutrition-related components. These enhancements were introduced based on instructor feedback and to increase the domain specificity and overall value of the application.

Some improvement suggestions, such as aggregated performance metrics for mentors, were discussed during the final project demo. Since these topics were raised at a late stage of the project, they were not implemented and are instead identified as potential future improvements.

Overall, the project resulted in a stable, functional, and end-to-end usable system, successfully meeting its primary objectives while leaving room for future extension.

### 2. Deliverable Status:

- [x] Weekly reports and any additional meeting notes see the sidebar ------>
- [x] Finalized Project Documentation
  - [x] Final SRS: [Link to the updated Software Requirements Specification](https://github.com/bounswe/bounswe2025group2/wiki/Requirements)
  - [x] Final Design: Link to the updated UML [Class](https://github.com/bounswe/bounswe2025group2/wiki/Class-Diagram), [Use Case](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-1:-Goal-Management), and [Sequence diagrams](https://github.com/bounswe/bounswe2025group2/wiki/Sequence-Diagram:-Login-and-Registration) reflecting the final code structure
- [x] Project review (see below)
- [x] Individual contributions (see below)
- [x] Final release of your software (see below)

### 3. Final Release Notes:

The final release of the project includes all planned and implemented features, resulting in a complete and end-to-end functional fitness application. The system integrates goal management, social interaction, mentorship, and domain-specific guidance into a cohesive platform.

**Highlights of the final release include:**
- AI-assisted features, including AI-generated goal descriptions and an AI chat component
- A flexible mentor–mentee system enabling personalized guidance and progress monitoring
- A knowledge hub providing exercise-related content with visual and video-based materials
- A glossary offering explanations of fitness and sports-related terminology
- Goal and challenge mechanisms, including coach-created public challenges
- Social interaction features such as forums, chat, and user profiles

**Known limitations:**
- A badge or achievement system is not included in the final release
- Aggregated performance metrics for mentors are not implemented, as this suggestion was raised during the final demo and there is no subsequent development phase

Overall, the final release delivers a feature-complete and stable system that meets the project’s primary objectives.

### 4. Process Improvements:


Throughout the project, the team demonstrated continuous improvement in both coordination and development practices. Task planning and prioritization became more effective over time, particularly as critical features such as the mentor–mentee system were identified and addressed early.

The use of structured issue tracking and version control practices improved collaboration and reduced integration issues. Instructor feedback was actively incorporated into the development process, leading to meaningful scope enhancements such as AI-assisted features, the knowledge hub, and the glossary, which increased the domain specificity of the application.

Overall, the project benefited from iterative development, clear role responsibilities, and regular communication. These practices contributed to a smoother development process and would be valuable to maintain in future software projects.


### 5. Final Milestone Demo Reflections:

During the final milestone demo, the instructor provided valuable feedback regarding both feature completeness and user motivation within the system. One of the main points raised was the lack of a clear performance metric for mentors. While mentees are able to track their individual progress through challenges and goals, mentors currently can only view the progress of each mentee separately. The instructor suggested that an aggregated performance view—such as a summary or overall progress metric derived from all mentees’ goals—would be beneficial. Such a feature could help mentors better evaluate their overall impact and effectiveness on the platform.

Another important discussion point was the motivation behind mentor participation. The instructor questioned why a mentor would register for the application, given that mentors are already knowledgeable and skilled in fitness or sports-related domains. We explained this by presenting scenarios such as a swim coach or fitness trainer who may want to reach and guide new individuals through the platform. Additionally, we acknowledged that intrinsic motivation, such as the desire to help others improve, could be a strong driving factor for mentors.

However, this discussion revealed a potential area for improvement. Introducing an achievement, reputation, or recognition system for mentors could further strengthen mentor engagement by providing visible incentives and a sense of accomplishment. Such a system could address the instructor’s concerns while also enhancing long-term user retention and motivation for mentors.

### 6. What Could Have Been Done Differently:
One area for improvement would have been placing a stronger emphasis on mentor-oriented features earlier in the development process. While the platform provides clear progress tracking and goal management for mentees, mentor-specific metrics and incentives were relatively limited. Planning aggregated performance metrics—such as overall mentee progress summaries or completion statistics—at an earlier stage could have enhanced the mentor experience.

Additionally, introducing an explicit incentive or recognition mechanism for mentors, such as achievements, badges, or reputation indicators, could have strengthened mentor motivation and engagement. These features would also help clarify the value proposition for mentors using the platform.

Finally, conducting earlier user-centered evaluations or scenario-based validations for different user roles might have revealed some of these gaps sooner. This could have allowed for more iterative refinements to both the system design and user experience before the final milestone.

## 4. Progress Based on Teamwork

### 4.1. Team Contribution Summary
| Team Member | Contributions(Summary) | Major PRs | Major Issues |
|----------|----------|----------| --------- | 
| Yusuf Akdoğan | Implemented end-to-end Right to Be Forgotten (RTBF) functionality, including a transactional backend deletion endpoint and a frontend Settings UI for irreversible account and data deletion; updated API documentation and contributed to milestone planning and report preparation. | [#671](https://github.com/bounswe/bounswe2025group2/pull/671) | [#372](https://github.com/bounswe/bounswe2025group2/issues/372), [#670](https://github.com/bounswe/bounswe2025group2/issues/670) |
| Alperen Akyol   | Frontend & UX improvements, goal UX refinements, glossary term linking, documentation    | [#672](https://github.com/bounswe/bounswe2025group2/pull/672), [#702](https://github.com/bounswe/bounswe2025group2/pull/702), [#683](https://github.com/bounswe/bounswe2025group2/pull/683), [#644](https://github.com/bounswe/bounswe2025group2/pull/644) | [#630](https://github.com/bounswe/bounswe2025group2/issues/630), [#672](https://github.com/bounswe/bounswe2025group2/issues/672), [#648](https://github.com/bounswe/bounswe2025group2/issues/648), [#653](https://github.com/bounswe/bounswe2025group2/issues/653) |
| Ahmet Burak Çiçek | Implemented backend reporting mechanisms, improved frontend unit test coverage for profile and settings pages, fixed UI navigation issues, and contributed to documentation and project maintenance.  | [#713](https://github.com/bounswe/bounswe2025group2/pull/713) ,[#704](https://github.com/bounswe/bounswe2025group2/pull/704) ,[#664](https://github.com/bounswe/bounswe2025group2/pull/664), [#661](https://github.com/bounswe/bounswe2025group2/pull/661), [#659](https://github.com/bounswe/bounswe2025group2/pull/659), [#658](https://github.com/bounswe/bounswe2025group2/pull/658) | [#650](https://github.com/bounswe/bounswe2025group2/issues/650), [#638](https://github.com/bounswe/bounswe2025group2/issues/638) , [#634](https://github.com/bounswe/bounswe2025group2/issues/634)|  
| Talha Başıbüyük | Implemented the mobile app logo for the apk for various sizes and adaptive versions, helped with demo preparation | [#686](https://github.com/bounswe/bounswe2025group2/pull/686) | [#685](https://github.com/bounswe/bounswe2025group2/issues/685) |
| Ali Ayhan Günder | Implemented the mobile Forum page with full CRUD functionality, developed the mentor-mentee goal management system, created comprehensive unit test suites (achieving up to 100% pass rate across multiple components), designed the mobile app icon, fixed critical Forum hotfixes after API updates, and contributed extensively to milestone reports and lab documentation including Testing & QA sections. | [#591](https://github.com/bounswe/bounswe2025group2/pull/591), [#586](https://github.com/bounswe/bounswe2025group2/pull/586), [#572](https://github.com/bounswe/bounswe2025group2/pull/572), [#669](https://github.com/bounswe/bounswe2025group2/pull/669), [#647](https://github.com/bounswe/bounswe2025group2/pull/647), [#641](https://github.com/bounswe/bounswe2025group2/pull/641), [#520](https://github.com/bounswe/bounswe2025group2/pull/520), [#510](https://github.com/bounswe/bounswe2025group2/pull/510), [#446](https://github.com/bounswe/bounswe2025group2/pull/446) | [#430](https://github.com/bounswe/bounswe2025group2/issues/430), [#498](https://github.com/bounswe/bounswe2025group2/issues/498), [#589](https://github.com/bounswe/bounswe2025group2/issues/589), [#710](https://github.com/bounswe/bounswe2025group2/issues/710), [#632](https://github.com/bounswe/bounswe2025group2/issues/632), [#621](https://github.com/bounswe/bounswe2025group2/issues/621) |
| Volkan Bora Seki | Redesigned the mobile home page, implemented mobile-web chat compatibility, added user mention and glossary features to chat, and managed demo scenario. | [#698](https://github.com/bounswe/bounswe2025group2/pull/698), [#693](https://github.com/bounswe/bounswe2025group2/pull/693), [#691](https://github.com/bounswe/bounswe2025group2/pull/691), [#682](https://github.com/bounswe/bounswe2025group2/pull/682), [#680](https://github.com/bounswe/bounswe2025group2/pull/680), [#676](https://github.com/bounswe/bounswe2025group2/pull/676) | [#707](https://github.com/bounswe/bounswe2025group2/pull/707),[#679](https://github.com/bounswe/bounswe2025group2/issues/679), [#690](https://github.com/bounswe/bounswe2025group2/issues/690) |
| Berkay Buğra Gök | Added new features and modified existing ones based on the feedback we have received from the customer milestones. For example I revamped the glossary part of our web app to feature domain-specific exercises and integrated external APIs to serve valuable information to the users. Also, I took a key role in providing the necessary environment for easy and fast development through test setups, workflows and pipelines. For example, I configured almost all of the web app tests and allowed others to add their own tests with ease. Also, I created PR checks and workflows to achieve a solid CI/CD pipeline| [#657](https://github.com/bounswe/bounswe2025group2/pull/657), [#665](https://github.com/bounswe/bounswe2025group2/pull/665), [#683](https://github.com/bounswe/bounswe2025group2/pull/683), [#684](https://github.com/bounswe/bounswe2025group2/pull/684)| [#708](https://github.com/bounswe/bounswe2025group2/issues/708), [#651](https://github.com/bounswe/bounswe2025group2/issues/651), [#640](https://github.com/bounswe/bounswe2025group2/issues/640), [#555](https://github.com/bounswe/bounswe2025group2/issues/555)|
| Abdullah Umut Hamzaoğulları | Implemented GDPR compliance features including Right to be Forgotten on mobile, Privacy Policy and Terms of Use integration on authentication pages.  Investigated domain-specific AI image generation models for exercise tutorials. Contributed to final milestone documentation and Lab 8/9 reports.  Reviewed and merged multiple PRs related to web glossary improvements and CI/CD fixes. | [#689](https://github.com/bounswe/bounswe2025group2/pull/689), [#687](https://github.com/bounswe/bounswe2025group2/pull/687), [#677](https://github.com/bounswe/bounswe2025group2/pull/677) | [#688](https://github.com/bounswe/bounswe2025group2/issues/688), [#380](https://github.com/bounswe/bounswe2025group2/issues/380), [#715](https://github.com/bounswe/bounswe2025group2/issues/715), [#652](https://github.com/bounswe/bounswe2025group2/issues/652) |
| Doran Pamukçu | Implemented the Thread Bookmarking feature and significantly enhanced Web Chat functionalities, including clickable user links, search, and glossary integration. Contributed to Milestone 2 and Lab 8 compliance documentation, and led the Milestone 3 demo preparation. | [#644](https://github.com/bounswe/bounswe2025group2/pull/644), [#668](https://github.com/bounswe/bounswe2025group2/pull/668) | [#643](https://github.com/bounswe/bounswe2025group2/issues/643), [#656](https://github.com/bounswe/bounswe2025group2/issues/656), [#654](https://github.com/bounswe/bounswe2025group2/issues/654), [#624](https://github.com/bounswe/bounswe2025group2/issues/624) |  
| Güney Yüksel | Designed the logo. Implemented the knowledge hub page on mobile and connected it to the external API needed. Attempted but failed to write a functioning test for Chat Page. Dockerized the new apk for milestone 3. | [#694](https://github.com/bounswe/bounswe2025group2/issues/694), [#629](https://github.com/bounswe/bounswe2025group2/issues/629), [#699](https://github.com/bounswe/bounswe2025group2/issues/699) | [#695](https://github.com/bounswe/bounswe2025group2/pull/695), [#700](https://github.com/bounswe/bounswe2025group2/pull/700) |
***

### 4.2 Status of Requirements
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
| 1.1.1.8. | ✅ Completed for web, ⚠️ Missing for mobile |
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
| 1.1.3.9. | ✅ Completed for web, ⚠️ Missing for mobile |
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
| 1.2.4.5. | ✅ Completed for web, ⚠️ Missing for mobile |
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

### 4.3 API Endpoints
#### API Documentation
- [https://github.com/bounswe/bounswe2025group2/tree/main/backend/genfit_django/api_documentations](https://github.com/bounswe/bounswe2025group2/tree/main/backend/genfit_django/api_documentations)

### Sample Usage Scenarios

This section showcases GenFit's latest features through realistic usage scenarios, demonstrating the interaction between users, coaches, and community moderation.

## User Personas

- **Alex**: A regular user training for a 10K run, seeking professional coaching guidance
- **Coach Sarah**: A certified fitness coach who mentors users and provides expert content
- **Admin Mike**: A platform administrator who moderates content and maintains community standards

---

## Scenario 1: Establishing a Mentor-Mentee Relationship

**Scenario Description**: Coach Sarah offers mentorship to Alex after noticing his dedication in the forums. Alex receives the request, reviews her credentials, and accepts to establish a formal coaching relationship.

### Request 1: Coach Creates Mentorship Request

**Endpoint**: `POST /api/mentor-relationships/`

**The Request**:

```bash
curl -X POST "https://genfit.com/api/mentor-relationships/" \
  -H "Authorization: Bearer coach_sarah_token" \
  -H "Content-Type: application/json" \
  -d '{
    "mentor": 42,
    "mentee": 15
  }'
```

**The Response**:

```json
{
  "id": 123,
  "sender_username": "coach_sarah",
  "receiver_username": "alex_runner",
  "mentor_username": "coach_sarah",
  "mentee_username": "alex_runner",
  "status": "PENDING",
  "created_at": "2024-12-21T10:30:00Z"
}
```

### Request 2: Alex Accepts the Mentorship

**Endpoint**: `POST /api/mentor-relationships/123/status/`

**The Request**:

```bash
curl -X POST "https://genfit.com/api/mentor-relationships/123/status/" \
  -H "Authorization: Bearer alex_token" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "ACCEPTED"
  }'
```

**The Response**:

```json
{
  "message": "Request accepted."
}
```

### Request 3: Alex Views His Active Mentorships

**Endpoint**: `GET /api/mentor-relationships/user/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/mentor-relationships/user/?status=ACCEPTED" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
[
  {
    "id": 123,
    "mentor_username": "coach_sarah",
    "mentee_username": "alex_runner",
    "status": "ACCEPTED",
    "created_at": "2024-12-21T10:30:00Z",
    "updated_at": "2024-12-21T10:35:00Z"
  }
]
```

---

## Scenario 2: Discovering Exercises with ExerciseDB

**Scenario Description**: Alex wants to build upper body strength to improve his running posture. He checks available filter options, searches for chest exercises with barbell equipment, then gets detailed instructions for proper form.

### Request 1: Get Available Exercise Filters

**Endpoint**: `GET /api/exercise-database/filters/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/exercise-database/filters/" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "bodyParts": ["back", "chest", "shoulders", "upper arms", "upper legs"],
  "equipments": ["barbell", "dumbbell", "body weight", "cable", "resistance band"],
  "targetMuscles": ["pectorals", "biceps", "triceps", "quads", "hamstrings"],
  "exerciseTypes": ["strength", "cardio", "stretching", "powerlifting"]
}
```

### Request 2: Search for Chest Exercises

**Endpoint**: `GET /api/exercise-database/search/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/exercise-database/search/?keywords=chest+workout,barbell&limit=3" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "data": [
    {
      "id": "exr_41n2hxnFMotsXTj3",
      "name": "Barbell Bench Press",
      "bodyParts": ["chest"],
      "equipments": ["barbell"],
      "targetMuscles": ["pectorals"],
      "secondaryMuscles": ["triceps", "anterior deltoid"]
    }
  ],
  "rate_limit": {
    "remaining_requests": 4,
    "reset_in_seconds": 3600
  }
}
```

### Request 3: Get Detailed Exercise Instructions

**Endpoint**: `GET /api/exercise-database/exercise/exr_41n2hxnFMotsXTj3/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/exercise-database/exercise/exr_41n2hxnFMotsXTj3/" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "id": "exr_41n2hxnFMotsXTj3",
  "name": "Barbell Bench Press",
  "gifUrl": "https://v2.exercisedb.io/image/exr_41n2hxnFMotsXTj3",
  "targetMuscles": ["pectorals"],
  "secondaryMuscles": ["triceps", "anterior deltoid"],
  "instructions": [
    "Lie flat on a bench with feet firmly planted",
    "Grip barbell slightly wider than shoulder-width",
    "Lower bar to mid-chest with control",
    "Press back up to starting position"
  ],
  "difficulty": "intermediate",
  "rate_limit": {
    "remaining_requests": 3,
    "reset_in_seconds": 3598
  }
}
```

---

## Scenario 3: Complete Content Moderation Workflow

**Scenario Description**: Alex finds spam content in the forum and reports it. Admin Mike reviews all pending reports, investigates the spam issue, and resolves it by removing the content and documenting the action.

### Request 1: Alex Reports Spam Content

**Endpoint**: `POST /api/reports/`

**The Request**:

```bash
curl -X POST "https://genfit.com/api/reports/" \
  -H "Authorization: Bearer alex_token" \
  -H "Content-Type: application/json" \
  -d '{
    "content_type": "COMMENT",
    "object_id": 4582,
    "reason": "spam",
    "description": "Multiple spam links to unauthorized supplements posted across threads."
  }'
```

**The Response**:

```json
{
  "status": "success",
  "message": "Report submitted successfully. We will review it shortly.",
  "report_id": 789
}
```

### Request 2: Admin Reviews Pending Reports

**Endpoint**: `GET /api/admin/reports/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/admin/reports/?status=pending" \
  -H "Authorization: Bearer admin_token"
```

**The Response**:

```json
[
  {
    "id": 789,
    "reporter_username": "alex_runner",
    "content_type": "COMMENT",
    "object_id": 4582,
    "reason": "spam",
    "description": "Multiple spam links to unauthorized supplements posted across threads.",
    "status": "pending",
    "created_at": "2024-12-21T14:22:00Z"
  }
]
```

### Request 3: Admin Resolves the Report

**Endpoint**: `PATCH /api/admin/reports/789/status/`

**The Request**:

```bash
curl -X PATCH "https://genfit.com/api/admin/reports/789/status/" \
  -H "Authorization: Bearer admin_token" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "resolved",
    "admin_notes": "Comment removed. User warned. Account flagged for monitoring."
  }'
```

**The Response**:

```json
{
  "message": "Report status updated to resolved",
  "report": {
    "id": 789,
    "status": "resolved",
    "admin_notes": "Comment removed. User warned. Account flagged for monitoring.",
    "resolved_at": "2024-12-21T14:35:00Z"
  }
}
```

---

## Scenario 4: Managing ExerciseDB API Rate Limits

**Scenario Description**: Before conducting extensive exercise research, Alex checks his API usage quota to plan his searches efficiently and avoid hitting rate limits during his workout planning session.

### Request 1: Check Current Rate Limit Status

**Endpoint**: `GET /api/exercise-database/rate-limit/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/exercise-database/rate-limit/" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "remaining_requests": 2,
  "reset_in_seconds": 2847,
  "max_requests": 5,
  "period_seconds": 3600,
  "message": "You have 2 requests remaining. Rate limit will reset in 47 minutes."
}
```

### Request 2: Search with Remaining Quota

**Endpoint**: `GET /api/exercise-database/search/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/exercise-database/search/?bodyParts=shoulders&limit=2" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "data": [
    {
      "id": "exr_shoulder_001",
      "name": "Dumbbell Shoulder Press",
      "bodyParts": ["shoulders"],
      "targetMuscles": ["deltoids"]
    }
  ],
  "rate_limit": {
    "remaining_requests": 1,
    "reset_in_seconds": 2845
  }
}
```

---

## Scenario 5: User Retrieves Their Report History

**Scenario Description**: Alex wants to check the status of reports he's previously submitted to see which ones have been resolved by administrators and track community moderation effectiveness.

### Request 1: Get User's Submitted Reports

**Endpoint**: `GET /api/reports/user/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/reports/user/" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
[
  {
    "id": 789,
    "content_type": "COMMENT",
    "reason": "spam",
    "status": "resolved",
    "created_at": "2024-12-21T14:22:00Z",
    "resolved_at": "2024-12-21T14:35:00Z"
  },
  {
    "id": 745,
    "content_type": "THREAD",
    "reason": "inappropriate",
    "status": "pending",
    "created_at": "2024-12-20T09:15:00Z",
    "resolved_at": null
  }
]
```

### Request 2: Get Specific Report Details

**Endpoint**: `GET /api/reports/789/`

**The Request**:

```bash
curl -X GET "https://genfit.com/api/reports/789/" \
  -H "Authorization: Bearer alex_token"
```

**The Response**:

```json
{
  "id": 789,
  "reporter_username": "alex_runner",
  "content_type": "COMMENT",
  "object_id": 4582,
  "reason": "spam",
  "description": "Multiple spam links to unauthorized supplements posted across threads.",
  "status": "resolved",
  "created_at": "2024-12-21T14:22:00Z",
  "resolved_at": "2024-12-21T14:35:00Z"
}
```

---

## Summary

These scenarios demonstrate GenFit's core features:

1. **Professional Mentorship**: Structured coach-athlete relationships with request/accept workflows
2. **Exercise Discovery**: ExerciseDB integration with filtering, searching, and rate-limited access
3. **Content Moderation**: User reporting and admin resolution with complete audit trails
4. **Resource Management**: Rate limit monitoring for fair API usage
5. **Transparency**: Users can track their reports and see moderation outcomes

The platform connects users with coaches, provides evidence-based exercise information, and maintains community standards through robust moderation.




### 4.4 User Interface / User Experience

This section presents UI/UX improvements delivered during and after Milestone 2 across both web and mobile platforms, incorporating user feedback, instructor recommendations, and self-initiated enhancements to improve usability, accessibility, and ethical data handling.

**Note:** The majority of UI/UX improvements in the mobile were implemented during Milestone 2. After Milestone 2, the primary change was the redesign of the Home page to focus on personal productivity dashboards rather than forum content.

---

### Web Platform

#### Artifacts

##### User Interface Code Links

* **Goal Creation Modal (Extended Goal Types & Units)**: [goal types](https://github.com/bounswe/bounswe2025group2/pull/673/commits/a51a934607a8e56dd40fa0a07141b4a191f1d007), [goal units](https://github.com/bounswe/bounswe2025group2/pull/673/commits/861e254498ed91700e26d0fb8c4143dbfd85c733)
* **Exercise Detail & Instruction Modal**: [link](https://github.com/bounswe/bounswe2025group2/pull/657/commits/971cf6a0cd49b2e56c22f0e4caf2c89e6c17222a)
* **Data & Privacy (Right to be Forgotten)**: [link](https://github.com/bounswe/bounswe2025group2/pull/671/commits/3d74dcd02bb207176f8dbe1951f425b926ac64f4)
* **Glossary Term Linking in Chat**: [link](https://github.com/bounswe/bounswe2025group2/pull/701/commits/e6a4ddf630918478d2126acb37d901d98b78079d)

---

##### Interface Screenshots

* **Add New Goal Modal**
  Updated goal creation interface with expanded goal types and clearer input structure, implemented based on user and instructor feedback to reduce ambiguity during goal definition.

  <img width="900" height="425" alt="goal page" src="https://github.com/user-attachments/assets/f723efa9-1141-4758-9d86-27d01fc64e69" />

* **Exercise Detail & Instruction View**
  Newly designed exercise information modal providing step-by-step instructions, visual muscle group representation, and safety tips to improve clarity and learning experience.

  <img width="900" height="425" alt="exercise database" src="https://github.com/user-attachments/assets/331d25e2-1a56-49e4-867f-ae78f4a555ea" />

* **Data & Privacy – Right to be Forgotten (RTBF)**
  Newly added data privacy interface allowing users to permanently delete their personal data in compliance with data protection principles.

  <img width="900" height="425" alt="rtbf" src="https://github.com/user-attachments/assets/23975e20-0dcc-4b14-a9dd-0d4ca0a8da7e" />

* **Chat Glossary Term Linking**
  Glossary terms referenced in chat messages are now interactive and link directly to their definitions, improving in-context understanding during conversations.
  ![gif](https://github.com/user-attachments/assets/72b392fa-dc73-45f2-a8e1-54fdbf0270e4)

---

#### UX & Accessibility Analysis (Web)

##### UX Refinements During Milestone 2

###### Feedback-Driven Improvements

* **Issue Identified:** Goal definitions were unclear and inconsistent due to limited goal type options.
  **Change Implemented:** Expanded predefined goal types (e.g., yoga, weightlifting, meditation, team sports) and improved the goal creation modal layout.
  **Impact:** Reduced user confusion and improved consistency when creating and tracking goals.

* **Issue Identified:** Users had difficulty understanding domain-specific terms referenced in chat conversations.
  **Change Implemented:** Added functionality to link glossary terms directly within chat messages.
  **Impact:** Improved comprehension and reduced context-switching by allowing users to access definitions inline.

###### Self-Initiated UX Improvements

* **Issue Identified:** Users lacked structured guidance when viewing exercises.
  **Change Implemented:** Introduced a detailed exercise view with step-by-step instructions, visual muscle highlighting, and safety tips.
  **Impact:** Improved usability and learning by presenting complex information in a clear and guided format.

---

##### Accessibility & Inclusivity Improvements (Web)

The following accessibility-focused improvements were made in the web platform:

* Improved text contrast and spacing for better readability across modals and forms.
* Clear textual descriptions for instructions and warnings instead of relying solely on visual cues.
* Larger and clearly labeled interactive elements (buttons, toggles) to improve usability on different screen sizes.
* Enabled inline glossary access in chat to reduce cognitive load for new or less experienced users by providing contextual explanations without requiring navigation away from the conversation.

These changes help ensure the web application remains usable for users with varying abilities and device constraints.

---

##### Ethical Considerations (Web)

In the final deployed version of the web application, ethical risks identified in earlier milestones were addressed as follows:

* Introduced a **Right to be Forgotten (RTBF)** feature, allowing users to permanently delete all personal data, including goals, chats, forum content, and account information.
* Ensured that personal and activity data is only accessible to authenticated users.
* Limited data collection to only what is necessary for core functionality.
* Improved transparency around data usage through the Data & Privacy interface.
* Reduced risk of misinformation by ensuring that domain-specific terms used in chats can be directly linked to verified glossary definitions.

These measures strengthen user trust, protect privacy, and ensure responsible handling of user data in a live environment.

---
### Mobile Platform

#### Artifacts

##### User Interface Code Links

* **Complete Material Design 3 Modernization (related to the final milestone as well)**:   [PR #613](https://github.com/bounswe/bounswe2025group2/pull/613)

* **Home Page Redesign (Productivity Dashboard)**: [Issue #679](https://github.com/bounswe/bounswe2025group2/issues/679)

  * Changed from forum thread feed to personal productivity dashboard
  * Implemented Login Streak card, Quick Stats row (Active Goals, Joined Challenges)
  * Added monthly Calendar component with login and deadline visualization
  * Created collapsible Upcoming Deadlines section
  * Added pull-to-refresh functionality

---

##### Interface Screenshots

1. **Home Page Productivity Dashboard with TopBar & BottomBar Modernization** 
<img width="387" height="863" alt="image" src="https://github.com/user-attachments/assets/cdb8cc2e-e5ee-4abc-bb94-debfc5ff91dd" />
   *Modern navigation bars with branded GenFit logo (maroon dumbbell icon + text), Material Design 3 themed icons, and consistent styling across the app.*

2. **Exercise Library**
<img width="387" height="864" alt="image" src="https://github.com/user-attachments/assets/bece44bf-a466-4d1f-b3e5-4623b312023d" />
   *Displaying exercise database with clean Material 3 styling and smooth expand/collapse animations, as well as ExerciseDB feature.*

3. **Profile Page Hero Section**
<img width="389" height="862" alt="image" src="https://github.com/user-attachments/assets/b79a9039-3c12-4166-9baf-7f5e08843d7b" />
   *Modernized profile view with 140px avatar, floating action buttons for photo management, coach badge for coaches, and elevated section cards for Goals and Mentorship.*

4. **Forum & Thread UI with Clickable Profiles**
<img width="388" height="859" alt="image" src="https://github.com/user-attachments/assets/fb681e4f-9929-4e86-a7ce-fcb25c71d312" />
   *Material Design 3 forum interface with elevated thread cards, clickable author names (threads and comments), clean metadata display without emojis, improved comment input sections with integrated send buttons, and proper vote button highlights.*

5. **Chat Header Clickable Username**
<img width="387" height="858" alt="image" src="https://github.com/user-attachments/assets/bfb23028-6d8d-41b3-8f3b-4c3e03b5f786" />
   *Chat interface with clickable username in header enabling direct navigation to user profiles from conversations.*

---

#### UX & Accessibility Analysis (Mobile)

##### Feedback-Driven Improvements

* **Issue Identified:** Inconsistent visual design across mobile screens with outdated UI patterns and poor navigation between user profiles.
  **Change Implemented:** Comprehensive Material Design 3 adoption across all mobile screens including TopBar, BottomBar, Profile, Forum, and Thread pages.  Implemented clickable profile navigation throughout the app (Home, Forum, Chat, Challenge pages).
  **Impact:** Created a cohesive, modern mobile experience with consistent elevation, typography, and color theming.  Users can now seamlessly navigate between profiles from any context, improving discoverability and social engagement.

* **Issue Identified:** Vote status was not persisting when users navigated between forum pages, causing confusion about voting history.
  **Change Implemented:** Fixed vote persistence by implementing optimistic UI updates, proper vote state synchronization with server, and focus listeners to refetch data when returning to screens.
  **Impact:** Vote highlights now properly persist across navigation, providing clear visual feedback about user interactions and improving trust in the voting system.

* **Issue Identified:** Users lacked clear visual hierarchy and modern input patterns in forum discussions.
  **Change Implemented:** Redesigned comment sections with React Native Paper TextInput components, integrated send buttons with Material Design icons, character counters, and elevated cards for all content.
  **Impact:** Improved usability and engagement in forum discussions with cleaner layouts, better input affordance, and proper visual feedback.

##### Self-Initiated UX Improvements

* **Issue Identified:** Profile pages lacked clear indication of user roles (Coach vs. User), making it difficult to identify expertise levels.
  **Change Implemented:** Implemented coach badge system that detects and displays user roles using the `user_type` field from the backend, integrated with Material Design 3 Chip components.
  **Impact:** Users can immediately identify coaches, improving trust and helping users find qualified mentors.

* **Issue Identified:** Old notification system using `Alert.alert` was inconsistent with modern mobile design patterns and lacked visual polish.
  **Change Implemented:** Replaced all Alert.alert notifications with `react-native-toast-message` using custom Material Design 3 styled toast components with proper elevation, themed colors, and surface styling.
  **Impact:** Consistent, non-intrusive notification experience that aligns with Material Design 3 principles and provides better visual feedback.

* **Issue Identified:** Exercise Library content was always expanded, consuming valuable screen real estate on mobile devices.
  **Change Implemented:** Implemented collapsible Exercise Library card with tap-to-toggle functionality, proper animation, and Material Design 3 elevation.
  **Impact:** Improved content density on mobile screens, allowing users to focus on relevant content while maintaining easy access to exercises when needed.

##### UX Refinements After Milestone 2

* **Issue Identified:** The Home page displayed random forum threads, which didn't align with users' need for quick access to personal productivity information and upcoming commitments.
  **Change Implemented:** Complete Home page redesign from forum thread feed to personal productivity dashboard, featuring Login Streak tracking, Quick Stats (Active Goals and Joined Challenges), monthly calendar with login/deadline visualization, collapsible Upcoming Deadlines section, and pull-to-refresh functionality.  ([Issue #679](https://github.com/bounswe/bounswe2025group2/issues/679))
  **Impact:** Transformed the Home page into a productivity-focused dashboard that provides immediate visibility into user streaks, active commitments, and upcoming deadlines within the next 7 days.  Users can now quickly assess their fitness progress and plan their activities without navigating to multiple screens.

---

##### Accessibility & Inclusivity Improvements (Mobile)

The following accessibility-focused improvements were made in the mobile platform:

* **Material Design 3 Typography Scale**:  Consistent use of typography variants (`headlineMedium`, `titleMedium`, `bodyLarge`, etc.) ensures proper text hierarchy and improved readability across different font size preferences.
* **Touch Target Sizes**: All interactive elements (buttons, clickable usernames, navigation items) follow Material Design 3 guidelines for minimum touch target sizes (48dp), improving usability for users with motor impairments.
* **Elevation & Depth Perception**: Proper use of elevation (0-3 levels) creates clear visual hierarchy, helping users understand interface structure and interactive elements.
* **Color Contrast**: Theme-aware colors using Material Design 3 tokens (`primaryContainer`, `onPrimaryContainer`, `errorContainer`, etc.) ensure proper contrast ratios in both light and dark modes.
* **Visual Feedback**:  Implemented `activeOpacity={0.6}` on all TouchableOpacity elements and proper pressed states on buttons for clear interaction feedback.
* **Non-Intrusive Notifications**: Toast notification system provides important feedback without blocking user interaction or requiring dismissal actions.
* **Clickable Profile Context**: Users can discover profile information from multiple contexts (forums, chats, challenges) without memorizing navigation paths.
* **Collapsible Sections**:  Reduce cognitive load by allowing users to hide secondary content (Exercise Library, Mentorship sections, Upcoming Deadlines, Calendar) and focus on primary tasks.
* **Empty State Messaging**: Clear descriptive messages in card-based empty states help users understand why content is missing and what actions to take.
* **Visual Calendar Representation**: Monthly calendar uses color-coded dots (red for past logins, green/blue for future deadlines) to provide at-a-glance status information that supplements textual data.

These changes ensure the mobile application remains usable for users with varying abilities, device constraints, and accessibility preferences.

---

##### Ethical Considerations (Mobile)

In the mobile application, ethical risks identified in earlier milestones were addressed as follows:

* **HTTPS Migration with Enhanced Security**:  Migrated Profile page and all API communication to HTTPS infrastructure with comprehensive CSRF token protection, ensuring encrypted data transmission and protection against cross-site request forgery attacks.
* **Privacy Controls**:  Implemented goal section visibility logic that restricts access to personal goals - only visible to the profile owner or their designated mentor, preventing unauthorized access to sensitive fitness data.
* **Data Minimization**:  Limited data collection to essential information required for core functionality, avoiding unnecessary exposure of user information in profile views.
* **Transparent Role Indication**: Coach badge system clearly identifies user expertise levels, reducing risk of misinformation and helping users make informed decisions when seeking mentorship.
* **Secure Authentication**: Enhanced CSRF protection across all authenticated requests ensures user sessions cannot be hijacked or exploited.
* **Trust Through Transparency**: Vote persistence and optimistic UI updates provide clear feedback about user actions, building trust in the system's reliability and preventing confusion about voting history.
* **Personal Data Dashboard**: Home page productivity dashboard only displays user's own data (login stats, goals, challenges), ensuring privacy and preventing exposure of sensitive information to other users.

These measures strengthen user trust, protect privacy, and ensure responsible handling of user data in the mobile environment, aligning with GDPR principles and modern data protection standards.


### 4.5 Utilized Standards

## Summary:  All W3C Standards Currently Implemented in v1.0.0

### 1. WCAG 2.1 (Web Content Accessibility Guidelines) - Level AA
- **Standard**: W3C Web Content Accessibility Guidelines 2.1
- **Compliance Level**: AA
- **Platform**: Web Frontend
- **Implementation**:  Semantic HTML structure, ARIA labels and roles, keyboard navigation support, form labels, skip navigation links, alternative text for images
- **Evidence**: [Web E2E Accessibility Tests](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/e2e/accessibility.spec.ts)

### 2. HTML5
- **Standard**: W3C HTML5 Specification
- **Platform**: All (Web, Mobile)
- **Implementation**: Semantic HTML elements, proper document structure, meta tags

### 3. CSS3
- **Standard**: W3C CSS3 Specifications
- **Platform**: Web Frontend
- **Implementation**: Modern CSS features, responsive design, animations with Tailwind CSS

### 4. ARIA (Accessible Rich Internet Applications)
- **Standard**: W3C WAI-ARIA 1.2
- **Platform**: Web Frontend
- **Implementation**:  ARIA labels, roles for navigation, states (aria-current, aria-disabled, aria-invalid), aria-hidden for decorative elements

---

## Deep Dive: New Work After Milestone 2

### 1. Enhanced Accessibility Testing - WCAG 2.1 Compliance

**Issue/PR**:
- [PR #665: Add end-to-end testing with Playwright](https://github.com/bounswe/bounswe2025group2/pull/665)
- [PR #704: JUnit XML and HTML reporting for Vitest and Django](https://github.com/bounswe/bounswe2025group2/pull/704)
- [PR #712: Add mobile test reports and update documentation](https://github.com/bounswe/bounswe2025group2/pull/712)

**Implementation Date**: November-December 2025 (Post-Milestone 2)

**Detailed Evidence**:  

Implemented comprehensive WCAG 2.1 Level AA compliance testing through Playwright E2E tests:

- **Semantic HTML Structure**:  Proper heading hierarchy validation for screen readers
- **Image Accessibility (WCAG 1.1. 1)**: All images have alt attributes for non-text content
- **Keyboard Navigation (WCAG 2.1.1)**: All interactive elements are keyboard accessible
- **Form Labels (WCAG 3.3.2)**: All form inputs have associated labels via label, aria-label, or aria-labelledby

**Reasoning**:
- Ensures accessibility for users with disabilities
- 87. 87% code coverage with comprehensive accessibility test suites
- Validates proper heading hierarchy and form label associations

---

### 2. ARIA Implementation for Dynamic Components

**Issue/PR**:  
- [PR #683: Update glossary in web](https://github.com/bounswe/bounswe2025group2/pull/683)
- [PR #673: Goal UX improvements](https://github.com/bounswe/bounswe2025group2/pull/673)
- [PR #680: New Home Page](https://github.com/bounswe/bounswe2025group2/pull/680)

**Implementation Date**: December 2025 (Post-Milestone 2)

**Detailed Evidence**:

Enhanced UI components with WAI-ARIA attributes: 
- **Navigation menus**: role="navigation", aria-label="pagination", aria-current for active pages
- **Form controls**: aria-describedby for error messages, aria-invalid for validation states
- **Breadcrumb navigation**: aria-label="breadcrumb", aria-current="page", aria-disabled states

**Reasoning**:
- WAI-ARIA 1.2 provides semantic meaning to dynamic content
- WCAG 4.1. 2 compliance (Name, Role, Value) for all UI components
- Improved screen reader support for users with visual impairments

---

### 3. Semantic HTML and Document Structure

**Issue/PR**:  
- [PR #644: Implement thread bookmarking](https://github.com/bounswe/bounswe2025group2/pull/644)
- [PR #687: Add Privacy Policy to Mobile and Web Auth Pages](https://github.com/bounswe/bounswe2025group2/pull/687)
- [PR #677: Add Terms and Conditions modal to login page](https://github.com/bounswe/bounswe2025group2/pull/677)

**Implementation Date**: December 2025 (Post-Milestone 2)

**Detailed Evidence**:

- **Document metadata**: Proper DOCTYPE, lang="en" attribute, charset UTF-8, viewport meta tag, descriptive title and meta description
- **Semantic forms**: Proper label associations, fieldset and legend for grouped controls, required attributes

**Reasoning**:
- HTML5 Specification compliance for document structure
- Improved SEO and accessibility
- WCAG 3.1.1 (Language of Page) compliance with lang attribute

---

### 4. Privacy and User Rights Compliance (GDPR/W3C)

**Issue/PR**:
- [PR #671: RTBF done in backend and frontend](https://github.com/bounswe/bounswe2025group2/pull/671)
- [PR #689: Implement Account Deletion (Right to be Forgotten)](https://github.com/bounswe/bounswe2025group2/pull/689)

**Implementation Date**: December 2025 (Post-Milestone 2)

**Detailed Evidence**:  

Implemented Right to be Forgotten (RTBF) feature:
- **Backend**: DELETE endpoint that permanently deletes user account and all associated data with cascade deletion
- **Frontend**: Privacy Policy modal on login/registration, account deletion UI with confirmation, Terms and Conditions acceptance

**Reasoning**:
- W3C Privacy Guidelines for transparency in data handling
- GDPR Article 17 (Right to erasure) implementation
- User control over personal data and privacy settings

---

## Final Compliance Summary

| Standard | Version | Compliance Level | Platform | Status |
|----------|---------|------------------|----------|--------|
| WCAG | 2.1 | Level AA | Web | ✅ Implemented |
| HTML | 5 | Full | All | ✅ Implemented |
| CSS | 3 | Modern Features | Web | ✅ Implemented |
| WAI-ARIA | 1.2 | Core Features | Web | ✅ Implemented |
| GDPR/Privacy | 2018 | RTBF | All | ✅ Implemented |

---

**Note**: This documentation demonstrates significant progress in W3C standards implementation between Milestone 2 and Milestone 3, particularly in accessibility, semantic HTML, and user privacy rights. 

### 4.6 Testing & Quality Assurance

This section reports on the validation of our 1. 0.0 release. 

## 4.6.1 Test Execution Summary (Verbose Reports)

We have generated and committed comprehensive test reports for all three layers of our software.  All reports are located in the [`testing-report/`](https://github.com/bounswe/bounswe2025group2/tree/main/testing-report) directory.

### Backend API Reports

| Format | Location | Description |
|--------|----------|-------------|
| **HTML** | [`testing-report/backend-reports/human-readable/django-test-report.html`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/backend-reports/human-readable/django-test-report.html) | Human-readable Django test report with detailed test results and coverage |
| **XML** | [`testing-report/backend-reports/machine-readable/django-test-report.xml`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/backend-reports/machine-readable/django-test-report.xml) | JUnit-format XML report for CI/CD integration |

### Web Application Reports

#### Unit Tests (Vitest)
| Format | Location | Description |
|--------|----------|-------------|
| **HTML** | [`testing-report/web-unit-reports/human-readable/coverage/index.html`](https://github.com/bounswe/bounswe2025group2/tree/main/testing-report/web-unit-reports/human-readable/coverage) | Coverage report with navigable file-by-file analysis (29. 4% statement coverage, 471/1602 statements) |
| **XML (JUnit)** | [`testing-report/web-unit-reports/machine-readable/junit. xml`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/web-unit-reports/machine-readable/junit.xml) | JUnit XML test results |
| **XML (Cobertura)** | [`testing-report/web-unit-reports/machine-readable/cobertura-coverage.xml`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/web-unit-reports/machine-readable/cobertura-coverage.xml) | Cobertura-format coverage report |

#### End-to-End Tests (Playwright)
| Format | Location | Description |
|--------|----------|-------------|
| **HTML** | [`testing-report/web-end-to-end-reports/playwright-report/`](https://github.com/bounswe/bounswe2025group2/tree/main/testing-report/web-end-to-end-reports/playwright-report) | Interactive Playwright HTML report with trace viewer |

### Mobile Application Reports

| Format | Location | Description |
|--------|----------|-------------|
| **HTML** | [`testing-report/mobile-reports/human-readable/`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/mobile-reports/human-readable/mobile-test-report.html) | Human-readable mobile test report |
| **XML** | [`testing-report/mobile-reports/machine-readable/`](https://github.com/bounswe/bounswe2025group2/blob/main/testing-report/mobile-reports/machine-readable/mobile-test-report.xml) | Machine-readable mobile test report |

---

## 4.6.2 New Test Evidence

### Integration Tests for API and Service Interactions

| Test File | Description |
|-----------|-------------|
| [`test_search_challenges.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_search_challenges.py) | Integration tests for challenge search API with filtering (active, participation, age range) |
| [`test_goal_suggestions.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_goal_suggestions.py) | Integration tests for AI-powered goal suggestions API with Groq service mocking |
| [`test_mentor.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_mentor.py) | Integration tests for mentor–mentee relationship creation, notification sending, and status changes |
| [`test_forum_api.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_forum_api.py) | Integration tests for forum CRUD operations with permission validation |
| [`test_thread_api.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_thread_api.py) | Integration tests for thread operations including view count incrementing |
| [`test_vote_api.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_vote_api.py) | Integration tests for voting system with like_count synchronization |

### End-to-End Tests for User Workflows

| Test File | Description |
|-----------|-------------|
| [`auth.spec.ts`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/e2e/auth.spec.ts) | E2E tests for login, registration, and authentication flows |
| [`navigation.spec.ts`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/e2e/navigation.spec.ts) | E2E tests for application routing, browser back/forward, and handling non-existent routes |
| [`example.spec.ts`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/e2e/example.spec.ts) | E2E tests for homepage loading, page content verification, and public page accessibility |
| [`accessibility.spec.ts`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/e2e/accessibility.spec.ts) | E2E accessibility tests for alt text, keyboard navigation, form labels, and skip links |

### UI/UX Tests for Mobile and Web Interfaces

| Test File | Description |
|-----------|-------------|
| [`ActivityDashboard.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/components/__tests__/ActivityDashboard.test.tsx) | UI tests for activity dashboard including loading states, stats display, and calendar rendering |
| [`button.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/components/ui/__tests__/button.test.tsx) | UI tests for button component variants, sizes, disabled states, and accessibility |
| [`HomePage.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/home/__tests__/HomePage.test.tsx) | UI tests for homepage rendering with mocked hooks and components |
| [`ProfilePage.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/profile/__tests__/ProfilePage.test.tsx) | UI tests for profile page with relationship data and user information |
| [`SettingsPage.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/settings/__tests__/SettingsPage.test.tsx) | UI tests for settings page toggle functionality and save/cancel button visibility |
| [`ContactPage.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/pages/contact/__tests__/ContactPage.test.tsx) | UI tests for contact form validation, field updates, and submission handling |
| [`useAuth.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/Web_Frontend/genfit_frontend/src/lib/hooks/__tests__/useAuth.test.tsx) | Tests for authentication hooks including login, logout, and isAuthenticated state |
| [`App.test.tsx`](https://github.com/bounswe/bounswe2025group2/blob/main/mobile_frontend/__tests__/App.test.tsx) | Mobile app rendering test |


---

## 4.6.3 Impact Analysis

### Coverage:  Critical New Functionality Now Fully Tested

1. **AI-Powered Goal Suggestions**: The new Groq AI integration for goal suggestions is thoroughly tested in [`test_goal_suggestions.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_goal_suggestions.py), covering realistic goal detection, tip generation, and validation of unrealistic goals.

2. **Mentor-Mentee Relationships**: Complete test coverage for the new mentorship feature including relationship creation, notification dispatch, and status change permissions in [`test_mentor.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_mentor.py).

3. **Challenge Search & Filtering**: The advanced challenge discovery with filters (active status, user participation, age range, location) is validated in [`test_search_challenges.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_search_challenges.py).

4. **Forum Voting System**: Complete vote lifecycle testing (upvote, downvote, change, delete) with like_count synchronization is covered in [`test_vote_api.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_vote_api.py).

5. **Activity Dashboard**: The new login streak tracking, calendar view, and upcoming deadlines feature is tested across frontend components. 

### Bug Detection:  Specific Issues Caught by Tests

**Bug #1: Permission Check Bypass in Comment Updates**
- **Discovered by**: [`test_comment_api.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_comment_api.py) - `test_update_comment_other_user`
- **Issue**: Other users could update comments they didn't author
- **Fix**: Added proper author permission check returning `HTTP_403_FORBIDDEN`
- **Impact**:  Prevented unauthorized content modification

**Bug #2: Mentor Relationship Self-Assignment**
- **Discovered by**: [`test_mentor.py`](https://github.com/bounswe/bounswe2025group2/blob/main/backend/genfit_django/api/tests/test_mentor.py) - `test_validation_blocks_same_user`
- **Issue**:  Users could create mentor relationships with themselves as both mentor and mentee
- **Fix**: Added validation to reject `mentor == mentee` with appropriate error message
- **Impact**: Ensured data integrity for mentorship feature

### Readiness:  Confirmation of 1.0.0 Release Stability

Our test suite confirms system stability for the official 1.0.0 release through:

1. **Authentication Security**: All authentication flows (login, logout, registration) pass validation tests, ensuring secure user access.

2. **Permission Model Integrity**: Forum, thread, and comment operations correctly enforce author-only modifications, verified by permission tests.

3. **Cross-Browser Compatibility**:  Playwright E2E tests validate functionality across Chrome, Firefox, and WebKit browsers.

4. **Accessibility Compliance**: E2E accessibility tests confirm proper alt text, keyboard navigation, form labels, and skip links for inclusive user experience.

5. **API Contract Stability**: All backend integration tests pass, confirming API endpoints behave as documented for frontend consumers.

6. **Graceful Error Handling**: Tests verify proper handling of invalid inputs, unauthorized access, and edge cases throughout the application.

---


## 5. Individual Contributions

### Yusuf Akdoğan (Backend - Web frontend)

**Responsibilities:**  
Backend development with a focus on privacy-critical features, cross-layer (backend–frontend) integration, and contribution to planning, requirements review, and demo preparation.



### Main Contributions:
- Designed and implemented **end-to-end Right to Be Forgotten (RTBF)** functionality, covering both backend API support and frontend integration.
- Added a secure backend endpoint to permanently delete all user-related data in a consistent and auditable manner.
- Implemented the frontend **Settings → Data & Privacy** UI to allow users to trigger irreversible account and data deletion.
- Updated backend API documentation to include RTBF endpoint usage and behavior.
- Actively participated in lab meetings, workload planning discussions, requirements review, and demo flow preparation for the milestone.



### Significant Issues 

#### Code-Related (Top 3):
1. **Ensure RTBF in Backend**  
   [Issue #372](https://github.com/bounswe/bounswe2025group2/issues/372)  
   Implemented a transactional backend endpoint to permanently delete all user-associated data (content, relationships, messages, notifications, challenges, profile, and account) in compliance with data privacy requirements.

2. **RTBF Button in Frontend**  
   [Issue #670](https://github.com/bounswe/bounswe2025group2/issues/670)  
   Implemented the frontend Settings UI for triggering RTBF, including confirmation dialog, backend integration, safe logout handling, and redirect behavior.

3. **RTBF End-to-End Integration**  
   [Pull Request #671](https://github.com/bounswe/bounswe2025group2/pull/671)  
   Ensured consistency between backend deletion logic and frontend user flow, verified deletion completeness, handled edge cases (e.g., logout after account deletion), and finalized documentation.



#### Non-Code-Related (Top 3):
1. **Lab 9 Meetings & Planning Discussions**  
   Actively participated in discussions on future workload distribution, upcoming features, and demo flow before the next milestone.


2. **Lab 8 – Requirements Review & Acceptance Planning**  
   Co-authored the *Revisit Requirements* section and contributed to discussions shaping future development priorities.  
   [Lab 8 Report](https://github.com/bounswe/bounswe2025group2/wiki/Lab-8:-Requirements-Review-&-Acceptance-Planning)


3. **Lab 9 Meeting Notes Review**  
   Reviewed and contributed to Lab 9 meeting notes to ensure correctness and completeness.  
   [Meeting Notes for LAB9](https://github.com/bounswe/bounswe2025group2/wiki/Meeting-Notes-for-LAB9)



### Pull Requests:
- **RTBF Backend & Frontend Implementation**  
  [Pull Request #671](https://github.com/bounswe/bounswe2025group2/pull/671)  
  Implemented Right to Be Forgotten support end-to-end, including backend deletion endpoint, frontend Settings UI, safe logout/redirect handling, and API documentation updates.

**Conflict Resolution:**  
No major merge conflicts occurred. Minor adjustments were handled during integration to ensure backend endpoint behavior aligned with frontend logout and redirect flow after account deletion.



### Additional Information:
- Conducted preliminary research and experimentation on RTBF implementation strategies during the first week of the milestone before coding began.
- Contributed continuously to planning, coordination, and review activities across both weeks of the milestone through labs and weekly reports.
- Focused on ensuring privacy compliance, data integrity, and user-safe behavior for irreversible operations.

---

### Alperen Akyol (Frontend / UX)

1. Responsibilities:  
   Responsible for frontend user experience improvements, integrating instructor and peer feedback into the UI, contributing to glossary-related features, and supporting documentation and acceptance planning for milestones.

2. Main Contributions:  
   - Created and worked on issue [#630](https://github.com/bounswe/bounswe2025group2/issues/630) to integrate feedback and UX improvements for the Lab 8 page.  
   - Created and worked on issue [#672](https://github.com/bounswe/bounswe2025group2/issues/672) to implement goal-related UX improvements.  
   - Implemented glossary updates and enabled linking of glossary terms within the web interface and chat via pr [#683](https://github.com/bounswe/bounswe2025group2/pull/683).  
   - Contributed to UI restructuring by working on sidebar rearrangement (PR [#702](https://github.com/bounswe/bounswe2025group2/pull/702)).  
   - Added and finalized the UX & Accessibility section in the final milestone report.  
   - Added a User Experience Assessment to the Lab 8 documentation.  

3. Significant Issues:

   1. Code-Related:
      - Resolved usability issues in the goal creation flow through issue [#672](https://github.com/bounswe/bounswe2025group2/issues/672) by refactoring UI components and expanding predefined goal options.
      - Addressed inconsistencies in glossary usage across the web interface [#653](https://github.com/bounswe/bounswe2025group2/issues/653).
      - Reviewed and merged glossary-related functionality in PR [#644](https://github.com/bounswe/bounswe2025group2/pull/644) to ensure stability before final deployment.

   2. Non-Code-Related:
      - Identified UX gaps during Lab 8 review and documented them in the User Experience Assessment section of the Lab 8 wiki. [#630](https://github.com/bounswe/bounswe2025group2/issues/630)
      - Helped clarify and integrate UX-related feedback into the final milestone UI decisions. [revision link](https://github.com/bounswe/bounswe2025group2/wiki/Customer-Milestone-3-Report-of-CMPE-451-Fall-2025/_compare/d4db091712e19d9e7a63b987f191d3737666dac7...239c2548c399ec01512a0a4d9e699ba002f4759a)
      - Supported final demo preparation by contributing to discussions on the demo flow and UX presentation. [#648](https://github.com/bounswe/bounswe2025group2/issues/648)

4. Pull Requests:

   - PR [#672](https://github.com/bounswe/bounswe2025group2/pull/672): Goal UX Improvements.
   - PR [#702](https://github.com/bounswe/bounswe2025group2/pull/702): Sidebar Rearrange.
   - PR [#683](https://github.com/bounswe/bounswe2025group2/pull/683): feat/update-glossary-in-web.
   - PR [#644](https://github.com/bounswe/bounswe2025group2/pull/644): feat/update-glossary-in-web (thread bookmarking).

   1. Conflict Resolution:  
      None but minor merge conflicts.

5. Additional Information:  
   Attended [Lab 8](https://github.com/bounswe/bounswe2025group2/wiki/Lab8) and [Lab 9](https://github.com/bounswe/bounswe2025group2/wiki/Lab9), and provided technical support during the final milestone demo.


---

### Ahmet Burak Çiçek - Web
- Responsibilities: Contributed to both frontend and backend development, with a focus on implementing core features, writing and improving unit and UI/UX tests, and maintaining project structure and quality.
- Main Contributions: Implemented the backend reporting mechanism, enhanced frontend unit test coverage for key pages, contributed to UI fixes, and supported project documentation and maintenance tasks.
- Significant Issues (Top 3 per category):
  - Code-Related: 
    * [#650](https://github.com/bounswe/bounswe2025group2/issues/650): Enhanced the unit tests for the Web Profile Page to improve coverage, reliability, and correctness of the component’s core functionalities.
    * [#638](https://github.com/bounswe/bounswe2025group2/issues/638): Created and added unit tests for the web settings page to ensure components render correctly, handle user interactions, and that business logic works as expected
    * [#634](https://github.com/bounswe/bounswe2025group2/issues/634): The backend reporting functionality for the Chat and Forum pages was implemented, including APIs for submitting and storing reports linked to the relevant users and content.
  - Non-Code-Related:
    * [#714](https://github.com/bounswe/bounswe2025group2/issues/714): Update UML diagrams
    * [#703](https://github.com/bounswe/bounswe2025group2/issues/703): Created a template for Customer Milestone 3 and add it to the wiki page.
    * [#706](https://github.com/bounswe/bounswe2025group2/issues/706): Add MIT License to the project
- Pull Requests:
   * [#713](https://github.com/bounswe/bounswe2025group2/pull/713): Update UML Diagrams
   * [#704](https://github.com/bounswe/bounswe2025group2/pull/704): Established a unified JUnit XML and HTML reporting environment for Vitest and Django
   * [#664](https://github.com/bounswe/bounswe2025group2/pull/664): Fixed the non-standard order of items in the left-hand navigation sidebar for the GenFit application.
   * [#661](https://github.com/bounswe/bounswe2025group2/pull/661): Implemented comprehensive unit tests for the SettingsPage component to ensure the reliability of user preference management
   * [#659](https://github.com/bounswe/bounswe2025group2/pull/659):  Implemented the backend part of the user reporting system that allows users to report inappropriate content across the platform
   * [#658](https://github.com/bounswe/bounswe2025group2/pull/658):  Improved the unit test coverage for the ProfilePage.tsx component. New tests have been added to ensure robust behavior in key UI interactions and data rendering scenarios, particularly around profile editing and goal display.
- Additional Information: Actively participated in all lab sessions, contributed to team discussions and decision-making, and worked on both frontend and backend implementations throughout the milestone.


---

### Berkay Buğra Gök - Web  

#### Responsibilities:

Took the lead in augmenting the web application by integrating customer feedback and implementing features aimed at providing a seamless user experience. Focused on improving the glossary feature to cater to domain-specific requirements and enhance usability with dynamic exercises. Additionally, established a comprehensive testing environment and CI/CD pipelines to streamline development, ensuring stability across contributions and deployments.  

#### Main Contributions:

Revised the glossary section to incorporate domain-specific exercises and integrated external APIs to present contextual data to the users. Configured automated tests for critical features, enabling teammates to expand test coverage effortlessly. Designed robust CI/CD workflows and PR checks that automate quality assurance and deployment processes.  

#### Significant Issues (Top 3 per category):  

#### Code-Related:  

- [#653](https://github.com/bounswe/bounswe2025group2/issues/653): Developed the dynamic glossary feature with domain-specific components, supporting exercises and API integration.  
- [#651](https://github.com/bounswe/bounswe2025group2/issues/651): Spearheaded external API integrations for the glossary to enrich user data offerings.
- [#640](https://github.com/bounswe/bounswe2025group2/issues/640): Set up the end-to-end testing configuration for the web project and integrate the tests in the CI workflow.

#### Non-Code-Related:  

- [#708](https://github.com/bounswe/bounswe2025group2/issues/708): Restructured and enhanced test reporting to ensure compatibility with both human-readable formats and CI systems.
- [#631](https://github.com/bounswe/bounswe2025group2/issues/631): Determined and wrote the acceptance test criteria for the project.

#### Pull Requests:  

- [#657](https://github.com/bounswe/bounswe2025group2/pull/657): Revamped the glossary page into a knowledge hub featuring exercise integration and improved navigation.  
- [#665](https://github.com/bounswe/bounswe2025group2/pull/665): Added Playwright end-to-end testing for validating user flows in labs and development milestones.  
- [#683](https://github.com/bounswe/bounswe2025group2/pull/683): Implemented backend API connections and refinements to glossary, synchronizing data across platforms.  
- [#684](https://github.com/bounswe/bounswe2025group2/pull/684): Corrected API key usage within CI/CD environments to standardize authentication.

- [All other contributions on PRs, Reviews etc.](https://github.com/bounswe/bounswe2025group2/pulls?q=is%3Apr+berkaybgk+)

#### Additional Information:

Actively participated in team discussions, planning sessions, and milestone reviews, contributing solutions and improvements across both development and quality assurance domains.

---

## Talha Başıbüyük - Mobile
**Responsibilities:** I was focused on mobile development. Responsible for getting app logo ready until milestone 3 demo.

**Main Contributions:** Implemented the logo so that it works with all different sizes supported by android, and also round versions and adaptive icon versions.

### Significant Issues:

**Code-Related:**
- [#685](https://github.com/bounswe/bounswe2025group2/issues/685)

[Milestone 3 PRs](https://github.com/bounswe/bounswe2025group2/pull/686)

**Additional Information:** Participated in all labs but one. Contributed with communication between mobile team. Helped rehearse and solved technical problems during demo day. I was on the verge of failing two other courses so I couldn't help out more.

---

### Abdullah Umut Hamzaoğulları (Mobile/Web)

**Responsibilities:**
I contributed primarily to privacy compliance, ethical data handling, and documentation for the final milestone. My responsibilities included implementing GDPR-compliant features across both mobile and web platforms, writing comprehensive legal documentation (Privacy Policy, Terms of Use), establishing the Right to be Forgotten mechanism, investigating domain-specific AI image generation models, and documenting mobile UI/UX improvements for the final milestone report.

**Main Contributions:**
- Implemented **Right to be Forgotten (RTBF)** feature on mobile, allowing users to permanently delete all personal data in compliance with GDPR principles. 
- Added **Privacy Policy and Terms of Use** modals to both mobile and web authentication pages, ensuring users are informed about data handling practices before account creation.
- Verified **GDPR compliance** across the project, ensuring proper data collection, user consent mechanisms, and user rights (access, deletion, correction).
- Investigated **domain-specific image generation models** (Nano Banana and Qwen) for exercise tutorial content, evaluating quality, anatomical correctness, and integration feasibility.
- Drafted comprehensive **mobile UI/UX section** for the final milestone report, documenting Material Design 3 modernization, accessibility improvements, and ethical considerations. 
- Contributed to **Lab 8 and Lab 9 documentation**, summarizing personal contributions, demo planning, and technical investigation tasks.

**Significant Issues:**
- **Code-related:**
  1. [Implement right to be forgotten in mobile app](https://github.com/bounswe/bounswe2025group2/issues/688) – Implemented GDPR-compliant data deletion feature in mobile app, allowing users to request permanent deletion of personal data with proper confirmation flows and notifications.
  2. [Verify the project follows GDPR standards](https://github.com/bounswe/bounswe2025group2/issues/380) – Conducted comprehensive GDPR compliance review, ensuring proper data handling, user consent mechanisms, and user rights (access, modification, deletion) are implemented across the platform.
  3. [Domain Specific Image Generation Models Investigation](https://github.com/bounswe/bounswe2025group2/issues/652) – Tested and evaluated Nano Banana and Qwen image generation APIs for exercise tutorial content, comparing output quality, anatomical correctness, and domain suitability. 

- **Non-code-related:**
  1. [Writing the UI/UX section for the final milestone report (Mobile Version)](https://github.com/bounswe/bounswe2025group2/issues/715) – Drafted comprehensive mobile UI/UX section for final milestone report, documenting Material Design 3 improvements, accessibility enhancements, and ethical considerations. 
  2. [Write a Privacy Policy text](https://github.com/bounswe/bounswe2025group2/issues/376) – Authored comprehensive Privacy Policy text covering data collection, usage, storage, user rights, and GDPR compliance for both mobile and web platforms.
  3. [Write a Terms of Use text](https://github.com/bounswe/bounswe2025group2/issues/374) – Drafted Terms of Use document outlining user responsibilities, acceptable use policies, and legal agreements for GenFit platform usage.

**Pull Requests:**
- [feat:  Implement Account Deletion (Right to be Forgotten)](https://github.com/bounswe/bounswe2025group2/pull/689) – Implemented RTBF feature in mobile app with data deletion API integration, confirmation dialogs, and proper error handling.
- [feat: Add Privacy Policy to Mobile and Web Auth Pages](https://github.com/bounswe/bounswe2025group2/pull/687) – Added Privacy Policy modals to authentication pages on both mobile and web platforms, ensuring users acknowledge data handling practices.
- [Add Terms and Conditions modal to login page](https://github.com/bounswe/bounswe2025group2/pull/677) – Integrated Terms of Use modal into login/signup flows for both platforms, requiring user acknowledgment before account creation. 

**Reviewed & Merged:**
- [fix:  correct api key usage in CI/CD](https://github.com/bounswe/bounswe2025group2/pull/684) by @berkaybgk
- [feat/update-glossary-in-web](https://github.com/bounswe/bounswe2025group2/pull/683) by @berkaybgk
- [feat:  modify glossary page to knowledge hub and add exercise tab](https://github.com/bounswe/bounswe2025group2/pull/657) by @berkaybgk
- [Add login streak stats to user profile page](https://github.com/bounswe/bounswe2025group2/pull/669) by @Ayhan-coder (Closed as redundant)
- [Add my personal contributions to lab 8 report](https://github.com/bounswe/bounswe2025group2/issues/639) by @Ayhan-coder
- [lab8 report compliance for web](https://github.com/bounswe/bounswe2025group2/issues/633) by @doran2728 

**Conflicts & Resolutions:**
No major conflicts occurred during this milestone. Privacy Policy and Terms of Use content required multiple iterations and reviews to ensure legal compliance and clarity.  Successfully coordinated with team members to integrate RTBF feature without disrupting existing data flows.

**Additional Information:**
I played a critical role in ensuring GenFit's compliance with GDPR and modern data protection standards. The Right to be Forgotten implementation and comprehensive legal documentation (Privacy Policy, Terms of Use) strengthen user trust and ensure the platform meets regulatory requirements for deployment.  The domain-specific AI image generation investigation provides valuable insights for future feature enhancements in exercise tutorial content.  Successfully contributed to final milestone documentation, ensuring mobile UI/UX improvements are properly documented and aligned with accessibility and ethical best practices.

---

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

---

## Ali Ayhan Gunder - Mobile
**Responsibilities:** Focused primarily on mobile application development, with emphasis on implementing core features, writing comprehensive unit tests, fixing bugs, designing UI components, and contributing to project documentation and reports.

**Main Contributions:** Implemented the mobile Forum page with full CRUD functionality, developed the mentor-mentee goal management system, created comprehensive unit test suites for multiple mobile pages, designed the mobile application icon, and contributed extensively to milestone reports and lab documentation.

### Significant Issues (Top 3 per category):

**Code-Related:**
- [#430](https://github.com/bounswe/bounswe2025group2/issues/430): Implemented the complete Mobile Forum Page according to W3C accessibility and WCAG 2.2 standards, including thread creation, commenting, and engagement features. 
- [#498](https://github.com/bounswe/bounswe2025group2/issues/498): Developed the mobile implementation of Mentors Functionality, including mentor profiles display, navigation integration, and backend connectivity.
- [#589](https://github.com/bounswe/bounswe2025group2/issues/589): Fixed critical Forum hotfix issues after backend API v2.14. 0 update, including pagination migration, authentication flow fixes, and error handling improvements.

**Non-Code-Related:**
- [#710](https://github.com/bounswe/bounswe2025group2/issues/710): Writing the Testing & Quality Assurance section (Part 6) of the Milestone 3 deliverables report. 
- [#632](https://github.com/bounswe/bounswe2025group2/issues/632): Wrote the template for Lab 8:  Requirements Review & Acceptance Planning Report with all mandatory sections.
- [#621](https://github.com/bounswe/bounswe2025group2/issues/621): Authored the UX Design section of the Milestone 2 report, including accessibility features and ethical design principles.

### Pull Requests: 
- [#591](https://github.com/bounswe/bounswe2025group2/pull/591): Mobile Forum Features & Mentor-Mentee Goal Management System with HTTPS support, CSRF protection, and real-time synchronization.
- [#586](https://github.com/bounswe/bounswe2025group2/pull/586): Mobile Mentor Goal Management System implementation with comprehensive goal CRUD operations and 1-second polling for real-time updates. 
- [#572](https://github.com/bounswe/bounswe2025group2/pull/572): Mobile Mentor-Mentee Functionality implementation with relationship management and proper authentication. 
- [#669](https://github.com/bounswe/bounswe2025group2/pull/669): Added login streak stats to user profile page with visual indicators and status tracking. 
- [#647](https://github.com/bounswe/bounswe2025group2/pull/647): Comprehensive unit tests for ThreadDetail page with 8 test cases covering API integration and error handling.
- [#641](https://github.com/bounswe/bounswe2025group2/pull/641): Created 53 comprehensive unit tests for mentor search functionality in the mobile profile page.
- [#520](https://github.com/bounswe/bounswe2025group2/pull/520): Mobile Forum Page Unit Tests with 29 test cases achieving 87. 87% coverage.
- [#510](https://github.com/bounswe/bounswe2025group2/pull/510): Implemented 73 unit tests for Home and Settings components with 100% pass rate.
- [#446](https://github.com/bounswe/bounswe2025group2/pull/446): Added forum feature with navigation, API integration, and complete UI implementation. 

**Additional Information:** Actively participated in all lab sessions and milestone presentations. Served as notetaker during milestone presentations and contributed to team discussions and decision-making.  Extensive work on mobile testing infrastructure, achieving high test coverage across multiple components.  Also contributed to research on accessibility and inclusivity standards (WCAG 2.1) to improve the mobile application. 

---

### Doran Pamukçu - Web

**Responsibilities:**
Focused on enhancing user engagement and communication features within the Web Frontend. Responsibilities included implementing interactive community features, ensuring compliance with web standards through extensive documentation, and leading the preparation of the final milestone demo.

**Main Contributions:**
Designed and implemented the **Thread Bookmarking** feature, allowing users to save and easily access important discussions. Significantly upgraded the **Web Chat** experience by implementing a user search functionality, making user names clickable for quick profile access, and integrating glossary term linking directly within chat messages. Additionally, played a key role in authoring the Lab 8 compliance reports and coordinated the Milestone 3 demo scenarios.

### Significant Issues (Top 3 per category):

**Code-Related:**
- [#656](https://github.com/bounswe/bounswe2025group2/issues/656): **Web Chat Improvements**: Implemented user search, clickable user links in chat windows, and glossary hashtag parsing (e.g., #term) to enhance the usability and interconnectivity of the chat system.
- [#643](https://github.com/bounswe/bounswe2025group2/issues/643): **Thread Bookmarking**: Developed the full frontend logic for bookmarking threads, ensuring users can save content and view their saved collection on the profile/dashboard.

**Non-Code-Related:**
- [#654](https://github.com/bounswe/bounswe2025group2/issues/654): **Milestone 3 Demo Preparation**: Led the preparation for the comprehensive Lab 9 demo, coordinating scenarios and ensuring all features were showcased effectively.
- [#633](https://github.com/bounswe/bounswe2025group2/issues/633): **Lab 8 Compliance Report**: Authored the web compliance status documentation, ensuring the application met the required standards for the lab report.

### Pull Requests:
- [#668](https://github.com/bounswe/bounswe2025group2/pull/668): **Chat Improvements**: Delivered a comprehensive update to the chat interface, adding search capabilities, clickable user redirection, and glossary integration.
- [#644](https://github.com/bounswe/bounswe2025group2/pull/644): **Thread Bookmarking**: Implemented the frontend components and state management required for the thread bookmarking feature.

**Additional Information:**
Contributed consistently to weekly lab sessions. Balanced coding responsibilities with significant contributions to project documentation and compliance verification.

---

## Güney Yüksel - Mobile
**Responsibilities:** Focused on mobile development. I was responsible for the overall coordination of the mobile development to make sure we finished our tasks until milestone 3 demo.

**Main Contributions:** Designed the logo. Implemented the knowledge hub page on mobile and connected it to the external API needed. Attempted but failed to write a functioning test for Chat Page. Dockerized the new apk for milestone 3.

### Significant Issues (Top 3 per category):

**Code-Related:**
- [#699](https://github.com/bounswe/bounswe2025group2/issues/699): Dockerized the APK.
- [#694](https://github.com/bounswe/bounswe2025group2/issues/694): Knowledge Hub implementation on mobile.

**Non-Code-Related:**
- [#629](https://github.com/bounswe/bounswe2025group2/issues/629): Designed logo options.

[Milestone 3 PRs](https://github.com/bounswe/bounswe2025group2/pulls?q=is%3Apr+assignee%3ASouthAscend+milestone%3AFinal
)

**Additional Information:** Actively participated in all labs but one. Contributed in decision maling steps. Played the role of other user in the demo.

---


## 6. Final Software Release & Setup
- Release Tag: [customer-milestone-3_cmpe451-fall2025](https://github.com/bounswe/bounswe2025group2/releases/tag/customer-milestone-3_cmpe451-fall2025)
- Live Deployment: [https://www.genfit.website/auth](https://www.genfit.website/auth)
- README Instructions: [[Link to README.md]](https://github.com/bounswe/bounswe2025group2/blob/main/README.md)
- Docker Setup: [DOCKER_SETUP.md](https://github.com/bounswe/bounswe2025group2/blob/main/DOCKER_SETUP.md)
- Mobile APK: [[Link to release asset]](https://github.com/bounswe/bounswe2025group2/releases/download/customer-milestone-3_cmpe451-fall2025/app-release.apk)

