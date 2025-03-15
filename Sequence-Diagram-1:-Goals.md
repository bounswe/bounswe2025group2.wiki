Below, you can find the sequence diagrams for the Goal mechanism. You can also visit [this page](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-1:-Goal-Management) for the use case diagrams of the goal mechanism in order to understand what they are actually used for.

----


## User Setting a Goal

```mermaid
sequenceDiagram
    actor User as Registered User
    participant Goal as Goal
    participant DB as Database

    User ->> Goal: setGoal(goal_type, goal_limit)

    rect rgb(40, 40, 40)

    alt Valid type and limit provided
        Goal ->> DB: saveGoal(goal_type, goal_limit)
        DB -->> Goal: success: goal saved
        Goal -->> User: return success

    else Invalid input or error
        DB -->> Goal: error: save error
        Goal -->> User: return error

    end

    end


```
----

## User Updating a Goal
```mermaid

sequenceDiagram
    actor User as Registered User
    participant Goal as Goal
    participant DB as Database

    User ->> Goal: updateGoal(action, quantity, id)

    rect rgb(40, 40, 40)

    alt Adding Valid Progress
        Goal ->> DB: progressGoal(quantity, id)
        DB -->> Goal: success: goal updated
        Goal -->> User: return success

    else Successfully Restarting Goal
        Goal ->> DB: restartGoal(id)
        DB -->> Goal: success: goal restarted
        Goal -->> User: return success

    else Successfully Deleting Goal
        Goal ->> DB: deleteGoal(id)
        DB -->> Goal: success: goal deleted
        Goal -->> User: return success

    else Else
        DB -->> Goal: error: update error
        Goal -->> User: return error
    end

    end

```


----

## Mentor Setting a Goal for His/Her Mentee
```mermaid
sequenceDiagram
    actor User as Registered User
    participant Goal as Goal
    participant DB as Database

    User ->> Goal: seeMenteeGoals(user_id)
    Goal ->> DB: getMenteeGoals(user_id)
    DB -->> Goal: Goals of the users which are mentored by the user
    Goal -->> User: Goals of the users which are mentored by the user

    User ->> Goal: setMenteeGoal(mentee_id, goal_type, goal_limit)

    rect rgb(40, 40, 40)
    
    alt Valid type and limit provided
        Goal ->> DB: saveGoal(mentee_id, goal_type, goal_limit)
        DB -->> Goal: success: goal saved
        Goal -->> User: return success
    else Invalid type or limit
        DB -->> Goal: error: save error
        Goal -->> User: return error
    end
    end


```