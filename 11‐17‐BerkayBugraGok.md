# Weekly Report: [11-17-BerkayBugraGok]

*   **Name:** Berkay Buğra Gök  
*   **Date of Report:** November 25, 2025  
*   **Reporting Period:** November 17, 2025 - November 24, 2025

---

Summary
- This week I focused on stabilizing backend mentor flows, improving nutrition parsing & UI by switching APIs, preparing the web demo (presentation data), and fixing related tests. The work included bug fixes, feature adjustments, UI improvements, CI/test fixes and demo-prep cleanups.
- Key results: merged fixes for mentor operations, switched nutrition API and updated UI, demo presentation changes merged, and updated tests & deployment scripts for demo stability.

What I did (detailed)
- Backend: fixed mentor relationship creation, removed duplicate notification creation, added transaction/error handling and improved validation and logging.
  - Implemented and merged: [#568](@bounswe/bounswe2025group2/pull/568) — "fix: apply fixes and add icon for mentor goals" (merged 2025-11-23)
- Nutrition: replaced Nutritionix with USDA FoodData Central and refactored backend parsing + frontend nutrition UI to show richer nutrient data.
  - Implemented and merged: [#556](@bounswe/bounswe2025group2/pull/556) — "feat: use a new api and update nutrition ui" (merged 2025-11-20)
- Demo & presentation changes: prepared web changes required for the demo, updated presentation data, fixed routes and small UI touches to make the demo coherent.
  - Implemented and merged: [#585](@bounswe/bounswe2025group2/pull/585) — "Feat/new presentation data and other small touches" (merged 2025-11-24)
- HTTP status behavior: changed several delete endpoints to consistently return 200 + success message (clients expect body), implemented and merged as a focused PR.
  - Implemented and merged: [#615](@bounswe/bounswe2025group2/pull/615) — "fix: http status code for 4 endpoint responses" (merged 2025-11-25)
- Tests & CI: fixed failing UI/unit tests that regressed after API/response changes; removed or flagged one-off population commands so they don't run on every push.
  - Example commits (selection): "update tests accordingly" — https://github.com/bounswe/bounswe2025group2/commit/b68eb4a500b704d4bfa892ca5444c54e3930349b
  - Fixed failing UI tests: https://github.com/bounswe/bounswe2025group2/commit/f3c274b58655f7d15e772c7b6494b5c51a5a9344
- Issues I opened / coordinated:
  - [#581](@bounswe/bounswe2025group2/issues/581) — Prepare Demo Changes (closed)
  - [#537](@bounswe/bounswe2025group2/issues/537) — Defining and clarifying Demo Data Strategy for Milestone 2 (closed)

Time spent (approx.)
- Backend fixes and PR work: 8 hours
- Frontend demo changes & UI: 6 hours
- Tests & CI cleanups: 6 hours
- Code review & coordination: 3 hours

Total: ~23 hours

Blocking issues / Risks
- Demo population scripts were one-off commands; these must be turned into idempotent scripts or run-once actions removed immediately after merge (I flagged this in PR comments).
- Playwright E2E will require a stable demo dataset and CI runner capable of running Playwright; I created the planning issues to track this.

Relevant artifacts & links (selected)
- PRs: [#568](@bounswe/bounswe2025group2/pull/568), [#556](@bounswe/bounswe2025group2/pull/556), [#585](@bounswe/bounswe2025group2/pull/585), [#615](@bounswe/bounswe2025group2/pull/615)  
