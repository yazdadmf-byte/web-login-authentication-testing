
# BUG-OTP-001: Inconsistent OTP Request Limit

## 1. Bug Information

- Bug ID: BUG-OTP-001
- Module: OTP Verification
- Bug Type: Functional / UI Consistency
- Severity: Medium
- Status: Open

## 2. Bug Summary

The OTP request warning indicates that the user
can request an OTP up to 3 times. However, the
application actually allows 5 requests before
blocking further attempts.

## 3. Preconditions

- User is on the OTP verification page.
- The OTP request functionality is available.

## 4. Steps to Reproduce

1. Open the OTP verification page.
2. Request an OTP code repeatedly.
3. Observe the warning message displayed by the application.
4. Continue requesting new OTP codes.
5. Count the total number of successful requests.
6. Attempt another request after the fifth request.

## 5. Expected Result

The displayed warning and the actual OTP request
limit should be consistent.

If the intended limit is 3 requests, the
application should block further requests
after the third attempt.

## 6. Actual Result

- The warning message indicates a limit of 3 requests.
- The application allows 5 successful OTP requests.
- Further requests are blocked after reaching the actual limit.
- The following message is displayed:

"too many OTP requests please try again later"

## 7. Impact

The inconsistency between the displayed warning
and actual application behavior may confuse users
and reduce the reliability of the interface.

## 8. Additional Notes

- OTP expiration after 2 minutes worked correctly.
- Incorrect OTP verification was blocked after 3 attempts.
- The request limit persisted after page refresh.

## 9. Evidence

Screenshots and additional test evidence will
be attached here.
