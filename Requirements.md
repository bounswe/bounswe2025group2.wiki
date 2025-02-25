# Requirements Specification

**Glossary:**



* WordA: Expl
* WordB: Expl
* WordC: Expl


1. **Functional Requirements**
    1. **User Requirements**
        1. **Account and Profile**
        2. **Login and Registration**
            1. Users shall be able to sign up, log in and log out.
            2. Users shall provide an appropriate and unique username along with a unique email address among all users, and a password to sign up. Passwords shall not need to be unique.
            3. Usernames shall meet the security criteria. Usernames must start with a lowercase letter, they shall consist only of alphanumeric characters, and contain at least one digit and one letter. Additionally, they shall be able to include characters only from the English alphabet. 
            4. Email address provided by the user during registration shall be confirmed via a confirmation email.
            5. Users shall be able to use their Google account to register and login, instead of using their email address.
            6. User passwords shall be strong, meeting the security criteria. Passwords must be at least 8 characters long, they can only include alphanumeric characters, and contain at least one letter and one digit. 
            7. Users shall be able to change their password via a confirmation email, sent to the email address provided during registration. This can also be used when users forget their password.  
            8. The system shall provide a “Remember Me” button. When enabled, users shall be able to login without entering username and password again. 
        3. **Forum Requirements**
            1. Users shall be able to create new discussion threads.
            2. Users shall be able to view forum threads and bookmark them for later.
            3. Users shall be able to reply to existing discussion threads.
            4. Users shall be able to upvote or downvote posts and comments.
            5. Users shall be able to report inappropriate content.
            6. Users shall be able to follow specific threads to get notifications on replies.
            7. Users shall be able to tag posts with relevant categories.
            8. Users shall be notified when someone replies to their posts or mentions them.
            9. Users shall be able to use search and filtering options to find relevant discussions.
            10. Users shall be able to edit or delete their own posts.
            11. Users shall be able to earn reputation badges based on the number of upvotes they receive (e.g., Beginner, Contributor, Expert, Mentor).
            12. Users shall be able to view the reputation badges of other members.
            13. Users shall be able to verify themselves as "Verified Mentor" and "Verified Coach".
            14. Users shall be able to identify verified coaches and mentors through a special icon displayed on their profiles, posts, and replies to establish trust.
    2. **System Requirements**
        1. **Goals and Rewards**
        2. **Interactive Directory**
        3. **Challenges and Leaderboards**
2. **Non-functional Requirements**
    1. **Performance**
        1. the system should support up to 1000 concurrent users
        2. the main page of app and website should load within 1 second under normal network conditions
        3. logging in to an account should take at most 3 seconds under normal network conditions
        4. upon completion of a challenge, the leaderboard should take at most 1 minute to be updated
    2. **Reliability**
        1. the System should have at least %99.9 monthly uptime
        2. The System shall backup its database every 24 hours
        3. Data Restoration should Occur within an hour in case of a system failure
    3. **Compatibility**
        1. the webpage should be compatible with Google Chrome (version 115+), Mozilla Firefox (Version 115+) and Apple Safari (Version 16+)
        2. The Mobile App shall be compatible with Android 12 and above
        3. The Mobile App Should Support Portrait orientation
        4. Both Web and Mobile apps should support resolutions 720p (1280x720) and above.
    4. **User Friendliness and Usability**
    5. **Privacy and Data Related**
    6. **Debugging (for maintainers)**