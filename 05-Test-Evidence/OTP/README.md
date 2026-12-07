
# OTP Test Evidence

This directory contains screenshots collected during manual OTP testing.

## Evidence List

| Evidence ID | Description | Related Test Cases |
|---|---|---|
| OTP-EVIDENCE-001 | Initial OTP generation message showing the 2-minute expiration notice and 3 verification tries | TC-OTP-001, TC-OTP-003, TC-OTP-004 |
| OTP-EVIDENCE-002 | Successful completion of 10 OTP generation requests | TC-OTP-007 |
| OTP-EVIDENCE-003 | Rate-limit error displayed after the 11th OTP generation request | TC-OTP-008 |
| OTP-EVIDENCE-004 | First incorrect OTP verification attempt | TC-OTP-004 |
| OTP-EVIDENCE-005 | Second incorrect OTP verification attempt | TC-OTP-004 |
| OTP-EVIDENCE-006 | Third incorrect OTP verification attempt | TC-OTP-004 |
| OTP-EVIDENCE-007 | Verification blocked after the maximum number of incorrect attempts | TC-OTP-004 |

## Evidence Collection Method

A Click Counter application with a time display was used to track the number and timing of OTP verification attempts.

The laptop screen was divided into two sections:
- The application under test.
- The Click Counter application displaying the attempt count and timing.

This setup provides supplementary evidence for the sequence and timing of verification attempts.

**Limitation:** The initial OTP message indicates a 2-minute expiration period, but the screenshots do not independently prove the exact expiration behavior.

## Notes

- Evidence files are provided for traceability between test cases and execution results.
- The screenshots document observed application behavior.
- Scenarios marked as NOT EXECUTED in the test execution report are not represented as successfully tested.
