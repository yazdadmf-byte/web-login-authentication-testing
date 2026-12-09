
# OTP Verification - Test Execution Report

## 1. Test Overview

- Application: TestYard
- Testing Type: Manual Testing
- Module: OTP Verification

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status | Evidence |
|---|---|---|---|---|
| TC-OTP-001 | Verify OTP using a valid code | The valid OTP was accepted and the user was redirected to the account. | PASS | - |
| TC-OTP-002 | Verify OTP using an incorrect code | The application rejected the incorrect OTP. | PASS | - |
| TC-OTP-003 | Verify OTP after expiration | The application displayed a 2-minute expiration notice. However, actual OTP expiration was not independently confirmed under controlled conditions. | OBSERVATION | - |
| TC-OTP-004 | Enter incorrect OTP repeatedly | After 3 consecutive incorrect verification attempts, further attempts were blocked. The 4th attempt was rejected. | PASS | OTP-EVIDENCE-004 to 007 |
| TC-OTP-005 | Request a new OTP before the previous code expires | Not verified. | NOT EXECUTED | - |
| TC-OTP-006 | Enter OTP using Persian digits | Not tested. | NOT EXECUTED | - |
| TC-OTP-007 | Submit repeated OTP requests | The application allowed 10 OTP requests. | PASS | OTP-EVIDENCE-002 |
| TC-OTP-008 | Submit another OTP request after reaching the limit | The 11th OTP request was blocked and a rate-limit error was displayed. | PASS | OTP-EVIDENCE-003 |
| TC-OTP-009 | Refresh the page after reaching the OTP request limit | Not verified under controlled conditions. | NOT EXECUTED | - |
| TC-OTP-010 | Request OTP using a different email after reaching the limit | Not verified under controlled conditions. | NOT EXECUTED | - |
| TC-OTP-011 | Request OTP using a different browser | Not tested. | NOT EXECUTED | - |
| TC-OTP-012 | Request OTP using a different network | Not tested. | NOT EXECUTED | - |
| TC-OTP-013 | Verify OTP after requesting a new code | Not verified. | NOT EXECUTED | - |
| TC-OTP-014 | Verify OTP after the maximum number of incorrect attempts | Recovery behavior after the verification restriction was not tested. | NOT EXECUTED | - |

## 3. Additional Observations

- The application displayed the message:
  "Code generated (expires in 2 minutes, 3 tries)".
- The 2-minute value refers to OTP expiration time.
- The 3-try value refers to the maximum number of OTP verification attempts.
- The verification-attempt limit is separate from the OTP request limit.
- The application allowed 10 OTP requests.
- The 11th OTP request was blocked by the application.
- After 3 incorrect OTP verification attempts, the 4th attempt was blocked.
- The exact cooldown duration for OTP requests and verification attempts has not been established.

## 4. Test Summary

| Metric | Count |
|---|---:|
| Total Test Scenarios | 14 |
| Passed | 5 |
| Failed | 0 |
| Observation | 1 |
| Not Executed | 8 |

## 5. Test Evidence Reference

Evidence files are stored in:

05-Test-Evidence/OTP/

| Evidence ID | Description |
|---|---|
| OTP-EVIDENCE-001 | Initial OTP generation message and expiration/verification-attempt information |
| OTP-EVIDENCE-002 | Successful OTP requests up to the 10th request |
| OTP-EVIDENCE-003 | Rate-limit error after the 11th OTP request |
| OTP-EVIDENCE-004 | First incorrect OTP verification attempt |
| OTP-EVIDENCE-005 | Second incorrect OTP verification attempt |
| OTP-EVIDENCE-006 | Third incorrect OTP verification attempt |
| OTP-EVIDENCE-007 | Verification blocked on the 4th attempt |

## Evidence Collection Method

A Click Counter application with a time display was used during OTP verification testing to track the number of attempts and their corresponding timing.

The laptop screen was divided into two sections:
- One section displayed the application under test.
- The other section displayed the click counter and time information.

This setup provides supplementary evidence of the number and timing of OTP verification attempts, particularly when verifying the three-attempt restriction.

**Note:** The timing evidence supports the sequence and timing of the attempts. It does not independently establish the exact OTP expiration time.

## 6. Notes

All executed results are based on observed
application behavior during manual testing.

The observed limits are:
- OTP expiration: approximately 2 minutes
- Incorrect verification attempts: 3
- OTP requests: 10 successful requests

These values represent observed behavior and
must be compared against official requirements
before being treated as confirmed specifications.

Scenarios marked as NOT EXECUTED require
additional testing before final conclusions
can be made.
