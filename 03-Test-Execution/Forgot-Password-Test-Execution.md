
# Forgot Password - Test Execution Report

## 1. Test Overview

- Application: TestYard
- Testing Type: Manual Testing
- Module: Forgot Password
- Execution Period: December 6–7, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-FP-001 | Submit the reset form with an empty email field | The message "email must be a valid address" appeared. | PASS |
| TC-FP-002 | Enter an invalid email format | The message "email must be a valid address" appeared. | PASS |
| TC-FP-003 | Enter an email with leading or trailing spaces | The email was accepted and the message "if that email exists, a reset link has been sent" appeared. | PASS |
| TC-FP-004 | Enter an email containing internal spaces | The application rejected the email and displayed "email must be a valid address". | PASS |
| TC-FP-005 | Enter a valid but unregistered email | The generic message "if that email exists, a reset link has been sent" appeared. | PASS |
| TC-FP-006 | Submit an email with different letter casing | The email was accepted and the application displayed the reset confirmation message. | PASS |
| TC-FP-007 | Submit repeated reset requests | After 10 reset requests, the message "too many reset requests, try again later" appeared. | PASS |
| TC-FP-008 | Submit another reset request after the rate limit is reached | Further reset requests were blocked and the rate-limit message remained visible. | PASS |
| TC-FP-009 | Refresh the page after reaching the request limit | The rate limit remained effective after refreshing the page. | PASS |
| TC-FP-010 | Submit a reset request using a different email after reaching the limit | The rate limit remained effective even after changing the email address. | PASS |
| TC-FP-011 | Verify reset request availability after the cooldown period | After waiting for two minutes, the application allowed another password reset request to be submitted. | PASS |
| TC-FP-012 | Verify actual reset email delivery | Not tested. A real email delivery could not be verified in the available demo environment. | NOT EXECUTED |
| TC-FP-013 | Open the password reset link or token | Not tested because no actual reset email and its link/token were accessed. | NOT EXECUTED |
| TC-FP-014 | Attempt to use an invalid or expired reset token | Not tested. | NOT EXECUTED |
| TC-FP-015 | Complete the password reset process | Not tested because the password reset flow could not be reached. | NOT EXECUTED |
| TC-FP-016 | Login using the new password | Not tested because a new password was not created. | NOT EXECUTED |
| TC-FP-017 | Login using the previous password after reset | Not tested because the password reset process was not completed. | NOT EXECUTED |

## 3. Additional Observations

- Empty and invalid email inputs were rejected with the same validation message.
- Leading and trailing spaces were accepted.
- Internal spaces in email addresses were rejected.
- The application displayed the same generic confirmation message for registered and unregistered email addresses.
- Email addresses with different letter casing were accepted.
- After 10 reset requests, the application displayed a rate-limit message.
- The rate limit persisted after page refresh.
- The rate limit also persisted when a different email address was used.
- After waiting for two minutes, another reset request was allowed.
- The reset confirmation message does not establish that an actual email was delivered.
- Actual email delivery, token validation, and the complete password reset process remain unverified.

## 4. Test Summary

| Metric | Count |
|---|---:|
| Total Test Scenarios | 17 |
| Passed | 11 |
| Failed | 0 |
| Not Executed | 6 |

## 5. Notes

All executed results are based on observed application behavior during manual testing.

The application allowed another reset request after the two-minute waiting period. This confirms recovery of request availability, but does not independently confirm actual email delivery.

The exact server-side implementation of the rate limit has not been verified.

Password reset email delivery, token validation, and password change scenarios remain untested because the available demo environment did not provide a verifiable email reset flow.
