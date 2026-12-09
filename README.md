# Web Authentication – Manual Software Testing

A manual QA portfolio project focused on evaluating authentication and account management workflows in the TestYard web application.

This project demonstrates practical skills in requirements analysis, test case design, manual test execution, defect investigation, and evidence-based test reporting.

## Project Overview

The objective of this project is to assess the behavior of web authentication workflows, validate input handling, identify potential issues, and document test results in a structured and traceable manner.

Testing is performed manually. Test cases, execution results, requirements, and supporting evidence are maintained in this GitHub repository.

## Application Under Test

- **Application:** TestYard
- **Testing Type:** Manual Software Testing
- **Test Environment:** Web Browser
- **Test Documentation:** Markdown
- **Version Control:** GitHub

## Testing Scope

The project covers five major authentication and account management modules:

| Module | Description |
|---|---|
| Login | Authentication, input validation, incorrect credentials, and account lockout |
| Registration | Registration form validation, input boundaries, duplicate accounts, and password rules |
| OTP Verification | OTP generation, verification, expiration behavior, and request/verification limits |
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

**Note:** `NOT EXECUTED` indicates test cases that have not yet been performed. `OBSERVATION` indicates that the application behavior was observed, but its conformity with the expected behavior could not be conclusively determined from the available requirements.

## Repository Structure

| Directory | Description |
|---|---|
| `01-Requirements-Analysis/` | Requirements analysis, requirements catalog, and traceability matrix |
| `02-Test-Cases/` | Documented test scenarios for each module |
| `03-Test-Execution/` | Actual test execution results |
| `04-Bug-Reports/` | Defect investigation and bug reports |
| `05-Test-Evidence/` | Screenshots and supporting test evidence |

## Test Documentation

Each module has dedicated test case and test execution documents.

The documentation aims to maintain traceability between:

- Identified requirements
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

A suspected OTP request-limit issue was investigated and classified as a false positive after distinguishing between OTP generation limits and incorrect verification attempts.

## Tools

- **GitHub:** Version control and project documentation
- **Markdown:** Test case and report documentation
- **Web Browser:** Manual test execution
- **Click Counter with Time Display:** Supplementary tracking of OTP verification attempts

## Project Status

**Status: Ongoing**

All five authentication modules have initial test case designs, execution reports, and requirements traceability documentation.

Selected test scenarios are supported by screenshots and supplementary evidence.

Remaining activities include:

- Reviewing unexecuted test scenarios.
- Verifying the complete password reset workflow, including actual email delivery and reset token validation.
- Resolving outstanding requirements traceability gaps.
- Expanding test evidence where necessary.
- Refining project documentation.

**Testing Limitation:** Some workflows depend on backend functionality that may not be fully available in the demonstration environment. Such scenarios are explicitly identified as unexecuted rather than reported as successful.

---

This repository is maintained as a practical manual software testing portfolio project.
