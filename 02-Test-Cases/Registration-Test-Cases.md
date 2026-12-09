
# Registration - Test Cases

## 1. Module Overview

This document contains detailed test cases designed
to evaluate the user registration functionality
of the TestYard web application.

The test cases cover input validation, boundary
conditions, duplicate account handling, password
validation, and successful registration.

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: User Registration

## 3. Test Cases

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC-REG-001 | Submit registration form with all fields empty | Empty values | Required field validation messages should appear |
| TC-REG-002 | Enter Full Name with fewer than 3 characters | 2 characters | Registration should be rejected |
| TC-REG-003 | Enter Full Name with exactly 3 characters | 3 characters | Name should be accepted |
| TC-REG-004 | Enter Full Name with exactly 100 characters | 100 characters | Name should be accepted |
| TC-REG-005 | Enter Full Name with 101 characters | 101 characters | Name should be rejected |
| TC-REG-006 | Enter numbers and special characters in Full Name | Name containing numbers and symbols | Input should follow the defined name validation requirements |
| TC-REG-007 | Enter a Persian Full Name | Persian characters | Persian characters should be handled correctly |
| TC-REG-008 | Enter an invalid email address | Invalid email format | An appropriate email validation error should appear |
| TC-REG-009 | Enter an email with leading or trailing spaces | Email with surrounding spaces | Input should be handled according to email normalization requirements |
| TC-REG-010 | Enter an email containing internal spaces | Email with internal spaces | Invalid email input should be rejected |
| TC-REG-011 | Register using an existing email address | Previously registered email | Duplicate registration should be prevented |
| TC-REG-012 | Register using an existing email with different letter casing | Same email with uppercase/lowercase variations | Duplicate email should still be detected |
| TC-REG-013 | Enter a password shorter than 6 characters | 5 characters | Password should be rejected |
| TC-REG-014 | Enter a password with exactly 6 characters | 6 characters | Password should be accepted |
| TC-REG-015 | Enter a password with exactly 30 characters | 30 characters | Password should be accepted |
| TC-REG-016 | Enter a password longer than 30 characters | 31 characters | Password should be rejected |
| TC-REG-017 | Enter spaces in the password | Password containing spaces | Password should follow the defined password policy |
| TC-REG-018 | Enter different Password and Confirm Password values | Different passwords | Password mismatch validation should appear |
| TC-REG-019 | Leave Confirm Password empty | Empty confirmation field | A required or password mismatch validation message should appear |
| TC-REG-020 | Register using valid information | Valid registration data | Account should be created successfully |
| TC-REG-021 | Register using an existing Full Name | Previously used Full Name | Behavior should follow the application's account uniqueness requirements |
| TC-REG-022 | Repeatedly click Create Account | Multiple consecutive clicks | Duplicate submissions should be prevented |

## 4. Testing Techniques

- Functional Testing
- Positive Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Input Validation Testing
- Duplicate Data Testing

## 5. Execution Reference

Actual results and execution statuses are documented
in the following report:

03-Test-Execution/Registration-Test-Execution.md

## 6. Notes

Expected results for behavior-dependent scenarios
must be validated against documented requirements.

Observed application behavior should not automatically
be classified as a defect without confirming the
intended requirements.
