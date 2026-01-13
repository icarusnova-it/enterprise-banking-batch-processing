# Error Report Example

## Overview

This document shows examples of error reports generated during batch processing.

## Error Report Structure

### Report Header

```
================================================================================
BATCH PROCESSING ERROR REPORT
================================================================================
Batch ID: BATCH-2024-01-15-001
Client ID: CLIENT-12345
File Name: payroll_20240115.csv
Processing Date: 2024-01-15 10:30:00 UTC
Status: PARTIAL_SUCCESS
================================================================================
```

### Summary Section

```
SUMMARY
-------
Total Records: 1,000
Processed Successfully: 990
Records with Errors: 10
Error Rate: 1.0%

Overall Status: PARTIAL_SUCCESS
```

### Error Summary by Type

```
ERROR SUMMARY BY TYPE
---------------------
FIELD_FORMAT_INVALID: 3
ACCOUNT_NOT_FOUND: 2
AMOUNT_OUT_OF_RANGE: 2
DATE_INVALID: 2
DUPLICATE_RECORD: 1
```

### Error Summary by Severity

```
ERROR SUMMARY BY SEVERITY
-------------------------
CRITICAL: 0
ERROR: 10
WARNING: 0
INFO: 0
```

## Detailed Error Report

### Record-Level Errors

```
DETAILED ERRORS
================

Record 1:
---------
Record ID: REC-001
Sequence Number: 1
Status: ERROR
Error Code: DATE_FORMAT_INVALID
Error Message: Date format invalid. Expected YYYY-MM-DD, found 01/15/2024
Field: ValueDate
Field Value: 01/15/2024
Suggested Fix: Change date format to YYYY-MM-DD (2024-01-15)

Record 5:
---------
Record ID: REC-005
Sequence Number: 5
Status: ERROR
Error Code: ACCOUNT_NOT_FOUND
Error Message: Account does not exist in system
Field: CreditAccount
Field Value: 9999999999
Suggested Fix: Verify account number or use valid account

Record 12:
---------
Record ID: REC-012
Sequence Number: 12
Status: ERROR
Error Code: AMOUNT_OUT_OF_RANGE
Error Message: Amount exceeds maximum limit of $1,000,000.00
Field: Amount
Field Value: 1,500,000.00
Suggested Fix: Reduce amount to within limit or request limit increase

Record 25:
---------
Record ID: REC-025
Sequence Number: 25
Status: ERROR
Error Code: DUPLICATE_RECORD
Error Message: Record ID already exists in batch
Field: RecordID
Field Value: REC-001
Suggested Fix: Use unique record ID

Record 50:
---------
Record ID: REC-050
Sequence Number: 50
Status: ERROR
Error Code: ACCOUNT_INACTIVE
Error Message: Account is not active
Field: DebitAccount
Field Value: 1111111111
Suggested Fix: Activate account or use different account
```

## File-Level Errors

### Example: Control Totals Mismatch

```
================================================================================
BATCH PROCESSING ERROR REPORT
================================================================================
Batch ID: BATCH-2024-01-15-002
Client ID: CLIENT-12345
File Name: payments_20240115.csv
Processing Date: 2024-01-15 11:00:00 UTC
Status: FAILED
================================================================================

SUMMARY
-------
Total Records: 1,000
Processed Successfully: 0
Records with Errors: 0
Error Rate: 0.0%

Overall Status: FAILED
Failure Reason: CONTROL_TOTALS_MISMATCH

FILE-LEVEL ERRORS
=================

Error Code: RECORD_COUNT_MISMATCH
Error Message: Record count mismatch between header and trailer
Details:
  Header Record Count: 1,000
  Actual Record Count: 999
  Trailer Record Count: 999
  Difference: 1 record missing

Error Code: AMOUNT_TOTAL_MISMATCH
Error Message: Total amount mismatch between header and calculated
Details:
  Header Total: $500,000.00
  Calculated Total: $499,999.50
  Trailer Total: $499,999.50
  Difference: $0.50

RECOMMENDED ACTIONS
-------------------
1. Verify file integrity - check for missing records
2. Recalculate control totals
3. Correct file and resubmit
```

## JSON Format Error Report

```json
{
  "batchId": "BATCH-2024-01-15-001",
  "clientId": "CLIENT-12345",
  "fileName": "payroll_20240115.csv",
  "processingDate": "2024-01-15T10:30:00Z",
  "status": "PARTIAL_SUCCESS",
  "summary": {
    "totalRecords": 1000,
    "processedSuccessfully": 990,
    "recordsWithErrors": 10,
    "errorRate": 1.0
  },
  "errorSummary": {
    "byType": {
      "FIELD_FORMAT_INVALID": 3,
      "ACCOUNT_NOT_FOUND": 2,
      "AMOUNT_OUT_OF_RANGE": 2,
      "DATE_INVALID": 2,
      "DUPLICATE_RECORD": 1
    },
    "bySeverity": {
      "CRITICAL": 0,
      "ERROR": 10,
      "WARNING": 0,
      "INFO": 0
    }
  },
  "errors": [
    {
      "recordId": "REC-001",
      "sequenceNumber": 1,
      "status": "ERROR",
      "errorCode": "DATE_FORMAT_INVALID",
      "errorMessage": "Date format invalid. Expected YYYY-MM-DD, found 01/15/2024",
      "field": "ValueDate",
      "fieldValue": "01/15/2024",
      "suggestedFix": "Change date format to YYYY-MM-DD (2024-01-15)"
    },
    {
      "recordId": "REC-005",
      "sequenceNumber": 5,
      "status": "ERROR",
      "errorCode": "ACCOUNT_NOT_FOUND",
      "errorMessage": "Account does not exist in system",
      "field": "CreditAccount",
      "fieldValue": "9999999999",
      "suggestedFix": "Verify account number or use valid account"
    }
  ]
}
```

## CSV Format Error Report

```csv
Record ID,Sequence Number,Status,Error Code,Error Message,Field,Field Value,Suggested Fix
REC-001,1,ERROR,DATE_FORMAT_INVALID,Date format invalid. Expected YYYY-MM-DD found 01/15/2024,ValueDate,01/15/2024,Change date format to YYYY-MM-DD (2024-01-15)
REC-005,5,ERROR,ACCOUNT_NOT_FOUND,Account does not exist in system,CreditAccount,9999999999,Verify account number or use valid account
REC-012,12,ERROR,AMOUNT_OUT_OF_RANGE,Amount exceeds maximum limit of $1000000.00,Amount,1500000.00,Reduce amount to within limit or request limit increase
```

## Error Report Best Practices

1. **Clear Error Messages**: Actionable, specific error messages
2. **Error Codes**: Standard error codes for programmatic handling
3. **Suggested Fixes**: Provide suggestions for fixing errors
4. **Multiple Formats**: Support human-readable and machine-readable formats
5. **Comprehensive**: Include all relevant information
6. **Categorized**: Group errors by type and severity

## Related Documents

- `docs/07-error-handling-and-reconciliation.md` - Error handling
- `examples/validation-rules-example.md` - Validation rules
- `docs/05-validation-and-controls.md` - Validation and controls
