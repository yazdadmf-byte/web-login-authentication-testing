
# Requirements Catalog

## 1. Purpose

This document identifies the functional requirements and application behaviors covered by the manual testing activities of the TestYard Web Authentication application.

## 2. Important Note

No official Software Requirements Specification (SRS) document was available for this project.

Therefore, the items documented below are classified as **Observed / Derived Requirements** based on application behavior during manual testing.

They should not be interpreted as officially confirmed business or system requirements.

## 3. Login Requirements

| ID | Requirement / Observed Behavior | Classification |
|---|---|---|
| REQ-LOG-001 | The application provides email and password fields for user authentication. | Observed |
| REQ-LOG-002 | Required-field validation is displayed when the email field is empty. | Observed |
| REQ-LOG-003 | Required-field validation is displayed when the password field is empty. | Observed |
| REQ-LOG-004 | Invalid email formats are rejected. | Observed |
| REQ-LOG-005 | An appropriate error message is displayed when an account does not exist. | Observed |
| REQ-LOG-006 | Incorrect passwords are rejected. | Observed |
| REQ-LOG-007 | Repeated failed login attempts trigger an account lockout mechanism. | Observed |
| REQ-LOG-008 | Correct credentials remain blocked while the account is locked. | Observed |
| REQ-LOG-009 | Login becomes possible again after the lockout period ends. | Observed |
| REQ-LOG-010 | Password characters are masked during entry. | Observed |

## 4. Registration Requirements

| ID | Requirement / Observed Behavior | Classification |
|---|---|---|
| REQ-REG-001 | The application provides a user registration form. | Observed |
| REQ-REG-002 | Required registration fields are validated. | Observed |
| REQ-REG-003 | Full Name input has an observed minimum length of 3 characters. | Observed |
| REQ-REG-004 | Full Name input has an observed maximum length of 100 characters. | Observed |
| REQ-REG-005 | Email format is validated during registration. | Observed |
| REQ-REG-006 | Duplicate email registration is rejected. | Observed |
| REQ-REG-007 | Duplicate email detection is case-insensitive. | Observed |
| REQ-REG-008 | Password input has an observed minimum length of 6 characters. | Observed |
| REQ-REG-009 | Password input has an observed maximum length of 30 characters. | Observed |
| REQ-REG-010 | Password and confirmation fields are compared during registration. | Observed |
| REQ-REG-011 | Successful registration displays a confirmation message. | Observed |

## 5. OTP Verification Requirements

| ID | Requirement / Observed Behavior | Classification |
|---|---|---|
| REQ-OTP-001 | The application generates an OTP for verification. | Observed |
| REQ-OTP-002 | A valid OTP is accepted. | Observed |
| REQ-OTP-003 | An incorrect OTP is rejected. | Observed |
| REQ-OTP-004 | The OTP generation message indicates a 2-minute expiration period. | Observed Message |
| REQ-OTP-005 | The OTP verification message indicates a maximum of 3 incorrect attempts. | Observed Message |
| REQ-OTP-006 | Further incorrect verification attempts are blocked after the maximum allowed attempts. | Observed |
| REQ-OTP-007 | Up to 10 OTP generation requests are accepted during the tested request-limit scenario. | Observed |
| REQ-OTP-008 | The 11th OTP generation request is blocked by a rate-limit mechanism. | Observed |

**Note:** The actual OTP expiration behavior has not been independently confirmed. The 2-minute duration is currently documented as information displayed by the application.

## 6. Profile and Session Management Requirements

| ID | Requirement / Observed Behavior | Classification |
|---|---|---|
| REQ-SES-001 | Authenticated users can access their profile page. | Observed |
| REQ-SES-002 | The profile page displays the user's name. | Observed |
| REQ-SES-003 | Users can update their profile name. | Observed |
| REQ-SES-004 | A successful profile update displays a confirmation message. | Observed |
| REQ-SES-005 | Updated profile information persists after page refresh. | Observed |
| REQ-SES-006 | Users can log out of their account. | Observed |
| REQ-SES-007 | Accessing a protected profile page after logout redirects the user to the login page. | Observed |

## 7. Forgot Password Requirements

| ID | Requirement / Observed Behavior | Classification |
|---|---|---|
| REQ-FP-001 | The application provides a password reset request workflow. | Observed |
| REQ-FP-002 | Email input is validated during password reset requests. | Observed |
| REQ-FP-003 | A generic confirmation message is displayed after a reset request. | Observed |
| REQ-FP-004 | Repeated reset requests trigger a rate-limit mechanism. | Observed |
| REQ-FP-005 | Further reset requests are blocked after the tested request limit is reached. | Observed |
| REQ-FP-006 | The reset request restriction persists after page refresh. | Observed |

**Note:** Actual reset email delivery, reset-token validation, and successful password replacement have not yet been verified.

## 8. Requirements Validation Status

The requirements in this document are derived from observed application behavior and executed manual tests.

Some behaviors remain unverified or require additional investigation.

The following distinctions are used:

- **Observed:** Behavior directly observed during manual testing.
- **Observed Message:** Information displayed by the application but not independently verified.
- **Not Yet Verified:** Functionality that has not been successfully tested.
- **Derived:** A requirement inferred from application behavior rather than official documentation.

## 9. Related Documentation

- `02-Test-Cases/` – Test case specifications
- `03-Test-Execution/` – Actual execution results
- `04-Bug-Reports/` – Defect investigation reports
- `05-Test-Evidence/` – Supporting screenshots and evidence
