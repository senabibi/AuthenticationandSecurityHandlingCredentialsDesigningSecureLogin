# 08 - Set Up Your Google OAuth Credentials

To implement "Sign In with Google" in your web application, you must register your app on the Google Cloud Console and generate OAuth credentials (a Client ID and Client Secret). Follow this step-by-step guide to set it up.

---

## Step-by-Step Setup Guide

### 1. Access Google Cloud Console
- Go to the [Google Cloud Console](https://console.cloud.google.com/).
- Sign in with your Google account.

### 2. Create a New Project
- Click on the project dropdown menu (in the top navigation bar, next to the Google Cloud logo).
- Click **"New Project"**.
- Enter a name for your project (e.g., `Secrets-Project`) and click **"Create"**.
- Ensure your newly created project is selected in the project dropdown.

### 3. Configure the OAuth Consent Screen
Before creating OAuth credentials, you must define the consent screen users see when logging in:
- Search for **"OAuth consent screen"** in the top search bar and click it.
- Choose **"External"** as the User Type (so any Google account can test/log in) and click **"Create"**.
- Complete the required fields:
  - **App name**: E.g., `Secrets App`
  - **User support email**: Select your email address.
  - **Developer contact information**: Enter your email address.
- Click **"Save and Continue"**.
- You can skip the "Scopes" and "Test Users" stages by clicking **"Save and Continue"** on those screens.

### 4. Create OAuth Credentials
- Go to the **"Credentials"** tab in the left-hand sidebar.
- Click on **"+ Create Credentials"** at the top and select **"OAuth client ID"**.
- Under **Application type**, select **"Web application"**.
- Name your credential (e.g., `Local Dev Client`).

### 5. Configure Redirect URIs
In the settings of your OAuth client:
- Scroll down to **Authorized JavaScript origins** and click **"+ Add URI"**.
  - Enter: `http://localhost:3000`
- Scroll down to **Authorized redirect URIs** and click **"+ Add URI"**.
  - Enter: `http://localhost:3000/auth/google/secrets`
  > [!IMPORTANT]
  > Make sure the redirect URI matches exactly what you configure in your Passport Google Strategy (`callbackURL`).

### 6. Get Client ID and Client Secret
- Click **"Create"**.
- A modal popup will appear displaying:
  - **Your Client ID**
  - **Your Client Secret**
- Copy both values. They are highly confidential.

### 7. Configure Environment Variables
Create or update your `.env` file in the root of your OAuth application (or secrets project) and paste these values:
```env
GOOGLE_CLIENT_ID=your_actual_client_id_here.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your_actual_client_secret_here
```

---

*Now that you have configured your credentials and environment variables, you are ready to proceed to the next step and write the Google Strategy implementation in code!*
