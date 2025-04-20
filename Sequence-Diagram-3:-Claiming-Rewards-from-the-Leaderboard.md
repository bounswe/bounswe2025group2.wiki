These are the two diagrams related to a user claiming their rewards from the leaderboard. <br/>
You can find the relevant use case diagram [here](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-3:-Claiming-Reward-through-Leaderboard).
## User Participating in a Challenge
Functions that couldn't be found in Class Diagram: shareResults().
```mermaid
sequenceDiagram
    actor User
    participant Server as System Server
    participant Trackers as External Trackers
    participant SocialMedia as Social Media API

    User ->> Server: joinChallenge(challenge)
    Server ->> User: sendNotification(user, "Challenge participation recorded.")
    Server ->> Trackers: joinChallenge(user)
    
    alt Successful performance data retrieval
        Trackers -->> Server: trackProgress(user)
    else Performance data error
        Trackers -->> Server: error: Performance data retrieval failed
    end
    
    opt Optional Social Media Sharing
        Server ->> SocialMedia: shareResults(user, challenge, platform, resultData)
        alt Successful share
            SocialMedia -->> Server: log: Share accomplished
        else Sharing failure
            SocialMedia -->> Server: error: Share failed
        end
    end
```
## User Claiming Their Rewards from the Leaderboard
Functions that couldn't be found in Class Diagram: claimReward().
```mermaid
sequenceDiagram
    actor User
    participant Server as System Server

    User ->> Server: claimReward(user, challenge)
    Server ->> Server: getRanking(user)
    note over Server: Internal process to validate leaderboard position
    
    alt Validation successful
        Server ->> User: sendNotification(user, "Reward validated")
        Server ->> User: Badge.assignToUser(user)
    else Validation failed
        Server ->> User: sendNotification(user, "Reward claim denied: Leaderboard criteria not met")
    end
```