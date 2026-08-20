# Evidence: BUG-LOAN-001

**Module:** Registration  
**Issue:** Invalid phone number format accepted during registration.  
**Observed Result:** Phone value abcd1234 was accepted without validation error.  
**Expected Result:** System should reject non-numeric characters and show a phone format error.
