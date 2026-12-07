
# Forgot Password - Test Cases

## 1. Module Overview

This document contains test cases designed to
evaluate the Forgot Password functionality of
the TestYard web application.

The test cases cover email validation, reset
request handling, rate limiting, email
normalization, and the password reset process.

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: Forgot Password

## 3. Test Cases

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC-FP-001 | Submit the reset form with an empty email field | Empty email | Email validation error should appear |
| TC-FP-002 | Enter an invalid email format | Invalid email address | Email validation error should appear |
| TC-FP-003 | Enter an email with leading or trailing spaces | Email with surrounding spaces | Application should handle surrounding spaces consistently |
| TC-FP-004 | Enter an email containing internal spaces | Email with internal spaces | Invalid email should be rejected |
| TC-FP-005 | Submit a valid but unregistered email | Unregistered email | A generic reset confirmation message should appear without revealing account existence |
| TC-FP-006 | Submit an email with different letter casing | Case-varied email address | Email address should be handled consistently regardless of letter casing |
| TC-FP-007 | Submit repeated reset requests | 10 consecutive requests | Rate limiting should be triggered according to configured limits |
| TC-FP-008 | Submit another reset request after the rate limit is reached | Additional reset request | Application should reject the request and display an appropriate message |
| TC-FP-009 | Refresh the page after reaching the request limit | Page refresh | Rate limit should remain effective after refresh |
| TC-FP-010 | Submit a reset request using a different email after reaching the limit | Different email address | Rate limiting behavior should be checked across different email addresses |
| TC-FP-011 | Verify reset request availability after the cooldown period | Request after waiting | Reset requests should become available again after the configured cooldown period |
| TC-FP-012 | Verify actual reset email delivery | Valid accessible email account | Reset email should be received successfully |
| TC-FP-013 | Open the password reset link or token | Received reset link/token | Valid reset link or token should allow access to the password reset process |
| TC-FP-014 | Attempt to use an invalid or expired reset token | Invalid or expired token | Application should reject the token |
| TC-FP-015 | Complete the password reset process | Valid new password | Password should be updated successfully |
| TC-FP-016 | Login using the new password | New password | Login should succeed |
| TC-FP-017 | Login using the previous password after reset | Old password | Login should be rejected |

## 4. Testing Techniques

- Functional Testing
- Negative Testing
- Equivalence Partitioning
- Input Validation Testing
- Security Testing
- Rate Limiting Testing
- Account Enumeration Prevention

## 5. Execution Reference

Actual test results and execution statuses
are documented in:

03-Test-Execution/Forgot-Password-Test-Execution.md

## 6. Notes

Some password reset scenarios require access
to a real email account and a functional
reset email service.

Scenarios that could not be verified during
manual testing must be marked accordingly
in the execution report.
