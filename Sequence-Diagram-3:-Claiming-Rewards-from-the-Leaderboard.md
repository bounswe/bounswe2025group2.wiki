These are the two diagrams related to a user claiming their rewards from the leaderboard. <br/>
You can find the relevant use case diagram [here](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-3:-Claiming-Reward-through-Leaderboard).
## User Participating in a Challenge
```mermaid
sequenceDiagram
    actor User
    participant Server as System Server
    participant Trackers as External Trackers
    participant SocialMedia as Social Media API

    User ->> Server: participateChallenge(userID, challengeID)
    Server ->> User: notifyUser(userID, Challenge participation recorded)
    Server ->> Trackers: recordPerformance(userID, challengeID, activityType, duration, distance)
    
    alt Successful performance data retrieval
        Trackers -->> Server: sendPerformanceData(userID, performanceMetrics)
    else Performance data error
        Trackers -->> Server: error: Performance data retrieval failed
    end
    
    opt Optional Social Media Sharing
        Server ->> SocialMedia: shareResults(userID, challengeID, platform, resultData)
        alt Successful share
            SocialMedia -->> Server: confirmShare(status, platform)
        else Sharing failure
            SocialMedia -->> Server: error: Share failed
        end
    end
```
## User Claiming Their Rewards from the Leaderboard
```mermaid
sequenceDiagram
    actor User
    participant Server as System Server

    User ->> Server: claimReward(userID, challengeID)
    Server ->> Server: validateLeaderboardPosition(userID, challengeID)
    note over Server: Internal process to validate leaderboard position
    
    alt Validation successful
        Server ->> User: notifyUser(userID, "Reward validated")
        Server ->> User: rewardUser(userID, rewardType)
    else Validation failed
        Server ->> User: notifyUser(userID, "Reward claim denied: Leaderboard criteria not met")
    end
```