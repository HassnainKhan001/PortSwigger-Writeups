# Lab 2: SQL Injection (Login Bypass)

## 🎯 Objective
To bypass the login mechanism and access the administrator account without knowing the password.

## 🔍 Vulnerability
The application does not sanitize user input in the login form, allowing SQL injection.

## 🛠️ Exploitation Steps
1. Intercepted the login request using Burp Suite.
2. Injected a payload into the `username` parameter.

## 💣 Payload Used
`username=administrator'--&password=12345`

## 🧠 How It Works
- The single quote `'` breaks the username string.
- The `--` comments out the password check in the query (`AND password='12345'`).
- The database only checks the username and logs us in.

## 🛡️ Prevention
- Use Parameterized Queries (Prepared Statements).
