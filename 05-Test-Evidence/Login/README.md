
# Login Test Evidence

## 1. Purpose

This directory contains screenshots collected during manual testing of the Login functionality.

The evidence supports authentication validation, error handling, successful login, and account lockout behavior.

## 2. Evidence Inventory

| Evidence ID | Related Test Case | Description |
|---|---|---|
| TC-LOGIN-003 | TC-LOGIN-003 | Generic error response for an invalid email format |
| TC-LOGIN-004 | TC-LOGIN-004 | Generic error response for an unregistered email |
| TC-LOGIN-005 | TC-LOGIN-005 | Error response for an incorrect password |
| TC-LOGIN-006 | TC-LOGIN-006 | Successful login and authenticated user profile |
| TC-LOGIN-009 | TC-LOGIN-009 | Account lockout message after repeated failed login attempts |
| TC-LOGIN-010 | TC-LOGIN-010 | Correct credentials remain blocked during account lockout |

## 3. Security Observations

- The application displays a generic authentication error for invalid credentials and unregistered email addresses.
- This behavior avoids directly revealing whether an email address is registered.
- During account lockout, the application continues to display the lockout message even when correct credentials are submitted.

These observations are consistent with security-oriented testing against user enumeration and account lockout information disclosure.

## 4. Evidence Files

- `TC-LOGIN-003.png`
- `TC-LOGIN-004.png`
- `TC-LOGIN-005.png`
- `TC-LOGIN-006.png`
- `TC-LOGIN-009.png`
- `TC-LOGIN-010.png`

## 5. Related Documentation

- `02-Test-Cases/Login-Test-Cases.md`
- `03-Test-Execution/Login-Test-Execution.md`
- `01-Requirements-Analysis/Requirements-Catalog.md`
- `01-Requirements-Analysis/Requirements-Traceability-Matrix.md`
