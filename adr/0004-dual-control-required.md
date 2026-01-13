# ADR 0004: Dual Control Required

## Status
Accepted

## Context

In banking batch processing, critical operations require additional controls. The question: should we require dual control (maker/checker) for all batches, or only for high-value/critical batches?

**Options:**
1. Dual control for all batches
2. Dual control only for high-value batches
3. No dual control (automated only)

## Decision

We will require **dual control (maker/checker)** for high-value and critical batches, with configurable thresholds and policies.

## Rationale

### 1. Regulatory Compliance

**Banking Regulations:**
- Many jurisdictions require dual control for high-value transactions
- Internal controls requirements
- Risk management mandates
- Fraud prevention

**Compliance:**
- Meet regulatory requirements
- Demonstrate internal controls
- Reduce fraud risk
- Audit trail

**Example**: High-value payment batch (> $1M)
- **Dual Control**: Maker uploads, checker approves, regulatory compliance
- **No Dual Control**: Regulatory violation, audit issues

### 2. Risk Management

**Risk Levels:**
- High-value batches: Higher risk
- Critical operations: Settlement, reconciliation
- Fraud prevention: Dual control reduces fraud risk
- Error prevention: Second review catches errors

**Risk-Based Approach:**
- Low-value batches: May not need dual control
- High-value batches: Dual control required
- Critical operations: Always require dual control

**Example**: Payroll batch $5M
- **Dual Control**: Maker uploads, checker reviews totals, approves
- **No Dual Control**: Higher fraud risk, error risk

### 3. Error Prevention

**Error Detection:**
- Second person reviews catches errors
- Different perspective
- Validation of totals
- Business rule verification

**Benefits:**
- Catch errors before processing
- Reduce processing errors
- Better data quality
- Fewer corrections needed

**Example**: Payroll batch
- **Dual Control**: Checker reviews, catches duplicate employee, prevents error
- **No Dual Control**: Error processed, correction needed later

### 4. Audit Trail

**Audit Requirements:**
- Who created batch (maker)
- Who approved batch (checker)
- When created and approved
- Approval status

**Dual Control Provides:**
- Complete audit trail
- Separation of duties
- Accountability
- Compliance evidence

**Example**: Audit trail shows
- Maker: Corporate client user
- Checker: Bank officer
- Both actions logged
- Compliance demonstrated

### 5. Fraud Prevention

**Fraud Risks:**
- Unauthorized batch creation
- Unauthorized processing
- Fraudulent transactions
- Internal fraud

**Dual Control Reduces:**
- Single person fraud risk
- Unauthorized processing
- Fraudulent batches
- Internal fraud

**Example**: Fraud attempt
- **Dual Control**: Maker creates fraudulent batch, checker rejects
- **No Dual Control**: Fraudulent batch processed

## Implementation

### Thresholds and Policies

**Configurable Thresholds:**
- Amount threshold: Batches above threshold require dual control
- Type-based: Certain batch types always require dual control
- Client-based: Certain clients require dual control
- Risk-based: Risk assessment determines requirement

**Example Policies:**
- Amount > $1M: Dual control required
- Settlement batches: Always dual control
- High-risk clients: Always dual control
- Routine payroll: May not require (if low value)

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

1. Maker creates batch
2. Maker submits for approval
3. Checker reviews
4. Checker approves or rejects
5. If approved, batch processed
6. If rejected, returned to maker

## Consequences

### Positive

✅ **Compliance**: Regulatory compliance
✅ **Risk Reduction**: Lower fraud and error risk
✅ **Error Prevention**: Second review catches errors
✅ **Audit Trail**: Complete audit trail
✅ **Fraud Prevention**: Reduced fraud risk

### Negative

❌ **Latency**: Adds approval step, increases latency
❌ **Operations Overhead**: Requires checker availability
❌ **Complexity**: More complex workflow
❌ **Bottleneck**: Checker availability can be bottleneck

### Mitigations

- **Automated Approval**: Low-risk batches auto-approved
- **Multiple Checkers**: Multiple checkers to avoid bottleneck
- **SLA Management**: Define approval SLAs
- **Escalation**: Escalation if checker unavailable

## Alternatives Considered

### 1. Dual Control for All Batches

**Rejected because:**
- Too much overhead for low-value batches
- Operational burden
- Delays for routine batches
- Not necessary for all batches

### 2. No Dual Control

**Rejected because:**
- Regulatory non-compliance
- Higher fraud risk
- Higher error risk
- Audit issues

### 3. Automated Approval with Exceptions

**Considered:**
- Automated approval for low-risk
- Manual approval for high-risk
- Good balance
- May implement in future

## Related Decisions

- ADR 0001: Batch Over Realtime
- ADR 0005: Auditability Mandatory

## References

- `docs/05-validation-and-controls.md` - Validation and controls
- `diagrams/validation-and-approval-flow.md` - Approval flow
