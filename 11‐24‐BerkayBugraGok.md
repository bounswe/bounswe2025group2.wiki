# Weekly Report: [11-24-BerkayBugraGok]

*   **Name:** Berkay Buğra Gök  
*   **Date of Report:** December 02, 2025  
*   **Reporting Period:** November 24, 2025 - December 01, 2025

---

Summary
- This week I focused on post-merge follow-ups, test updates caused by the merged changes, and initiation of acceptance/E2E testing planning for Lab 8. I also created the issues to track E2E implementation and acceptance planning.

What I did (detailed)
- Post-merge cleanups and test fixes
  - Updated tests and test mocks to match the new nutrition API responses and other endpoint changes.
  - Commits: "update tests accordingly" — https://github.com/bounswe/bounswe2025group2/commit/b68eb4a500b704d4bfa892ca5444c54e3930349b
- Endpoint status change PR merged
  - Implemented and merged: [#615](@bounswe/bounswe2025group2/pull/615) — "fix: http status code for 4 endpoint responses" (merged 2025-11-25). This ensures delete operations return 200 + body where appropriate.
- Acceptance / E2E planning
  - Created issue for acceptance test planning: [#631](@bounswe/bounswe2025group2/issues/631) — Determine and Write Acceptance Test Planning for Lab 8 (open)
  - Created issue for Playwright E2E: [#640](@bounswe/bounswe2025group2/issues/640) — Implement Playwright End-to-End Testing for Lab 8 (open)
- Demo follow-ups
  - Flagged removal of one-off demo population commands in PR comments to avoid repeated runs post-merge.
  - Commented in PR: reminder to remove run-once commands after merging ([#585](@bounswe/bounswe2025group2/pull/585) discussion).

Time spent (approx.)
- Tests & test-mock updates: 8 hours
- Acceptance/E2E planning & issue creation: 3 hours
- Demo cleanups & PR follow-ups: 4 hours
- Reviews & coordination: 2 hours
Total: ~17 hours

Key artifacts & links
- PR: [#615](@bounswe/bounswe2025group2/pull/615) — fix: http status code for 4 endpoint responses  
- Planning issues: [#631](@bounswe/bounswe2025group2/issues/631), [#640](@bounswe/bounswe2025group2/issues/640)  
- Demo PR and notes: [#585](@bounswe/bounswe2025group2/pull/585)
