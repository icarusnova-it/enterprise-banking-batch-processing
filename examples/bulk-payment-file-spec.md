# Bulk Payment File Specification

## Overview

This document specifies the file format for bulk payment uploads in corporate banking systems.

## File Format

**Format**: CSV (Comma-Separated Values)
**Encoding**: UTF-8
**Version**: 2.0
**Date**: 2024-01-15

## File Structure

```
Header Record
Data Records (1 to N)
Trailer Record
```

## Record Types

### 1. Header Record

**Format**: First record in file
**Fields**:

| Field | Position | Type | Length | Required | Description |
|-------|----------|------|--------|----------|-------------|
| Record Type | 1 | String | 1 | Yes | Always "H" |
| Batch ID | 2 | String | 20 | Yes | Unique batch identifier |
| Client ID | 3 | String | 15 | Yes | Corporate client identifier |
| File Date | 4 | Date | 10 | Yes | File creation date (YYYY-MM-DD) |
| Currency | 5 | String | 3 | Yes | Currency code (ISO 4217) |
| Record Count | 6 | Integer | 10 | Yes | Number of data records |
| Total Amount | 7 | Decimal | 15.2 | Yes | Total amount (with 2 decimals) |
| File Version | 8 | String | 5 | Yes | File format version (e.g., "2.0") |
| Reserved | 9 | String | 20 | No | Reserved for future use |

**Example**:
```
H,BATCH-2024-01-15-001,CLIENT-12345,2024-01-15,USD,1000,500000.00,2.0,
```

### 2. Data Records

**Format**: Payment transaction records
**Fields**:

| Field | Position | Type | Length | Required | Description |
|-------|----------|------|--------|----------|-------------|
| Record Type | 1 | String | 1 | Yes | Always "D" |
| Record ID | 2 | String | 20 | Yes | Unique record identifier |
| Sequence Number | 3 | Integer | 10 | Yes | Sequential record number |
| Debit Account | 4 | String | 20 | Yes | Source account number |
| Credit Account | 5 | String | 20 | Yes | Destination account number |
| Amount | 6 | Decimal | 15.2 | Yes | Payment amount (with 2 decimals) |
| Currency | 7 | String | 3 | Yes | Currency code (ISO 4217) |
| Value Date | 8 | Date | 10 | Yes | Value date (YYYY-MM-DD) |
| Payment Reference | 9 | String | 50 | Yes | Payment reference/description |
| Beneficiary Name | 10 | String | 100 | No | Beneficiary name |
| Beneficiary Address | 11 | String | 200 | No | Beneficiary address |
| Payment Method | 12 | String | 10 | Yes | Payment method (WIRE, ACH, etc.) |
| Urgency | 13 | String | 10 | No | Urgency level (NORMAL, URGENT) |
| Reserved | 14 | String | 50 | No | Reserved for future use |

**Example**:
```
D,REC-001,1,1234567890,9876543210,1000.00,USD,2024-01-16,PAY-001,John Doe,123 Main St,WIRE,NORMAL,
```

### 3. Trailer Record

**Format**: Last record in file
**Fields**:

| Field | Position | Type | Length | Required | Description |
|-------|----------|------|--------|----------|-------------|
| Record Type | 1 | String | 1 | Yes | Always "T" |
| Batch ID | 2 | String | 20 | Yes | Batch ID (must match header) |
| Record Count | 3 | Integer | 10 | Yes | Number of data records (must match header) |
| Total Amount | 4 | Decimal | 15.2 | Yes | Total amount (must match header) |
| Hash | 5 | String | 64 | Yes | SHA-256 hash of all data records |
| Reserved | 6 | String | 50 | No | Reserved for future use |

**Example**:
```
T,BATCH-2024-01-15-001,1000,500000.00,a1b2c3d4e5f6...,,
```

## Validation Rules

### Syntactic Validation

1. **File Structure**
   - File must start with header record
   - File must end with trailer record
   - At least one data record required

2. **Record Format**
   - All records must be valid CSV
   - Field count must match specification
   - No empty records allowed

3. **Encoding**
   - File must be UTF-8 encoded
   - Special characters properly encoded

### Semantic Validation

1. **Data Types**
   - Record Type: Must be "H", "D", or "T"
   - Dates: Must be YYYY-MM-DD format
   - Amounts: Must be numeric with 2 decimals
   - Integers: Must be numeric

2. **Required Fields**
   - All required fields must be present
   - No null values in required fields

3. **Field Formats**
   - Dates: Valid date format
   - Amounts: Positive, within limits
   - Account numbers: Valid format
   - Currency codes: Valid ISO 4217 codes

### Business Validation

1. **Amount Validation**
   - Amount > 0
   - Amount within account limits
   - Amount within batch limits

2. **Account Validation**
   - Debit account exists
   - Credit account exists
   - Accounts are active
   - Accounts allow payments

3. **Date Validation**
   - Value date not in past (or within allowed range)
   - Value date not too far in future
   - Business date (not weekend/holiday if required)

4. **Reference Validation**
   - Payment reference unique (or within batch)
   - Payment method valid
   - Currency matches account currency

### Control Validation

1. **Record Count**
   - Header record count = actual data record count
   - Trailer record count = actual data record count
   - No missing records
   - No extra records

2. **Total Amount**
   - Header total = sum of data record amounts
   - Trailer total = sum of data record amounts
   - Totals match exactly

3. **Hash Verification**
   - Calculate hash of all data records
   - Compare with trailer hash
   - Must match exactly

4. **Batch ID Consistency**
   - Header batch ID = trailer batch ID
   - Batch ID unique (not already processed)

## Error Codes

### File-Level Errors

- `FILE_FORMAT_INVALID`: File format not recognized
- `FILE_ENCODING_INVALID`: File encoding not UTF-8
- `FILE_STRUCTURE_INVALID`: File structure incorrect
- `MISSING_HEADER`: Header record missing
- `MISSING_TRAILER`: Trailer record missing
- `CONTROL_TOTALS_MISMATCH`: Control totals don't match

### Record-Level Errors

- `RECORD_FORMAT_INVALID`: Record format incorrect
- `FIELD_MISSING`: Required field missing
- `FIELD_FORMAT_INVALID`: Field format incorrect
- `FIELD_VALUE_INVALID`: Field value invalid
- `AMOUNT_INVALID`: Amount invalid or out of range
- `ACCOUNT_INVALID`: Account doesn't exist or invalid
- `DATE_INVALID`: Date invalid or out of range
- `CURRENCY_INVALID`: Currency code invalid
- `DUPLICATE_RECORD`: Duplicate record ID

## Example File

```
H,BATCH-2024-01-15-001,CLIENT-12345,2024-01-15,USD,2,2000.00,2.0,
D,REC-001,1,1234567890,9876543210,1000.00,USD,2024-01-16,PAY-001,John Doe,123 Main St,WIRE,NORMAL,
D,REC-002,2,1234567890,9876543211,1000.00,USD,2024-01-16,PAY-002,Jane Smith,456 Oak Ave,WIRE,NORMAL,
T,BATCH-2024-01-15-001,2,2000.00,a1b2c3d4e5f6...,,
```

## Version History

- **Version 2.0** (2024-01-15): Added hash verification, enhanced validation
- **Version 1.0** (2023-01-01): Initial version

## Backward Compatibility

- Version 2.0 files are backward compatible with version 1.0 processing
- Version 1.0 files can be processed by version 2.0 system (with warnings)

## Related Documents

- `docs/04-file-based-processing.md` - File-based processing
- `docs/05-validation-and-controls.md` - Validation and controls
- `examples/validation-rules-example.md` - Validation rules example
