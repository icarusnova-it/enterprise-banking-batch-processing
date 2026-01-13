# Corporate Bulk Upload Flow

## Overview

This diagram shows the detailed flow for corporate bulk file uploads, including the maker/checker approval process.

## Mermaid Diagram

```mermaid
sequenceDiagram
    participant Client as Corporate Client
    participant Portal as Banking Portal
    participant System as Batch System
    participant Maker as Maker (Client)
    participant Checker as Checker (Bank Officer)
    participant Process as Processing Engine
    participant DB as Database
    participant Notify as Notification Service
    
    Client->>Portal: Login & Authenticate
    Portal->>System: Verify Access
    
    Client->>Portal: Upload Bulk File
    Portal->>System: Receive File
    System->>System: Store in Landing Zone
    System->>System: Initial Validation (Format, Size)
    
    alt File Invalid
        System->>Notify: Send Error Notification
        Notify->>Client: Email Error Report
    else File Valid
        System->>System: Generate Batch ID
        System->>System: Queue for Processing
        System->>Maker: Notify File Received
        
        Maker->>Portal: Review File Details
        Maker->>Portal: Submit for Approval
        
        System->>Checker: Notify Pending Approval
        Checker->>Portal: Review Batch
        Checker->>Portal: Validate Totals
        Checker->>Portal: Check Business Rules
        
        alt Checker Rejects
            Checker->>System: Reject Batch
            System->>Notify: Send Rejection Notification
            Notify->>Maker: Email Rejection with Reasons
        else Checker Approves
            Checker->>System: Approve Batch
            System->>Process: Initiate Processing
            
            Process->>Process: Parse File
            Process->>Process: Validate Records
            Process->>DB: Load to Staging
            Process->>Process: Business Validation
            Process->>DB: Apply Transactions
            Process->>Process: Reconciliation
            
            alt Processing Success
                Process->>System: Mark Completed
                System->>DB: Update Batch Status
                System->>Notify: Send Success Notification
                Notify->>Client: Email Confirmation
                Notify->>Checker: Email Completion Notice
            else Processing Failure
                Process->>System: Mark Failed
                System->>DB: Log Errors
                System->>Notify: Send Failure Notification
                Notify->>Client: Email Error Report
                Notify->>Checker: Email Failure Alert
            end
        end
    end
```

## Detailed Steps

### Phase 1: File Upload
1. **Authentication**: Client authenticates via portal
2. **File Upload**: Client uploads bulk file
3. **Reception**: System receives and stores file
4. **Initial Validation**: Format, size, structure validation

### Phase 2: Maker Review
1. **Notification**: Maker notified of file receipt
2. **Review**: Maker reviews file details
3. **Submission**: Maker submits for approval

### Phase 3: Checker Approval
1. **Notification**: Checker notified of pending approval
2. **Review**: Checker reviews batch
3. **Validation**: Checker validates totals and rules
4. **Decision**: Approve or reject

### Phase 4: Processing
1. **Initiation**: Processing initiated after approval
2. **Parsing**: File parsed and validated
3. **Staging**: Data loaded to staging
4. **Application**: Transactions applied
5. **Reconciliation**: Totals verified

### Phase 5: Completion
1. **Status Update**: Batch marked as completed/failed
2. **Notifications**: Notifications sent to all parties
3. **Reports**: Reports generated and available

## Key Features

- **Dual Control**: Maker and checker separation
- **Comprehensive Validation**: Multiple validation layers
- **Audit Trail**: All actions logged
- **Notifications**: All parties kept informed
- **Error Handling**: Detailed error reporting
