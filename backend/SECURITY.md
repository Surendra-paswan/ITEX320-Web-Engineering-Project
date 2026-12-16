# Security Report – Users API

## 1. Introduction

Security is an important part of developing a REST API because APIs handle sensitive information, user accounts, authentication credentials, and database operations. The `users-api` project uses several security practices to protect users and prevent unauthorized access.

This report evaluates the API against the **OWASP Top 10 (2021)** security risks and explains the protections implemented, risks that are not currently applicable, and one remaining weakness that should be addressed.

## 2. OWASP Top 10 Security Assessment

| OWASP Category | How the Users API Defends Against It |
|---|---|
| **A01: Broken Access Control** | The API protects `/users` routes using JWT Bearer authentication and authorization checks so unauthenticated users cannot access protected resources. |
| **A02: Cryptographic Failures** | Passwords are hashed using scrypt instead of being stored as plain text, and sensitive JWT secrets are kept in environment variables rather than committed to Git. |
| **A03: Injection** | Input validation, including an allow-list regular expression for user names, helps reject unexpected input; database queries must also use parameterized operations. |
| **A04: Insecure Design** | The API separates authentication, authorization, and business logic, and uses short-lived access tokens with a refresh-token mechanism to reduce the impact of stolen credentials. |
| **A05: Security Misconfiguration** | The API uses environment-based configuration and controlled CORS settings; production deployment must also enforce HTTPS and secure HTTP headers. |
| **A06: Vulnerable and Outdated Components** | npm dependencies should be monitored using `npm audit`, Dependabot alerts, and automatic security updates to identify known vulnerabilities. |
| **A07: Identification and Authentication Failures** | Password hashing, JWT authentication, short-lived access tokens, and refresh-token rotation help protect user accounts and authentication sessions. |
| **A08: Software and Data Integrity Failures** | Dependency lockfiles and reviewed Git changes help maintain predictable dependencies and protect the integrity of application updates. |
| **A09: Security Logging and Monitoring Failures** | Request IDs and centralized error handling help trace application failures; security events such as repeated login failures should also be logged and monitored. |
| **A10: Server-Side Request Forgery (SSRF)** | SSRF is not currently applicable to the API's basic user-management operations because they do not require fetching arbitrary URLs supplied by users. |

## 3. Remaining Security Weakness

One remaining weakness is insufficient protection against automated login attempts if login rate limiting and account lockout are not fully enforced.

An attacker could repeatedly attempt different passwords against a user's account, potentially leading to a brute-force attack. To fix this weakness, I would implement rate limiting on authentication endpoints, apply temporary account lockout after repeated failed login attempts, and monitor suspicious login activity.

## 4. Conclusion

The `users-api` applies several important security practices, including password hashing, JWT authentication, authorization, input validation, secure secret management, and refresh-token handling. However, security is an ongoing process rather than a one-time implementation. Therefore, regular dependency audits, security testing, monitoring, and improvements to authentication protection are necessary to maintain a secure and reliable API.