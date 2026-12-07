
# BUG-OTP-001: OTP Request Limit - False Positive

## 1. Bug Overview

- Bug ID: BUG-OTP-001
- Module: OTP Verification
- Severity: Not Applicable
- Priority: Not Applicable
- Status: Closed - Not a Bug
- Report Type: False Positive

## 2. Initial Observation

During initial testing, the message:

"Code generated (expires in 2 minutes, 3 tries)"

was interpreted as an indication that the application
allowed only 3 OTP generation requests.

However, this interpretation was incorrect.

## 3. Investigation Results

Further investigation confirmed that:

- "2 minutes" refers to the OTP expiration time.
- "3 tries" refers to the maximum number of incorrect OTP verification attempts.
- The verification-attempt limit is independent of the OTP request limit.
- The application allowed 10 OTP generation requests.
- The 11th OTP request was blocked and a rate-limit error was displayed.

## 4. Expected Result

The OTP verification-attempt limit and OTP request
limit should be clearly distinguished during testing.

The application should enforce its configured
limits consistently.

## 5. Actual Result

The application allowed 10 OTP requests and blocked
the 11th request.

The "3 tries" message referred to OTP verification
attempts, not OTP generation requests.

## 6. Conclusion

The initial issue was caused by an incorrect
interpretation of the OTP generation message.

No mismatch between the displayed verification
limit and the actual OTP request limit was confirmed.

Therefore, this report is classified as a False
Positive and closed as Not a Bug.

## 7. Related Test Documentation

- 02-Test-Cases/OTP-Test-Cases.md
- 03-Test-Execution/OTP-Test-Execution.md

## 8. Test Evidence

Evidence of the OTP request limit and verification
attempt behavior can be added to:

05-Test-Evidence/OTP/
