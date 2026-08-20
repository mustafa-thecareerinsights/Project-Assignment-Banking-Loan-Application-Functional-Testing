# Regression Testing Report

**Employee Name:** Kaleemuddin  
**Project:** Banking Loan Application Functional Testing

## Regression Scope

Regression testing was performed on the following modules after initial defect fixes were applied:

- User Registration, Customer Login, Loan Application Form
- KYC Document Upload, Loan Eligibility, EMI Calculator
- Loan Approval/Rejection Workflows

## Regression Test Cases

| Test Case ID | Module | Scenario | Status |
|---|---|---|---|
| TC-LOAN-001 | Registration | Registration page loads | Pass |
| TC-LOAN-002 | Registration | Register with valid details | Pass |
| TC-LOAN-005 | Login | Login with valid credentials | Pass |
| TC-LOAN-008 | Loan Application | Submit with valid data | Pass |
| TC-LOAN-012 | KYC Upload | Upload valid document | Pass |
| TC-LOAN-016 | Loan Eligibility | Eligible customer check | Pass |
| TC-LOAN-020 | EMI Calculator | EMI calculation accuracy | Pass |
| TC-LOAN-023 | Loan Approval | Approval workflow | Pass |
| TC-LOAN-024 | Loan Rejection | Rejection workflow | Pass |
| TC-LOAN-025 | Notifications | Email on submission | Pass |

## Regression Summary

| Metric | Count |
|---|---:|
| Total Regression Cases | 10 |
| Passed | 10 |
| Failed | 0 |
| Pass Percentage | 100% |

## Conclusion

No new defects were introduced after initial fixes. All previously passing functionality continues to work as expected.
