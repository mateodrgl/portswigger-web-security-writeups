# Username enumeration via different responses

* **Platform:** PortSwigger Web Security Academy
* **Category:** Server-Side Vulnerabilities / Authetication
* **Difficulty:** Apprentice
* **Tools Used:** Burp Suite Community Edition (Proxy, Intruder)

---

## 1. Executive Summary
This lab contains an authentication vulnerability where the login functionality returns subtly different error messages depending on whether a submitted username exists in the system. By automating login requests with **Burp Intruder**, an attacker can determine a valid username and subsequently brute-force its password to compromise the user account.
---

## 2. Vulnerability Analysis
* **Vulnerable Endpoint / Parameter:** `POST /login` (`username` and `password` parameters)
* **Root Cause:** Instead of returning a uniform, generic error message for all failed login attempts, the application leaks account existence by responding with `"Invalid username"` when the username does not exist, and `"Incorrect password"` when a valid username is paired with a wrong password.

---

## 3. Exploitation Steps
1. Attempt a login with arbitrary credentials (e.g., `test:test`) while proxying traffic through **Burp Suite**.
2. Locate the `POST /login` request in **Burp Proxy > HTTP history** and send it to **Burp Intruder**.
3. **Username Enumeration:**
	• In **Intruder**, clear all default payload positions and mark only the `username` parameter (`username=§test§&password=test`), keeping the attack type set to **Sniper**.
	• Load the provided candidate usernames wordlist into the **Payloads** tab and start the attack.
	• Sort the results by **Length** (or search responses) to identify the single request that returns `"Incorrect password"` instead of `"Invalid username"`.
4. **Password Brute-Force:**
	• Return to **Intruder**, set the identified valid username as static, and mark only the `password` parameter (`username=<valid_user>&password=§test§`).
	• Load the provided candidate passwords wordlist and run the attack.
	• Sort by **Status code** to find the `302 Found` redirect indicating a successful login.
5. Log in to the application via the browser using the discovered valid username and password to solve the lab.

![Burp Intruder Proof](./images/08-authentication-proof.png)

---

## 4. Security Impact
* **Account Enumeration:** Attackers can harvest a verified list of active usernames, significantly reducing the search space required for credential-stuffing or brute-force attacks.
* **Account Takeover:** Combined with weak password policies or missing rate-limiting, attackers can gain unauthorized access to user accounts.
---

## 5. Remediation
* **Primary Fix (Generic Error Messages):** Return an identical, generic error message (e.g., *"Invalid username or password")* along with identical HTTP status codes and response times regardless of whether the username or password was incorrect.
* **Defense in Depth:** Implement rate-limiting, progressive delays, or temporary account lockouts after multiple failed login attempts, and enforce strong password policies alongside Multi-Factor Authentication (MFA).
