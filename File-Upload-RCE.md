# Lab: Remote Code Execution via Web Shell Upload

**Platform:** PortSwigger Web Security Academy
**Date:** [Aaj ki tareekh]
**Category:** File Upload Vulnerabilities
**Severity:** Critical

## 🎯 Objective
To exploit a file upload vulnerability to upload a malicious PHP web shell and retrieve the secret file (`/home/carlos/secret`) from the server.

## 🔍 Vulnerability Analysis
The application allows users to upload avatar images but fails to properly validate the file type, extension, or content. Because the server allows uploading and executing `.php` files, an attacker can upload a web shell to execute arbitrary commands.

## 🛠️ Exploitation Steps

### 1. Create the Payload (Web Shell)
Created a local file named `exploit.php` with the following code to read the target file:
```php
<?php echo file_get_contents('/home/carlos/secret'); ?>
