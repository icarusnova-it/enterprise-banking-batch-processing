# Validation Rules Example

## Overview

This document provides examples of validation rules used in batch processing systems.

## Validation Rule Categories

### 1. Syntactic Validation Rules

**Purpose**: Validate file structure and format

**Examples**:

#### File Format Validation
```yaml
Rule: FILE_FORMAT_VALID
Description: File must be valid CSV format
Check: File can be parsed as CSV
Error Code: FILE_FORMAT_INVALID
Severity: CRITICAL
Action: Reject file
```

#### File Encoding Validation
```yaml
Rule: FILE_ENCODING_VALID
Description: File must be UTF-8 encoded
Check: File encoding is UTF-8
Error Code: FILE_ENCODING_INVALID
Severity: CRITICAL
Action: Reject file
```

#### File Structure Validation
```yaml
Rule: FILE_STRUCTURE_VALID
Description: File must have header, data records, and trailer
Check: 
  - First record is header (starts with "H")
  - Last record is trailer (starts with "T")
  - At least one data record exists
Error Code: FILE_STRUCTURE_INVALID
Severity: CRITICAL
Action: Reject file
```

### 2. Semantic Validation Rules

**Purpose**: Validate data types and formats

**Examples**:

#### Date Format Validation
```yaml
Rule: DATE_FORMAT_VALID
Description: Date must be in YYYY-MM-DD format
Field: ValueDate
Check: Matches pattern ^\d{4}-\d{2}-\d{2}$
Error Code: DATE_FORMAT_INVALID
Severity: ERROR
Action: Reject record
Example Valid: 2024-01-15
Example Invalid: 01/15/2024, 15-01-2024
```

#### Amount Format Validation
```yaml
Rule: AMOUNT_FORMAT_VALID
Description: Amount must be numeric with 2 decimal places
Field: Amount
Check: 
  - Is numeric
  - Has exactly 2 decimal places
  - Format: ^\d+\.\d{2}$
Error Code: AMOUNT_FORMAT_INVALID
Severity: ERROR
Action: Reject record
Example Valid: 1000.00, 1234.56
Example Invalid: 1000, 1000.5, $1000.00
```

#### Account Number Format Validation
```yaml
Rule: ACCOUNT_FORMAT_VALID
Description: Account number must be 10 digits
Field: DebitAccount, CreditAccount
Check: Matches pattern ^\d{10}$
Error Code: ACCOUNT_FORMAT_INVALID
Severity: ERROR
Action: Reject record
Example Valid: 1234567890
Example Invalid: 123-456-7890, 12345, ABC123
```

### 3. Business Validation Rules

**Purpose**: Validate business rules and constraints

**Examples**:

#### Amount Range Validation
```yaml
Rule: AMOUNT_RANGE_VALID
Description: Amount must be between $0.01 and $1,000,000.00
Field: Amount
Check: 0.01 <= Amount <= 1,000,000.00
Error Code: AMOUNT_OUT_OF_RANGE
Severity: ERROR
Action: Reject record
Example Valid: 100.00, 500000.00
Example Invalid: 0.00, 2000000.00
```

#### Account Existence Validation
```yaml
Rule: ACCOUNT_EXISTS
Description: Account must exist in system
Field: DebitAccount, CreditAccount
Check: Account exists in account master table
Error Code: ACCOUNT_NOT_FOUND
Severity: ERROR
Action: Reject record
Lookup: SELECT * FROM accounts WHERE account_number = ?
```

#### Account Status Validation
```yaml
Rule: ACCOUNT_ACTIVE
Description: Account must be active
Field: DebitAccount, CreditAccount
Check: Account status = 'ACTIVE'
Error Code: ACCOUNT_INACTIVE
Severity: ERROR
Action: Reject record
Lookup: SELECT status FROM accounts WHERE account_number = ?
```

#### Date Range Validation
```yaml
Rule: DATE_RANGE_VALID
Description: Value date must be within allowed range
Field: ValueDate
Check: 
  - ValueDate >= CurrentDate (or within past 30 days if allowed)
  - ValueDate <= CurrentDate + 90 days
Error Code: DATE_OUT_OF_RANGE
Severity: ERROR
Action: Reject record
Example Valid: Today, Today + 30 days
Example Invalid: Yesterday (if not allowed), Today + 100 days
```

#### Duplicate Detection
```yaml
Rule: NO_DUPLICATE_RECORDS
Description: Record ID must be unique within batch
Field: RecordID
Check: RecordID not already processed in this batch
Error Code: DUPLICATE_RECORD
Severity: ERROR
Action: Reject record
Check: SELECT COUNT(*) FROM batch_records WHERE record_id = ? AND batch_id = ?
```

