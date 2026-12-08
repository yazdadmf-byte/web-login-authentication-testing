
# Web Authentication – Manual Software Testing

A manual QA portfolio project focused on testing authentication and account management workflows in the TestYard web application.

The project demonstrates practical knowledge of test analysis, test case design, manual test execution, defect investigation, and evidence-based reporting.

## Project Overview

The objective of this project is to evaluate the behavior of web authentication workflows, identify potential issues, validate input handling, and document test results in a structured and traceable manner.

Testing is performed manually, with test cases and execution results maintained in Markdown format.

## Application Under Test

- **Application:** TestYard
- **Testing Type:** Manual Software Testing
- **Test Environment:** Web Browser
- **Test Documentation:** Markdown
- **Test Management:** GitHub Repository

## Testing Scope

The project currently covers five major modules:

| Module | Description |
|---|---|
| Login | Authentication, input validation, incorrect credentials, and account lockout |
| Registration | Registration form validation, input boundaries, duplicate accounts, and password rules |
| OTP Verification | OTP generation, verification, expiration notice, and request/verification limits |
| Profile & Session Management | Profile access, profile updates, session behavior, and logout |
| Forgot Password | Password reset requests, email validation, request rate limiting, and cooldown recovery |

## Testing Techniques

The following testing techniques and approaches are applied:

- Functional Testing
- Positive and Negative Testing
- Boundary Value Analysis (BVA)
- Equivalence Partitioning (EP)
- Input Validation Testing
- Error Handling Testing
- Session Management Testing
- Security-Oriented Testing
- Exploratory Testing

## Test Execution Summary

The current execution reports contain the following results:

| Module | Total Test Cases | PASS | OBSERVATION | NOT EXECUTED |
|---|---:|---:|---:|---:|
| Login | 12 | 10 | 2 | 0 |
| Registration | 22 | 17 | 5 | 0 |
| OTP Verification | 14 | 6 | 0 | 8 |
| Profile & Session | 6 | 6 | 0 | 0 |
| Forgot Password | 17 | 11 | 0 | 6 |
| **Total** | **71** | **50** | **7** | **14** |

**Note:** Test cases marked as `NOT EXECUTED` have not been verified. `OBSERVATION` is used when behavior was observed but its expected result cannot be conclusively determined from the available requirements.

## Repository Structure

| Directory | Description |
|---|---|
| `01-Requirements-Analysis/` | Requirements analysis and testing scope |
| `02-Test-Cases/` | Documented test scenarios for each module |
| `03-Test-Execution/` | Actual test execution results |
| `04-Bug-Reports/` | Defect investigation and bug reports |
| `05-Test-Evidence/` | Screenshots and supporting test evidence |

## Test Documentation

Each module has dedicated test case and test execution documents.

The documentation aims to maintain traceability between:
- Test scenarios
- Execution results
- Supporting evidence
- Defect reports, where applicable

## Defect Reporting

Potential defects are investigated and documented using structured reports containing:

- Bug ID
- Summary
- Preconditions
- Steps to Reproduce
- Expected Result
- Actual Result
- Severity and Priority
- Status
- Supporting Evidence

A suspected OTP request-limit issue was investigated and classified as a false positive after clarifying the distinction between OTP generation limits and incorrect verification attempts.

## Tools

- GitHub – Version control and project documentation
- Markdown – Test case and report documentation
- Web Browser – Manual test execution
- Click Counter with Time Display – Supplementary tracking of OTP verification attempts

## Project Status

**Status: Ongoing**

The five authentication modules have initial test case design, execution reports, and requirements traceability documentation.

Selected scenarios are supported by screenshots and supplementary test evidence.

Further work includes:
- Reviewing unexecuted test scenarios.
- Verifying the complete password reset workflow, including actual email delivery and token validation.
- Expanding test evidence where necessary.
- Improving requirements traceability.
- Refining the final project documentation.

---

This repository is maintained as a practical manual software testing portfolio project.
