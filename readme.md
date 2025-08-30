# Keycloak OIDC PoC — Pure PKCE

## 1. Purpose

This project is a **minimal proof-of-concept site** that demonstrates how to implement **OIDC login with Keycloak** using the **Authorization Code Flow with PKCE**, without relying on the Keycloak JavaScript adapter.\
It is intended for developers who want a lightweight example to test login flows, inspect issued tokens, and understand how PKCE works end-to-end.

***

## 2. Installation / How to Run

1. Clone or download this repository.

2. Start a simple HTTP server in the folder that contains `index.html`. For example:

   ```bash
   python3 -m http.server 3000 --bind 127.0.0.1
   ```
   or any other webserver

3. Open the app in your browser:

   ```
   http://127.0.0.1:3000/index.html
   ```

**Requirements:**

* A Keycloak server (or any OIDC provider) accessible from your machine.

* A public client in your Keycloak realm with **Standard Flow ON** and **PKCE S256 enabled**.

* Valid redirect URIs configured in Keycloak, e.g. `http://127.0.0.1:3000/index.html`.

***

## 3. How to Use

* At the top of the page, fill in:

  * **Issuer URL** (e.g., `http://localhost:8080` for a local keycloak instance)

  * **Realm** (e.g., staging)

  * **Client ID**

  * **Redirect URI** The url your hosting this demo, like `http://localhost:3000/index.html`

* These values are stored in your browser’s `localStorage` so they persist across redirects.

* Click **“Login with OIDC”**:

  * You’ll be redirected to Keycloak.

  * After login, you’ll return to this page, tokens are exchanged, and your basic user info will be displayed.

* Click **“Refresh token”** to reload the user profile from the stored access token.

* Click **“Logout”** to perform a real RP-initiated logout at the Keycloak server and return to your redirect URI.

***

## 4. License
MIT License
