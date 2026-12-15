# Lab: File Path Traversal (Simple Case)

**Platform:** PortSwigger Web Security Academy
**Date:** [Aaj ki tareekh]
**Category:** Path Traversal / Directory Traversal
**Severity:** High

## 🎯 Objective
To exploit a path traversal vulnerability in the image loading functionality to retrieve the contents of the `/etc/passwd` file from the server.

## 🔍 Vulnerability Analysis
The application uses a `filename` parameter to load images from the server without properly validating the file path. The backend code likely concatenates user input directly into a file path:

```python
# Vulnerable code example (Python)
filepath = "/var/www/images/" + request.args.get('filename')
with open(filepath, 'rb') as f:
    return f.read()
