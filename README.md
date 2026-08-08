# Authentication and Security

### Handling Credentials & Designing a Secure Login Flow

Welcome to the **Authentication and Security** learning repository. This project consolidates six progressive levels of web security implementation, demonstrating the evolution of credentials management from simple plaintext storage to modern Google OAuth 2.0 and user secrets management.

---

## 🗺️ Progression of Authentication

Below is a breakdown of each stage of implementation, showing how security is layered on at each step:

| Folder / Step | Security Level | Primary Technology | Description | Status |
| :--- | :--- | :--- | :--- | :--- |
| [**`01 - Introduction`**](./01%20-%20Introduction%20to%20Authentication) | Conceptual | None | Theory of Authentication vs. Authorization & Plaintext flaws | 📖 Guide |
| [**`02 - Plaintext Login`**](./02%20-%20Registering%20Users%20with%20Email%20and%20Password) | ❌ Insecure (Level 1) | Node.js, Express, PG | Credentials stored in database as plaintext | 💻 Code |
| [**`03 - Basic Encryption`**](./03%20-%20Encryption%20and%20Hashing) | ⚠️ Weak (Level 2) | MD5 Hashing | Basic hashing. Susceptible to dictionary & rainbow table attacks | 💻 Code |
| [**`04 - Hacking Concepts`**](./04%20-%20How%20to%20Hack%20Passwords) | Conceptual | None | Understanding brute-force, dictionary attacks, & rainbow tables | 📖 Guide |
| [**`05 - Salting & Hashing`**](./05%20-%20for%20Improved%20Encryption) | 🛡️ Secure (Level 2b) | Bcrypt | Password salting & key stretching (slowing down hash calculation) | 💻 Code |
| [**`06 - Sessions & Cookies`**](./06%20-%20Managing%20Cookies%20and%20Sessions) | 🛡️ Secure (Level 3) | Passport.js, Express-Session | Session state management & cookie persistence | 💻 Code |
| [**`07 - Environment Vars`**](./07%20-%20Hide%20your%20Secrets%20with%20Environment%20Variables) | 🛡️ Secure (Level 4) | Dotenv (`.env`) | Keeping sensitive database/session credentials out of source code | 💻 Code |
| [**`08 - OAuth Setup Guide`**](./08%20-%20Set%20up%20your%20Google%20OAuth%20Credentials) | Conceptual | Google Cloud Console | Registering client applications for external identity providers | 📖 Guide |
| [**`09 - Google OAuth`**](./09%20-%20OAuth:%20Implement%20%22Sign%20In%20with%20Google%22) | 🏆 Production (Level 5) | Passport-Google-OAuth2 | Delegating authentication to Google (Passwordless login) | 💻 Code |
| [**`10 - Secrets Submission`**](./10%20-%20Let%20Users%20Submit%20Secrets) | 🏆 Full App (Level 6) | Full Stack Integration | Authenticated users can submit, retrieve, and display private secrets | 💻 Code |

---

## 🛠️ Prerequisites & Local Setup

### 1. PostgreSQL Database Setup
Ensure you have PostgreSQL running. Run the following queries to set up the necessary table and columns:

```sql
-- 1. Create the base user table
CREATE TABLE users(
  id SERIAL PRIMARY KEY,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(100)
);

-- 2. Add secret column (For step 10 - Secrets Submission)
ALTER TABLE users ADD COLUMN secret TEXT;
```

### 2. Environment Variables Configuration
For projects from Level 4 (`07`) onwards, you must configure a `.env` file. Create a file named `.env` in the root of the project you want to run, using this template:

```env
PG_USER=postgres
PG_HOST=localhost
PG_DATABASE=secrets
PG_PASSWORD=your_postgres_password
PG_PORT=5432
SESSION_SECRET=YourSuperLongRandomSessionSecretWord
GOOGLE_CLIENT_ID=your_google_oauth_client_id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_google_oauth_client_secret
```

---

## 🚀 Running Any Project Locally

To run any of the codebases, follow these commands in your terminal:

1. Navigate to the desired folder:
   ```bash
   cd "path/to/Authentication and Security - Handling Credentials & Designing a Secure Login/02 - Registering Users with Email and Password"
   ```
2. Install the node package dependencies:
   ```bash
   npm install
   ```
3. Start the node server:
   ```bash
   node index.js
   ```
4. Access the web app in your browser at:
   `http://localhost:3000`

---

## 🔒 Summary of Security Best Practices Demonstrated
1. **Never store plaintext passwords**: Always use strong cryptographic hashing.
2. **Never roll your own hashing algorithm**: Use trusted libraries like `bcrypt`.
3. **Use unique salting and sufficient cost factor**: Prevents rainbow tables and brute force attacks.
4. **Leverage secure session management**: Protect session IDs and prevent session hijacking.
5. **Keep secrets out of version control**: Always use `.env` files and add them to `.gitignore`.
6. **Prefer OAuth where possible**: Reduces password fatigue for users and delegates high-security login flows to specialized identity providers (like Google).
