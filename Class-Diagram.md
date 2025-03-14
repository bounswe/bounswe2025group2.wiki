```mermaid
classDiagram
    class User {
        - String username
        - String email
        - String password
        - List~Badge~ allBadges
        - List~Challenge~ allChallenges
        - List~Goal~ allGoals
        - List~String~ archivedPosts
        - List~Notification~ notifications
        + register()::int
        + login()::int
        + logout()::int
        + editProfile(Map~String changeFileds, String changeValues~ changes)::int
        + joinChallenge(Challenge challenge)::int
        + trackProgress(Challenge challenge)::int
        + getUserInfo()::Map~String fields, String values~ info
        + getArchivedForumThreads()::List~String~ archivedPosts
        + getNotifications()::List~Notification~ notifications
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
        + updateProfile(Map~String changeFileds, String changeValues~ changes)::int
        + updateChallanges(Map~Challange changedChallanges, String changeValues~ changes)::int
        + updateGoals(Map~Goal changedGoals, String changeValues~ changes)::int
        + updateInterests(Map~String changeFileds, String changeValues~ changes)::int
        + follow()::int
        + block()::int
        + mute()::int
        + getProfileInfo()::Map~String fields, String values~ info
        + getFollows()::List~String~ usernames
        + getFollowers()::List~String~ usernames
        + getForumThreads()::List~String~ posts
        + loadImage()::int
    }

    class Badge {
        - String name
        - String description
        - String icon
        + getBadgeInfo()::int
        + assignToUser(User user)::int
        + loadImage()::int
    }

    class Mentor {
        - List~String~ activeMentees
        - List~String~ pastMentees
        - List~Feedback~ givenFeedbacks
        + setGoals(String username_mentee, Goal goal)
        + trackMenteeProgress(String username_mentee)
        + provideFeedback(String username_mentee, String feedback)
        + getActiveMentees()::List~String~ activeMentees
        + getPastMentees()::List~String~ pastMentees
        + updateMentees(Map~String fields, String values~)::int
        + getGivenFeedbacks()::List~Feedback~ givenFeedbacks
    }

    class Coach {
        - List~String~ verificationData
        + getVerificationData()::List~String~ verificationData
    }

    class Mentee {
        - List~String~ activeMentors
        - List~String~ pastMentors
        - List~String~ activeCoaches
        - List~String~ pastCoaches
        - List~Feedback~ feedbacks
        + getActiveMentors()::List~String~ activeMentors
        + getPastMentors()::List~String~ pastMentors
        + getActiveCoaches()::List~String~ activeCoaches
        + getPastCoaches()::List~String~ pastCoaches
        + updateCoachesAndMentors(Map~String fields, String values~)::int
        + getFeedbacks()::List~Feedback~ feedbacks
    }

    class Feedback {
        - String content
        - boolean isRead
        + getContent()::String content
        + isRead()::Boolean isRead
    }

    class SearchDirectory {
        - List~String~ displayedResults
        + getSearchResults(Map~String filters, String values~)::List~String~ displayedResults
    }

    class Challenge {
    - String name
    - String type
    - Date startDate
    - Date endDate
    - String status
    - ListUser participants
    + joinChallenge(User user) : void
    + trackProgress(User user) : void
    }

    class Milestone {
        - String description
        - Date targetDate
        - boolean achieved
        + markAchieved() : void
    }

    Collapse
    class Goal {
        - String type
        - String metric
        - double targetValue
        - double currentValue
        - String status
        + updateProgress(double newValue) : void
        + restartGoal() : void
    }

    class Leaderboard {
        - Challenge challenge
        - Map~User, Double~ rankings
        - Date lastUpdated
        + updateRanking(User user, double value) : void
        + getRanking(User user) : int
        + filterRankings(String criteria) : List~User~
        + resetRanking() : void
        + animateRankingUpdate() : void
    }

    class Chat {
        - String chatId
        - List~User~ participants
        - List~Message~ messages
        + addMessage(Message message) : void
        + getChatHistory() : List~Message~
        + sendReadReceipt(Message message) : void
        + startGroupChat(List~User~ participants) : void
        + addReaction(Message message, String reaction) : void
        + setTypingIndicator(User user, boolean isTyping) : void
    }

    class Message {
        - String content
        - Date timestamp
        - User sender
        + addReaction(String reaction) : void
    }

    class Forum {
        +List~Thread~ threads
        +createThread(Thread thread) "void"
        +deleteThread(Thread thread) "void"
        +getThreads() List~Thread~
        +searchThreads(String keyword) List~Thread~
    }
    
    class Thread {
        -String threadId
        -String title
        -Post rootPost
        -List~String~ tags
        +editThread(String newTitle) void
        +deleteThread() void
    }

    class Post {
        -String postId
        -String content
        -User author
        -Date createdAt
        -int upvotes
        -int downvotes
        -List~Post~ replies
        +reply(Post reply) void
        +editPost(String newContent) void
        +deletePost() void
        +upvote() void
        +downvote() void
        +reportPost() void
    }

    class ForumAdmin {
        -String adminId
        -List~Thread~ reportedThreads
        +moderateThread(Thread thread) void
        +moderatePost(Post post) void
        +deleteThread(Thread thread) void
        +deletePost(Post post) void
        +suspendUser(User user) void
    }

    class Notification {
        -String notificationId
        -User recipient
        -String message
        -boolean isRead
        -Date timestamp
        +markAsRead() void
    }

    class NotificationSystem {
        -List~Notification~ notifications
        +sendNotification(User recipient, String message) void
        +getNotifications(User user) List~Notification~
        +markAllAsRead(User user) void
    }

    class User {
        -String userId
        -String username
        -String email
        -Profile profile
        -List~Notification~ notifications
        +createThread(String title, String content) void
        +postInThread(Thread thread, String content) void
        +replyToPost(Post parentPost, String content) void
        +upvotePost(Post post) void
        +downvotePost(Post post) void
        +reportPost(Post post) void
        +receiveNotification(Notification notification) void
    }

    Forum "1" --> "0..*" Thread : has
    Thread "1" --> "1" Post : rootPost
    Post "1" --> "0..*" Post : replies
    Thread "1" --> "1" User : created by
    Post "1" --> "1" User : written by
    Thread "0..*" --> "1" ForumAdmin : moderated by
    Post "0..*" --> "1" ForumAdmin : moderated by
    User "1" --> "0..*" Notification : receives
    NotificationSystem "1" --> "0..*" Notification : manages
    Notification "1" --> "1" User : sent to

    Challenge --> "0..*" Goal : "has" 
    Challenge --> Leaderboard : "tracked by"
    Chat --> "0..*" Message
    User "1" -- "1" Profile : has
    User "1" -- "0..*" Badge : has
    User <|-- Mentor
    User <|-- Mentee
    Mentor <|-- Coach
    Mentor "1" -- "0..*" Feedback : sends
    Coach "1" -- "0..*" Feedback : sends
    Mentee "0..*" -- "1" Feedback : receives
    User "1" -- "0..*" SearchDirectory : uses
```