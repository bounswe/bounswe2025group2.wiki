# Sequence Diagram: Login and Registration
You can visit the corresponding use-case diagram via [this link](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-:-Login-&-Registration). The reset password flow is included because it is directly related to login process. You can find the sequence diagram below.

## Registration Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App
    participant Auth as Auth Service
    participant DB as Database
    participant Email as Email Service

    User ->> UI: Enter registration details
    UI ->> Auth: Send registration request
    Auth ->> Email: Send email verification code
    Email ->> User: Receive verification code


    User ->> UI: Enter verification code
    UI ->> Auth: Verify code

    alt Code is Correct
        Auth ->> DB: Store user details
        DB ->> Auth: Confirm storage
        Auth ->> UI: Show "Email verified. Registration successful."
        UI ->> User: Display success message
    else Code is Incorrect
        Auth ->> UI: Show "Invalid verification code."
        UI ->> User: Display "Incorrect code. Please try again."
    end
```


## Login Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App
    participant Auth as Auth Service
    participant DB as Database

    User ->> UI: Enter username & password
    UI ->> Auth: Authenticate user
    Auth ->> DB: Verify credentials

    alt Correct Password
        DB ->> Auth: Return success
        Auth ->> UI: Send login success
        UI ->> User: Display dashboard
    else Wrong Password
        DB ->> Auth: Return failure
        Auth ->> UI: Send error message
        UI ->> User: Display "Incorrect password" message
    else User Not Found
        DB ->> Auth: Return failure
        Auth ->> UI: Send error message
        UI ->> User: Display "User does not exist" message
    end
```


## Password Reset Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App
    participant Auth as Auth Service
    participant DB as Database
    participant Email as Email Service

    User ->> UI: Click "Forgot Password"
    UI ->> Auth: Request password reset
    Auth ->> DB: Check if user exists

    alt User Exists
        DB ->> Auth: Return user data
        Auth ->> Email: Send verification code
        Email ->> User: Receive verification code
        User ->> UI: Enter verification code
        UI ->> Auth: Verify code

        alt Code is Correct
            Auth ->> UI: "Verification successful. Enter new password."
            UI ->> User: Open password reset page
            User ->> UI: Enter new password
            UI ->> Auth: Send new password
            Auth ->> DB: Update password
            DB ->> Auth: Confirm update
            Auth ->> UI: Show "Password successfully reset"
            UI ->> User: Display "Password reset successful. You can now log in."
        else Code is Incorrect
            Auth ->> UI: Show "Invalid verification code. Password reset failed."
            UI ->> User: Display "Incorrect verification code. Please restart the process."
        end
    else User Not Found
        Auth ->> UI: Show "User not found. Please check your username."
        UI ->> User: Display "Incorrect username. Please try again."
    end
```
