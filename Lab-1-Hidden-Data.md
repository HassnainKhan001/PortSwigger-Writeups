# Lab 1: SQL Injection (Retrieving Hidden Data)

## 📌 Lab Details
- **Platform:** PortSwigger Web Security Academy
- **Difficulty:** Apprentice
- **Date:** 27-Nov-2026 (yahan aaj ki date likhein)
- **Vulnerability Type:** SQL Injection (In-band / Error-based)

## 🎯 Objective
The goal of this lab was to exploit a SQL injection vulnerability in the product category filter to retrieve hidden, unreleased products from the database.

## 🔍 Vulnerability Analysis
The web application takes user input from the `category` parameter and directly concatenates it into an SQL query without any sanitization or parameterized statements. 

The backend query likely looked like this:
`SELECT * FROM products WHERE category = 'Pets' AND released = 1;`

## 🛠️ Exploitation Steps
1. Intercepted the HTTP request using Burp Suite Proxy.
2. Identified the vulnerable parameter: `category=Pets`.
3. Modified the request by injecting a single quote `'` to break out of the string.
4. Appended `OR 1=1--` to make the query evaluate to true and comment out the rest.
5. Forwarded the request and observed all products (including hidden ones) in the response.

## 💣 Payload Used
`' OR 1=1--`

## 🧠 How It Works (Technical Explanation)
- **`'` (Single Quote):** Closes the string literal in the SQL query.
- **`OR 1=1`:** A condition that is always true. This forces the database to return every row in the table, ignoring the original `category` filter.
- **`--` (Comment):** Comments out the remaining part of the original query (i.e., `' AND released = 1`), preventing syntax errors.

## 🛡️ Remediation & Prevention
- **Parameterized Queries (Prepared Statements):** Ensure that user input is treated as data, not executable code.
- **Input Validation:** Validate and sanitize all user inputs on the server side.
- **Least Privilege:** The database user should only have permissions to execute required operations (e.g., no DROP table permissions).
