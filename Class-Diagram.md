# Class Diagram Evolution

This document shows the evolution of our class diagram from the initial draft to the final implementation.

## Initial Draft 

The initial draft represented a more theoretical approach with broader class relationships and functionality.

```mermaid
classDiagram
    class User {
        - String username
        - String email
        - String password
        - String userID
        - List~Badge~ allBadges
        - List~Challenge~ allChallenges
        - List~Goal~ allGoals
        - List~String~ archivedPosts
        - List~Notification~ notifications
        + register() int
        + login() int
        + logout() int
        + editProfile(Map~String changeFileds, String changeValues~ changes) int
        + joinChallenge(Challenge challenge) int
        + trackProgress(Challenge challenge) int
        + getUserInfo() Map~String fields, String values~ info
        + getArchivedForumThreads() List~String~ archivedPosts
        + getNotifications() List~Notification~ notifications
    }
     class Goal {
        - String type
        - String metric
        - double targetValue
        - double currentValue
        - String status
        + updateProgress(double newValue) int
        + restartGoal() int
    }

    class Profile {
        - String username
        - String bio
        - String profilePicture
        - List~Badge~ activeBadges
        - List~Challenge~ activeChallenges
        - List~Goal~ activeGoals
        - List~String~ sportsInterests
        - List~String~ posts
        - String userType
        + updateProfile(Map~String changeFileds, String changeValues~ changes) int
        + updateChallanges(Map~Challange changedChallanges, String changeValues~ changes) int
        + updateGoals(Map~Goal changedGoals, String changeValues~ changes) int
        + updateInterests(Map~String changeFileds, String changeValues~ changes) int
        + follow() int
        + block() int
        + mute() int
        + getProfileInfo() Map~String fields, String values~ info
        + getFollows() List~String~ usernames
        + getFollowers() List~String~ usernames
        + getForumThreads() List~String~ posts
        + loadImage() int
    }

    class Badge {
        - String name
        - String description
        - String icon
        - String source
        + getBadgeInfo() int
        + assignToUser(User user) int
        + loadImage() int
        + getSource() String
    }

    class Mentor {
        - List~String~ activeMenteeIDs
        - List~String~ pastMenteeIDs
        - List~Feedback~ givenFeedbacks
        + setGoals(String username_mentee, Goal goal)
        + trackMenteeProgress(String username_mentee)
        + provideFeedback(String username_mentee, String feedback)
        + getActiveMenteeIDs() List~String~ activeMenteeIDs
        + getPastMenteeIDs() List~String~ pastMenteeIDs
        + updateMenteeIDs(Map~String fields, String values~) int
        + getGivenFeedbacks() List~Feedback~ givenFeedbacks
    }

    class Coach {
        - List~String~ verificationData
        + getVerificationData() List~String~ verificationData
    }
    User <|-- Coach
    class Mentee {
        - List~String~ activeMentorIDs
        - List~String~ pastMentorIDs
        - List~String~ activeCoachIDs
        - List~String~ pastCoachIDs
        - List~Feedback~ feedbacks
        + getActiveMentorIDs() List~String~ activeMentorIDs
        + getPastMentorIDs() List~String~ pastMentorIDs
        + getActiveCoachIDs() List~String~ activeCoachIDs
        + getPastCoachIDs() List~String~ pastCoachIDs
        + updateCoachAndMentorIDs(Map~String fields, String values~) int
        + getFeedbacks() List~Feedback~ feedbacks
    }
    User <|-- Mentor
    User <|-- Mentee


    class Feedback {
        - String content
        - boolean isRead
        + getContent() String content
        + isRead() Boolean isRead
    }

    class SearchDirectory {
        - List~String~ displayedResults
        + getSearchResults(Map~String filters, String values~) List~String~ displayedResults
    }

     class Challenge {
        - String name
        - String type
        - Date startDate
        - Date endDate
        - String status
        - List~User~ participants 
        + joinChallenge(User user) int
        + trackProgress(User user) int
        + getName() String 
        + setName(String name) int
        + getType() String 
        + setType(String type) int 
        + getStartDate() Date 
        + setStartDate(Date date) int
        + getEndDate() Date 
        + setEndDate(Date date) int
        + getStatus() String 
        + setStatus(String status) int
        + getParticipants() List~User~ 
        + setParticipants(List~User~ participants) int
    }



    class Leaderboard {
        - Challenge challenge
        - Map~User, int~ rankings
        - Date lastUpdated
        + updateRanking(User user, double value) int
        + getRanking(User user) int
        + filterRankings(String criteria) List~User~
        + resetRanking() int
        + animateRankingUpdate() int
    }

    class Chat {
        - String chatId
        - List~User~ participants
        - List~Message~ messages
        + addMessage(Message message) int
        + getChatHistory()  List~Message~
        + sendReadReceipt(Message message) int
        + startGroupChat(List~User~ participants) int
        + addReaction(Message message, String reaction) int
        + setTypingIndicator(User user, boolean isTyping) int
    }

    class Message {
        - String content
        - Date timestamp
        - User sender
        + addReaction(String reaction) int
    }
    class MailSystem  {
        - List~Mail~ queuedMails
        + sendMail(User recipient, String subject, String content) int
        + scheduleLeadMail(User user) int
        + getQueuedMails() List~Mail~
        + notifyMailEvent(User user, Mail mail) int
    }
     
    class Mail  {
        - String subject
        - String content
        - Date timestamp
        - boolean isSent
    }

    class Forum {
        +List~Thread~ threads
        +createThread(Thread thread) int
        +deleteThread(Thread thread) int
        +getThreads() List~Thread~
        +searchThreads(String keyword) List~Thread~
    }
    
    class Thread {
        -String threadId
        -String title
        -Post rootPost
        -List~String~ tags
        +editThread(String newTitle) int
        +deleteThread() int
        +postInThread(Thread thread, String content) int
        +sendNotification(Notification notification) int
    }

    class Post {
        -String postId
        -String content
        -User author
        -Date createdAt
        -int upvotes
        -int downvotes
        -List~Post~ replies
        +reply(Post reply) int
        +editPost(String newContent) int
        +deletePost() int
        +upvote() int
        +downvote() int
        +reportPost() int
    }

    class ForumAdmin {
        -String adminId
        -List~Thread~ reportedThreads
        +moderateThread(Thread thread) int
        +moderatePost(Post post) int
        +deleteThread(Thread thread) int
        +deletePost(Post post) int
        +suspendUser(User user) int
    }

    class Notification {
        -String notificationId
        -User recipient
        -String message
        -boolean isRead
        -Date timestamp
        +markAsRead() int
    }

    class NotificationSystem {
        -List~Notification~ notifications
        +sendNotification(User recipient, String message) int
        +getNotifications(User user) List~Notification~
        +markAllAsRead(User user) int
    }

    Forum "1" *-- "0..*" Thread  : has
    Thread "1" *-- "1" Post  : rootPost
    Post "1" -- "0..*" Post  : replies
    Thread "1" o-- "1" User  : created by
    Post "1" o-- "1" User  : written by
    Thread "1..*" -- "1" User  : moderated by
    User "1" -- "0..*" Notification :  receives
    NotificationSystem "1" -- "0..*" Notification  : manages
     
    Challenge "1..*" -- "1" Leaderboard  : "tracked by"
    Chat "1" *-- "1..*" Message  : has
    
    User "1" *-- "1" Profile  : has
    User "1" o-- "0..*" Badge  : has
    User "1" o-- "0..*" Goal : has
    User <|-- Mentor
    User <|-- Mentee
    Mentor <|-- Coach
    Mentor "1" -- "0..*" Feedback  : sends
    Coach "1" -- "0..*" Feedback  : sends
    Coach "1" o-- "0..*" Goal : can set/view goals
    Mentee "0..*" -- "1" Feedback  : receives
    User "1" -- "0..*" SearchDirectory  :  uses
    MailSystem "1" --> "1" NotificationSystem : uses
    MailSystem "1" *-- "1..*" Mail : has
    
```

