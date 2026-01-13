# Validation and Approval Flow

## Overview

This diagram shows the detailed validation and approval workflow, including maker/checker process and error handling.

## Mermaid Diagram

```mermaid
flowchart TD
    Start([File Received]) --> Validate1{Syntactic<br/>Validation}
    
    Validate1 -->|Invalid| Error1[File Format Error]
    Error1 --> Report1[Generate Error Report]
    Report1 --> Notify1[Notify Client]
    Notify1 --> End1([End - File Rejected])
    
    Validate1 -->|Valid| Parse[Parse File]
    Parse --> Validate2{Semantic<br/>Validation}
    
    Validate2 -->|Invalid| Error2[Data Format Error]
    Error2 --> Report2[Generate Error Report]
    Report2 --> Notify2[Notify Client]
    Notify2 --> End2([End - File Rejected])
    
    Validate2 -->|Valid| Validate3{Business<br/>Validation}
    
    Validate3 -->|Invalid| Collect[Collect Errors]
    Collect --> CheckErrors{Critical<br/>Errors?}
    
    CheckErrors -->|Yes| Error3[Critical Business Error]
    Error3 --> Report3[Generate Error Report]
    Report3 --> Notify3[Notify Client]
    Notify3 --> End3([End - File Rejected])
    
    CheckErrors -->|No| Partial[Partial Processing<br/>Valid Records]
    Partial --> Report4[Generate Partial Report]
    Report4 --> Notify4[Notify Client]
    Notify4 --> End4([End - Partial Success])
    
    Validate3 -->|Valid| Control{Control<br/>Validation}
    
    Control -->|Invalid| Error4[Control Totals Mismatch]
    Error4 --> Report5[Generate Error Report]
    Report5 --> Notify5[Notify Client]
    Notify5 --> End5([End - File Rejected])
    
    Control -->|Valid| CheckDual{Dual Control<br/>Required?}
    
    CheckDual -->|No| Process[Process Batch]
    CheckDual -->|Yes| Maker[Maker Review]
    
    Maker --> MakerValidate{Maker<br/>Validates}
    MakerValidate -->|Rejects| MakerReject[Maker Rejects]
    MakerReject --> Report6[Generate Rejection Report]
    Report6 --> Notify6[Notify Client]
    Notify6 --> End6([End - Rejected by Maker])
    
    MakerValidate -->|Approves| Checker[Checker Review]
    Checker --> CheckerValidate{Checker<br/>Validates}
    
    CheckerValidate -->|Rejects| CheckerReject[Checker Rejects]
    CheckerReject --> Report7[Generate Rejection Report]
    Report7 --> Notify7[Notify Maker]
    Notify7 --> End7([End - Rejected by Checker])
    
    CheckerValidate -->|Approves| Process
    
    Process --> Reconcile[Reconciliation]
    Reconcile --> ReconcileCheck{Reconciliation<br/>Success?}
    
    ReconcileCheck -->|Failure| ReconcileError[Reconciliation Failure]
    ReconcileError --> Alert[Alert Operations]
    Alert --> End8([End - Reconciliation Failed])
    
    ReconcileCheck -->|Success| Complete[Mark Completed]
    Complete --> Report8[Generate Completion Report]
    Report8 --> Notify8[Notify All Parties]
    Notify8 --> End9([End - Success])
    
    style Validate1 fill:#ffe1e1
    style Validate2 fill:#ffe1e1
    style Validate3 fill:#ffe1e1
    style Control fill:#ffe1e1
    style CheckDual fill:#fff4e1
    style Maker fill:#fff4e1
    style Checker fill:#fff4e1
    style Process fill:#e1f5ff
    style Reconcile fill:#e1f5ff
```

## Validation Layers

### 1. Syntactic Validation
- File format (CSV, XML, fixed-width)
- File encoding
- File structure
- File integrity

**Failure**: File rejected immediately

### 2. Semantic Validation
- Data types
- Field formats
- Required fields
- Field lengths

**Failure**: File rejected, detailed errors

### 3. Business Validation
- Business rules
- Reference data
- Limits and constraints
- Duplicate detection

**Failure**: 
- Critical errors → file rejected
- Non-critical → partial processing

### 4. Control Validation
- Record counts
- Total amounts
- Hash verification
- Sequence numbers

**Failure**: File rejected (critical)

## Approval Process

### Dual Control Check
- Determine if dual control required
- Based on amount, type, policy

### Maker Review
- Maker reviews file
- Validates business rules
- Approves or rejects

### Checker Review
- Checker reviews file
- Validates totals
- Approves or rejects

## Processing and Reconciliation

### Processing
- Apply transactions
- Update balances
- Generate results

### Reconciliation
- Verify totals
- Verify counts
- Financial reconciliation

**Failure**: Alert operations, investigate

## Error Handling

- **File-Level Errors**: Reject entire file
- **Record-Level Errors**: Partial processing
- **Critical Errors**: Reject immediately
- **Non-Critical Errors**: Collect and report
