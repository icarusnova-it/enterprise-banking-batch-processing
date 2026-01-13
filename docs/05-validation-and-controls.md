# Validation and Controls

## Overview

Validation and controls are **critical** in banking batch processing. They ensure data quality, prevent errors, and maintain regulatory compliance. This document covers the comprehensive validation strategy required for enterprise banking systems.

## Validation Layers

### 1. Syntactic Validation

**Purpose**: Validate file structure and format

**Checks:**
- File format (CSV, XML, fixed-width)
- File encoding (UTF-8, ASCII)
- File structure (header, records, trailer present)
- File integrity (not corrupted, readable)
- File size (within limits)

**Example**: Verify file is valid CSV, UTF-8 encoded, has header and trailer records.

**Failure Impact**: File rejected, no processing

### 2. Semantic Validation

**Purpose**: Validate data types, formats, and structure

**Checks:**
- Data types (numbers, dates, strings)
- Field formats (date format, number format)
- Field lengths (within limits)
- Required fields present
- Optional fields format (if present)

**Example**: Validate date is YYYY-MM-DD format, amount is numeric with 2 decimals.

**Failure Impact**: Record rejected, other records may process

### 3. Business Validation

**Purpose**: Validate business rules and constraints

**Checks:**
- Business rules (amount limits, date ranges)
- Reference data (accounts exist, codes valid)
- Relationships (parent-child, dependencies)
- Duplicate detection
- Cross-field validation

**Example**: Validate payment amount within account limit, account exists and active.

**Failure Impact**: Record rejected, detailed error logged

### 4. Control Validation

**Purpose**: Verify control totals and counts

**Checks:**
- Record count matches trailer
- Total amounts match trailer
- Hash verification
- Date consistency
- Sequence numbers

**Example**: Verify 1,000 records processed, total $100,000 matches control totals.

**Failure Impact**: Entire file rejected (critical)

## Validation Rules by Type

### Amount Validation

**Rules:**
- Amount > 0 (positive)
- Amount within limits (min/max)
- Amount precision (decimal places)
- Currency valid
- Amount format (numeric, no special chars)

**Example**: Validate amount between $0.01 and $1,000,000, 2 decimal places.

### Date Validation

**Rules:**
- Date format valid
- Date in valid range (not future, not too old)
- Business date (not weekends/holidays if required)
- Date consistency (value date vs transaction date)

**Example**: Validate date is YYYY-MM-DD, not more than 30 days in future, not weekend.

### Account Validation

**Rules:**
- Account number format valid
- Account exists in system
- Account is active
- Account type valid for transaction
- Account has sufficient permissions

**Example**: Validate account exists, is active checking account, allows payments.

### Reference Validation

**Rules:**
- Reference codes exist in reference data
- Reference codes valid for context
- Reference relationships valid
- Reference data up-to-date

**Example**: Validate currency code exists in currency reference table.

### Duplicate Detection

**Rules:**
- Duplicate record ID in same file
- Duplicate transaction (same account, amount, date)
- Duplicate batch ID (already processed)

**Example**: Detect if same record ID appears twice in file.

## Control Mechanisms

### 1. Control Totals

**Purpose**: Verify batch totals match expected values

**Types:**
- **Record Count**: Number of records
- **Amount Totals**: Sum of amounts
- **Hash Totals**: Hash of key fields
- **Balance Totals**: Account balance changes

**Implementation:**
- Trailer record contains control totals
- Calculate totals during processing
- Compare calculated vs expected
- Fail if mismatch

**Example**: Trailer shows count=1000, total=$500,000. Verify processing matches.

### 2. Record Counts

**Purpose**: Verify all records processed

**Checks:**
- Header record count matches actual
- Trailer record count matches processed
- No missing records
- No extra records

**Example**: Header says 1,000 records, verify exactly 1,000 processed.

### 3. Hash Verification

**Purpose**: Verify data integrity

**Implementation:**
- Calculate hash of key fields per record
- Sum hashes or create composite hash
- Compare with trailer hash
- Fail if mismatch

**Example**: Calculate hash of (account, amount, date) for each record, compare with trailer.

### 4. Sequence Numbers

**Purpose**: Verify no records skipped

**Implementation:**
- Records have sequence numbers
- Verify sequential (no gaps, no duplicates)
- Fail if sequence broken

**Example**: Records numbered 1-1000, verify all present, no gaps.

## Dual Control (Maker/Checker)

### Overview

**Principle**: Critical operations require two people

**Maker**: Creates/submits the batch
**Checker**: Approves/validates before processing

**Separation**: Different people, different roles

### Maker Responsibilities

