# Bulk Load Patterns

## Overview

Bulk load patterns are essential for processing large volumes of data efficiently. In banking, these patterns handle corporate file uploads, payroll processing, and bulk transactions.

## Core Patterns

### 1. File-Based Ingestion

**Pattern**: Files uploaded via portal, SFTP, or API

**Flow:**
1. Client uploads file (CSV, XML, fixed-width)
2. File stored in landing zone
3. File validated (structure, format)
4. File moved to processing queue
5. Batch processing initiated

**Characteristics:**
- Asynchronous processing
- File-based contract
- Versioned file formats
- Schema validation

**Example**: Corporate client uploads payroll file via banking portal. File validated, then processed in batch.

### 2. Chunked Processing

**Pattern**: Large files split into chunks for parallel processing

**Flow:**
1. File received and validated
2. File split into chunks (e.g., 10,000 records per chunk)
3. Chunks processed in parallel
4. Results aggregated
5. Final validation and commit

**Benefits:**
- Parallel processing (faster)
- Fault isolation (one chunk fails, others continue)
- Resource management (process chunks within limits)
- Progress tracking (chunk-level status)

**Example**: 100,000 record file split into 10 chunks of 10,000. Processed in parallel, results combined.

### 3. Staging Tables

**Pattern**: Data loaded into staging tables before final processing

**Flow:**
1. File parsed and loaded into staging table
2. Data validated in staging
3. Business rules applied
4. Valid records moved to production
5. Invalid records logged for review

**Benefits:**
- Separation of concerns (staging vs production)
- Validation before production impact
- Easy rollback (delete staging data)
- Audit trail (staging table history)

**Example**: Payroll file loaded into `staging.payroll_upload`. Validated, then moved to `production.payroll_transactions`.

### 4. Control Records

**Pattern**: File includes control/trailer records with totals

**Structure:**
```
Header Record: File metadata, batch ID, date
Data Records: Transaction records
Trailer Record: Record count, total amount, hash
```

**Validation:**
- Record count matches trailer
- Total amount matches trailer
- Hash verification
- Date consistency

**Example**: File with 1,000 records, trailer shows count=1000, total=$500,000. Validate count and total match.

### 5. Two-Phase Processing

**Pattern**: Validate first, then apply

**Phase 1: Validation**
- Parse file
- Validate all records
- Check business rules
- Verify control totals
- Generate validation report

**Phase 2: Application**
- Only if validation passes
- Apply transactions
- Update balances
- Generate confirmation
- Send notifications

**Benefits:**
- All-or-nothing validation
- No partial application
- Clear error reporting
- Safe retry

**Example**: Payroll file validated completely. If valid, all payments applied. If invalid, none applied, error report generated.

## Advanced Patterns

### 6. Streaming Processing

**Pattern**: Process file as it's read (streaming)

**Flow:**
1. File read in chunks
2. Each chunk processed immediately
3. Results accumulated
4. No need to load entire file into memory

**Use Cases:**
- Very large files (> 1 GB)
- Memory constraints
- Real-time processing needs

**Example**: 10 GB file processed in 1 MB chunks, processed as read.

### 7. Incremental Processing

**Pattern**: Process only new/changed records

**Flow:**
1. Identify new records (since last batch)
2. Process only new records
3. Update last processed timestamp
4. Skip already processed records

**Benefits:**
- Faster processing
- Reduced load
- Idempotent (safe to rerun)

**Example**: Daily payroll file. Process only records not in previous batch.

### 8. Parallel File Processing

**Pattern**: Multiple files processed in parallel

**Flow:**
1. Multiple files received
2. Files validated independently
3. Files processed in parallel
4. Results aggregated
5. Combined reconciliation

**Benefits:**
- Faster overall processing
- Independent failure (one file fails, others continue)
- Resource utilization

**Example**: 10 corporate clients upload files simultaneously. All processed in parallel.

### 9. Hierarchical Processing

**Pattern**: Process parent-child relationships

**Structure:**
- Parent record (header)
- Child records (details)
- Validation across hierarchy
- Atomic processing (all or nothing)

**Example**: Invoice batch with header (invoice) and lines (line items). Validate and process together.

### 10. Multi-Stage Processing

