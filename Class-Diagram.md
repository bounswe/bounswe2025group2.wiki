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

    class ChallengeParticipant {
        - double current_value
        - DateTime joined_at
        - DateTime last_updated
        - DateTime finish_date
        + updateProgress(double added_value) void
        + getCurrentProgress() double
        + getCompletionPercentage() double
        + hasCompleted() boolean
        + getDaysParticipating() int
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
    UserWithType "1" --* "1" Profile : has

    %% One-to-Many Relationships
    UserWithType "1" --o "*" FitnessGoal : has
    UserWithType "1" --o "*" Challenge : creates
    UserWithType "1" --o "*" Thread : authors
    UserWithType "1" --o "*" Comment : writes
    UserWithType "1" --o "*" Subcomment : writes
    UserWithType "1" --o "*" Vote : makes
    UserWithType "1" --o "*" Notification : receives
    UserWithType "1" --o "*" AiTutorChat : has

    %% Many-to-Many Relationships (through ChallengeParticipant)
    Challenge "1" --o "*" ChallengeParticipant : has
    ChallengeParticipant "*" --o "1" UserWithType : participates

    %% One-to-Many Forum Relationships
    Forum "1" --o "*" Thread : contains
    Thread "1" --o "*" Comment : has
    Comment "1" --o "*" Subcomment : has

    %% One-to-Many AI Chat Relationships
    AiTutorChat "1" --o "*" UserAiMessage : contains
    AiTutorChat "1" --o "*" AiTutorResponse : contains

    class Vote {
        <<enumeration>>
        UPVOTE
        DOWNVOTE
    }

    class Notification {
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

    class FitnessGoal {
        <<enumeration>>
        WALKING_RUNNING
        WORKOUT
        CYCLING
        SWIMMING
        SPORTS
    }