1. **Create Batch**: Prepare file, enter data
2. **Initial Validation**: Basic checks
3. **Submit for Approval**: Submit to checker
4. **Correct Errors**: Fix issues identified by checker

### Checker Responsibilities

1. **Review Batch**: Review file and data
2. **Validate**: Perform validation checks
3. **Approve or Reject**: Approve if valid, reject if not
4. **Audit Trail**: Log approval/rejection

### Approval Workflow

**Flow:**
1. Maker creates batch
2. Maker submits for approval
3. Checker reviews
4. Checker approves or rejects
5. If approved, batch processed
6. If rejected, returned to maker

**Example**: Corporate client (maker) uploads payroll file. Bank officer (checker) reviews and approves before processing.

### When Dual Control Required

**Mandatory for:**
- High-value batches (> threshold)
- Critical operations (settlement, reconciliation)
- Regulatory requirements
- Risk management policies

**Optional for:**
- Low-value batches
- Routine operations
- Pre-approved templates

### Audit Trail

**What to Log:**
- Who created batch (maker)
- When created
- Who approved (checker)
- When approved
- Approval status
- Any comments/notes

## Validation Strategies

### 1. Fail-Fast Validation

**Strategy**: Stop on first error

**Use When:**
- Critical errors (file format, control totals)
- All-or-nothing processing
- Fast feedback needed

**Example**: File format invalid → stop immediately, don't parse.

### 2. Collect-All-Errors Validation

**Strategy**: Collect all errors, report at end

**Use When:**
- Record-level errors
- Want to see all issues
- Partial processing allowed

**Example**: Validate all records, collect all errors, report complete error list.

### 3. Progressive Validation

**Strategy**: Validate in stages, stop at first failure

**Stages:**
1. File structure → if fail, stop
2. Record format → if fail, stop
3. Business rules → collect errors, continue
4. Control totals → if fail, stop

**Example**: Validate structure first, if OK validate records, if OK validate business rules.

### 4. Parallel Validation

**Strategy**: Validate multiple aspects simultaneously

**Benefits:**
- Faster validation
- Comprehensive error reporting
- Better user experience

**Example**: Validate format, data types, and business rules in parallel.

## Error Handling

### Error Classification

**Critical Errors** (fail entire batch):
- File format invalid
- Control totals mismatch
- Critical business rule violation
- Security violation

**Warning Errors** (record rejected):
- Record format issue
- Missing optional field
- Non-critical business rule violation

**Info Messages**:
- Data enrichment applied
- Default values used
- Assumptions made

### Error Reporting

**Error Report Contents:**
- File identifier
- Batch ID
- Error summary (counts by type)
- Detailed errors:
  - Record number
  - Field name
  - Error code
  - Error message
  - Suggested fix

**Format:**
- Human-readable report
- Machine-readable (CSV, JSON)
- Portal display
- Email notification

### Error Recovery

**Strategies:**
- **Retry**: Automatic retry for transient errors
- **Manual Review**: Queue for manual review
- **Correction**: Allow file correction and resubmission
- **Partial Processing**: Process valid records, report errors

## Validation Performance

### Optimization Strategies

1. **Early Validation**: Validate as early as possible
2. **Parallel Validation**: Validate multiple aspects in parallel
3. **Caching**: Cache reference data for lookups
4. **Batch Validation**: Validate records in batches
5. **Lazy Validation**: Defer expensive validations

### Monitoring

**Metrics:**
- Validation time
- Error rate
- Error types distribution
- Validation throughput

**Alerts:**
- High error rate
- Slow validation
- Validation failures

## Regulatory Compliance

### Validation Requirements

**Regulatory mandates:**
- Comprehensive validation
- Audit trail of validations
- Error reporting
- Correction procedures

**Compliance:**
- Document validation rules
- Log all validations
- Report validation results
- Maintain validation history

### Audit Trail

**What to Log:**
- All validation checks performed
- Validation results
- Errors found
- Corrections made
- Approvals/rejections

**Retention:**
- Regulatory retention periods
- Access controls
- Immutability (cannot be modified)

## Best Practices

1. **Comprehensive Validation**: Validate at all levels
2. **Clear Error Messages**: Actionable, specific errors
3. **Performance**: Optimize validation for speed
4. **Documentation**: Document all validation rules
5. **Testing**: Test validation with various scenarios
6. **Monitoring**: Track validation metrics
7. **Continuous Improvement**: Refine validation based on errors

## Next Steps

- Review `docs/06-idempotency-and-reprocessing.md` for reprocessing strategies
- Check `examples/validation-rules-example.md` for validation rule examples
- Study `docs/07-error-handling-and-reconciliation.md` for error handling patterns
