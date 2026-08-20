# Test Plan — Banking Loan Application Functional Testing

**Employee Name:** Kaleemuddin  
**Project:** Banking Loan Application Functional Testing

## 1. Introduction

This test plan describes the scope, approach, resources, and schedule of testing activities for the Banking Loan Application.

## 2. Test Objectives

- Verify customer registration and login functionality.
- Validate loan application form fields and business rules.
- Test KYC document upload and verification workflow.
- Verify loan eligibility criteria based on income, credit score, and age.
- Validate EMI calculator accuracy against standard formulas.
- Test loan approval and rejection workflows end-to-end.
- Verify email and SMS notification delivery.
- Validate mobile responsiveness and cross-browser compatibility.

## 3. Scope

### In Scope
- User Registration and Login
- Loan Application Submission
- KYC Document Upload
- Loan Eligibility Engine
- EMI Calculator
- Loan Approval and Rejection Workflows
- Email and SMS Notifications
- Mobile and Cross-Browser Testing

### Out of Scope
- Payment gateway integration testing
- Database-level testing
- Performance and load testing
- Security penetration testing

## 4. Test Strategy

| Testing Type | Description |
|---|---|
| Smoke Testing | Verify critical paths before full testing |
| Functional Testing | Validate all features against requirements |
| Regression Testing | Re-test after defect fixes |
| Cross-Browser Testing | Test on Chrome, Firefox, Edge, Safari |
| Mobile Responsiveness | Test on 375px, 768px, 1024px viewports |

## 5. Entry and Exit Criteria

### Entry Criteria
- Application deployed to test environment
- Test data prepared
- Test cases reviewed and approved

### Exit Criteria
- All high-priority test cases executed
- All critical and high-severity defects resolved
- Test summary report prepared

## 6. Test Environment

| Component | Details |
|---|---|
| Browser | Chrome 126, Firefox 128, Edge 126, Safari 17 |
| OS | Windows 11, macOS Sonoma |
| Mobile | Android 14, iOS 17 |
| Test Data | Sample customer records with varying eligibility |

## 7. Risks and Mitigation

| Risk | Mitigation |
|---|---|
| Test environment downtime | Coordinate with DevOps for stable environment |
| Incomplete requirements | Clarify with business analyst before testing |
| Third-party service dependency | Use mock services where possible |

## 8. Deliverables

- Test Plan, Functional Test Cases, Test Execution Report
- Defect Report, Regression Testing Report, Smoke Testing Report
- Screenshots/Evidence, Test Summary Report
