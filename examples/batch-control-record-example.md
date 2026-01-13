# Batch Control Record Example

## Overview

This document shows examples of control records used in batch processing for validation and reconciliation.

## Control Record Types

### 1. Header Control Record

**Purpose**: File metadata and expected totals

**Example (CSV Format)**:
```
H,BATCH-2024-01-15-001,CLIENT-12345,2024-01-15,USD,1000,500000.00,2.0,2024-01-15T10:30:00Z
```

**Fields Explained**:
- `H`: Record type (Header)
- `BATCH-2024-01-15-001`: Unique batch identifier
- `CLIENT-12345`: Corporate client identifier
- `2024-01-15`: File creation date
- `USD`: Currency code
- `1000`: Expected record count
- `500000.00`: Expected total amount
- `2.0`: File format version
- `2024-01-15T10:30:00Z`: File creation timestamp

### 2. Trailer Control Record

**Purpose**: Verification totals and hash

**Example (CSV Format)**:
```
T,BATCH-2024-01-15-001,1000,500000.00,a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890,2024-01-15T10:35:00Z
```

**Fields Explained**:
- `T`: Record type (Trailer)
- `BATCH-2024-01-15-001`: Batch ID (must match header)
- `1000`: Actual record count (must match header)
- `500000.00`: Actual total amount (must match header)
- `a1b2c3...`: SHA-256 hash of all data records
- `2024-01-15T10:35:00Z`: Processing timestamp

## Control Totals

### Record Count Control

**Header**: `Record Count: 1000`
**Trailer**: `Record Count: 1000`
**Validation**: Must match exactly

**Example**:
```
Header: 1000 records expected
Processing: 1000 records processed
Trailer: 1000 records confirmed
Status: ✅ Match
```

### Amount Control

**Header**: `Total Amount: $500,000.00`
**Trailer**: `Total Amount: $500,000.00`
**Validation**: Must match exactly (to the cent)

**Example**:
```
Header: $500,000.00 expected
Processing: $500,000.00 processed
Trailer: $500,000.00 confirmed
Status: ✅ Match
```

### Hash Control

**Purpose**: Data integrity verification

**Calculation**:
1. Concatenate all data records (excluding header/trailer)
2. Calculate SHA-256 hash
3. Compare with trailer hash

**Example**:
```
Data Records Hash: a1b2c3d4e5f6...
Trailer Hash: a1b2c3d4e5f6...
Status: ✅ Match (Data integrity verified)
```

## Control Record Validation

### Validation Rules

1. **Batch ID Consistency**
   - Header batch ID must match trailer batch ID
   - Batch ID must be unique (not already processed)

2. **Record Count Match**
   - Header record count = actual data records
   - Trailer record count = actual data records
   - All counts must match

3. **Amount Match**
   - Header total = sum of data record amounts
   - Trailer total = sum of data record amounts
   - Totals must match exactly (to the cent)

4. **Hash Verification**
   - Calculated hash = trailer hash
   - Must match exactly
   - Verifies data integrity

### Validation Failure Examples

**Example 1: Record Count Mismatch**
```
Header: 1000 records expected
Processing: 999 records found
Trailer: 999 records
Status: ❌ FAIL - Record count mismatch
Action: Reject file, investigate missing record
```

**Example 2: Amount Mismatch**
```
Header: $500,000.00 expected
Processing: $499,999.50 processed
Trailer: $499,999.50
Status: ❌ FAIL - Amount mismatch ($0.50 difference)
Action: Reject file, investigate discrepancy
```

**Example 3: Hash Mismatch**
```
Calculated Hash: a1b2c3d4e5f6...
Trailer Hash: x9y8z7w6v5u4...
Status: ❌ FAIL - Hash mismatch (data integrity issue)
Action: Reject file, investigate data corruption
```

## XML Format Example

**Header**:
```xml
<Header>
  <RecordType>H</RecordType>
  <BatchID>BATCH-2024-01-15-001</BatchID>
  <ClientID>CLIENT-12345</ClientID>
  <FileDate>2024-01-15</FileDate>
  <Currency>USD</Currency>
  <RecordCount>1000</RecordCount>
  <TotalAmount>500000.00</TotalAmount>
  <FileVersion>2.0</FileVersion>
  <Timestamp>2024-01-15T10:30:00Z</Timestamp>
</Header>
```

**Trailer**:
```xml
<Trailer>
  <RecordType>T</RecordType>
  <BatchID>BATCH-2024-01-15-001</BatchID>
  <RecordCount>1000</RecordCount>
  <TotalAmount>500000.00</TotalAmount>
  <Hash>a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890</Hash>
  <Timestamp>2024-01-15T10:35:00Z</Timestamp>
</Trailer>
```

## Fixed-Width Format Example

**Header** (200 characters):
```
H BATCH-2024-01-15-001 CLIENT-12345  2024-01-15USD1000       500000.00    2.0  2024-01-15T10:30:00Z
```

**Trailer** (200 characters):
```
T BATCH-2024-01-15-001 1000       500000.00    a1b2c3d4e5f6789012345678901234567890123456789012345678901234567890 2024-01-15T10:35:00Z
```

## Best Practices

1. **Always Include Control Records**: Header and trailer required
2. **Verify Totals**: Always verify control totals match
3. **Hash Verification**: Use hash for data integrity
4. **Unique Batch IDs**: Ensure batch IDs are unique
5. **Timestamp**: Include timestamps for audit trail
6. **Versioning**: Include file format version

## Related Documents

- `docs/05-validation-and-controls.md` - Validation and controls
- `examples/bulk-payment-file-spec.md` - File specification
- `diagrams/settlement-and-reconciliation.md` - Reconciliation flow
