# Reprocessing Flow

## Overview

This diagram shows the flow for reprocessing failed batches, including idempotency checks and rollback strategies.

## Mermaid Diagram

```mermaid
flowchart TD
    Start([Batch Failed]) --> Analyze[Analyze Failure]
    Analyze --> FailureType{Failure<br/>Type?}
    
    FailureType -->|File Error| FileError[File Format/Structure Error]
    FileError --> CorrectFile[Client Corrects File]
    CorrectFile --> Resubmit[Resubmit File]
    Resubmit --> Validate[Validate File]
    Validate -->|Valid| Process[Process Batch]
    Validate -->|Invalid| FileError
    
    FailureType -->|Validation Error| ValidationError[Business Rule Violation]
    ValidationError --> CorrectData[Client Corrects Data]
    CorrectData --> Resubmit
    
    FailureType -->|Processing Error| ProcessingError[System/Processing Error]
    ProcessingError --> CheckState{Batch<br/>State?}
    
    CheckState -->|Not Started| Retry[Automatic Retry]
    CheckState -->|Partially Processed| Rollback[Rollback Required]
    
    Rollback --> RollbackType{Rollback<br/>Type?}
    RollbackType -->|Logical| LogicalRollback[Logical Rollback<br/>Mark Records]
    RollbackType -->|Physical| PhysicalRollback[Physical Rollback<br/>Delete Records]
    
    LogicalRollback --> ResetState[Reset Batch State]
    PhysicalRollback --> ResetState
    
    ResetState --> CheckIdempotency{Idempotency<br/>Check}
    CheckIdempotency -->|Already Processed| Skip[Skip Processing<br/>Return Results]
    CheckIdempotency -->|Not Processed| Process
    
    Retry --> RetryCheck{Retry<br/>Count?}
    RetryCheck -->|Under Limit| Process
    RetryCheck -->|Over Limit| Manual[Manual Intervention]
    
    Process --> IdempotentCheck{Idempotent<br/>Check}
    IdempotentCheck -->|Already Processed| Skip
    IdempotentCheck -->|Not Processed| ProcessRecords[Process Records]
    
    ProcessRecords --> RecordCheck{Record<br/>Processed?}
    RecordCheck -->|Yes| SkipRecord[Skip Record]
    RecordCheck -->|No| ProcessRecord[Process Record]
    
    SkipRecord --> NextRecord[Next Record]
    ProcessRecord --> StoreResult[Store Result]
    StoreResult --> NextRecord
    
    NextRecord --> MoreRecords{More<br/>Records?}
    MoreRecords -->|Yes| RecordCheck
    MoreRecords -->|No| Reconcile[Reconciliation]
    
    Reconcile --> ReconcileCheck{Reconciliation<br/>Success?}
    ReconcileCheck -->|Failure| ReconcileError[Reconciliation Error]
    ReconcileError --> Alert[Alert Operations]
    Alert --> Manual
    
    ReconcileCheck -->|Success| Complete[Mark Completed]
    Complete --> Notify[Notify All Parties]
    Notify --> End([End - Success])
    
    Skip --> End
    
    Manual --> Investigate[Investigate Issue]
    Investigate --> Fix[Fix Issue]
    Fix --> Resubmit
    
    style FailureType fill:#ffe1e1
    style CheckState fill:#fff4e1
    style RollbackType fill:#fff4e1
    style CheckIdempotency fill:#e1f5ff
    style IdempotentCheck fill:#e1f5ff
    style RecordCheck fill:#e1f5ff
    style ReconcileCheck fill:#e1f5ff
```

## Reprocessing Scenarios

### 1. File Error
- File format or structure error
- Client corrects file
- File resubmitted
- New processing attempt

### 2. Validation Error
- Business rule violation
- Client corrects data
- File resubmitted
- New processing attempt

### 3. Processing Error
- System or processing failure
- Check batch state
- Retry or rollback as needed

## Rollback Strategies

### Logical Rollback
- Mark records as rolled back
- Don't delete records
- Preserve audit trail
- Can restore if needed

### Physical Rollback
- Delete records
- Restore previous state
- Clean state
- More complex

## Idempotency Checks

### Batch-Level
- Check if batch already processed
- Use batch ID
- Skip if already processed
- Return existing results

### Record-Level
- Check if record already processed
- Use record ID or hash
- Skip if already processed
- Process only new records

## Retry Logic

### Automatic Retry
- Retry for transient errors
- Exponential backoff
- Maximum retry limit
- Automatic recovery

### Manual Intervention
- After max retries
- Persistent errors
- Manual investigation
- Fix and resubmit

## Best Practices

1. **Always Check Idempotency**: Before processing
2. **Safe Rollback**: Logical rollback preferred
3. **Record-Level Tracking**: Track each record
4. **Comprehensive Logging**: Log all attempts
5. **Clear Error Messages**: Actionable errors