**Pattern**: Multiple processing stages with validation between

**Stages:**
1. **Ingestion**: File received, stored
2. **Parsing**: File parsed, structure validated
3. **Validation**: Business rules, data quality
4. **Enrichment**: Data enrichment, lookups
5. **Application**: Apply to production
6. **Reconciliation**: Verify results

**Benefits:**
- Clear separation of concerns
- Validation at each stage
- Easy to debug
- Flexible processing

## File Format Patterns

### Fixed-Width Files

**Characteristics:**
- Fixed column positions
- No delimiters
- Efficient (smaller files)
- Requires format specification

**Example:**
```
0001JOHN DOE    00123456789012345678901234567890
0002JANE SMITH  00234567890123456789012345678901
```

### Delimited Files (CSV)

**Characteristics:**
- Delimiter-separated (comma, pipe, tab)
- Flexible columns
- Easy to read
- Requires escaping rules

**Example:**
```
ID,Name,Amount,Account
0001,"John Doe",1000.00,1234567890
0002,"Jane Smith",2000.00,2345678901
```

### XML Files

**Characteristics:**
- Structured, hierarchical
- Self-describing
- Validatable (XSD)
- Larger file size

**Example:**
```xml
<Batch>
  <Header>
    <BatchID>BATCH001</BatchID>
    <Date>2024-01-15</Date>
  </Header>
  <Records>
    <Record>
      <ID>0001</ID>
      <Name>John Doe</Name>
      <Amount>1000.00</Amount>
    </Record>
  </Records>
</Batch>
```

### JSON Files

**Characteristics:**
- Modern, widely used
- Easy to parse
- Hierarchical
- Larger than fixed-width

**Example:**
```json
{
  "batchId": "BATCH001",
  "date": "2024-01-15",
  "records": [
    {
      "id": "0001",
      "name": "John Doe",
      "amount": 1000.00
    }
  ]
}
```

## Error Handling Patterns

### Record-Level Errors

**Pattern**: Invalid records don't fail entire batch

**Flow:**
1. Process all records
2. Invalid records logged
3. Valid records processed
4. Error report generated
5. Partial success allowed

**Example**: 1,000 records, 10 invalid. 990 processed, 10 in error report.

### File-Level Errors

**Pattern**: Critical errors fail entire file

**Flow:**
1. File structure invalid → fail file
2. Control totals don't match → fail file
3. Business rule violation → fail file
4. No partial processing

**Example**: Control total mismatch. Entire file rejected, no records processed.

### Retry Patterns

**Pattern**: Automatic retry with backoff

**Strategies:**
- **Immediate retry**: Retry immediately (transient errors)
- **Exponential backoff**: Wait longer between retries
- **Max retries**: Limit retry attempts
- **Manual review**: After max retries, queue for manual review

## Performance Optimization

### 1. Parallel Processing

- Process chunks in parallel
- Multiple files simultaneously
- Database parallel operations

### 2. Bulk Operations

- Bulk inserts vs individual inserts
- Batch database operations
- Reduced network round-trips

### 3. Indexing Strategy

- Index staging tables appropriately
- Remove indexes during bulk load
- Rebuild indexes after load

### 4. Resource Management

- Connection pooling
- Memory management
- CPU utilization
- I/O optimization

## Security Patterns

### 1. File Encryption

- Encrypt files in transit (TLS)
- Encrypt files at rest
- Key management

### 2. Digital Signatures

- Sign files with digital signature
- Verify signature before processing
- Non-repudiation

### 3. Access Control

- Authentication (who can upload)
- Authorization (what files allowed)
- Audit logging

## Best Practices

1. **Contract-First**: Define file format before implementation
2. **Versioning**: Support multiple file format versions
3. **Validation**: Validate early and often
4. **Idempotency**: Safe to reprocess
5. **Monitoring**: Track processing metrics
6. **Error Reporting**: Detailed, actionable error reports
7. **Documentation**: Clear file format specifications

## Next Steps

- Review `docs/05-validation-and-controls.md` for validation strategies
- Study `docs/06-idempotency-and-reprocessing.md` for idempotency patterns
- Check `examples/bulk-payment-file-spec.md` for file format examples
