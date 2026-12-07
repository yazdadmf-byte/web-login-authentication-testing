# Login Test Cases

## Module Overview
This document contains test cases designed
to evaluate the login functionality of the
TestYard web application.

## Test Scenarios

| Test ID | Test Scenario | Expected Result |
|---|---|---|
| TC-LOGIN-001 | Submit login form with empty fields | Required field validation messages should appear |
| TC-LOGIN-002 | Enter invalid email format | Invalid email address error should appear |
| TC-LOGIN-003 | Enter valid but unregistered email | No account with this email message should appear |
| TC-LOGIN-004 | Enter incorrect password | Appropriate password error should appear |
| TC-LOGIN-005 | Repeatedly enter incorrect passwords | Account lockout message should appear |
| TC-LOGIN-006 | Attempt login with correct password after lockout | Login should remain blocked until the lockout period expires |

## Testing Type
- Functional Testing
- Negative Testing
- Input Validation Testing
- Boundary Testing
- Security-Oriented Testing
