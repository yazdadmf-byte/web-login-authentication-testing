
# Registration - Test Execution Report

## 1. Test Environment

- Application: TestYard
- Test Type: Manual Testing
- Module: User Registration
- Execution Date: December 6, 2026

## 2. Test Execution Results

| Test ID | Test Scenario | Actual Result | Status |
|---|---|---|---|
| TC-REG-001 | Submit with all fields empty | Name, Email and Password validation messages appeared | PASS |
| TC-REG-002 | Enter Full Name with fewer than 3 characters | Registration was rejected | PASS |
| TC-REG-003 | Enter Full Name with exactly 3 characters | Registration accepted the name | PASS |
| TC-REG-004 | Enter Full Name with exactly 100 characters | Registration accepted the name | PASS |
| TC-REG-005 | Enter Full Name with 101 characters | Registration rejected the name | PASS |
| TC-REG-006 | Enter numbers and symbols in Full Name | Numbers and symbols were accepted | OBSERVATION |
| TC-REG-007 | Enter a Persian Full Name | Persian characters were accepted | PASS |
| TC-REG-008 | Enter an invalid email address | Email validation error appeared | PASS |
| TC-REG-009 | Enter an email with leading or trailing spaces | Email was accepted | OBSERVATION |
| TC-REG-010 | Enter an email with internal spaces | Email was rejected | PASS |
| TC-REG-011 | Register with an existing email | "an account with this email already existed" appeared | PASS |
| TC-REG-012 | Register with an existing email using different letter casing | Duplicate email was still detected | PASS |
| TC-REG-013 | Enter a password shorter than 6 characters | Password was rejected | PASS |
| TC-REG-014 | Enter a password with exactly 6 characters | Password was accepted | PASS |
| TC-REG-015 | Enter a password with 30 characters | Password was accepted | PASS |
| TC-REG-016 | Enter a password longer than 30 characters | Password was rejected | PASS |
| TC-REG-017 | Enter spaces in the password | Spaces were accepted | OBSERVATION |
| TC-REG-018 | Enter different Password and Confirm Password values | Password mismatch error appeared | PASS |
| TC-REG-019 | Leave Confirm Password empty | "password do not match" appeared | PASS |
| TC-REG-020 | Register using valid information | Account was successfully created | PASS |
| TC-REG-021 | Register using an existing Full Name | Duplicate name was accepted | OBSERVATION |
| TC-REG-022 | Repeatedly click Create Account | No specific restriction or error was observed | OBSERVATION |

## 3. Validation Messages

- Name: name must be 3-100 characters
- Email: email must be a valid address
- Password: password must be 6-30 characters
- Password mismatch: password do not match
- Duplicate email: an account with this email already existed

## 4. Additional Observations

- Full Name accepts Persian characters.
- Full Name accepts numbers and special symbols.
- Email addresses with leading and trailing spaces are accepted.
- Email addresses containing internal spaces are rejected.
- Email duplicate detection is case-insensitive.
- Password fields accept spaces.
- Duplicate Full Names are allowed.
- No restriction was observed for repeated Create Account clicks.
- Password matching is case-sensitive.

## 5. Successful Registration

After submitting valid registration information,
the application displayed a success message:

"account created - you can now log in"

The user was able to proceed to the login page.

## 6. Test Summary

- Total Test Scenarios: 22
- Passed: 17
- Observations: 5
- Failed: 0

## 7. Conclusion

The Registration module was tested using
functional, negative, and boundary value testing.

The application correctly enforced several
input validation rules, including Full Name
and Password length restrictions.

Several additional behaviors were observed
and documented for further investigation.

Further testing may be required to determine
whether all observed behaviors comply with
the application's intended requirements.
