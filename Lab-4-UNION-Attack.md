# Lab 4: SQL Injection (UNION Attack)

## 🎯 Objective
To use a UNION attack to retrieve data from the database and confirm the number of columns.

## 🔍 Vulnerability
The application reflects query results in the response.

## 🛠️ Exploitation Steps
1. Confirmed 3 columns using `ORDER BY`.
2. Injected a `UNION SELECT` query with 3 `NULL` values.

## 💣 Payload Used
`' UNION SELECT NULL, NULL, NULL--`

## 🧠 How It Works
- `UNION` combines the results of two queries.
- `NULL` is used because it matches any data type and prevents type mismatch errors.
- This confirms we can inject our own queries and extract data.
