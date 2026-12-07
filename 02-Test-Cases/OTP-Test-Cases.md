
# OTP Verification - Test Cases

## 1. Module Overview

This document contains test cases designed to
evaluate the OTP verification functionality of
the TestYard web application.

The test cases cover OTP generation, verification,
expiration, input validation, request limitations,
and rate-limiting behavior.

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: OTP Verification

## 3. Test Cases

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC-OTP-001 | Verify OTP using a valid code | Correct OTP | OTP should be accepted and the user should be redirected to the account. |
| TC-OTP-002 | Verify OTP using an incorrect code | Incorrect OTP | Application should reject the code and display an appropriate error message. |
| TC-OTP-003 | Verify OTP after expiration | OTP older than 2 minutes | Expired OTP should be rejected. |
| TC-OTP-004 | Enter incorrect OTP repeatedly | 3 consecutive incorrect attempts | Further verification attempts should be blocked according to the displayed limit. |
| TC-OTP-005 | Request a new OTP before the previous code expires | Existing OTP and a new OTP request | Application should handle the previous and newly generated OTP consistently. |
| TC-OTP-006 | Enter OTP using Persian digits | Persian numeral OTP | Application should handle Persian digits according to its input requirements. |
| TC-OTP-007 | Submit repeated OTP requests | 10 consecutive OTP requests | Application should allow up to 10 requests and enforce the observed request limit afterward. |
| TC-OTP-008 | Submit another OTP request after reaching the limit | 11th OTP request | Application should block the request and display an appropriate rate-limit error. |
| TC-OTP-009 | Refresh the page after reaching the OTP request limit | Page refresh | The request limitation should remain effective after refreshing the page. |
| TC-OTP-010 | Request OTP using a different email after reaching the limit | Different email address | Application should handle the request limit consistently when the email address changes. |
| TC-OTP-011 | Request OTP using a different browser | Another browser | Request limitation behavior should be checked across browsers. |
| TC-OTP-012 | Request OTP using a different network | Different network connection | Request limitation behavior should be checked across network connections. |
| TC-OTP-013 | Verify OTP after requesting a new code | Previously generated OTP and newly generated OTP | Application should handle both codes according to its OTP replacement policy. |
| TC-OTP-014 | Verify OTP after the maximum number of incorrect attempts | Correct OTP after 3 incorrect attempts | Application should enforce the verification-attempt restriction according to its configured policy. |

## 4. Testing Techniques

- Functional Testing
- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Input Validation Testing
- Security Testing
- Rate Limiting Testing
- Expiration Testing

## 5. Execution Reference

Actual test results and execution statuses
are documented in:

03-Test-Execution/OTP-Test-Execution.md

## 6. Notes

The application displayed the following message
after generating an OTP:

"Code generated (expires in 2 minutes, 3 tries)"

The message indicates:
- OTP expiration time: 2 minutes
- Maximum verification attempts: 3 tries

These verification attempts must not be confused
with the number of OTP generation requests.

During testing, the application allowed 10 OTP
requests and blocked the 11th request.

These values represent observed behavior and
should be compared against official requirements
before being treated as confirmed specifications.
