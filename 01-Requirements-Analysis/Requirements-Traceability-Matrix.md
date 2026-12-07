
# Requirements Traceability Matrix (RTM)

## 1. Purpose

This matrix establishes traceability between identified application requirements, test cases, and test execution results.

It helps evaluate test coverage and identify requirements that have not yet been fully verified.

## 2. Traceability Matrix

### Login

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-LOG-001 | TC-LOGIN-001, TC-LOGIN-002, TC-LOGIN-003, TC-LOGIN-004, TC-LOGIN-005, TC-LOGIN-006 | Covered |
| REQ-LOG-002 | TC-LOGIN-001 | Covered |
| REQ-LOG-003 | TC-LOGIN-002 | Covered |
| REQ-LOG-004 | TC-LOGIN-003 | Covered |
| REQ-LOG-005 | TC-LOGIN-004 | Covered |
| REQ-LOG-006 | TC-LOGIN-005 | Covered |
| REQ-LOG-007 | TC-LOGIN-009 | Covered |
| REQ-LOG-008 | TC-LOGIN-010 | Covered |
| REQ-LOG-009 | TC-LOGIN-011 | Covered |
| REQ-LOG-010 | TC-LOGIN-007 | Covered |

### Registration

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-REG-001 | TC-REG-001 to TC-REG-022 | Covered |
| REQ-REG-002 | TC-REG-001 | Covered |
| REQ-REG-003 | TC-REG-002, TC-REG-003 | Covered |
| REQ-REG-004 | TC-REG-004, TC-REG-005 | Covered |
| REQ-REG-005 | TC-REG-010, TC-REG-011, TC-REG-012 | Covered |
| REQ-REG-006 | TC-REG-013 | Covered |
| REQ-REG-007 | TC-REG-014 | Covered |
| REQ-REG-008 | TC-REG-015, TC-REG-016 | Covered |
| REQ-REG-009 | TC-REG-017, TC-REG-018 | Covered |
| REQ-REG-010 | TC-REG-019, TC-REG-020 | Covered |
| REQ-REG-011 | TC-REG-021 | Covered |

### OTP Verification

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-OTP-001 | TC-OTP-001, TC-OTP-007, TC-OTP-008 | Covered |
| REQ-OTP-002 | TC-OTP-001 | Covered |
| REQ-OTP-003 | TC-OTP-002 | Covered |
| REQ-OTP-004 | TC-OTP-003 | Partially Verified |
| REQ-OTP-005 | TC-OTP-004 | Covered |
| REQ-OTP-006 | TC-OTP-004 | Covered |
| REQ-OTP-007 | TC-OTP-007 | Covered |
| REQ-OTP-008 | TC-OTP-008 | Covered |

### Profile and Session Management

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-SES-001 | TC-SES-001 | Covered |
| REQ-SES-002 | TC-SES-002 | Covered |
| REQ-SES-003 | TC-SES-003 | Covered |
| REQ-SES-004 | TC-SES-003 | Covered |
| REQ-SES-005 | TC-SES-004 | Covered |
| REQ-SES-006 | TC-SES-005 | Covered |
| REQ-SES-007 | TC-SES-006 | Covered |

### Forgot Password

| Requirement ID | Related Test Cases | Execution Status |
|---|---|---|
| REQ-FP-001 | TC-FP-001 to TC-FP-017 | Partially Covered |
| REQ-FP-002 | TC-FP-001, TC-FP-002, TC-FP-003, TC-FP-004 | Covered |
| REQ-FP-003 | TC-FP-005, TC-FP-006, TC-FP-007 | Covered |
| REQ-FP-004 | TC-FP-007, TC-FP-008 | Covered |
| REQ-FP-005 | TC-FP-008, TC-FP-009 | Covered |
| REQ-FP-006 | TC-FP-010 | Not Yet Verified |

## 3. Coverage Notes

- A requirement is considered covered when at least one related test case has been designed.
- Coverage does not necessarily mean that all related test cases have been executed successfully.
- Partially verified requirements need additional execution or evidence.
- Test cases marked NOT EXECUTED remain part of the planned test coverage.

## 4. Known Coverage Gaps

The following areas require additional verification:

- Actual OTP expiration behavior.
- OTP behavior after requesting a replacement code.
- OTP restriction recovery behavior.
- Password reset email delivery.
- Reset token validation and expiration.
- Successful password replacement.
- Login using the new password after reset.
- Login using the old password after reset.
- Forgot Password request-limit recovery.

## 5. Related Documents

- `Requirements-Catalog.md`
- `02-Test-Cases/`
- `03-Test-Execution/`