## Final Draft

The final draft incorporated more practical implementation details and focused on the core functionalities.

```mermaid
classDiagram
    class UserWithType {
        - String username
        - String email
        - String password
        - String user_type
        - boolean is_verified_coach
        - boolean is_active
        - boolean is_staff
        - boolean is_superuser
        + register() int
        + login() int
        + logout() int
        + verifyCoach() boolean
        + updateUserType(String newType) int
        + toggleActive() boolean
        + getFullName() String
        + isCoach() boolean
        + getAssignedGoals() List~FitnessGoal~
        + getCreatedChallenges() List~Challenge~
    }

    class Profile {
        - String name
        - String surname
        - String bio
        - String location
        - Date birth_date
        - String profile_picture
        - DateTime created_at
        - DateTime updated_at
        + updateProfile(Map~String changeFields, String changeValues~ changes) int
        + getAge() int
        + updateProfilePicture(File picture) int
        + deleteProfilePicture() int
        + getFullName() String
        + updateLocation(String newLocation) int
        + getProfileStats() Map~String, int~
    }

    class FitnessGoal {
        - String goal_type
        - String title
        - String description
        - double target_value
        - double current_value
        - String unit
        - DateTime start_date
        - DateTime target_date
        - String status
        - DateTime last_updated
        + getProgressPercentage() double
        + updateProgress(double newValue) int
        + changeStatus(String newStatus) int
        + extendTargetDate(DateTime newDate) int
        + resetProgress() int
        + isCompleted() boolean
        + getDaysRemaining() int
    }

    class Challenge {
        - String title
        - String description
        - String challenge_type
        - double target_value
        - String unit
        - String location
        - double longitude
        - double latitude
        - DateTime start_date
        - DateTime end_date
        - DateTime created_at
        - int min_age
        - int max_age
        + isActive() boolean
        + getParticipantCount() int
        + addParticipant(UserWithType user) int
        + removeParticipant(UserWithType user) int
        + updateTargetValue(double newValue) int
        + getLeaderboard() List~ChallengeParticipant~
        + isEligible(UserWithType user) boolean
        + getDuration() int
    }

    class Forum {
        - String title
        - String description
        - DateTime created_at
        - DateTime updated_at
        - boolean is_active
        - int order
        + createThread(Thread thread) int
        + getActiveThreads() List~Thread~
        + getPinnedThreads() List~Thread~
        + toggleActive() boolean
        + updateOrder(int newOrder) int
    }

    class Thread {
        - String title
        - String content
        - DateTime created_at
        - DateTime updated_at
        - boolean is_pinned
        - boolean is_locked
        - int view_count
        - int like_count
        - int comment_count
        - DateTime last_activity
        + addComment(Comment comment) int
        + incrementViewCount() int
        + togglePin() boolean
        + toggleLock() boolean
        + updateContent(String newContent) int
        + isEditable(UserWithType user) boolean
    }

    class Comment {
        - String content
        - int like_count
        - int subcomment_count
        - DateTime created_at
        - DateTime updated_at
        + addSubcomment(Subcomment subcomment) int
        + incrementLikeCount() int
        + decrementLikeCount() int
        + edit(String newContent) int
        + delete() int
        + isEditable(UserWithType user) boolean
    }

    class Subcomment {
        - String content
        - int like_count
        - DateTime created_at
        - DateTime updated_at
        + incrementLikeCount() int
        + decrementLikeCount() int
        + edit(String newContent) int
        + delete() int
        + isEditable(UserWithType user) boolean
    }

    class Vote {
        - String vote_type
        - DateTime created_at
        - DateTime updated_at
        + toggleVote() int
        + getVoteType() String
        + isUpvote() boolean
    }

    class Notification {
        - String notification_type
        - String title
        - String message
        - int related_object_id
        - String related_object_type
        - boolean is_read
        - boolean is_email_sent
        - DateTime created_at
        + markAsRead() void
        + sendEmail() boolean
        + getRelatedObject() Object
        + getTimeSinceCreated() String
    }

    class AiTutorChat {
        - String chat_id
        - DateTime created_at
        - DateTime updated_at
        + sendMessage(String message) int
        + getHistory() List~Message~
        + clearHistory() int
        + isActive() boolean
        + getLastMessage() Message
    }

    class UserAiMessage {
        - String message
        - DateTime created_at
        - DateTime updated_at
        + getMessage() String
        + getTimestamp() DateTime
        + isEditable() boolean
        + edit(String newContent) int
    }

    class AiTutorResponse {
        - String response
        - DateTime created_at
        - DateTime updated_at
        + getResponse() String
        + getTimestamp() DateTime
        + isSuccessful() boolean
        + getResponseType() String
    }

    %% One-to-One Relationships
    UserWithType "1" *--* "1" Profile : has

    %% One-to-Many Relationships
    UserWithType "1" -- "*" FitnessGoal : has
    UserWithType "1" -- "*" Challenge : creates
    UserWithType "1" -- "*" Thread : authors
    UserWithType "1" -- "*" Comment : writes
    UserWithType "1" -- "*" Subcomment : writes
    UserWithType "1" -- "*" Vote : makes
    UserWithType "1" -- "*" Notification : receives
    UserWithType "1" -- "*" AiTutorChat : has

    %% Enum relationships
    FitnessGoal --> goal_type : uses
    Vote --> vote_type : uses
    Notification --> notification_type : uses

    %% One-to-Many Forum Relationships
    Forum "1" *-- "*" Thread : contains
    Thread "1" *-- "*" Comment : has
    Comment "1" *-- "*" Subcomment : has

    %% One-to-Many AI Chat Relationships
    AiTutorChat "1" *-- "*" UserAiMessage : contains
    AiTutorChat "1" *-- "*" AiTutorResponse : contains

    class vote_type {
        <<enumeration>>
        UPVOTE
        DOWNVOTE
    }

    class notification_type  {
        <<enumeration>>
        LIKE
        COMMENT
        TAG
        REPLY
        CHALLENGE
        PROGRESS
        GOAL
        FEEDBACK
        SYSTEM
        NEW_MESSAGE
        GOAL_INACTIVE
    }

    class goal_type {
        <<enumeration>>
        WALKING_RUNNING
        WORKOUT
        CYCLING
        SWIMMING
        SPORTS
    }


```

