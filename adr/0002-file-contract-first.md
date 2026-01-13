# ADR 0002: File Contract First

## Status
Accepted

## Context

When designing batch processing systems, we need to decide when to define file formats and contracts. Should we:
1. Define file format first (contract-first)
2. Implement processing first, then define format (implementation-first)
3. Evolve format as needed (ad-hoc)

## Decision

We will use a **contract-first** approach: define file formats, schemas, and contracts before implementation.

## Rationale

### 1. Client Integration

**Corporate Client Needs:**
- Corporate clients need to prepare files
- They need clear specifications
- They need to test file formats
- Contract-first enables parallel development

**Example**: Corporate client needs to integrate payroll file upload
- **Contract-first**: Client gets specification, can prepare files, test integration
- **Implementation-first**: Client waits for implementation, then adapts

### 2. Versioning and Compatibility

**File Format Evolution:**
- File formats need versioning
- Backward compatibility important
- Clear versioning strategy needed
- Contract-first enables proper versioning

**Example**: Payroll file format v1 and v2
- **Contract-first**: Clear versioning, backward compatibility planned
- **Ad-hoc**: Versioning added later, compatibility issues

### 3. Validation

**Validation Requirements:**
- Files must be validated against schema
- Validation rules defined in contract
- Early validation prevents errors
- Contract-first enables comprehensive validation

**Example**: XML file validation
- **Contract-first**: XSD schema defined, validation against schema
- **Implementation-first**: Validation added later, may miss cases

### 4. Testing

**Testing Needs:**
- Need test files for testing
- Test files based on contract
- Contract-first enables test file creation
- Parallel testing possible

**Example**: Testing batch processing
- **Contract-first**: Create test files based on contract, test early
- **Implementation-first**: Test files created after implementation

### 5. Documentation

**Documentation Requirements:**
- Clear file format documentation
- Examples and samples
- Error codes and messages
- Contract-first enables comprehensive documentation

**Example**: File format documentation
- **Contract-first**: Documentation created with contract, comprehensive
- **Ad-hoc**: Documentation added later, may be incomplete

### 6. Multiple Implementations

**Multiple Systems:**
- Multiple systems may process same file format
- Contract-first enables consistent implementation
- Shared contract across systems
- Reduces inconsistencies

**Example**: Payment file processed by multiple systems
- **Contract-first**: All systems use same contract, consistent
- **Implementation-first**: Each system may interpret differently

## Contract Definition

### Components

1. **File Structure**
   - Header, records, trailer
   - Record structure
   - Field positions/layouts

2. **Data Types**
   - Field types (string, number, date)
   - Formats (date format, number format)
   - Lengths and constraints

3. **Validation Rules**
   - Required fields
   - Format validation
   - Business rules
   - Reference data

4. **Control Records**
   - Header record format
   - Trailer record format
   - Control totals
   - Hash verification

5. **Error Codes**
   - Standard error codes
   - Error messages
   - Error handling

6. **Versioning**
   - Version identification
   - Backward compatibility
   - Migration path

## Implementation

### Contract Artifacts

1. **Schema Files**
   - XSD for XML
   - JSON Schema for JSON
   - Format specification for fixed-width/CSV

2. **Documentation**
   - File format specification
   - Field descriptions
   - Examples and samples
   - Error codes

3. **Test Files**
   - Valid test files
   - Invalid test files (for error testing)
   - Edge cases

4. **Validation Rules**
   - Validation rule definitions
   - Business rule specifications

## Consequences

### Positive

✅ **Clear Specifications**: Well-defined file formats
✅ **Parallel Development**: Client and bank can work in parallel
✅ **Better Testing**: Test files available early
✅ **Versioning**: Proper versioning strategy
✅ **Documentation**: Comprehensive documentation
✅ **Consistency**: Consistent implementation across systems

### Negative

❌ **Upfront Work**: More work upfront
❌ **Change Management**: Changes require contract updates
❌ **Rigidity**: Less flexibility for quick changes

### Mitigations

- **Iterative Contracts**: Start with basic contract, iterate
- **Change Process**: Clear process for contract changes
- **Versioning**: Support multiple versions
- **Flexibility**: Allow extensions where appropriate

## Alternatives Considered

### 1. Implementation-First

**Rejected because:**
- Client integration delayed
- Testing delayed
- Documentation incomplete
- Inconsistencies possible

### 2. Ad-Hoc Evolution

**Rejected because:**
- No clear structure
- Versioning issues
- Compatibility problems
- Documentation gaps

## Related Decisions

- ADR 0001: Batch Over Realtime
- ADR 0003: Idempotent Batch Design

## References

- `docs/04-file-based-processing.md` - File-based processing
- `examples/bulk-payment-file-spec.md` - File specification example
