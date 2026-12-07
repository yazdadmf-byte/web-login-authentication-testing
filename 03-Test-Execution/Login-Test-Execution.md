# Login - Test Execution Report

## 1. Test Overview

- Application: TestYard
- Testing Type: Manual Testing
- Module: Login
- Execution Date: December 6, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-LOGIN-001 | Submit login form with both fields empty | "email required" message appeared. | PASS |
| TC-LOGIN-002 | Enter email and leave password empty | "password required" message appeared. | PASS |
| TC-LOGIN-003 | Enter an invalid email format | "invalid email address" message appeared. | PASS |
| TC-LOGIN-004 | Enter a valid but unregistered email | "No account with this email" message appeared. | PASS |
| TC-LOGIN-005 | Enter a registered email with an incorrect password | "email or password incorrect" message appeared. | PASS |
| TC-LOGIN-006 | Login using valid credentials | User successfully logged in and accessed the account. | PASS |
| TC-LOGIN-007 | Inspect password field visibility | Password characters were masked. | PASS |
| TC-LOGIN-008 | Inspect password visibility controls | No Show/Hide password control was observed. | OBSERVATION |
| TC-LOGIN-009 | Enter incorrect passwords repeatedly | After approximately 8 unsuccessful attempts, the account was temporarily locked. | PASS |
| TC-LOGIN-010 | Attempt login with correct credentials during lockout | Login remained blocked even with correct credentials. | PASS |
| TC-LOGIN-011 | Attempt login after lockout expiration | After approximately one minute, login with correct credentials succeeded. | PASS |
| TC-LOGIN-012 | Inspect lockout feedback | Lockout messages appeared, but no remaining lockout time was displayed. | OBSERVATION |

## 3. Additional Observations

- The observed lockout threshold was approximately 8 unsuccessful login attempts.
- The observed lockout duration was approximately one minute.
- During the lockout period, valid credentials did not allow access.
- The application did not display a countdown or remaining lockout time.
- The password field masked entered characters.
- No Show/Hide password control was observed.

## 4. Test Summary

| Metric | Count |
|---|---:|
| Total Test Scenarios | 12 |
| Passed | 10 |
| Observations | 2 |
| Failed | 0 |

## 5. Notes

Observed behavior is documented based on manual
testing. Items marked as observations require
comparison with official requirements before
being classified as defects.
