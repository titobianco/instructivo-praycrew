# Sign in with Google

This flow uses Google OAuth authentication, so you don’t need a PrayCrew-specific password.

---

## Prerequisites

- Have an active Google account.  
- Have accepted PrayCrew’s permission during the OAuth flow.

---

## Steps

1. On the main login screen, click **Sign in with Google**.  
2. You will be redirected to Google; if you aren’t signed in, enter your account.  
3. Google will ask you to **allow** PrayCrew to access your basic profile (email and name).  
4. After granting consent, you will automatically return to PrayCrew’s Dashboard, already signed in.

---

## Screenshots

![“Continue with Gmail” button](assets/img/en/login-google-boton.jpg)  
*“Continue with Gmail” button on the start screen.*

![Google account chooser](assets/img/en/login-google-chooser.jpg)  
*Android native dialog to choose the Google account.*

![Google consent](assets/img/en/login-google-consent.jpg)  
*Consent screen: “Allow Google to sign you in to PrayCrew”.*

---

## Common errors

| Common errors | Reason                         | Solution                                 |
|---------------|--------------------------------|------------------------------------------|
|               | Invalid request                 | Refresh the page and try again.          |
|               | Token denied or expired         | Re-authorize in Google.                  |
|               | User not registered in PrayCrew | Complete registration first with the same email. |

