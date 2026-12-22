# 002: Store raw X12 in bronze, parse per transaction set in silver

**Status:** Accepted
**Date:** 2026-12-20

## Context

X12 files are hierarchical: an interchange (ISA/IEA) holds functional groups (GS/GE), which hold transaction sets (ST/SE), which hold nested loops and segments. Each transaction set (834, 837, 835 and so on) has its own loop structure, and delimiters are declared per file in the ISA segment. Parsing logic will change as more sets and edge cases are added.

## Options considered

1. Parse fully at ingestion and store only structured tables.
2. Store raw transaction sets in bronze; parse in silver with one parser per transaction set.
3. Use an external EDI translator before data reaches the lakehouse.

## Decision

Option 2. Bronze splits each file into transaction sets and keeps the raw segment text plus envelope metadata. Silver runs a PySpark parser per transaction set that reads delimiters from the ISA segment, walks loops, and writes conformed entities.

## Consequences

- A parser bug never loses data: fix the parser and re-run silver from bronze.
- New transaction sets are added by writing one parser, without touching ingestion.
- HIPAA validation is not done here: the on-prem engine owns it, and silver parses only transactions it accepted (see [003](003-validation-on-prem-results-in-silver.md)).
- More work than buying a translator, but it shows the parsing and data modeling skills the project is meant to demonstrate.
