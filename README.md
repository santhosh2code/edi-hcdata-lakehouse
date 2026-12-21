# Healthcare EDI Data Lakehouse

An end-to-end lakehouse for **all HIPAA X12 EDI transactions** a health plan exchanges with providers, employers and clearinghouses: enrollment, eligibility, claims, claim status, prior authorization, payments and acknowledgments. Built on **Databricks, PySpark and Delta Lake**, deployable on **Azure (ADLS Gen2)** or **GCP (Cloud Storage)**, using **synthetic data only**.

The goal: turn raw, segment-delimited X12 files into trusted, PHI-safe analytics that follow a member and a claim across every transaction, from enrollment to payment.

> Status: 🚧 in progress (see [Roadmap](#roadmap))

---

## Architecture

![Architecture](docs/architecture.png)

<details>
<summary>Diagram as code (Mermaid)</summary>

```mermaid
flowchart LR
    subgraph TP["Trading partners (synthetic)"]
        P1[Providers / clearinghouses<br/>837, 270, 276, 278]
        P2[Employers / exchanges<br/>834, 820]
        P3[Health plan<br/>835, 271, 277, 278 resp, 999]
    end

    subgraph LAKE["Cloud data lake: ADLS Gen2 (Azure) or Cloud Storage (GCP)"]
        L[Landing zone<br/>raw X12 files]
        Q[Quarantine<br/>rejected files]
    end

    subgraph DBX["Databricks (Azure or GCP) + Delta Lake"]
        B[Bronze<br/>raw files + ISA/GS/ST<br/>envelope metadata]
        SV[Silver<br/>parsed per transaction set<br/>conformed entities, SCD2, DQ]
        G[Gold<br/>enrollment, eligibility,<br/>claim lifecycle, payments,<br/>prior auth, partner SLAs]
    end

    UC[Unity Catalog<br/>PHI masks, row filters,<br/>lineage, audit]
    D[Dashboards]
    CI[GitHub Actions +<br/>Databricks Asset Bundles]

    P1 & P2 & P3 --> L --> B --> SV --> G --> D
    B -. invalid envelopes .-> Q
    UC -.governs.-> B & SV & G
    CI -.tests + deploys.-> DBX
```

</details>

Design decisions are recorded in [`docs/decisions/`](docs/decisions/).

## Transaction sets covered

| X12 set | Name | Direction | Business domain |
| --- | --- | --- | --- |
| 834 | Benefit Enrollment and Maintenance | Employer / exchange → plan | Enrollment |
| 820 | Premium Payment | Employer / exchange → plan | Premium |
| 270 / 271 | Eligibility Inquiry / Response | Provider ↔ plan | Eligibility |
| 837P / 837I / 837D | Health Care Claim (professional, institutional, dental) | Provider → plan | Claims |
| 276 / 277 | Claim Status Request / Response | Provider ↔ plan | Claim status |
| 278 | Services Review (prior authorization) | Provider ↔ plan | Utilization management |
| 835 | Claim Payment / Remittance Advice | Plan → provider | Payments |
| 999 / TA1 | Implementation / Interchange Acknowledgment | Both ways | Partner quality |

## What the analytics answer

| Gold mart | Built from | Example questions |
| --- | --- | --- |
| Enrollment | 834 | Adds, terms and changes by month; membership by plan and region |
| Eligibility | 270 / 271 | Inquiry volume, hit rate, response time |
| Claim lifecycle | 837 → 277 → 835 | Days from submission to payment, status history per claim |
| Payments and denials | 835 | Paid vs billed, denial rate by reason code (CARC), PMPM cost |
| Prior authorization | 278 | Approval rate, turnaround time, top requested services |
| Premium reconciliation | 820 vs 834 | Premium received vs members enrolled |
| Trading partner quality | 999 / TA1 | Rejection rate and acknowledgment time per partner |

## Tech stack

| Area | Tools |
| --- | --- |
| Storage | Azure Data Lake Storage Gen2 or Google Cloud Storage, Delta Lake |
| Processing | Databricks on Azure or GCP, PySpark, Spark SQL |
| Ingestion | Auto Loader (incremental file ingestion) |
| EDI parsing | PySpark segment parser; envelope and loop handling |
| Governance | Unity Catalog (PHI column masks, row filters, lineage, audit) |
| Data quality | Delta Live Tables expectations / custom checks, quarantine |
| CI/CD | GitHub Actions, Databricks Asset Bundles, pytest |
| Data generation | Python generators producing synthetic X12 files |

## Data

All data is **synthetic**. No real PHI or production EDI is used anywhere in this repo.

_TBD: generator design, file counts and volumes per transaction set._

## Medallion layers

| Layer | Purpose | Key techniques |
| --- | --- | --- |
| Bronze | Raw X12 files, one row per transaction set, with interchange (ISA), group (GS) and transaction (ST) metadata | Auto Loader, ingestion timestamp, source file, partner ID; invalid envelopes routed to quarantine |
| Silver | Parsed, conformed entities shared across transaction sets: member, subscriber, provider, enrollment span, eligibility inquiry, claim header/line, claim status, authorization, remittance, premium payment | Segment/loop parsing, MERGE, SCD Type 2 on member and provider, DQ expectations |
| Gold | Business marts (see table above) | Claim lifecycle joins on claim control numbers across 837, 277 and 835 |

## Data model

_TBD: entity diagram linking member, provider, claim, authorization and payment across transaction sets._

## Governance and PHI protection

_TBD: Unity Catalog setup, masked columns (member name, DOB, subscriber ID, address), group access, row filter by line of business, audit queries._

## Data quality

_TBD: envelope validation, required segments, code set checks, duplicate detection, quarantine handling, DQ scorecard._

## CI/CD

_TBD: what runs on every pull request (lint, unit tests for parsers), how merges deploy dev → prod with Asset Bundles._

## How to run

```bash
# 1. Clone
git clone https://github.com/santhosh2code/edi-hcdata-lakehouse.git
cd edi-hcdata-lakehouse

# 2. Generate synthetic X12 files
# TBD

# 3. Deploy jobs to your Databricks workspace
databricks bundle deploy -t dev
databricks bundle run -t dev <job_name>
```

## Scaling

_TBD: what changes at 1M+ transactions/day: partitioning by transaction set and date, liquid clustering, file sizing, streaming ingestion, cluster sizing, cost estimate._

## Design decisions and trade-offs

See [`docs/decisions/`](docs/decisions/). Each note records the context, the decision and its consequences.

## Roadmap

- [x] Repo, README skeleton, architecture sketch
- [ ] Synthetic X12 generators (834, 270/271, 837, 276/277, 278, 835, 820, 999)
- [ ] Bronze ingestion with Auto Loader + envelope validation and quarantine
- [ ] Silver: X12 parsers per transaction set, conformed entities, SCD Type 2, data quality checks
- [ ] Gold marts: enrollment, eligibility, claim lifecycle, payments and denials, prior auth, premium, partner quality
- [ ] Unity Catalog PHI masking and row filters
- [ ] CI with GitHub Actions + pytest
- [ ] CD with Databricks Asset Bundles
- [ ] Dashboards
- [ ] Scaling and cost write-up

## Author

**Santhosh Kumar Reddy Mopuru** · Senior Data Engineer · [LinkedIn](https://www.linkedin.com/in/santhosh-mopuru)
