# IDOR Vulnerability – Unauthorized Basket Access

## 1. Overview

- **Application:** OWASP Juice Shop
- **Vulnerability:** Insecure Direct Object Reference (IDOR)
- **Category:** Broken Access Control
- **Testing Tool:** Burp Suite (Proxy and Repeater)
- **Environment:** Local authorized lab

## 2. Description

An authenticated user was able to access another user's shopping basket by modifying the basket identifier in an HTTP request.

The application returned basket information without properly verifying whether the requested basket belonged to the authenticated user.

## 3. Test Scenario

Two separate test accounts were created:

- **Account A:** User ID 26, Basket ID 6
- **Account B:** User ID 27, Basket ID 7

The test was performed while authenticated as Account B.

The authenticated identity was verified using:

`GET /rest/user/whoami`

The server confirmed User ID 27.

The following request was then sent using Account B's valid Authorization header:

`GET /rest/basket/6`

## 4. Actual Result

The server returned:

`HTTP/1.1 200 OK`

The response contained:

- Basket ID: 6
- User ID: 26
- Product information
- Product quantity

This confirmed that Account B could retrieve basket information belonging to Account A.

## 5. Expected Result

The server should verify resource ownership and deny access when the requested basket does not belong to the authenticated user.

## 6. Security Impact

An authenticated user may gain unauthorized read access to another user's shopping basket information.

Only unauthorized read access was verified during this assessment.

## 7. Recommended Remediation

- Enforce server-side ownership checks for every basket request.
- Verify that the requested basket belongs to the authenticated user.
- Never rely solely on client-controlled object identifiers.
- Add automated tests for cross-user access attempts.

## 8. Tools Used

- Burp Suite
- OWASP Juice Shop
- HTTP Repeater

## 9. Disclaimer

This assessment was performed exclusively in a local, authorized OWASP Juice Shop lab.
## Evidence

![IDOR Evidence](idor-evidence.png)
