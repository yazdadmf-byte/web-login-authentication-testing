
# Registration Test Evidence

## 1. Purpose

This directory contains screenshots collected during manual testing of the Registration functionality.

The evidence supports field validation, boundary value analysis, duplicate account handling, and successful account creation.

## 2. Evidence Inventory

| Evidence File | Related Test Case | Description |
|---|---|---|
| TC-REG-001.png | TC-REG-001 | Registration form submission with all fields empty |
| TC-REG-002.png | TC-REG-002 | Full Name below the minimum length |
| TC-REG-005.png | TC-REG-005 | Full Name exceeding the maximum length |
| TC-REG-008.png | TC-REG-008 | Invalid email format |
| TC-REG-011.png | TC-REG-011 | Registration using an already registered email |
| TC-REG-012.png | TC-REG-012 | Duplicate email detection with different letter casing |
| TC-REG-013.png | TC-REG-013 | Password below the minimum length |
| TC-REG-016.png | TC-REG-016 | Password exceeding the maximum length |
| TC-REG-020.png | TC-REG-020 | Successful user registration |

## 3. Evidence Guidelines

- Each screenshot corresponds to an executed test case.
- Input values and application responses should be clearly visible.
- Evidence should not expose sensitive personal information.
- Screenshots support test execution results but do not replace the corresponding test documentation.

## 4. Related Documentation

- `02-Test-Cases/Registration-Test-Cases.md`
- `03-Test-Execution/Registration-Test-Execution.md`
- `01-Requirements-Analysis/Requirements-Catalog.md`
- `01-Requirements-Analysis/Requirements-Traceability-Matrix.md`
