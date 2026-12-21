# File path traversal, simple case

* **Platform:** PortSwigger Web Security Academy
* **Category:** Server-Side Vulnerabilities / Path traversal
* **Difficulty:** Apprentice
* **Tools Used:** Burp Suite Community Edition (Proxy, Repeater)

---

## 1. Executive Summary
> This lab contains a path traversal vulnerability in the display of product images. By manipulating the `filename` query parameter with directory traversal sequences (`../`), an attacker can escape the intended web image directory and retrieve arbitrary sensitive files from the server's filesystem, such as '/etc/passwd'.

---

## 2. Vulnerability Analysis
* **Vulnerable Endpoint / Parameter:** `GET /image?filename=<product_image>.jpg`
* **Root Cause:** The application takes user-supplied input from the `filename` parameter and appends it directly to a base directory path (e.g., `/var/www/images/`) on the server's filesystem without validating or sanitizing path traversal sequences (`../`).

---

## 3. Exploitation Steps
1. Browse to the shop application while proxying traffic through **Burp Suite** with intercepting turned on.
2. Click **Foward** once and open **Proxy > HTTP history** and locate a `GET`request loading a product image (e.g., `GET /image?filename=20.jpg`).
3. Right-click the request and select **Send to Repeater**.
4. In **Burb Repeater**, replace the `filename` parameter value with traversal sequences (`../`) to navigate up to the root directory and target `/etc/passwd`:
   ```
   GET /image?filename=../../../etc/passwd HTTP/2
   ```
5. Click **Send** and inspect the HTTP response. The server returns a `200 OK` status code along with the raw contents of the `/etc/passwd` file, solving the lab.
![Burp Repeater Proof](./images/03-path-traversal-proof.png)

---

## 4. Security Impact
* **Confidentiality:**  Attackers can read sensitive system files, application source code, and configuration files containing hardcoded credentials or API keys.
* **Further Compromise:** Exposed configuration details or user account lists (like `/etc/passwd`) can be leveraged to escalate privileges or chain with other vulnerabilities.

---

## 5. Remediation
* **Primary Fix:** Reference files using indirect identifiers (such as a database ID mapped to a specific filename) rather than passing raw filenames in user requests.
* **Defense in Depth:** If user input must be used, canonicalize the full file path on the server (e.g., using `realpath()` or `Path.normalize()`) and strictly verify that the resolved path starts with the expected base directory.
