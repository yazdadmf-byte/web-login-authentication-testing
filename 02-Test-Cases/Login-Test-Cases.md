
# Login - Test Cases

## 1. Module Overview

This document contains test cases designed
to evaluate the login functionality of the
TestYard web application.

The test cases cover input validation,
authentication, password handling,
and account lockout behavior.

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: Login

## 3. Test Cases

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC-LOGIN-001 | Submit login form with both fields empty | Empty email and password | Email required validation message should appear |
| TC-LOGIN-002 | Enter email and leave password empty | Valid email, empty password | Password required validation message should appear |
| TC-LOGIN-003 | Enter an invalid email format | Invalid email address | Email validation error should appear |
| TC-LOGIN-004 | Enter a valid but unregistered email | Unregistered email | No account with this email message should appear |
| TC-LOGIN-005 | Enter a registered email with an incorrect password | Valid email, incorrect password | Email or password incorrect message should appear |
| TC-LOGIN-006 | Login using valid credentials | Valid registered email and password | User should successfully access the account |
| TC-LOGIN-007 | Inspect password field visibility | Any password value | Password characters should be masked |
| TC-LOGIN-008 | Inspect password visibility controls | Login page | Password visibility controls should match UI requirements |
| TC-LOGIN-009 | Enter incorrect passwords repeatedly | Approximately 8 incorrect attempts | Account lockout should be triggered according to configured limits |
| TC-LOGIN-010 | Attempt login with correct credentials during lockout | Correct credentials during lockout | Login should remain blocked until the lockout period expires |
| TC-LOGIN-011 | Attempt login after lockout expiration | Correct credentials after approximately 1 minute | Login should be allowed again |
| TC-LOGIN-012 | Inspect lockout feedback | Account in lockout state | Lockout message should clearly inform the user about the restriction |

## 4. Testing Techniques

- Functional Testing
- Positive and Negative Testing
- Boundary Value Analysis (BVA)
- Equivalence Partitioning (EP)
- Input Validation Testing
- Security-Oriented Testing
- Error Handling Testing

## 5. Execution Reference

Detailed actual results and execution statuses
are documented in:

03-Test-Execution/Login-Test-Execution.md

## 6. Notes

The observed lockout threshold was approximately
8 unsuccessful login attempts.

The lockout period was approximately one minute.

These values represent observed behavior and
must be compared against documented requirements
before being treated as confirmed specifications.
