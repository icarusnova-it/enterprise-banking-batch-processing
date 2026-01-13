# Idempotency and Reprocessing

## Overview

Idempotency and reprocessing are **essential** for reliable batch processing. They ensure that batches can be safely retried, reprocessed, and recovered from failures without causing duplicate transactions or data corruption.

## What is Idempotency?

**Definition**: An operation is idempotent if performing it multiple times produces the same result as performing it once.

**In Batch Processing**: Processing the same batch multiple times should:
- Produce the same results
- Not create duplicate transactions
- Not cause data corruption
- Be safe to retry

**Example**: Process payroll file twice → same payments created once, not duplicated.

## Why Idempotency Matters

### 1. Failure Recovery

**Scenario**: Batch fails halfway through

**Without Idempotency:**
- Retry creates duplicates
- Data corruption
- Manual cleanup required

**With Idempotency:**
- Safe to retry
- No duplicates
- Automatic recovery

### 2. Network Issues

**Scenario**: Network timeout, unclear if batch processed

**Without Idempotency:**
- Risk of duplicate processing
- Manual verification needed
- Uncertainty

**With Idempotency:**
- Safe to retry
- Idempotent check prevents duplicates
- Clear status

### 3. Operational Errors

**Scenario**: Operator accidentally reprocesses batch

**Without Idempotency:**
- Duplicate transactions
- Data issues
- Manual correction

**With Idempotency:**
- Safe reprocessing
- No duplicates
- No manual intervention

## Idempotency Strategies

### 1. Unique Batch ID

**Strategy**: Each batch has unique identifier

**Implementation:**
- Generate unique batch ID on submission
- Store batch ID with batch metadata
- Check if batch ID already processed
- If processed, skip or return existing results

**Example**: Batch ID `BATCH-2024-01-15-001`. Check if processed, if yes skip.

**Key Points:**
- Batch ID must be unique
- Batch ID immutable (cannot change)
- Batch ID stored in audit trail

### 2. Record-Level Idempotency

**Strategy**: Each record has unique identifier

**Implementation:**
- Each record has unique record ID
- Check if record ID already processed
- If processed, skip or update
- Process only new records

**Example**: Record ID `REC-001`. Check if processed, if yes skip.

**Use Cases:**
- Partial batch processing
- Incremental processing
- Record-level recovery

### 3. Hash-Based Idempotency

**Strategy**: Hash key fields to detect duplicates

**Implementation:**
- Calculate hash of key fields (account, amount, date, reference)
- Check if hash already exists
- If exists, skip (duplicate)
- If not, process

**Example**: Hash(account=123, amount=1000, date=2024-01-15, ref=PAY001). Check if hash exists.

**Benefits:**
- Detects duplicates even with different record IDs
- Works across batches
- Flexible (can hash any fields)

### 4. State-Based Idempotency

**Strategy**: Track processing state

**Implementation:**
- Batch has state (PENDING, PROCESSING, COMPLETED, FAILED)
- Check state before processing
- If COMPLETED, skip
- If FAILED, can retry
- Update state during processing

**Example**: Batch state = COMPLETED → skip processing, return results.

**States:**
- **PENDING**: Not started
- **PROCESSING**: Currently processing
- **COMPLETED**: Successfully completed
- **FAILED**: Failed, can retry
- **CANCELLED**: Cancelled, won't process

### 5. Transaction-Based Idempotency

**Strategy**: Use database transactions for idempotency

**Implementation:**
- Use unique constraints (batch ID, record ID)
- Database prevents duplicates
- Transaction rollback on failure
- Retry safe

**Example**: Unique constraint on batch_id. Insert fails if duplicate.

**Benefits:**
- Database enforces idempotency
- No application logic needed
- Atomic operations

## Reprocessing Strategies

### 1. Full Reprocessing

**Strategy**: Reprocess entire batch from scratch

**Use When:**
- Batch failed completely
- Data corruption suspected
- Need clean reprocessing

**Process:**
1. Mark original batch as failed
2. Create new batch (or reuse batch ID)
3. Process all records
4. Verify results

**Example**: Payroll batch failed, reprocess entire file.

**Considerations:**
- Must be idempotent
- May need to rollback previous attempt
- Can be time-consuming

### 2. Partial Reprocessing

**Strategy**: Reprocess only failed records

**Use When:**
- Some records succeeded
- Only some records failed
- Want to avoid reprocessing successful records

**Process:**
1. Identify failed records
2. Create batch with only failed records
3. Process failed records
4. Merge results

**Example**: 1,000 records, 50 failed. Reprocess only 50 failed records.

**Benefits:**
- Faster
- Less resource usage
- Focused on errors

### 3. Incremental Reprocessing

**Strategy**: Process only new/changed records

