# [Lab Title]

* **Platform:** PortSwigger Web Security Academy
* **Category:** Server-Side Vulnerabilities / [Topic]
* **Difficulty:** Apprentice / Practitioner
* **Tools Used:** Burp Suite Community Edition, Browser DevTools

---

## 1. Executive Summary
*Briefly describe the vulnerability and the goal of the lab in 1–2 sentences.*
> [**Example:** This lab contains a SQL injection vulnerability in the product category filter. By manipulating the `category` URL parameter, an attacker can bypass application logic and retrieve unreleased products from the database.]

---

## 2. Vulnerability Analysis
*Explain **why** the application is vulnerable and what happens under the hood.*
* [**Vulnerable Endpoint / Parameter:** `GET /filter?category=Gifts`]
* [**Root Cause:** User input from the `category` parameter is concatenated directly into a backend SQL query without sanitization or parameterization.]

---

## 3. Exploitation Steps
*Provide a clear, step-by-step walkthrough so anyone could reproduce your findings.*

[1. Intercept the request to `/filter?category=Gifts` using **Burp Proxy** and send it to **Burp Repeater**.]
[2. Test for SQL injection by appending a single quote (`'`) to the parameter value (`category=Gifts'`), which triggers a `500 Internal Server Error`.]
[3. Modify the payload to alter the query logic so the condition always evaluates to true]
   ```http
   GET /filter?category=Gifts'+OR+1=1-- HTTP/1.1
   ```
[4. Forward the modified request and verify in the response that hidden items are now displayed.]

*(Optional: Add a screenshot of your Burp Repeater request/response here using `![Burp Repeater Proof](./images/lab01-proof.png)`)*

---

## 4. Security Impact
*Explain the real-world business risk if this existed in a production app.*
* [**Confidentiality:** Unauthorized users can access sensitive or unpublished data.]
* [**Data Integrity:** Depending on database permissions, attackers could potentially modify or delete records.]

---

## 5. Remediation (How to Fix It)
*Show recruiters you know how developers should secure the code.*
* [**Primary Fix:** Use **Parameterized Queries (Prepared Statements)** instead of string concatenation so user input is treated strictly as data, not executable SQL code.]
* [**Defense in Depth:** Apply the principle of least privilege to the database user account used by the web application.]
