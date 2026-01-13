# ADR 0003: Idempotent Batch Design

## Status
Accepted

## Context

Batch processing systems must handle failures, retries, and reprocessing. A critical question: should batches be idempotent (safe to process multiple times) or not?

**Non-idempotent approach:**
- Process batch once
- If failure, manual intervention
- Risk of duplicate processing
- Complex recovery

**Idempotent approach:**
- Safe to process multiple times
- Automatic retry on failure
- No duplicate transactions
- Simpler recovery

## Decision

We will design all batches to be **idempotent**: processing the same batch multiple times produces the same result as processing it once.

## Rationale

### 1. Failure Recovery

**Failure Scenarios:**
- Network failures during processing
- System crashes
- Database connection lost
- Partial processing

**Without Idempotency:**
- Retry creates duplicates
- Data corruption
- Manual cleanup required
- Complex recovery

**With Idempotency:**
- Safe to retry
- No duplicates
- Automatic recovery
- Simpler operations

**Example**: Batch fails halfway through
- **Non-idempotent**: Retry creates duplicate transactions, manual cleanup
- **Idempotent**: Retry processes only unprocessed records, no duplicates

### 2. Network Issues

**Uncertainty Scenarios:**
- Network timeout, unclear if processed
- Connection lost, status unknown
- Retry needed, but was it processed?

**Without Idempotency:**
- Risk of duplicate processing
- Manual verification needed
- Uncertainty

**With Idempotency:**
- Safe to retry
- Idempotent check prevents duplicates
- Clear status

**Example**: Network timeout during processing
- **Non-idempotent**: Unclear if processed, risk of duplicates
- **Idempotent**: Check if processed, safe to retry if not

### 3. Operational Errors

**Human Error:**
- Operator accidentally reprocesses batch
- Wrong batch selected
- Duplicate submission

**Without Idempotency:**
- Duplicate transactions
- Data issues
- Manual correction

**With Idempotency:**
- Safe reprocessing
- No duplicates
- No manual intervention

**Example**: Operator reprocesses batch by mistake
- **Non-idempotent**: Duplicate transactions created, manual correction
- **Idempotent**: Reprocessing safe, no duplicates, no action needed

### 4. System Reliability

**System Requirements:**
- Automatic retry on transient errors
- Self-healing systems
- Reduced manual intervention
- Higher reliability

**Idempotency Enables:**
- Automatic retry
- Self-healing
- Reduced operations overhead
- Higher system reliability

## Implementation Strategy

### 1. Unique Batch ID

**Requirement**: Each batch has unique identifier

**Implementation:**
- Generate unique batch ID on submission
- Store batch ID with batch metadata
- Check if batch ID already processed
- If processed, skip or return existing results

**Example**: Batch ID `BATCH-2024-01-15-001`
- Check if processed
- If yes, skip processing, return results
- If no, process batch

### 2. Record-Level Idempotency

**Requirement**: Each record has unique identifier

**Implementation:**
- Each record has unique record ID
- Check if record ID already processed
- If processed, skip or update
- Process only new records

**Example**: Record ID `REC-001`
- Check if processed
- If yes, skip
- If no, process

### 3. Hash-Based Detection

**Requirement**: Detect duplicates even with different IDs

**Implementation:**
- Calculate hash of key fields (account, amount, date, reference)
- Check if hash already exists
- If exists, skip (duplicate)
- If not, process

**Example**: Hash(account=123, amount=1000, date=2024-01-15, ref=PAY001)
- Check if hash exists
- If yes, skip (duplicate)
- If no, process

### 4. State Management

**Requirement**: Track processing state

**Implementation:**
- Batch has state (PENDING, PROCESSING, COMPLETED, FAILED)
- Check state before processing
- If COMPLETED, skip
- If FAILED, can retry
- Update state during processing

**Example**: Batch state = COMPLETED
- Skip processing
- Return existing results

### 5. Database Constraints

**Requirement**: Database enforces idempotency

**Implementation:**
- Unique constraints on batch ID, record ID
- Database prevents duplicates
- Transaction rollback on failure
- Retry safe

**Example**: Unique constraint on batch_id
- Insert fails if duplicate
- Database enforces idempotency

## Consequences

### Positive

✅ **Reliability**: Higher system reliability
✅ **Automatic Recovery**: Automatic retry on failure
✅ **Operations**: Reduced manual intervention
✅ **Safety**: No duplicate transactions
✅ **Simplicity**: Simpler error recovery

### Negative

❌ **Complexity**: More complex implementation
❌ **Performance**: Idempotency checks add overhead
❌ **Storage**: Need to store processing state

### Mitigations

- **Efficient Checks**: Optimize idempotency checks
- **Indexing**: Index batch ID, record ID for fast lookups
- **Caching**: Cache processing state
- **Performance Testing**: Test idempotency overhead

## Alternatives Considered

### 1. Non-Idempotent Design

**Rejected because:**
- Risk of duplicates
- Complex recovery
- Manual intervention required
- Lower reliability

### 2. Manual Idempotency

**Rejected because:**
- Error-prone
- Inconsistent
- Operations overhead
- Not scalable

## Related Decisions

- ADR 0001: Batch Over Realtime
- ADR 0002: File Contract First

## References

- `docs/06-idempotency-and-reprocessing.md` - Idempotency patterns
- `diagrams/reprocessing-flow.md` - Reprocessing flow
