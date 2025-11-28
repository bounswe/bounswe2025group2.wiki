# Weekly Report: 11-24-AbdullahUmutHamzaogullari

* **Name:** Abdullah Umut Hamzaogullari
* **Date of Report:** December 1, 2025
* **Reporting Period:** November 24, 2025 – December 1, 2025

---

## 1. Work Completed This Week

### Pull Requests / Mobile Implementation

#### Clickable Profiles & Navigation Enhancement
* **[PR #527](https://github.com/bounswe/bounswe2025group2/pull/527)** - Made thread authors' profile pictures and commenters' names clickable on mobile home page
  - Refactored `handleUsernamePress` to accept dynamic username arguments
  - Wrapped profile pictures and usernames in `TouchableOpacity` components
  - Added clickable comment author names with proper navigation
  - Ensured backward compatibility with existing Thread component props

#### Profile Page Migration & Testing
* **[PR #564](https://github.com/bounswe/bounswe2025group2/pull/564)** - Updated Profile page for HTTPS backend migration
  - Migrated from `http://164. 90.166.81:8000` to `https://www.genfit.website/api/`
  - Implemented enhanced CSRF protection with `Referer` header
  - Added payload filtering to exclude empty string fields before sending to backend
  - Enhanced error handling with detailed console logging and user-friendly messages
  - Fixed endpoint path consistency by removing leading slashes
  - Created comprehensive unit tests with Jest configuration
  - Documented testing setup in `TESTING_SETUP.md`
  - All 65 tests passing across 4 test suites

#### Forum & Thread UI Modernization
* **[PR #565](https://github.com/bounswe/bounswe2025group2/pull/565)** - Modernized Forum UI with Material Design 3
  - Completely redesigned forum experience with Material Design 3 components from React Native Paper
  - Made all author names clickable (thread creators and comment authors) with navigation to profiles
  - Replaced emoji icons with clean text-based metadata displays
  - Implemented elevated cards with proper Material Design 3 elevation
  - Redesigned comment input sections with integrated send buttons and character counters
  - Added custom Material Design 3 toast notifications
  - Fixed vote status persistence when navigating between pages with optimistic UI updates

#### Chat Navigation Enhancement
* **[PR #590](https://github.com/bounswe/bounswe2025group2/pull/590)** - Made chat header username clickable
  - Wrapped header username text in TouchableOpacity component
  - Added direct navigation to user profile from chat conversations
  - Implemented null safety checks for username availability
  - Maintained existing UI styling and layout

#### Profile Page Redesign & Coach Badge
* **[PR #601](https://github.com/bounswe/bounswe2025group2/pull/601)** - Profile Page UI (Re)Modernization & Coach Badge Feature
  - Implemented coach badge detection from `/api/users/` endpoint using `user_type` field
  - Modernized mentorship section with Material Design 3 Card components
  - Refactored relationship action buttons with proper icons and styling
  - Added card-based layouts for mentors, mentees, and pending requests
  - Updated goal section visibility logic (only visible to owner or their mentor)
  - Enhanced visual feedback with proper spacing, dividers, and chip components

#### Challenge Page Enhancements
* **[PR #603](https://github.com/bounswe/bounswe2025group2/pull/603)** - Made profiles clickable on Challenge page
  - Added coach username display in `ChallengeCard` component
  - Added coach username display in `ChallengeDetailContent` modal
  - Made coach and participant usernames clickable with navigation to profile pages
  - Updated Challenge type definition to include `coach_username` field
  - Implemented consistent styling using `TouchableOpacity`

#### Complete Mobile UI Modernization
* **[PR #613](https://github.com/bounswe/bounswe2025group2/pull/613)** - Mobile App UI Modernization with Material 3 Design System
  - Redesigned TopBar with branded logo (maroon icon + GenFit text)
  - Rebuilt BottomBar with custom Material Community Icons implementation
  - Complete Home page redesign with modern thread cards and sort filter
  - Implemented collapsible Exercise Library card with tap-to-toggle functionality
  - Modernized Profile page hero section with larger avatar and floating action buttons
  - Redesigned Mentorship section with full-width horizontal list cards
  - Updated Goals section styling and repositioned above Mentorship
  - Added elevation and rounded corners to all section cards
  - Replaced Alert. alert with react-native-toast-message notifications
  - Applied Material 3 theming with maroon (#800000) primary color throughout

### Pull Request Reviews

* Reviewed and merged **[PR #591](https://github.com/bounswe/bounswe2025group2/pull/591)** - Mobile forum fix by @Ayhan-coder
* Reviewed and merged **[PR #599](https://github.com/bounswe/bounswe2025group2/pull/599)** - Sending chats done by @volkanBora123

### Issues / Documentation / Lab Activities

#### Mobile MVP Features
* Implemented clickable profiles on Home Page (Posts/comments) for Milestone 2 MVP: [#490](https://github.com/bounswe/bounswe2025group2/issues/490)
* Implemented clickable profiles on Forum Page (threads) for Milestone 2 MVP: [#492](https://github.com/bounswe/bounswe2025group2/issues/492)
* Implemented clickable profiles on Chat Page for Milestone 2 MVP: [#493](https://github.com/bounswe/bounswe2025group2/issues/493)
* Implemented clickable profiles on Challenge Page for Milestone 2 MVP: [#495](https://github.com/bounswe/bounswe2025group2/issues/495)
* Added Coach/User tags to profile pages on mobile: [#497](https://github.com/bounswe/bounswe2025group2/issues/497)

#### Profile & Backend Migration
* Updated the Profile page code for Mobile to new Backend & new IP: [#562](https://github.com/bounswe/bounswe2025group2/issues/562)
* Wrote unit tests for Mobile Profile Page: [#563](https://github.com/bounswe/bounswe2025group2/issues/563)

#### Complete Mobile UI Modernization Initiative
* Modernized the mobile frontend UI to comply with Material Design 3 principles (Parent Issue): [#600](https://github.com/bounswe/bounswe2025group2/issues/600)
* Mobile: TopBar Modernization: [#604](https://github.com/bounswe/bounswe2025group2/issues/604)
* Mobile: BottomBar Modernization: [#605](https://github.com/bounswe/bounswe2025group2/issues/605)
* Mobile: Home Page Complete Redesign: [#606](https://github.com/bounswe/bounswe2025group2/issues/606)
* Mobile: Exercise Library Collapsible Card: [#607](https://github.com/bounswe/bounswe2025group2/issues/607)
* Mobile: Profile Page Hero Section Redesign: [#608](https://github.com/bounswe/bounswe2025group2/issues/608)
* Mobile: Mentorship Section Modernization: [#609](https://github. com/bounswe/bounswe2025group2/issues/609)
* Mobile: Goals Section Styling and Reordering in Profile: [#610](https://github.com/bounswe/bounswe2025group2/issues/610)
* Mobile: Profile Section Cards Elevation and Styling: [#611](https://github.com/bounswe/bounswe2025group2/issues/611)
* Mobile: Replace Alert. alert with Toast Notifications: [#612](https://github.com/bounswe/bounswe2025group2/issues/612)

#### Documentation & Lab Activities
* Documented my personal contributions to the Milestone 2 in the Customer Milestone 2 report.
---

## 2. Other Contributions & Notes

* Focused heavily on Material Design 3 implementation across the mobile app for visual consistency and modern UX
* Performed extensive manual testing for all navigation flows and profile interactions
* Emphasized accessibility and proper CSRF protection in all implementations
* Contributed to milestone preparation activities including demo planning and report writing
* Maintained code quality with self-reviews and comprehensive documentation
* Reviewed and merged team members' PRs, ensuring code quality and consistency
* All PRs were successfully reviewed and merged, contributing significantly to Milestone 2 deliverables

---

## Summary Statistics

* **Pull Requests Created & Merged**: 7 PRs
* **Pull Requests Reviewed & Merged**: 2 PRs
* **Issues Addressed**: 16 individual issues
* **Focus Areas**: Mobile UI modernization, Material Design 3 implementation, navigation enhancements, HTTPS migration, profile functionality, unit testing