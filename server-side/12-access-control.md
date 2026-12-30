# User ID controlled by request parameter with password disclosure

* **Platform:** PortSwigger Web Security Academy
* **Category:** Server-Side Vulnerabilities / Access Control
* **Difficulty:** Apprentice
* **Tools Used:** Web Browser, Browser Developer Tools (Inspect Element / Page Source)

---

## 1. Executive Summary
This lab contains an Insecure Direct Object Reference (IDOR) vulnerability on the user account page, compounded by sensitive data disclosure in the HTML response. By modifying the `id` query parameter directly in the browser's URL bar to `administrator`, an authenticated standard user can view the administrator's profile page, extract their pre-filled password using Browser Developer Tools, log in as the administrator, and delete the target user (`carlos`).

---

## 2. Vulnerability Analysis
* **Vulnerable Endpoint / Parameter:** `GET /my-account?id=wiener`
* **Root Cause:**
 1. **Broken Access Control (IDOR):** The backend relies directly on the user-controllable `id` parameter in the URL to determine which account data to fetch, rather than verifying the identity of the currently authenticated user via their server-side session token.
 2. **Sensitive Data Exposure:** The application populates the current user's password directly into a masked HTML input field (`type="password"`) in the page markup, making the plaintext value readable in the DOM.

---

## 3. Exploitation Steps
1. Log in to the application using the provided valid credentials (`wiener:peter`) and navigate to My account (`/my-account?id=wiener`).
2. Modify the `id` query parameter directly in the browser's address bar from `wiener` to `administrator` and load the page.
3. Right-click the masked password field on the administrator's profile page and select **Inspect** to open **Browser Developer Tools** (or view the page source).
4. Locate the `<input type="password" name="password" value="...">` element in the DOM and copy the plaintext administrator password from the value attribute.
5. Log out of the `wiener` account, log in as `administrator` using the extracted password, navigate to the **Admin panel**, and delete the user `carlos` to solve the lab.

![DevTools Proof](./images/12-access-control-proof.png)

---

## 4. Security Impact
* **Full Privilege Escalation / Account Takeover:** Any low-privileged authenticated user can read other users' profile details and compromise the `administrator` account, leading to full administrative control over the application.
* **Confidentiality & Integrity Loss:** Compromising the admin account allows unauthorized deletion of user accounts and manipulation of application data.

---

## 5. Remediation
* **Primary Fix (Enforce Server-Side Session Checks):** Do not rely on client-supplied parameters like `?id=` to identify the current user. Instead, retrieve the user's identity and role strictly from the authenticated server-side session object.
* **Never Return Passwords to the Client:** Applications should never store passwords in plaintext or send password values back in HTTP responses, even inside masked `<input type="password">` fields. Password update forms should always render empty input fields.
