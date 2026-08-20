# Evidence: BUG-LOAN-002

**Module:** Loan Application  
**Issue:** Loan amount exceeding maximum limit was accepted.  
**Observed Result:** Amount 99999999 was accepted without any validation error.  
**Expected Result:** System should show maximum loan amount limit error and prevent submission.
