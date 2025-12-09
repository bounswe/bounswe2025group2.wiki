# Meeting Notes
**Date:** December 9, 2025  
**Time:** 14:00 – 15:45  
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
  - Muscle-group visualization on exercise cards
  - Login streak gamification
  - Seamless mobile + web experience

**Agreed Demo Scenario (tentative):**
1. User logs in → login streak increases
2. Browses exercises → sees highlighted muscle groups
3. Receives a personalized challenge from mentor in chat
4. Looks up a term in the dynamic glossary
5. A user violates community rules → another user reports → admin bans via web panel

→ First rehearsal scheduled for Lab 10.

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
| Admin Panel & User Role (web only)          | Web            | Yusuf                 | High     |
| Reporting + User Ban Mechanism              | Web + Mobile   | Burak / Talha         | High     |
| Login Streak Display & Counter              | Mobile Profile | Alperen               | Medium   |
| Send Challenge from Mentor via Chat         | Web + Mobile   | Volkan                | High     |
| User Search Functionality                   | Web            | Güney                 | Medium   |
| Chat Search Functionality                   | Web + Mobile   | Berkay                | Medium   |
| Muscle Visualization Images                 | Exercise Lib   | Ayhan / Talha         | High     |
| Fix Profile Picture Display Bug             | Mobile         | Alperen               | High     |

---
### Next Steps / Action Items
- [ ] Fix profile picture bug – deadline 12/12/2025
- [ ] Complete muscle visualization assets – 18/12/2025
- [ ] Implement admin panel & moderation tools – 15/12/2025
- [ ] First full demo rehearsal in Lab 10 (16/12/2025)
- [ ] Update project board with new tasks and owners by 11/12/2025

---
**End of Notes**  
Great energy and clear decisions today – we are on track for a strong final milestone! 🚀