# Key Changes and Evolution

## 1. User Model Changes
- Changed from `User` to `UserWithType` to better reflect Django implementation
- Simplified user type handling with a single `user_type` field instead of inheritance (`NORMAL | COACH | MENTOR`)
- Added verification and status fields (`is_verified_coach`, `is_active`, `is_staff`, `is_superuser`)
- Integrated Django's built-in user management features (password hashing, timestamps, account flags)
- Added privacy & timezone fields to support profile visibility and Activity Stream / timestamp requirements

## 2. Profile Enhancement
- More focused profile attributes (`name`, `surname`, `bio`, `location`, `birth_date`, `profile_picture` + `profile_picture_alt_text`)
- Better defined relationship with user (one-to-one `Profile`)
- Removed redundant fields that are handled by other models (challenges, goals, notifications)
- Added proper timestamp tracking (`created_at`, `updated_at`)
- Enhanced profile picture handling (upload, alt text, delete) and explicit privacy controls

## 3. Challenge System
- Added `ChallengeParticipant` as an intermediary model for per-user challenge state (`progress_value`, `joined_at`, `last_update`)
- More specific location handling with `location`, `latitude`, `longitude` for search/filtering
- Age restriction implementation (`min_age`, `max_age`) and eligibility checks (`isEligible`)
- Better progress tracking (manual input + optional device sync)
- Enhanced participant management (add/remove, per-user progress, rank calculation)

