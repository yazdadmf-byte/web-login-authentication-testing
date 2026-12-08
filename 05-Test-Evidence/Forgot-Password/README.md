
# Forgot Password - Test Evidence

## 1. Overview

This directory contains screenshots captured during the manual testing of the Forgot Password functionality of the TestYard web application.

The screenshots provide visual evidence for selected test scenarios documented in:

`02-Test-Cases/Forgot-Password-Test-Cases.md`

Actual execution results are documented in:

`03-Test-Execution/Forgot-Password-Test-Execution.md`

## 2. Evidence Inventory

| Evidence File | Related Test Case | Description |
|---|---|---|
| TC-FP-001.png | TC-FP-001 | Empty email field validation |
| TC-FP-002.png | TC-FP-002 | Invalid email format validation |
| TC-FP-003.png | TC-FP-003 | Email input with leading or trailing spaces |
| TC-FP-004.png | TC-FP-004 | Email input containing internal spaces |
| TC-FP-005.png | TC-FP-005 | Generic confirmation message for an unregistered email |
| TC-FP-006.png | TC-FP-006 | Email input with different letter casing |
| TC-FP-008.png | TC-FP-008 | Rate-limit response after reaching the request limit |
| TC-FP-010.png | TC-FP-010 | Rate-limit behavior when using a different email address |

## 3. Evidence Capture Notes

- Screenshots are captured from the application during manual test execution.
- Each screenshot is named after its corresponding test case ID.
- Screenshots should clearly show the relevant input and application response whenever possible.
- Sensitive personal information, including real email addresses, should be hidden or anonymized before uploading.
- Screenshots support the recorded test results but do not replace the detailed execution report.

## 4. Scenarios Without Separate Screenshots

The following executed scenarios are documented in the Test Execution report without separate screenshots:

- TC-FP-007: Repeated reset requests and request-limit behavior.
- TC-FP-009: Rate-limit persistence after page refresh.
- TC-FP-011: Availability of a new reset request after the two-minute cooldown period.

These results were recorded through direct manual observation.

## 5. Unexecuted Scenarios

No screenshots are available for the following scenarios because they have not been executed:

- TC-FP-012: Actual reset email delivery.
- TC-FP-013: Opening the password reset link or token.
- TC-FP-014: Invalid or expired reset token validation.
- TC-FP-015: Completing the password reset process.
- TC-FP-016: Logging in using the new password.
- TC-FP-017: Logging in using the previous password after reset.

The available demo environment did not provide a verifiable email-based password reset flow.

## 6. Related Documentation

- `02-Test-Cases/Forgot-Password-Test-Cases.md`
- `03-Test-Execution/Forgot-Password-Test-Execution.md`
- `01-Requirements-Analysis/Requirements-Catalog.md`
- `01-Requirements-Analysis/Requirements-Traceability-Matrix.md`
