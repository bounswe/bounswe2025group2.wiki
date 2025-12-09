# Meeting Notes
**Date:** December 9, 2025  
**Time:** 15:00 – 17:00  
**Note Taker:** Ali Ayhan Günder  
---
## Agenda
- Ethical aspects of the application
- Final milestone & demo preparation
- New feature decisions
- Bug reports & fixes
- Data strategy and glossary management
---
## Attendees
- [x] Yusuf Akdoğan
- [x] Alperen Akyol
- [x] Muhammet Talha Başibüyük
- [x] Ahmet Burak Çiçek
- [x] Berkay Buğra Gök
- [x] Ali Ayhan Günder *(Note taker)*
- [x] Doran Pamukçu
- [x] Volkan Bora Seki
- [ ] Güney Yüksel
- [x] Abdullah Umut Hamzaoğulları
---
## Discussion Points

### Ethical Considerations & Responsible Design
- Revisited lecture topics on ethics: user privacy, addictive gamification (login streaks), responsible use of camera/location permissions.
- Decision: Add explicit consent screens and a short “Responsible Use” section in the app.

### Final Milestone & Demo Planning
- Demo duration: 8–10 minutes
- Core elements to showcase:
  - Mentor → User challenge sending via chat
  - Dynamic glossary with coach moderation
  - Community reporting + admin banning workflow
  - Login streak gamification
  - Seamless mobile + web experience

**Agreed Demo Scenario (tentative):**
1. User logs in → login streak increases
2. Browses exercises → sees highlighted muscle groups
3. Receives a personalized challenge from mentor in chat
4. Looks up a term in the dynamic glossary
5. A user violates community rules → another user reports → admin bans via web panel

→ First rehearsal scheduled for Final demo.

### Technical Topics & Stretch Goals
- Wireless ad-hoc connection / offline mode briefly discussed → postponed as stretch goal.

### Data Strategy & Glossary Management
- Glossary will become fully dynamic (no more static JSON).
- New workflow:
  - Coaches can propose new terms and delete existing ones
  - Admin reviews, approves, edits, or rejects proposals
- Decision: Admin role will be web-only.

### Bug Reports (Mobile)
- Profile picture not visible on Home and Forum pages (reported by Ali) → high-priority fix this week.

### New Features & Improvements (Decided & Assigned)

| Feature / Task                              | Platform       | Assigned To           | Priority |
|---------------------------------------------|----------------|-----------------------|----------|
| Dynamic Glossary (CRUD + proposal workflow) | Web + Mobile   | Doran / Güney         | High     |
| Login Streak Display & Counter              | Mobile Profile | -               | Medium   |
| Send Challenge via Chat         | Web + Mobile   | Volkan        | High     |
| User Search Functionality                   | Web            | Güney                 | Medium   |
| Chat Search Functionality                   | Web + Mobile   | Ahmet / Ayhan        | Medium   |
| Fix Profile Picture Display Bug             | Mobile         | Umut                  | High     |
| Send Glossary item from Chat             | Mobile         | Ayhan                  | High     |
| Widen the Goal types            | Backen + Web         | Alperen                  | High     |
| Adding predefined unit types to goals           | Backend + Web         | Alperen                  | High     |


---
### Next Steps / Action Items
- [ ] Fix profile picture bug – deadline 12/12/2025
- [ ] Implement admin panel & moderation tools – 15/12/2025
- [ ] First full demo rehearsal in Final demo (16/12/2025)
- [ ] Update project board with new tasks and owners by 11/12/2025
- [ ] Glossary Refactor mobile and web 12/12/2025