**Use When:**
- Daily/incremental batches
- Only new records since last batch
- Avoid reprocessing existing records

**Process:**
1. Identify new records (since last batch)
2. Process only new records
3. Update last processed timestamp
4. Skip already processed records

**Example**: Daily payroll file. Process only records not in previous batch.

**Benefits:**
- Efficient
- Fast processing
- Idempotent by design

### 4. Rollback and Reprocess

**Strategy**: Rollback previous attempt, then reprocess

**Use When:**
- Previous attempt partially succeeded
- Need clean state
- Data integrity critical

**Process:**
1. Rollback previous attempt (logical or physical)
2. Reset batch state
3. Reprocess batch
4. Verify results

**Example**: Batch partially processed, rollback changes, reprocess.

**Types of Rollback:**
- **Logical Rollback**: Mark records as rolled back, don't delete
- **Physical Rollback**: Delete records, restore previous state

## Implementation Patterns

### Pattern 1: Idempotent Check at Start

```pseudocode
function processBatch(batchId) {
    // Check if already processed
    if (isBatchProcessed(batchId)) {
        return getBatchResults(batchId);
    }
    
    // Mark as processing
    markBatchProcessing(batchId);
    
    try {
        // Process batch
        results = processBatchRecords(batchId);
        
        // Mark as completed
        markBatchCompleted(batchId, results);
        
        return results;
    } catch (error) {
        // Mark as failed
        markBatchFailed(batchId, error);
        throw error;
    }
}
```

### Pattern 2: Record-Level Idempotency

```pseudocode
function processRecord(recordId, recordData) {
    // Check if record already processed
    if (isRecordProcessed(recordId)) {
        return getRecordResult(recordId);
    }
    
    // Process record
    result = processRecordData(recordData);
    
    // Mark as processed
    markRecordProcessed(recordId, result);
    
    return result;
}
```

### Pattern 3: Hash-Based Duplicate Detection

```pseudocode
function processRecord(recordData) {
    // Calculate hash
    hash = calculateHash(recordData.keyFields);
    
    // Check if hash exists
    if (hashExists(hash)) {
        return getExistingResult(hash);
    }
    
    // Process record
    result = processRecordData(recordData);
    
    // Store hash
    storeHash(hash, result);
    
    return result;
}
```

## Rollback Strategies

### 1. Logical Rollback

**Strategy**: Mark records as rolled back, don't delete

**Implementation:**
- Add rollback flag to records
- Queries exclude rolled back records
- Can restore by removing flag
- Preserves audit trail

**Example**: Set `rolled_back = true` on records, queries filter out.

**Benefits:**
- Preserves history
- Can restore
- Audit trail intact

### 2. Physical Rollback

**Strategy**: Delete records, restore previous state

**Implementation:**
- Delete records created by batch
- Restore previous state
- Update balances
- Clear processing state

**Example**: Delete payment transactions, restore account balances.

**Benefits:**
- Clean state
- No orphaned records
- Simpler queries

**Risks:**
- Data loss if not careful
- Complex if dependencies exist

### 3. Compensation Transactions

**Strategy**: Create compensating transactions to reverse

**Implementation:**
- Create reverse transactions
- Opposite of original
- Net effect is zero
- Preserves audit trail

**Example**: Payment of $1000 → create reversal of -$1000.

**Benefits:**
- Complete audit trail
- Can see what was reversed
- No data deletion

## Best Practices

### 1. Always Use Batch IDs

- Every batch must have unique ID
- Check batch ID before processing
- Store batch ID in results

### 2. Record-Level Identifiers

- Each record should have unique ID
- Check record ID before processing
- Support record-level idempotency

### 3. State Management

- Track batch state clearly
- Update state atomically
- Handle state transitions correctly

### 4. Hash Verification

- Use hashes for duplicate detection
- Hash key fields (not all fields)
- Store hashes for future checks

### 5. Audit Trail

- Log all processing attempts
- Log idempotency checks
- Log rollbacks and reprocessing

### 6. Testing

- Test idempotency thoroughly
- Test reprocessing scenarios
- Test failure and recovery

## Common Pitfalls

### 1. Not Checking Idempotency

**Problem**: Process batch without checking if already processed

**Solution**: Always check batch ID/state before processing

### 2. Race Conditions

**Problem**: Multiple processes try to process same batch

**Solution**: Use locking, atomic state updates

### 3. Partial State Updates

**Problem**: State updated but processing not completed

**Solution**: Use transactions, atomic updates

### 4. Missing Record IDs

**Problem**: Records don't have unique IDs

**Solution**: Generate unique IDs for all records

## Next Steps

- Review `docs/07-error-handling-and-reconciliation.md` for error handling
- Check `adr/0003-idempotent-batch-design.md` for architectural decisions
- Study `docs/10-operational-model.md` for operational procedures