## 4. Forum System
- More structured approach with clear hierarchy (`Forum` → `Thread` → `Comment` → `Subcomment`)
- Added view counts, like/comment counters and `last_activity` for sorting and feeds
- Implemented proper content moderation features (report flows, moderation actions, appeals)
- Enhanced thread management (pin, lock, edit, moderation metadata)
- Added support for pinned and locked threads and ARIA/alt-text accessibility considerations

## 5. Notification System
- Simplified notification types (enumerated `notification_type`) and standardized payload (`related_object_type` / `related_object_id`)
- Added `NotificationSettings` per user so channels (in-app / push / email) and topics can be toggled
- Added email integration via a `Mailer`/queue abstraction that respects opt-ins and KVKK consent rules
- Better object relation handling to link notifications to forum posts, challenges, goals, leaderboard events
- Enhanced notification tracking (`is_read`, `is_email_sent`, timestamps) and inbox-like behavior

## 6. New Features

### AI Tutor System
- Added chat models (`AiTutorChat`, `UserAiMessage`, `AiTutorResponse`) to support opt-in AI tutor
- Complete chat functionality with message history tracking and basic activity monitoring
- Response management (status, timestamps, response types)

### Enhanced Voting System
- Upvote / downvote functionality via explicit `Vote` model
- Vote tracking for reputation calculations
- Vote toggle capability (idempotent toggle semantics)

### Improved Forum Structure
- Hierarchical comment/subcomment system with tagging and mentions
- Activity tracking for threads and comments to support feeds and leaderboards
- Built-in content moderation tools (reports, appeals, moderator actions)

### Activity Stream & Accessibility
- `ActivityStreamItem` to represent Activity Stream 2.0–compliant items for portability and feeds
- Accessibility metadata surfaced in models (alt text, ARIA-ready labels, keyboard navigability flags)

## 7. Removed / Simplified Features
- Simplified badge system: retained badges but streamlined implementation (icon + alt text + placement)
- Removed redundant mail system; replaced by `Mailer`/queue integrated with NotificationSettings
- Streamlined mentor/mentee relationship: replaced inheritance with explicit `MentorMenteeRelation` relation objects (request/accept/active/end)
- Removed unnecessary inheritance complexity across domain models in favor of composition and relation tables (maps cleanly to Django ORM and REST resources)
