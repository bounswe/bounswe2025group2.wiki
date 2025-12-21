**12-15-AbdullahUmutHamzaogullari**

* **Name:** Abdullah Umut Hamzaogullari  
* **Date of Report:** December 21, 2025  
* **Reporting Period:** December 15, 2025 – December 22, 2025

---

## 1. Work Completed This Week

### Pull Requests / Mobile & Web Implementation

#### Privacy Policy Integration
* **[PR #687](https://github.com/bounswe/bounswe2025group2/pull/687)** - Add Privacy Policy to Mobile and Web Auth Pages
  - Implemented Privacy Policy modal on both mobile and web authentication pages
  - Created accessible, scrollable modal with proper Material Design 3 styling for mobile
  - Ensured users acknowledge privacy practices before account creation
  - Integrated comprehensive privacy text covering data collection, usage, and user rights
  - Achieved cross-platform consistency in privacy disclosure presentation

#### Right to be Forgotten (RTBF) - Mobile Implementation
* **[PR #689](https://github.com/bounswe/bounswe2025group2/pull/689)** - Implement Account Deletion (Right to be Forgotten)
  - Implemented complete GDPR-compliant data deletion feature for mobile platform
  - Created user-friendly Settings UI for irreversible account and data deletion
  - Integrated confirmation dialogs with multi-step verification to prevent accidental deletion
  - Connected to backend `/api/delete-account/` endpoint for transactional data removal
  - Implemented proper error handling and user feedback mechanisms
  - Added navigation flow from Profile → Settings → Account Deletion
  - Ensured compliance with GDPR "Right to be Forgotten" principles

### Pull Request Reviews

* Reviewed **[PR #684](https://github.com/bounswe/bounswe2025group2/pull/684)** - fix: correct api key usage in CI/CD by @berkaybgk
  - Verified proper API key configuration in CI/CD pipeline
  - Ensured secure handling of sensitive credentials
  - Approved changes for deployment workflow improvements

* Reviewed **[PR #683](https://github.com/bounswe/bounswe2025group2/pull/683)** - feat/update-glossary-in-web by @berkaybgk
  - Reviewed glossary updates and improvements for web platform
  - Validated consistency with mobile glossary implementation
  - Ensured proper integration with existing knowledge hub features

* Reviewed **[PR #657](https://github.com/bounswe/bounswe2025group2/pull/657)** - feat: modify glossary page to knowledge hub and add exercise tab by @berkaybgk
  - Reviewed transformation of glossary page into comprehensive knowledge hub
  - Validated exercise tab integration and external API connections
  - Provided feedback on UI/UX improvements and exercise detail modal implementation

* Reviewed **[PR #669](https://github.com/bounswe/bounswe2025group2/pull/669)** - Add login streak stats to user profile page by @Ayhan-coder
  - Identified redundancy with existing home page implementation
  - Recommended closing PR to avoid duplicate functionality
  - Helped coordinate with team to consolidate login streak features

### Issues / Implementation & Compliance

#### GDPR & Privacy Compliance
* Completed GDPR compliance verification:  [#380](https://github.com/bounswe/bounswe2025group2/issues/380)
  - Conducted comprehensive review of data collection and storage practices
  - Verified user consent mechanisms are properly implemented
  - Ensured users can access, modify, and delete their personal data
  - Validated Privacy Policy and Terms of Use documentation
  - Confirmed project meets GDPR compliance standards

* Implemented Right to be Forgotten on mobile:  [#688](https://github.com/bounswe/bounswe2025group2/issues/688)
  - Analyzed data deletion requirements across all user-generated content
  - Designed intuitive UI/UX for deletion request flow
  - Integrated API calls with proper error handling
  - Implemented multi-step confirmation to prevent accidental data loss
  - Tested thoroughly on multiple Android devices and emulators

#### Legal Documentation
* Authored Privacy Policy text:  [#376](https://github.com/bounswe/bounswe2025group2/issues/376)
  - Collaborated with @berkaybgk to draft comprehensive Privacy Policy
  - Covered data collection, usage, storage, sharing, and retention policies
  - Documented user rights under GDPR (access, rectification, erasure, portability)
  - Ensured compliance with privacy regulations and best practices
  - Created clear, accessible language for non-technical users

* Authored Terms of Use text: [#374](https://github.com/bounswe/bounswe2025group2/issues/374)
  - Collaborated with @berkaybgk to draft Terms of Use document
  - Outlined user responsibilities and acceptable use policies
  - Defined platform usage rights and restrictions
  - Documented account termination and data retention policies
  - Ensured legal protection for both users and platform

### Documentation & Reporting

#### Lab 8 Contributions
* Documented personal contributions to Lab 8 report: [#636](https://github.com/bounswe/bounswe2025group2/issues/636)
  - Summarized features implemented, issues resolved, and testing completed
  - Highlighted challenges faced during GDPR compliance implementation
  - Documented decision-making process for privacy features
  - Updated wiki with comprehensive Lab 8 contributions

#### Final Milestone Report - UI/UX Section
* Drafted mobile UI/UX section for final milestone report: [#715](https://github.com/bounswe/bounswe2025group2/issues/715)
  - Documented comprehensive Material Design 3 modernization across mobile platform
  - Detailed UX refinements during and after Milestone 2
  - Documented accessibility and inclusivity improvements (typography, touch targets, elevation, color contrast)
  - Covered ethical considerations including HTTPS migration, privacy controls, data minimization, and RTBF implementation
  - Integrated code links, interface descriptions, and impact statements
  - Structured section to complement web UI/UX documentation

---

## 2. Other Contributions & Notes

* **Cross-Platform Consistency**: Ensured Privacy Policy and Terms of Use are consistent across mobile and web platforms, providing unified user experience
* **GDPR Leadership**: Took ownership of GDPR compliance verification and Right to be Forgotten implementation, ensuring GenFit meets regulatory requirements
* **Legal Foundation**: Collaborated on foundational legal documents (Privacy Policy, Terms of Use) that protect both users and the platform
* **Code Review Focus**: Actively reviewed team members' PRs related to web improvements, CI/CD fixes, and glossary enhancements
* **Documentation Excellence**: Maintained comprehensive documentation for compliance features, lab contributions, and final milestone UI/UX analysis
* **Privacy-First Approach**: Prioritized user privacy and data protection throughout all implementation decisions

---

## 3. Summary Statistics

* **Pull Requests Created**: 2 PRs (Privacy Policy integration, RTBF mobile implementation)
* **Pull Requests Reviewed**: 4 PRs (CI/CD fix, glossary updates, knowledge hub transformation, login streak)
* **Issues Addressed**: 6 issues (GDPR compliance, RTBF mobile, Privacy Policy, Terms of Use, Lab 8 documentation, UI/UX milestone report)
* **Documentation Contributions**: Lab 8 report, Final Milestone UI/UX section (mobile)
* **Focus Areas**:  GDPR compliance, privacy implementation, legal documentation, cross-platform consistency, code review, milestone documentation