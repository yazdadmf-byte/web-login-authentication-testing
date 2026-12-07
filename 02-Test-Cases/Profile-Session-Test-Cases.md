
# Profile & Session Management - Test Cases

## 1. Module Overview

This document contains test cases designed to
evaluate profile management and session handling
in the TestYard web application.

The test cases cover profile access, profile
information updates, data persistence, logout,
and protected page access.

## 2. Test Environment

- Application: TestYard
- Testing Type: Manual Testing
- Module: Profile & Session Management

## 3. Test Cases

| Test ID | Test Scenario | Test Data | Expected Result |
|---|---|---|---|
| TC-SESSION-001 | Access the profile page after successful login | Valid login credentials | User should be redirected to the profile page |
| TC-SESSION-002 | Verify the default profile name | Existing profile information | The profile page should display the current user name |
| TC-SESSION-003 | Update the profile name | QA Tester | The updated name should be saved successfully |
| TC-SESSION-004 | Verify profile data persistence after refresh | Previously updated profile name | The updated name should remain visible after refreshing the page |
| TC-SESSION-005 | Logout from the application | Logged-in user session | User should be logged out and redirected to the login page |
| TC-SESSION-006 | Access the protected profile page after logout | Logged-out session | Access should be denied and the user should be redirected to the login page |

## 4. Testing Techniques

- Functional Testing
- Positive Testing
- Session Management Testing
- State Transition Testing
- Data Persistence Testing
- Access Control Testing

## 5. Execution Reference

Actual test results and execution statuses
are documented in:

03-Test-Execution/Profile-Session-Test-Execution.md

## 6. Notes

These test cases are based on the profile
and session behaviors explored during
manual testing.

Additional session security scenarios
may be added in future testing activities.
