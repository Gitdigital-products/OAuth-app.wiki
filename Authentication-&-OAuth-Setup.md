# 🔐 Authentication & OAuth Setup Guide
This guide explains how GitDigital Products handles user sessions and secure data access using OAuth 2.0. To maintain a "trust-less" and secure environment, we utilize the GitHub identity provider to verify users without storing sensitive passwords.
🏗️ The OAuth Flow
GitDigital uses the Authorization Code Flow. This ensures that the user's credentials never touch our servers.
 * Request: User clicks "Login" on gitdigital-products.github.io.
 * Redirect: User is sent to GitHub's secure authorization page.
 * Callback: After approval, GitHub redirects the user back to our site with a temporary code.
 * Exchange: Our backend (or serverless proxy) exchanges that code for an access_token.
🛠️ Application Credentials
If you are setting up a development environment or a fork of this project, use these settings in your GitHub Developer Dashboard.

| Parameter | Production Value | Development Value |
|---|---|---|
| Application Name | GitDigital Products | GitDigital-Dev |
| Homepage URL | https://gitdigital-products.github.io | http://localhost:3000 |
| Authorization Callback URL | https://gitdigital-products.github.io/callback | http://localhost:3000/callback |

🔑 Requested Scopes
We keep permissions to the absolute minimum required for functionality:
 * read:user: To display your GitHub profile and avatar on the dashboard.
 * user:email: To send digital product delivery receipts and license keys.
 * repo (optional): Only requested if a product requires automated repository access (e.g., private code templates).
🛡️ Security Best Practices
> [!IMPORTANT]
> Never commit your CLIENT_SECRET to the repository.
> 
 * Environment Variables: Always store secrets in a .env file locally or in GitHub Actions Secrets for deployment.
 * State Parameter: We utilize a unique state string in the request to prevent Cross-Site Request Forgery (CSRF) attacks.
 * Token Storage: Access tokens should be stored in HttpOnly cookies or secure session storage, never in plain localStorage.
🚀 Troubleshooting
 * Mismatched Redirect URI: Ensure your redirect_uri in the code exactly matches the one registered in the GitHub Developer settings (including the https://).
 * Invalid Scopes: If a user cannot access a product, check if they granted all required scopes during the initial popup.
