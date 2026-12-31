# User ID controlled by request parameter with password disclosure

* **Platform:** PortSwigger Web Security Academy
* **Category:** Server-Side Vulnerabilities / Access Control
* **Difficulty:** Apprentice
* **Tools Used:** Burp Suite Community Edition (Proxy, Intruder)

---

## 1. Executive Summary
This lab contains a Server-Side Request Forgery (SSRF) vulnerability in the product stock check feature. Because the server fetches data from a user-supplied URL without validation, an attacker can scan the internal `192.168.0.0/24` network to discover a hidden back-end admin interface on port `8080` and trigger an administrative request to delete the user `carlos`.

---

## 2. Vulnerability Analysis
* **Vulnerable Endpoint / Parameter:** `POST /product/stock` (`stockApi` parameter)
* **Root Cause:** The stock check endpoint accepts a full URL via the `stockApi` parameter and makes an HTTP request directly from the server side without validating the destination IP address or hostname against an allowlist, allowing access to internal network resources normally unreachable from the internet.

---

## 3. Exploitation Steps
1. Navigate to any product page, click **Check stock**, and intercept the `POST /product/stock` request in **Burp Proxy**.
2. Send the request to **Burp Intruder** to scan the internal `192.168.0.X` subnet on port `8080`.
3. In **Intruder**, clear all payload markers and set a single position on the final octet of the IP address:
   `stockApi=http://192.168.0.§1§:8080/admin`
4. Configure the **Payloads** tab with payload type **Numbers** (`From: 1`, `To: 255`, `Step: 1`) and start the attack.
5. Sort the Intruder results by **Status code** to locate the single IP address returning `200 OK`, revealing the active internal admin panel (`http://192.168.0.<X>:8080/admin`).
6. Modify the `POST /product/stock` request in **Proxy** by changing the `stockApi` parameter to the successful request from Step 5.
7. Inspect the HTML response to confirm the delete endpoint path, and modify the `stockApi` parameter to delete `carlos`:
   `stockApi=http://192.168.0.<X>:8080/admin/delete?username=carlos`
8. **Forward** the request to delete the user and solve the lab.

![Intruder Proof](./images/06-SSRF-proof_1.png)

![Proxy Proof](./images/06-SSRF-proof_2.png)

---

## 4. Security Impact
* **Internal Network Recon & Lateral Movement:** Attackers can bypass firewalls and NAT boundaries to scan internal subnets, discover internal services, and interact with unprotected back-end APIs.
* **Unauthorized Administrative Actions:** Because internal services often implicitly trust requests originating from within the local network, SSRF allows attackers to perform privileged actions (such as deleting users or reading cloud instance metadata).

---

## 5. Remediation
* **Primary Fix (Strict Allowlisting):** Enforce a strict allowlist of permitted hostnames, IP addresses, and ports that the server is allowed to request, rather than relying on blocklists (which can often be bypassed).
* **Network Segmentation & Authentication:** Require explicit authentication on all internal back-end services (such as internal admin panels) rather than relying solely on network-level trust, and restrict outbound traffic from the web server to only necessary internal hosts.