#### Currency Validation
```yaml
Rule: CURRENCY_VALID
Description: Currency code must be valid ISO 4217 code
Field: Currency
Check: Currency exists in currency reference table
Error Code: CURRENCY_INVALID
Severity: ERROR
Action: Reject record
Lookup: SELECT * FROM currencies WHERE code = ?
Example Valid: USD, EUR, GBP
Example Invalid: XXX, US$, dollars
```

### 4. Control Validation Rules

**Purpose**: Verify control totals and counts

**Examples**:

#### Record Count Validation
```yaml
Rule: RECORD_COUNT_MATCH
Description: Record count must match between header, actual, and trailer
Check:
  - Header record count = actual data record count
  - Trailer record count = actual data record count
  - All counts match exactly
Error Code: RECORD_COUNT_MISMATCH
Severity: CRITICAL
Action: Reject file
Example:
  Header: 1000
  Actual: 1000
  Trailer: 1000
  Status: ✅ Match
```

#### Amount Total Validation
```yaml
Rule: AMOUNT_TOTAL_MATCH
Description: Total amount must match between header, calculated, and trailer
Check:
  - Header total = sum of data record amounts
  - Trailer total = sum of data record amounts
  - All totals match exactly (to the cent)
Error Code: AMOUNT_TOTAL_MISMATCH
Severity: CRITICAL
Action: Reject file
Example:
  Header: $500,000.00
  Calculated: $500,000.00
  Trailer: $500,000.00
  Status: ✅ Match
```

#### Hash Validation
```yaml
Rule: HASH_MATCH
Description: Calculated hash must match trailer hash
Check:
  - Calculate SHA-256 hash of all data records
  - Compare with trailer hash
  - Must match exactly
Error Code: HASH_MISMATCH
Severity: CRITICAL
Action: Reject file (data integrity issue)
Example:
  Calculated: a1b2c3d4e5f6...
  Trailer: a1b2c3d4e5f6...
  Status: ✅ Match
```

## Validation Rule Implementation

### Rule Definition Format

```yaml
Rule:
  ID: RULE_ID
  Name: Rule Name
  Description: Rule description
  Category: SYNTAXIC | SEMANTIC | BUSINESS | CONTROL
  Severity: CRITICAL | ERROR | WARNING | INFO
  Field: Field name (if applicable)
  Check: Validation logic
  Error Code: ERROR_CODE
  Error Message: Human-readable error message
  Action: REJECT_FILE | REJECT_RECORD | WARNING | INFO
  Lookup: SQL query or reference data lookup (if applicable)
```

### Example Rule Set

```yaml
ValidationRules:
  - ID: FILE_FORMAT_VALID
    Name: File Format Valid
    Category: SYNTAXIC
    Severity: CRITICAL
    Check: Can parse as CSV
    Error Code: FILE_FORMAT_INVALID
    Action: REJECT_FILE
    
  - ID: DATE_FORMAT_VALID
    Name: Date Format Valid
    Category: SEMANTIC
    Severity: ERROR
    Field: ValueDate
    Check: Matches ^\d{4}-\d{2}-\d{2}$
    Error Code: DATE_FORMAT_INVALID
    Action: REJECT_RECORD
    
  - ID: AMOUNT_RANGE_VALID
    Name: Amount Range Valid
    Category: BUSINESS
    Severity: ERROR
    Field: Amount
    Check: 0.01 <= Amount <= 1000000.00
    Error Code: AMOUNT_OUT_OF_RANGE
    Action: REJECT_RECORD
    
  - ID: RECORD_COUNT_MATCH
    Name: Record Count Match
    Category: CONTROL
    Severity: CRITICAL
    Check: Header count = Actual count = Trailer count
    Error Code: RECORD_COUNT_MISMATCH
    Action: REJECT_FILE
```

## Validation Execution Order

1. **Syntactic Validation** (File-level)
   - File format
   - File encoding
   - File structure
   - If fails → reject file

2. **Semantic Validation** (Record-level)
   - Data types
   - Field formats
   - Required fields
   - If fails → reject record

3. **Business Validation** (Record-level)
   - Business rules
   - Reference data
   - Limits and constraints
   - If fails → reject record (or file if critical)

4. **Control Validation** (File-level)
   - Record counts
   - Amount totals
   - Hash verification
   - If fails → reject file

## Related Documents

- `docs/05-validation-and-controls.md` - Validation and controls
- `examples/bulk-payment-file-spec.md` - File specification
- `examples/batch-control-record-example.md` - Control records
