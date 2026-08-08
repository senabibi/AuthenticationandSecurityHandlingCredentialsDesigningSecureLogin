# 01 - Introduction to Authentication

Welcome to the first step of learning secure user authentication! In this section, we cover the core concepts of authentication, authorization, and the fundamental security risks of early web designs.

## What is Authentication (AuthN)?
**Authentication** is the process of verifying *who* a user is. It answers the question: **"Are you who you say you are?"**
Common methods of authentication include:
- Something you know (password, PIN, security questions)
- Something you have (phone, security key, token)
- Something you are (fingerprint, face recognition, biometrics)

## Authentication vs. Authorization (AuthN vs. AuthZ)
It is crucial to understand the difference between these two terms:
- **Authentication (AuthN)**: Verifies the identity of a user (e.g., logging in with email and password).
- **Authorization (AuthZ)**: Verifies what the user is allowed to do *after* they are authenticated (e.g., whether a logged-in user has permission to delete a post, access admin panels, or edit settings).

```
[ User Logged In ] ---> ( Authentication: Success )
                               |
                               v
                       [ Accessing Resource ] ---> ( Authorization: Allowed? )
```

## The Danger of Plaintext Password Storage
In the early days of the web, systems stored passwords exactly as users typed them—in **plaintext**. 
If a user registered with:
- **Email**: `user@example.com`
- **Password**: `supersecure123`

The database stored:
| id | email | password |
| :--- | :--- | :--- |
| 1 | user@example.com | supersecure123 |

### Why is this highly insecure?
1. **Database Breaches**: If an attacker gains access to the database (via SQL injection, misconfigured backups, or internal leaks), they instantly see everyone's passwords.
2. **Credential Stuffing**: Most people reuse passwords across multiple websites. If website A is breached and stores passwords in plaintext, hackers will try those same email/password combinations on websites B, C, and D (like online banking, social media, or email services).
3. **Internal Trust**: Database administrators or engineers with database access can see and misuse user credentials.

---

*In the next step, we will implement this basic (and insecure) authentication model to understand how register/login flows function on a backend server before we begin securing them.*
