
# Test Evidence

## 1. Purpose

This directory contains screenshots and supporting evidence collected during manual testing.

Test evidence is used to support execution results, document observed application behavior, and provide visual references for reported defects.

## 2. Evidence Structure

Evidence is organized by application module:

- `Login/` - Login validation, authentication, and account lockout evidence.
- `Registration/` - Registration form validation and account creation evidence.
- `OTP/` - OTP generation, request limitations, and verification evidence.
- `Profile-Session/` - Profile management and session behavior evidence.
- `Forgot-Password/` - Password reset request and rate-limiting evidence.

Each module directory contains its own README documenting the available evidence and related test cases.

## 3. Evidence Naming Convention

Evidence files should use the related test case ID or bug ID.

Examples:

- `TC-LOGIN-001.png`
- `TC-REG-008.png`
- `TC-OTP-008.png`
- `TC-FP-008.png`
- `BUG-OTP-001.png`

For multiple screenshots related to one test case, use sequential numbering:

- `TC-OTP-001-01.png`
- `TC-OTP-001-02.png`

## 4. Evidence Guidelines

- Evidence must correspond to an actual test execution or observation.
- Screenshots should clearly show the relevant application behavior.
- Sensitive information should be hidden or excluded.
- Each evidence item should reference its related test case or bug report.
- Screenshots alone should not be treated as proof of behavior that they cannot independently establish.

## 5. Current Evidence Coverage

The OTP module currently contains documented screenshots covering OTP generation, request limitations, and verification attempts.

Evidence for other modules will be added as it is collected and reviewed.

## 6. Related Documentation

- `01-Requirements-Analysis/Requirements-Catalog.md`
- `01-Requirements-Analysis/Requirements-Traceability-Matrix.md`
- `02-Test-Cases/`
- `03-Test-Execution/`
- `04-Bug-Reports/`
