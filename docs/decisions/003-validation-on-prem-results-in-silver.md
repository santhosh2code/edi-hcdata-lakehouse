# 003: Validate on the on-prem EDI platform; correlate results in silver

**Status:** Accepted
**Date:** 2026-12-21

## Context

HIPAA X12 validation (SNIP levels 1–7: integrity, requirements, balancing, situational rules, code sets, product types and trading partner-specific rules) already runs on an established on-prem EDI platform. That platform generates the acknowledgments partners expect (TA1, 999, 277CA) and is the system of record for whether a transaction was accepted.

Every inbound file is delivered to the on-prem validation engine and to the cloud data lake **at the same time**. The engine's outputs (acknowledgments, SNIP results, error and warning details) are then shipped to the lake by secure transfer.

## Options considered

1. Re-implement HIPAA validation in the lakehouse.
2. Wait for the on-prem engine to finish, then send only accepted files to the cloud.
3. Ingest raw files and validation results independently, and correlate them in silver.

## Decision

Option 3.

- **Bronze** holds two append-only tables: raw X12 (split into transaction sets, with ISA/GS/ST control numbers) and validation results (status, SNIP level, error code, segment, loop, element per file or transaction).
- **Silver** correlates them on trading partner + ISA13 (interchange control number) + GS06 (group control number) + ST02 (transaction control number):
  - **Accepted** transactions are parsed into conformed entities.
  - **Rejected** transactions go to error tables with segment, loop and SNIP level, and are never parsed into business entities.
  - **Awaiting results**: raw transactions whose validation results have not arrived yet are held and re-checked on each run. If results are still missing after an agreed window (for example 24 hours), they are flagged for operations.
- **Gold** adds partner-quality marts: rejection rate by partner, SNIP level and error code, and time to acknowledge.

## Consequences

- One source of truth for validation: analytics always agree with what partners were told in their 999/277CA.
- No duplicate rule engine to build and keep in sync with the on-prem platform.
- Raw data reaches the lake without waiting for validation, so ingestion is never blocked by the on-prem platform.
- Silver must handle results arriving after (or, rarely, before) the raw file: correlation is idempotent and re-runs pick up late matches.
- Correlation depends on control numbers being unique per partner. Duplicate or resent interchanges need a tie-breaker (file name, receipt time or file hash).
- In this repo the on-prem engine is simulated by a generator that produces validation results and acknowledgments for each synthetic file.
