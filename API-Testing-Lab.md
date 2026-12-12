# Lab: Exploiting an API endpoint using documentation

**Platform:** PortSwigger Web Security Academy
**Date:** [Aaj ki tareekh]
**Category:** API Testing

## 🎯 Objective
To exploit exposed API documentation to find the DELETE endpoint and delete the user 'carlos'.

## 🔍 Vulnerability Analysis
The application exposes its API documentation publicly at the `/api` endpoint. This documentation reveals the available HTTP methods and endpoints, making it easy for an attacker to understand how to interact with the backend and perform unauthorized actions.

## 🛠️ Exploitation Steps
1. Navigated to the `/api` endpoint to view the exposed documentation.
2. The documentation revealed the following endpoints:
   - `GET /user/[username]`
   - `DELETE /user/[username]`
   - `PATCH /user/[username]`
3. Intercepted the request used to update the email (PATCH method) and sent it to Burp Repeater.
4. Modified the request to change the method from `PATCH` to `DELETE`.
5. Changed the endpoint from `/api/user/wiener` to `/api/user/carlos`.
6. Removed the JSON body from the request (since it's not needed for a DELETE request).
7. Sent the request and received a `200 OK` response.

## 💣 Request Used
```http
DELETE /api/user/carlos HTTP/2
Host: [lab-id].web-security-academy.net
...
