# Weekly Report (Week 13)

**Name:** Ali Ayhan Gunder  
**Date of Report:** December 21, 2025  
**Reporting Period:** December 15, 2025 – December 21, 2025

## Work Completed / Progress This Week

**Issue Resolution:**
- Closed [#667](https://github.com/bounswe/bounswe2025group2/issues/667) — Login Streak Display & Counter (completed UI design and partial implementation, marked as cancelled/completed)
- Closed [#666](https://github.com/bounswe/bounswe2025group2/issues/666) — Fix Profile Picture Display Bug (completed investigation and fixes, marked as cancelled/completed)
- Closed [#629](https://github.com/bounswe/bounswe2025group2/issues/629) — Design a mobile application icon for Genfit (all acceptance criteria met)

**New Issues Created & In Progress:**
- [#710](https://github.com/bounswe/bounswe2025group2/issues/710) — Write the 6th part (Testing & Quality Assurance) of Milestone 3 deliverables report (in progress, high workload)
- [#711](https://github.com/bounswe/bounswe2025group2/issues/711) — Write human readable and machine readable mobile testing reports (in progress, moderate workload)

**Testing & Documentation:**
- [#712](https://github.com/bounswe/bounswe2025group2/pull/712) — Add mobile test reports and update documentation (open, just created, comprehensive HTML & XML test reports)

**Previously Open PRs Merged:**
- [#647](https://github.com/bounswe/bounswe2025group2/pull/647) — Mobile unittest for thread detail page (merged Dec 15 by Ayhan-coder)
- [#641](https://github.com/bounswe/bounswe2025group2/pull/641) — Create tests for mentor functionality in mobile profile page (merged Dec 16 by @SouthAscend)

## Pull Requests

**Created this week:**
- [#712](https://github.com/bounswe/bounswe2025group2/pull/712) — Add mobile test reports and update documentation (created Dec 21, open, needs review)

**Merged this week:**
- [#647](https://github.com/bounswe/bounswe2025group2/pull/647) — Mobile unittest for thread detail page (merged Dec 15)
- [#641](https://github.com/bounswe/bounswe2025group2/pull/641) — Create tests for mentor functionality in mobile profile page (merged Dec 16)

**Closed this week:**
- [#674](https://github.com/bounswe/bounswe2025group2/pull/674) — Show profile pictures for comment authors in threads (closed Dec 16)
- [#669](https://github.com/bounswe/bounswe2025group2/pull/669) — Add login streak stats to user profile page (closed Dec 15)

**Still Open:**
- [#660](https://github.com/bounswe/bounswe2025group2/pull/660) — Mobile forum detail page unit tests (needs review, 3/4 tests passing)

## Code Reviews & Collaboration

- Merged [#647](https://github.com/bounswe/bounswe2025group2/pull/647) — Thread detail page unit tests after completing review
- Coordinated with @SouthAscend on mobile app icon design review ([#629](https://github.com/bounswe/bounswe2025group2/issues/629))
- Created comprehensive mobile test reports documenting current test status (127 total tests, 92 passing - 72. 4%)

## Other Contributions

- Created detailed mobile test reports in both HTML (human-readable) and XML (JUnit machine-readable) formats
- Updated testing documentation with README files explaining report usage and structure
- Documented known test failures and provided actionable recommendations: 
  - Forum Component:  29/29 tests (96.87% coverage)
  - ThreadDetail Component: 7/7 tests (53.84% coverage)
  - Home Component: 0/35 tests (React Navigation mock issues)
  - Settings Component: 0/3 tests (timeout issues)
  - Profile Component:  0/1 test (SafeAreaProvider missing)
- Added performance metrics and code coverage analysis (9. 25% statements, target 80%)

## Notes / Next Steps

- **High Priority**:  Complete Testing & Quality Assurance section for Milestone 3 report ([#710](https://github.com/bounswe/bounswe2025group2/issues/710)) - Deadline: Dec 23
- **High Priority**: Get mobile test reports PR ([#712](https://github.com/bounswe/bounswe2025group2/pull/712)) reviewed and merged
- Get forum detail unit tests PR ([#660](https://github.com/bounswe/bounswe2025group2/pull/660)) reviewed - address the 1 failing test
- Fix React Navigation mocking issues in Home component tests to improve test pass rate
- Add SafeAreaProvider wrapper to Profile tests to resolve test failures
- Increase code coverage from 9.25% towards 80% target for release readiness
- Complete Impact Analysis section documenting bugs caught and stability confirmation for 1. 0. 0 release
- Generate and commit final test reports for backend, web, and mobile layers

---

**Summary:** This week focused on completing the Final Milestone deliverables, particularly the Testing & Quality Assurance section.  Successfully merged 2 previously open unit test PRs (thread detail and mentor search tests), and created comprehensive mobile test reports with both human-readable HTML and machine-readable XML formats.  Closed multiple issues related to profile pictures, login streaks, and app icon design. Created 2 new issues for milestone report documentation and testing reports.  Current test status shows 72.4% pass rate (92/127 tests) with identified action items for improving coverage. 