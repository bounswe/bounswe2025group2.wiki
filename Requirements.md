
# Requirements Specification

**Glossary:**



* User
* Goal
* Profile
* Mentor
* Coach
* Challenge
* Mentor
* Coach
* Mentee
* Trainee
* (Goal) Progress
* (Goal) Milestone
* Badge
* 
1. **Functional Requirements**
    1. **User Requirements**
        1. **Account and Profile**
            1. Users shall be able to create an account by providing a unique username, a valid email address, and a password.
            2. All users shall start as regular users (trainees) upon registration.
            3. Users shall have the option to apply for a mentor/coach role through their profile settings.
            4. Once approved, mentors and coaches shall gain additional permissions such as:
                1. Setting fitness goals for mentees.
                2. Tracking mentee progress.
                3. Providing structured feedback and training tips.
                4. Gaining a verified badge displayed on their profile.
            5. Each user shall have a profile that includes their username, profile picture, and a short bio.
            6. Users shall be able to edit their profile details, including their name, bio, and profile picture.
            7. Users shall be able to set their preferred sports categories and fitness interests.
            8. The profile shall display earned badges, fitness goals, and progress updates.
            9. Users shall be able to adjust their profile visibility settings (public, private, or visible only to friends/mentors).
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
        4. **Goals & Rewards Requirements**
            1. The user shall be able to set personal fitness goals. Fitness goals should have pre-defined types like:
                1. Walking/Running
                2. Workout
                3. Sports - (Category)
            2. The user shall be able to track and see goal progress on his/her profile.
            3. The user shall be able to update or restart the set goals.
            4. The mentors and coaches shall be able to set goals for their mentees and trainees and track their progress.
    2. **System Requirements**
        1. **Account & Profile**
            1. The system shall implement a verification process for mentor/coach applications.
        2. **Goals & Rewards Requirements**
            1. The system shall offer rewards for the Goal Milestones. The rewards can be:
                1. Badges to display on profile
                2. Virtual currency to join local events
            2. The system shall implement measures to prevent unfair progress accumulation on the goal.
        3. **Interactive Directory**
        4. **Challenges and Leaderboards**
2. **Non-functional Requirements**
    1. **Performance**
        1. The system should support up to 1000 concurrent users
        2. The main page should load within 1 second under normal network conditions
    2. **Reliability**
    3. **Compatibility**
    4. **User Friendliness and Usability**
    5. **Privacy and Data Related**
    6. **Debugging (for maintainers)**