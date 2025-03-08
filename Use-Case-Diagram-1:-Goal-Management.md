```plantuml
@startuml
left to right direction

actor User

actor Mentor

rectangle "System " {
rectangle "Goal Management" {
    usecase "View own Goals" as UC1
    usecase "Set Goal" as UC2
    usecase "Set Goal Limit" as UC3
    usecase "Select Goal Type" as UC4
    usecase "Update Goal" as UC5
    usecase "Delete Goal" as UC6
    usecase "Restart Goal" as UC7
    usecase "Update Goal Progress" as UC8
    usecase "View Goal Details" as UC11
}

rectangle "Mentor Actions" {
    usecase "View Mentee Goals" as UC9
    usecase "Select Mentee" as UC10
}

    }

User  <|--  Mentor
Mentor --> UC9
UC9 ..> UC10 : <<include>>
UC2 ..> UC10 : <<extends>>
UC2 ..> UC3 : <<include>>
UC2 ..> UC4 : <<include>>
UC2 ..> UC1 : <<extends>>
User --> UC1
UC11 ..> UC1: <<extends>>
UC11 ..> UC10: <<extends>>
UC5 ..> UC1: <<extends>>
UC6 ..> UC5
UC7 ..> UC5
UC8 ..> UC5


@enduml

```


