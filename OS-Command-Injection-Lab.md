# Lab: OS Command Injection (Simple Case)

**Platform:** PortSwigger Web Security Academy  
**Date:** [Aaj ki tareekh]  
**Category:** OS Command Injection  
**Severity:** Critical

## 🎯 Objective
To exploit an OS command injection vulnerability in the stock check functionality to execute arbitrary commands on the server and retrieve the server username.

## 🔍 Vulnerability Analysis
The application takes user input (`storeId`) and passes it directly to a system command without sanitization. The backend likely uses `os.system()` or `subprocess` with shell=True, concatenating user input into the command string.

Vulnerable code pattern (Python):
```python
store_id = request.form['storeId']
command = f"stock_check {store_id}"
os.system(command)
