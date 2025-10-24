# Sequence Diagram: Login and Registration
You can visit the corresponding use-case diagram via [this link](https://github.com/bounswe/bounswe2025group2/wiki/Use-Case-Diagram-:-Login-&-Registration).
The **password reset flow** is also included, as it is directly connected to the login process.  
The complete unified sequence diagram is shown below.
## Registration Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App (RegisterView)
    participant Auth as RegistrationService
    participant Email as Django Email Backend
    participant Token as Token Utility
    participant DB as Django ORM

    User ->> UI: Submit registration form (email, username, password)
    UI ->> Auth: register(request)
    Auth ->> Token: generate_token(user)
    Token -->> Auth: return token
    Auth ->> Email: send_mail(email, verification_link_with_token)
    Email ->> User: Email with verification link

    User ->> UI: Click verification link (uidb64, token)
    UI ->> Auth: verify_email(uidb64, token)
    Auth ->> Token: decode_uid(uidb64)
    Token -->> Auth: return uid
    Auth ->> DB: get_user_by_id(uid)

    alt User exists and token is valid
        Auth ->> Token: check_token(user, token)
        Token -->> Auth: token valid
        Auth ->> DB: user.is_active = True
        DB -->> Auth: User saved
        Auth ->> UI: Return success response
        UI ->> User: Display "Email verified. Registration successful."
    else Invalid token or user not found
        Auth ->> UI: Return error response
        UI ->> User: Display "Invalid or expired verification link"
    end



```


## Login Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App (LoginView)
    participant Auth as LoginService
    participant DB as Django ORM

    User ->> UI: Submit login form (username, password)
    UI ->> Auth: user_login(request)
    Auth ->> DB: get_user_by_username(username)
    DB -->> Auth: user found

    alt User exists and password is correct
        Auth ->> DB: Check user.is_active
        DB -->> Auth: user.is_active (True/False)
        
        alt User is active
            Auth ->> UI: Return success response (login successful)
            UI ->> User: Display "Login successful."
        else User not active
            Auth ->> UI: Return error response (verify email)
            UI ->> User: Display "Please verify your email first."
        end

    else Invalid credentials
        Auth ->> UI: Return error response (invalid credentials)
        UI ->> User: Display "Invalid credentials."
    end
```


## Password Reset Flow

```mermaid
sequenceDiagram
    participant User
    participant UI as Web App (PasswordResetView)
    participant Auth as PasswordResetService
    participant Email as Django Email Backend
    participant Token as Token Utility

    User ->> UI: Submit password reset form (email)
    UI ->> Auth: request_password_reset(email)
    Auth ->> Token: generate_password_reset_token(user)
    Token -->> Auth: return token
    Auth ->> Email: send_mail(email, password_reset_link_with_token)
    Email ->> User: Email with password reset link

    User ->> UI: Click password reset link (uidb64, token)
    UI ->> Auth: reset_password(uidb64, token, new_password)
    Auth ->> Token: decode_uid(uidb64)
    Token -->> Auth: return uid
    Auth ->> DB: get_user_by_id(uid)

    alt User exists and token is valid
        Auth ->> Token: check_token(user, token)
        Token -->> Auth: token valid
        Auth ->> DB: update_password(user, new_password)
        DB -->> Auth: Password updated
        Auth ->> UI: Return success response
        UI ->> User: Display "Password reset successful."
    else Invalid token or user not found
        Auth ->> UI: Return error response
        UI ->> User: Display "Invalid or expired password reset link"
    end

```
