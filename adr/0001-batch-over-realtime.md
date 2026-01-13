# ADR 0001: Batch Over Realtime for Corporate Bulk Operations

## Status
Accepted

## Context

Corporate banking clients frequently need to process large volumes of transactions (payroll, bulk payments, collections). The question arises: should these be processed in real-time or as batch operations?

**Real-time approach:**
- Process each transaction immediately via API
- Low latency (< 1 second per transaction)
- Immediate feedback
- Higher infrastructure costs
- More complex error handling at scale

**Batch approach:**
- Process transactions in files/batches
- Scheduled or event-triggered processing
- Bulk operations
- Lower infrastructure costs
- Natural fit for file-based workflows

## Decision

We will use **batch processing** for corporate bulk operations instead of real-time processing.

## Rationale

### 1. Volume and Efficiency

**Corporate Reality:**
- Corporate clients process thousands to millions of transactions
- They provide files, not individual API calls
- Bulk operations are more efficient than individual transactions

**Example**: 50,000 payroll payments
- **Realtime**: 50,000 API calls, 50,000 database transactions, high overhead
- **Batch**: 1 file upload, bulk database operations, optimized processing

### 2. Operational Windows

**Banking Operations:**
- Banks have defined operational windows
- End-of-day, overnight, scheduled windows
- Batch processing fits naturally into these windows
- Real-time would require 24/7 high availability

**Example**: Payroll processing at end-of-day window (6 PM - 6 AM)
- Batch: Process during window, no real-time pressure
- Realtime: Would require 24/7 availability, higher costs

### 3. Cost Efficiency

**Infrastructure Costs:**
- Batch: Lower infrastructure costs (scheduled resources)
- Realtime: Higher costs (always-on, high availability)
- Bulk operations more efficient than individual

**Example**: 
- Batch: Process 100,000 records in 30 minutes, scheduled resources
- Realtime: 100,000 API calls, always-on infrastructure, higher costs

### 4. Regulatory and Compliance

**Banking Requirements:**
- Dual control (maker/checker) - natural in batch workflows
- Reconciliation - batch totals easier to reconcile
- Audit trails - batch processing provides clear audit trails
- Settlement - end-of-day settlement is batch-oriented

**Example**: Payroll batch
- Batch: Maker uploads file, checker approves, batch processed, reconciliation performed
- Realtime: Would need approval per transaction or complex approval workflows

### 5. Error Handling

**Error Management:**
- Batch: Comprehensive error reports, partial processing, clear error handling
- Realtime: Individual transaction errors, more complex error handling at scale

**Example**: 1,000 records, 10 errors
- Batch: Process 990, detailed error report for 10
- Realtime: 10 failed API calls, need to track and handle individually

### 6. File-Based Workflows

**Corporate Client Behavior:**
- Corporate clients work with files (CSV, XML, fixed-width)
- They upload files via banking portals or SFTP
- File-based workflows are standard in corporate banking
- Real-time would require changing client behavior

**Example**: Corporate client uploads payroll file via portal
- Batch: Natural workflow, file upload → processing
- Realtime: Would require API integration, changing client behavior

## When Realtime is Appropriate

Realtime processing is appropriate for:
- **Customer-facing transactions**: ATM withdrawals, point-of-sale
- **Low-latency requirements**: < 1 second response needed
- **Individual transactions**: Not bulk operations
- **Interactive workflows**: User waiting for response

## Consequences

### Positive

✅ **Efficiency**: Bulk operations more efficient
✅ **Cost**: Lower infrastructure costs
✅ **Compliance**: Natural fit for dual control and reconciliation
✅ **Workflow**: Matches corporate client behavior
✅ **Error Handling**: Comprehensive error reporting
✅ **Scalability**: Better scalability for high volumes

### Negative

❌ **Latency**: Not suitable for low-latency requirements
❌ **Real-time Feedback**: No immediate transaction confirmation
❌ **Always-On**: Requires scheduled windows, not 24/7

### Mitigations

- **Hybrid Approach**: Use batch for bulk, realtime for urgent individual transactions
- **Status Tracking**: Provide batch status tracking for visibility
- **Notifications**: Send notifications on batch completion
- **SLA Management**: Define and meet batch processing SLAs

## Alternatives Considered

### 1. Pure Realtime

**Rejected because:**
- Inefficient for high volumes
- Higher costs
- Doesn't match corporate client workflows
- Complex error handling at scale

### 2. Near-Realtime (Micro-batch)

**Considered but:**
- Still batch-oriented (file-based)
- More frequent than end-of-day
- Good for some use cases, but not all

### 3. Hybrid Approach

**Accepted for:**
- Batch for bulk operations
- Realtime for urgent individual transactions
- Best of both worlds

## Related Decisions

- ADR 0002: File Contract First
- ADR 0003: Idempotent Batch Design
- ADR 0004: Dual Control Required

## References

- `docs/02-batch-processing-in-banking.md` - Batch processing in banking context
- `docs/03-bulk-load-patterns.md` - Bulk load patterns
