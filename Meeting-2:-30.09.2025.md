# Meeting Notes

**Date:** 2025-09-30
**Time:** 15.00-16.50

## Agenda
- Discuss [Enhancements to projects](https://moodle.bogazici.edu.tr/mod/page/view.php?id=997853) and integrate relevant ones to our project
- Discuss the mobile and front reworks that have been done in week 1
- Decide on the customary meeting date
- Discuss on requirements we need to refine

## Attendees
- [x] Yusuf Akdoğan  
- [x] Alperen Akyol **(Note taker)**
- [x] Muhammet Talha Başibüyük  
- [x] Ahmet Burak Çiçek
- [x] Berkay Buğra Gök 
- [x] Ali Ayhan Günder 
- [x] Doran Pamukçu  
- [x] Volkan Bora Seki  
- [x] Güney Yüksel
- [x] Abdullah Umut Hamzaoğulları

## Discussion Points

- We decided on conducting the customary meeting on 10 October 2025, our communication expert (Yusuf) will handle the scheduling with TA
- Mobile and front's foundations are looking much better now (special thanks to Berkay and Güney); login and registration are working on both.
- We will now quickly start implementing the pages on both mobile and front, below are the first team meeting dates:
  - Mobile team (Güney, Volkan, Talha, Abdullah, Ayhan) will meet at 01.10.25 - 19:00
  - Front team (Berkay, Alperen, Yusuf, Doran, Ahmet) will meet at 01.10.25 - 22.00
- Here is the breakdown of the current state of W3C standards compliance in our project. The ones i did not list here are already implemented and present on current requirements:
  - The ones that are already are being **done** but **not** present on requirements:
    - Follow consistent and predictable navigation patterns.
    - Language format support (We already use UTF-8)
    - We support [the right to be forgotten](https://en.wikipedia.org/wiki/Right_to_be_forgotten)
  - The ones that **will** be added to project and **not** present on requirements:
    - Provide text alternatives for non-text content.
    - Ensure compatibility with assistive technologies.
    - Represent user activities in a standardized format.
    - Add local timezone support.
    - Provide a reporting mechanism for inappropriate content.
    - Provide a support e-mail.
    - Add legal disclosure: Terms of use, Privacy policy, Cookie consents.
    - Add https to the project for encryption for data in transit and at rest.
    - Add django cross domain request blocking for data protection.
  - The ones that are **not relevant** to our project and **will not** be implemented:
    - Use consistent device descriptions for IoT integration.
    - Ensure smart devices interoperate across systems.
- We will decide on these standarts on later milestones:
  - Use standard language tags (BCP 47).
  - Support both left-to-right and right-to-left scripts.
  - Apply locale-appropriate formats for currencies.

- Here are some useful links to W3C standarts:
  - [Principles for improving app accessibility](https://developer.android.com/guide/topics/ui/accessibility/principles)
  - [Web Content Accessibility Guidelines 2.1](https://www.w3.org/TR/WCAG21/)
  - [Activity Streams 2.0](https://www.w3.org/TR/activitystreams-core)
  - [Internationalization](https://www.w3.org/International/i18n-drafts/nav/about)

## Action Items

- Yusuf will schedule the custormary meeting on 10 October.
- Yusuf and Abdullah will refine the requirements based on the discussion points.
- Both teams will divide the work on their meetings.
