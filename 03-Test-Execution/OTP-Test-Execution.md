
# OTP Verification - Test Execution Report

## 1. Test Environment

- Application: TestYard
- Test Type: Manual Testing
- Module: OTP Verification
- Execution Date: December 6, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-OTP-001 | Enter a valid OTP | The valid OTP was accepted, and the user was successfully redirected to the account | PASS |
| TC-OTP-002 | Enter an incorrect OTP | Incorrect OTP was rejected | PASS |
| TC-OTP-003 | Enter an expired OTP | OTP expired after approximately 2 minutes | PASS |
| TC-OTP-004 | Enter incorrect OTP repeatedly | Verification was blocked after 3 incorrect attempts | PASS |
| TC-OTP-007 | Request OTP repeatedly | Application allowed 5 requests despite the warning indicating a limit of 3 | OBSERVATION |

## 3. Additional Observations

- OTP expiration time was approximately 2 minutes.
- Verification was restricted after 3 incorrect attempts.
- The OTP request warning and actual request limit were inconsistent.
- Further investigation is required to determine the exact rate-limit behavior.

## 4. Test Summary

- Total Test Scenarios: 5
- Passed: 4
- Observations: 1
- Not Executed: 0

## 5. Conclusion

The OTP verification module demonstrated
basic validation and attempt restriction behavior.

An inconsistency was identified between
the displayed OTP request limit and the
actual application behavior.
