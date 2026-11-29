# Lab 3: SQL Injection (Determining Columns)

## 🎯 Objective
To determine the number of columns returned by the database query using `ORDER BY`.

## 🔍 Vulnerability
The `category` parameter is vulnerable to SQL injection.

## 🛠️ Exploitation Steps
1. Intercepted the request and sent it to Burp Repeater.
2. Injected `ORDER BY 1--`, `ORDER BY 2--`, `ORDER BY 3--` incrementally.
3. Observed a 500 Internal Server Error on `ORDER BY 4--`.

## 💣 Payload Used
`' ORDER BY 4--`

## 🧠 How It Works
- `ORDER BY` sorts the data by the specified column number.
- When we request a column number that doesn't exist (4), the database throws an error (500).
- This confirms the table has **3 columns**.
