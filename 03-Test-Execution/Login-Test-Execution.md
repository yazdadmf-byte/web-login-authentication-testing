
# Login Test Execution Report

## 1. Test Environment

- Application: TestYard
- Test Type: Manual Testing
- Module: Login
- Execution Date: December 6, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-LOGIN-001 | Submit with empty fields | "email required" message appeared. After entering email, "password required" appeared. | PASS |
| TC-LOGIN-002 | Enter invalid email format | "invalid email address" message appeared. | PASS |
| TC-LOGIN-003 | Enter valid but unregistered email | "No account with this email" message appeared. | PASS |
| TC-LOGIN-004 | Enter incorrect password | "email or password incorrect" message appeared. | PASS |
| TC-LOGIN-005 | Repeatedly enter incorrect passwords | Account lockout message appeared after approximately 8 failed attempts. | PASS |
| TC-LOGIN-006 | Login with correct password during lockout | Login remained blocked until the lockout period expired. | PASS |

## 3. Additional Observations

- The password field masks entered characters.
- No Show/Hide password option was observed.
- The lockout message displayed:
  "too many failed logins for this account"
  "Try again later"
- The lockout period lasted approximately one minute.
- No remaining lockout time was displayed.
- Login succeeded after the lockout period expired.

## 4. Test Summary

- Total Test Cases: 6
- Passed: 6
- Failed: 0

## 5. Conclusion

The Login module behaved as expected during the
executed test scenarios.

All six documented test cases passed.
