
# Requirements Traceability Matrix (RTM)

## 1. Purpose

This matrix establishes traceability between the identified application requirements, their related test cases, and actual test execution results.

It helps evaluate test coverage, identify unverified requirements, and detect test cases that are not yet mapped to a documented requirement.

## 2. Status Definitions

- **Designed:** At least one related test case has been documented.
- **Executed:** Related test cases have been executed. Refer to the execution report for individual results.
- **Partially Executed:** Some related test cases have been executed, while others remain unexecuted.
- **Not Executed:** No related test case has been executed.
- **Partially Verified:** The behavior has been observed, but additional verification or evidence is required.

Test design coverage and execution status are evaluated separately.

## 3. Traceability Matrix

### 3.1 Login

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-LOG-001 | TC-LOGIN-001 to TC-LOGIN-006 | Executed |
| REQ-LOG-002 | TC-LOGIN-001 | Executed |
| REQ-LOG-003 | TC-LOGIN-002 | Executed |
| REQ-LOG-004 | TC-LOGIN-003 | Executed |
| REQ-LOG-005 | TC-LOGIN-004 | Executed |
| REQ-LOG-006 | TC-LOGIN-005 | Executed |
| REQ-LOG-007 | TC-LOGIN-009 | Executed |
| REQ-LOG-008 | TC-LOGIN-010 | Executed |
| REQ-LOG-009 | TC-LOGIN-011 | Executed |
| REQ-LOG-010 | TC-LOGIN-007 | Executed |
| REQ-LOG-OBS-001 | TC-LOGIN-008 | Observation |
| REQ-LOG-OBS-002 | TC-LOGIN-012 | Observation |


### 3.2 Registration

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-REG-001 | TC-REG-001 to TC-REG-022 | Partially Executed |
| REQ-REG-002 | TC-REG-001 | Executed |
| REQ-REG-003 | TC-REG-002, TC-REG-003 | Executed |
| REQ-REG-004 | TC-REG-004, TC-REG-005 | Executed |
| REQ-REG-005 | TC-REG-008 | Executed |
| REQ-REG-006 | TC-REG-011 | Executed |
| REQ-REG-007 | TC-REG-012 | Executed |
| REQ-REG-008 | TC-REG-013, TC-REG-014 | Executed |
| REQ-REG-009 | TC-REG-015, TC-REG-016 | Executed |
| REQ-REG-010 | TC-REG-018, TC-REG-019 | Executed |
| REQ-REG-011 | TC-REG-020 | Executed |

#### Additional Observed Behaviors

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-REG-OBS-001 | TC-REG-006 | Observation |
| REQ-REG-OBS-002 | TC-REG-007 | Executed |
| REQ-REG-OBS-003 | TC-REG-009, TC-REG-010 | Executed |
| REQ-REG-OBS-004 | TC-REG-017 | Observation |
| REQ-REG-OBS-005 | TC-REG-021 | Observation |
| REQ-REG-OBS-006 | TC-REG-022 | Observation |

### 3.3 OTP Verification

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-OTP-001 | TC-OTP-001, TC-OTP-007, TC-OTP-008 | Executed |
| REQ-OTP-002 | TC-OTP-001 | Executed |
| REQ-OTP-003 | TC-OTP-002 | Executed |
| REQ-OTP-004 | TC-OTP-003 | Partially Verified |
| REQ-OTP-005 | TC-OTP-004 | Executed |
| REQ-OTP-006 | TC-OTP-004 | Executed |
| REQ-OTP-007 | TC-OTP-007 | Executed |
| REQ-OTP-008 | TC-OTP-008 | Executed |

### 3.4 Profile and Session Management

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-SES-001 | TC-SESSION-001 | Executed |
| REQ-SES-002 | TC-SESSION-002 | Executed |
| REQ-SES-003 | TC-SESSION-003 | Executed |
| REQ-SES-004 | TC-SESSION-003 | Executed |
| REQ-SES-005 | TC-SESSION-004 | Executed |
| REQ-SES-006 | TC-SESSION-005 | Executed |
| REQ-SES-007 | TC-SESSION-006 | Executed |

### 3.5 Forgot Password

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-FP-001 | TC-FP-001 to TC-FP-017 | Partially Executed |
| REQ-FP-002 | TC-FP-001, TC-FP-002, TC-FP-003, TC-FP-004 | Executed |
| REQ-FP-003 | TC-FP-005 | Executed |
| REQ-FP-004 | TC-FP-007, TC-FP-008 | Executed |
| REQ-FP-005 | TC-FP-008 | Executed |
| REQ-FP-006 | TC-FP-009 | Executed |
| REQ-FP-OBS-001 | TC-FP-006 | Executed |
| REQ-FP-OBS-002 | TC-FP-010 | Executed |

## 4. Traceability Limitations

Some test cases are exploratory in nature and do not represent independently confirmed application requirements.

Their expected behavior must be evaluated against official requirements or clarified through further investigation.

Unexecuted test cases remain part of the planned test scope and must not be considered verified.

The detailed list of unverified scenarios is maintained in the Requirements Catalog and corresponding Test Execution reports.

### Login
- TC-LOGIN-008: Password visibility controls.
- TC-LOGIN-012: Lockout feedback.

### Registration
- TC-REG-006: Numbers and special characters in Full Name.
- TC-REG-007: Persian Full Name.
- TC-REG-017: Spaces in password.
- TC-REG-021: Duplicate Full Name.
- TC-REG-022: Repeated Create Account clicks.

### OTP Verification
- TC-OTP-005: Requesting a new OTP before the previous code expires.
- TC-OTP-006: Persian digits.
- TC-OTP-009: Refresh after reaching the request limit.
- TC-OTP-010: Different email after reaching the request limit.
- TC-OTP-011: Different browser.
- TC-OTP-012: Different network.
- TC-OTP-013: Verification after requesting a new OTP.
- TC-OTP-014: Recovery behavior after maximum incorrect attempts.

### Forgot Password
- TC-FP-006: Email address with different letter casing.
- TC-FP-010: Different email after reaching the request limit.
- TC-FP-011: Rate-limit recovery after cooldown.
- TC-FP-012 to TC-FP-017: Email delivery and password reset workflow.

These scenarios should be mapped to additional requirements or explicitly classified as exploratory tests in a future revision.

## 5. Known Verification Gaps

The following areas require additional testing or evidence:

- Independent verification of actual OTP expiration.
- OTP replacement behavior after requesting a new code.
- OTP verification restriction recovery.
- OTP request-limit behavior across different browsers and networks.
- Password reset email delivery.
- Reset token validation and expiration.
- Successful password replacement.
- Login using the new password after reset.
- Login using the old password after reset.
- Forgot Password request-limit recovery after the full cooldown period.

## 6. Traceability Notes

- A designed test case does not automatically mean that the related requirement has been successfully verified.
- Execution results must be checked in the corresponding Test Execution report.
- OBSERVATION results must not be interpreted as confirmed defects without validating the expected behavior.
- NOT EXECUTED scenarios remain open verification items.
- Requirements in this project are derived from observed application behavior because an official SRS document was not available.

## 7. Related Documents

- Requirements-Catalog.md
- 02-Test-Cases/
- 03-Test-Execution/
- 04-Bug-Reports/
- 05-Test-Evidence/
