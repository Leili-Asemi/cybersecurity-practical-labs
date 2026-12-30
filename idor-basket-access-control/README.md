# IDOR Vulnerability – Unauthorized Basket Access

## Overview
- **Application:** OWASP Juice Shop
- **Vulnerability:** Insecure Direct Object Reference (IDOR)
- **Category:** Broken Access Control
- **Testing Tool:** Burp Suite
- **Environment:** Local authorized lab

## Description
An authenticated user was able to access another user's shopping basket by changing the basket ID in an HTTP request.

## Test Scenario
Two separate test accounts were used:

- Account A: User ID 26, Basket ID 6
- Account B: User ID 27, Basket ID 7

While authenticated as Account B, the following request was sent using Account B's valid Authorization header:

`GET /rest/basket/6`

## Actual Result
The server returned:

`HTTP/1.1 200 OK`

The response contained basket information belonging to User ID 26, including product details and quantity.

## Expected Result
The server should verify basket ownership and deny access to resources belonging to another user.

## Security Impact
An authenticated user may access another user's shopping basket information without authorization.

Only unauthorized read access was verified.

## Recommended Remediation
- Enforce server-side ownership checks on every basket request.
- Verify that the requested basket belongs to the authenticated user.
- Never rely solely on client-controlled object identifiers.
- Add automated authorization tests.

## Tools Used
- Burp Suite
- OWASP Juice Shop
- HTTP Repeater

## Disclaimer
This assessment was performed exclusively in a local, authorized OWASP Juice Shop lab.
