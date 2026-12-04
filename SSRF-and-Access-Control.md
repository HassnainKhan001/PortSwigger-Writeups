# PortSwigger Labs Write-ups (Week 2)

Yahan main apne Web Security Academy ke safar ko document kar raha hoon. 

---

## 1. Basic SSRF against the local server (Monday)

**🔍 Vulnerability Type:** Server-Side Request Forgery (SSRF)

**🎯 Goal:** Access the internal admin panel and delete the user 'carlos'.

**🛠️ Exploitation Steps:**
1. Intercepted the "Check stock" request using Burp Suite.
2. Found the vulnerable parameter: `stockApi`.
3. Changed the URL to access the local server: `stockApi=http://localhost/admin`.
4. Forwarded the request, which revealed the admin panel.
5. Used the same technique to send a delete request: `stockApi=http://localhost/admin/delete?username=carlos`.

**🧠 Why it Works:**
The server trusts user-supplied URLs and fetches data from them without validation. This allows an attacker to force the server to make requests to internal resources (like localhost) that are not accessible from the outside.

**🛡️ Prevention:**
- Implement an allowlist (whitelist) of allowed domains.
- Block access to internal IP addresses (localhost, 127.0.0.1) and cloud metadata endpoints (169.254.169.254).

---

## 2. SSRF with Blacklist-Based Input Filter (Tuesday)

**🔍 Vulnerability Type:** SSRF with Filter Bypass

**🎯 Goal:** Bypass the filter to access the admin panel and delete 'carlos'.

**🛠️ Exploitation Steps:**
1. Tried `http://localhost/admin` which was blocked by the server's blacklist filter.
2. Bypassed the filter by using alternative IP representations:
   - `http://127.1/admin` (Shortened IP)
   - `http://127.0.0.1.nip.io/admin` (DNS trick)
3. Successfully accessed the admin panel and executed the delete request.

**🧠 Why it Works:**
The filter simply blocked the string "localhost" or "127.0.0.1". By using alternative encodings or DNS rebinding, the attacker bypasses the filter while the server still resolves the URL to the local IP.

**🛡️ Prevention:**
- Do not rely on blacklists (they are easily bypassed).
- Use strict allowlists.
- Resolve the DNS first and check the IP address before making the request.

---

## 3. IDOR (User ID controlled by request parameter) (Wednesday)

**🔍 Vulnerability Type:** Insecure Direct Object Reference (IDOR) / Horizontal Privilege Escalation

**🎯 Goal:** Retrieve Carlos's API key.

**🛠️ Exploitation Steps:**
1. Logged in as user 'wiener'.
2. Intercepted the profile request: `GET /my-account?id=wiener`.
3. Changed the `id` parameter from `wiener` to `carlos`.
4. The server returned Carlos's profile page containing his API key.

**🧠 Why it Works:**
The application does not verify if the user making the request is the actual owner of the requested resource. It solely relies on the user-supplied `id` parameter.

**🛡️ Prevention:**
- Implement proper access control checks (Server-side authorization).
- Verify that the logged-in user's session matches the requested user ID.

---

## 4. Vertical Privilege Escalation (Unprotected Admin Functionality) (Thursday)

**🔍 Vulnerability Type:** Broken Access Control / Vertical Privilege Escalation

**🎯 Goal:** Access the admin panel and delete user 'carlos'.

**🛠️ Exploitation Steps:**
1. Checked the `/robots.txt` file, which leaked the hidden admin panel path: `/administrator-panel`.
2. Navigated to `https://[lab-url]/administrator-panel` without any authentication.
3. Successfully accessed the admin panel and deleted the user 'carlos'.

**🧠 Why it Works:**
The admin panel was not protected by authentication or authorization checks. Anyone who knows the URL can access the functionality. Additionally, the developer leaked the path in `robots.txt`.

**🛡️ Prevention:**
- Enforce authentication and authorization for all admin pages.
- Do not leak sensitive paths in `robots.txt`.
