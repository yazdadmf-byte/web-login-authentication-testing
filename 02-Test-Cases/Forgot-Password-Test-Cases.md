
# Forgot Password - Test Cases

## 1. Module Overview

This document defines test cases designed to evaluate the Forgot Password functionality of the TestYard web application.

The test cases cover:
- Email input validation
- Password reset request handling
- Rate limiting and cooldown behavior
- Email normalization and account enumeration prevention
- Password reset email delivery and token handling
- Password replacement and subsequent authentication

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: Forgot Password
- Test Environment: Web Application
- Browser: Chrome

## 3. Test Cases

| Test ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result |
|---|---|---|---|---|---|
| TC-FP-001 | Submit the reset form with an empty email field | Forgot Password page is accessible | 1. Leave the email field empty. 2. Submit the form. | Empty email | An email validation error should be displayed. |
| TC-FP-002 | Enter an invalid email format | Forgot Password page is accessible | 1. Enter an invalid email address. 2. Submit the form. | Invalid email format | The application should reject the input and display an email validation error. |
| TC-FP-003 | Enter an email with leading or trailing spaces | Forgot Password page is accessible | 1. Enter an email address containing surrounding spaces. 2. Submit the form. | Email with leading/trailing spaces | Verify whether the application trims surrounding spaces and processes the email. |
| TC-FP-004 | Enter an email containing internal spaces | Forgot Password page is accessible | 1. Enter an email address containing spaces within the address. 2. Submit the form. | Email with internal spaces | The application should reject the invalid email address. |
| TC-FP-005 | Submit a valid but unregistered email | Forgot Password page is accessible | 1. Enter a syntactically valid but unregistered email. 2. Submit the form. | Unregistered email | A generic confirmation message should be displayed without revealing whether the account exists. |
| TC-FP-006 | Submit an email with different letter casing | Forgot Password page is accessible | 1. Enter an email address using different letter casing. 2. Submit the form. | Case-varied email address | Verify whether the application handles the email consistently regardless of letter casing. |
| TC-FP-007 | Submit repeated reset requests | Forgot Password page is accessible and no active request limit is in effect | 1. Submit 10 consecutive reset requests. 2. Record the response to each request. | 10 consecutive requests | The first 10 requests should be accepted if the observed request limit is 10 successful requests. |
| TC-FP-008 | Submit another reset request after reaching the request limit | The request limit has been reached | 1. Submit one additional reset request. 2. Observe the response. | 11th request | The application should block the additional request and display an appropriate rate-limit message. |
| TC-FP-009 | Refresh the page after reaching the request limit | The request limit has been reached | 1. Refresh the page. 2. Submit another reset request. | Page refresh and additional request | The request limit should remain effective after refreshing the page. |
| TC-FP-010 | Submit a reset request using a different email after reaching the limit | The request limit has been reached for another email address | 1. Change the email address. 2. Submit another reset request. | Different email address | Observe and record whether the rate limit is enforced across different email addresses. |
| TC-FP-011 | Verify reset request availability after the cooldown period | The request limit has been reached | 1. Wait for the observed two-minute cooldown period to expire. 2. Submit another reset request. | Request after two minutes | The application should allow a new reset request after the cooldown period expires. |
| TC-FP-012 | Verify actual reset email delivery | A valid accessible email account is available | 1. Submit a reset request using the email account. 2. Check the inbox and spam folder. | Valid accessible email account | A password reset email should be received. |
| TC-FP-013 | Open the password reset link or token | A reset email containing a link or token has been received | 1. Open the received reset link. 2. Observe the resulting page. | Received reset link/token | A valid reset link or token should provide access to the password reset process. |
| TC-FP-014 | Attempt to use an invalid or expired reset token | The password reset page or token verification endpoint is accessible | 1. Submit an invalid or expired token. 2. Observe the response. | Invalid or expired token | The application should reject the token and prevent password reset. |
| TC-FP-015 | Complete the password reset process | A valid reset link or token is available | 1. Open the reset page. 2. Enter a valid new password. 3. Submit the form. | Valid new password | The password should be updated successfully and an appropriate confirmation should be displayed. |
| TC-FP-016 | Login using the new password | Password reset has been completed successfully | 1. Navigate to the login page. 2. Enter the registered email and new password. 3. Submit the form. | New password | Login should succeed using the new password. |
| TC-FP-017 | Login using the previous password after reset | Password reset has been completed successfully | 1. Navigate to the login page. 2. Enter the registered email and previous password. 3. Submit the form. | Previous password | Login should be rejected when using the previous password. |

## 4. Testing Techniques

- Functional Testing
- Negative Testing
- Equivalence Partitioning
- Input Validation Testing
- Security Testing
- Rate Limiting Testing
- Account Enumeration Prevention
- Boundary Value Analysis (BVA)

## 5. Execution Reference

Actual test results, execution statuses, and observations are documented in:

`03-Test-Execution/Forgot-Password-Test-Execution.md`

## 6. Notes

- Some password reset scenarios require access to a real email account and a functional reset email service.
- Scenarios that cannot be verified in the available test environment must be marked accordingly in the execution report.
- Observed application behavior must be distinguished from formally defined requirements.
- Test case design does not imply successful execution or verification.
