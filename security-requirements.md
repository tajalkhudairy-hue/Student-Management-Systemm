# Security Requirements — Online Learning System

## 1. Unauthorized Account Access / Credential Stuffing
- **Risk:** Attackers may attempt automated login guesses or reuse leaked passwords to access student or instructor accounts.
- **Security Requirement:** Enforce strong password rules, rate limiting on failed login attempts, and optional multi-factor authentication (MFA) for sensitive roles.

## 2. Exposure of Data in Transit
- **Risk:** Sensitive data such as login credentials, personal profiles, and assignment submissions could be intercepted if transmitted over unencrypted connections.
- **Security Requirement:** Require HTTPS (TLS) across all pages and API endpoints and redirect all HTTP traffic to HTTPS.

## 3. Broken Access Control / Privilege Escalation
- **Risk:** A regular student might attempt to access instructor-only grading controls or administrative settings by manipulating URLs or requests.
- **Security Requirement:** Implement strict role-based access control (RBAC) checks on the server side for every protected action and endpoint.
