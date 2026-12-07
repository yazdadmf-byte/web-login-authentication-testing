
# Profile & Session Management - Test Execution Report

## 1. Test Overview

- Application: TestYard
- Testing Type: Manual Testing
- Module: Profile & Session Management
- Execution Date: December 6, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-SESSION-001 | Access the profile page after successful login | After successful login, the user was redirected to the profile page. | PASS |
| TC-SESSION-002 | Verify the default profile name | The profile page displayed the default name "practice user". | PASS |
| TC-SESSION-003 | Update the profile name | The name was changed to "QA Tester". The message "Updated successfully" was displayed. | PASS |
| TC-SESSION-004 | Verify profile data persistence after refresh | After refreshing the page, the updated name "QA Tester" remained visible. | PASS |
| TC-SESSION-005 | Logout from the application | Clicking Logout successfully ended the session and redirected the user to the Login page. | PASS |
| TC-SESSION-006 | Access the protected profile page after logout | Direct access to the protected profile page after logout redirected the user to the Login page. | PASS |

## 3. Additional Observations

- The profile page displayed an editable user name.
- The application provided an "Updated successfully" confirmation after changing the profile name.
- Updated profile information persisted after refreshing the page.
- Logout redirected the user to the Login page.
- Access to the protected profile page was denied after logout.

## 4. Test Summary

| Metric | Count |
|---|---:|
| Total Test Scenarios | 6 |
| Passed | 6 |
| Failed | 0 |
| Not Executed | 0 |

## 5. Notes

All results in this report are based on
the observed behavior during manual testing.

Further session security scenarios may be
added in future testing activities.
