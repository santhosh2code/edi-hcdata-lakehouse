# 001: Use a medallion (bronze / silver / gold) architecture

**Status:** Accepted
**Date:** 2026-12-20

## Context

A healthcare insurance company receives and sends many X12 transaction sets (834, 820, 270/271, 837, 276/277, 278, 835, 999) from many trading partners. Files arrive late, get resent, carry corrections, and sometimes fail HIPAA validation on the on-prem EDI platform. Analysts need trusted, PHI-safe tables that connect a member and a claim across transaction sets, and engineers need to reprocess history when a parsing or business rule changes.

## Decision

Organize the lakehouse into three Delta Lake layers:

| Layer | Guarantee |
| --- | --- |
| **Bronze** | An append-only, unmodified copy of every X12 file, one row per transaction set, with envelope metadata (ISA, GS, ST control numbers, partner, transaction type) and audit columns. Validation results from the on-prem engine land in a separate bronze table (see [003](003-validation-on-prem-results-in-silver.md)). Everything downstream can be rebuilt from here. |
| **Silver** | Parsed, conformed entities shared across transaction sets (member, provider, enrollment span, claim, claim status, authorization, remittance, premium payment), deduplicated, with data quality rules enforced and SCD Type 2 history for members and providers. |
| **Gold** | Business marts at a stated grain (enrollment, eligibility, claim lifecycle, payments and denials, prior authorization, premium reconciliation, partner quality), with PHI masked by Unity Catalog. |

## Consequences

- Parser fixes are cheap: re-parse silver from bronze without asking partners to resend files.
- Each layer is a clear test boundary, so malformed EDI never reaches analysts.
- Storage cost is higher (data is stored up to three times). Bronze retention and archival offset this.
- Adds pipeline hops and latency. Fine for daily and hourly batch; real-time transactions (270/271, 276/277) can move to streaming later.
