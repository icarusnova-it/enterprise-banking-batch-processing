# Banking Batch Processing Glossary

## A

**Approval Workflow**: Process where a batch requires approval (maker/checker) before processing.

**Audit Trail**: Complete record of all operations, including who, what, when, and results.

**Amount Reconciliation**: Verification that total amounts match between header, calculated, and trailer.

## B

**Batch ID**: Unique identifier for a batch, used for tracking and idempotency.

**Batch Processing**: Processing of multiple transactions together in a scheduled or event-triggered manner.

**Bulk Processing**: Processing of large volumes of data, typically file-based.

**Business Validation**: Validation of business rules, constraints, and reference data.

## C

**Checker**: Person who reviews and approves a batch (part of dual control).

**Control Record**: Record containing totals, counts, or hashes for validation (header or trailer).

**Control Totals**: Totals used for validation and reconciliation (record counts, amounts, hashes).

**Corporate Banking**: Banking services for corporate clients, often involving bulk operations.

**Cross-System Reconciliation**: Verification that totals match across multiple systems.

## D

**Data Record**: Individual transaction record in a batch file.

**Digital Signature**: Cryptographic signature used to verify file authenticity and integrity.

**Dual Control**: Requirement for two people (maker and checker) for critical operations.

## E

**End-of-Day (EOD)**: Scheduled window for batch processing, typically at end of business day.

**Error Report**: Report detailing errors found during batch processing.

**Error Recovery**: Process of recovering from errors, including retry and rollback.

## F

**File-Based Processing**: Processing based on file uploads rather than individual API calls.

**Financial Reconciliation**: Verification that financial balances are correct and balanced.

## H

**Hash Verification**: Verification of data integrity using cryptographic hash.

**Header Record**: First record in a file, containing file metadata and expected totals.

## I

**Idempotency**: Property where processing the same batch multiple times produces the same result.

**Incremental Processing**: Processing only new or changed records since last batch.

## M

**Maker**: Person who creates or submits a batch (part of dual control).

**Maker/Checker**: Dual control process requiring both maker and checker.

## O

**Operational Window**: Scheduled time window for batch processing (e.g., end-of-day, overnight).

## P

**Partial Processing**: Processing of valid records while skipping invalid ones.

**Payment Gateway**: External service for processing payments.

**Port**: Interface defining contract between application and adapters (hexagonal architecture).

## R

**Record Count Reconciliation**: Verification that record counts match between header, actual, and trailer.

**Record ID**: Unique identifier for an individual record in a batch.

**Reconciliation**: Process of verifying that totals, counts, and balances match.

**Reconciliation Report**: Report showing reconciliation results and status.

**Reprocessing**: Processing a batch again, typically after failure or correction.

**Rollback**: Reversal of processing, either logical (marking) or physical (deletion).

## S

**Semantic Validation**: Validation of data types, formats, and field values.

**Settlement**: End-of-day process of finalizing and reconciling transactions.

**Staging Table**: Temporary table used for validation before moving to production.

**Syntactic Validation**: Validation of file structure, format, and encoding.

## T

**Trailer Record**: Last record in a file, containing verification totals and hash.

**Two-Phase Processing**: Processing approach with validation phase followed by application phase.

## V

**Validation**: Process of checking data against rules and constraints.

**Value Date**: Date when a transaction takes effect (value date vs transaction date).

## Related Documents

- `docs/01-context-and-scope.md` - Context and scope
- `docs/02-batch-processing-in-banking.md` - Batch processing in banking
- `docs/05-validation-and-controls.md` - Validation and controls
