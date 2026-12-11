# Week 3: Authentication, JWT, and XSS Write-ups

Yeh document Week 3 ke dauran solve ki gayi PortSwigger Web Security Academy labs ka khulasa hai.

---

## 1. Username Enumeration via Different Responses (Authentication)
**Platform:** PortSwigger Web Security Academy
**Date:** [Date]

### 🎯 Objective
To identify a valid username and brute-force the password by analyzing different server responses.

### 🔍 Vulnerability
The application returns different error messages for invalid usernames versus invalid passwords ("Invalid username" vs "Incorrect password"). This allows attackers to enumerate valid users.

### 🛠️ Exploitation Steps
1. Intercepted the login request using Burp Suite.
2. Used Burp Intruder with a wordlist of candidate usernames.
3. Analyzed the response lengths to identify the valid username (response length differed for valid users).
4. Used the valid username and ran a second Intruder attack with a password wordlist to find the correct password.

### 🛡️ Prevention
- Use generic error messages (e.g., "Invalid username or password").
- Implement rate limiting and account lockout mechanisms.

---

## 2. JWT Authentication Bypass via Unverified Signature (JWT)
**Platform:** PortSwigger Web Security Academy
**Date:** [Date]

### 🎯 Objective
To modify a JWT token to gain administrator privileges.

### 🔍 Vulnerability
The server does not verify the signature of the JWT. It solely relies on the data in the payload to grant access.

### 🛠️ Exploitation Steps
1. Logged in as a normal user and intercepted the request containing the JWT.
2. Sent the request to Burp Repeater and opened the JWT Editor tab.
3. Modified the Payload from `"role": "user"` to `"role": "admin"`.
4. Since the signature is not verified, we kept the original signature (or cleared it).
5. Sent the request, which granted access to the admin panel.

### 🛡️ Prevention
- Always verify the JWT signature using the appropriate secret key or public key.
- Reject tokens with invalid or missing signatures.

---

## 3. DOM XSS in document.write Sink (XSS)
**Platform:** PortSwigger Web Security Academy
**Date:** [Date]

### 🎯 Objective
To execute an alert script by exploiting a DOM-based XSS vulnerability.

### 🔍 Vulnerability
The application uses JavaScript's `document.write` to insert user input from the URL (`location.search`) directly into the HTML page without sanitization.

### 🛠️ Exploitation Steps
1. Identified the vulnerable `search` parameter in the URL.
2. Used a break-out payload to close the existing HTML tags and inject a new `<svg>` tag.
3. The browser executed the payload, triggering the alert.

### 💣 Payload Used
`"><svg/onload=alert(1)>`

### 🧠 Why It Works
The `">` sequence breaks out of the current HTML context. The `<svg>` tag's `onload` event triggers the `alert(1)` function immediately upon rendering.

### 🛡️ Prevention
- Avoid using `document.write` with untrusted user input.
- Use safe DOM methods like `textContent` or `innerText`.
- Implement output encoding.
