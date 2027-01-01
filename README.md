# APCD Graph Lake — Public

> **Boundary notice:** This repository is a **sanitized public repository** built with zero shared Git history from its private core repository. Public lakehouse architecture, zero-copy Parquet property-graph layouts, 6 analytical query scenarios, GraphRVA presentation slides, and synthetic API contracts are documented openly; proprietary causal ranking heuristics, ontology weighting, production S3/ECR deployment IaC, and real claims snapshots remain encapsulated in the private core repository. See [`PATENT_DISCLOSURE_GATE.md`](PATENT_DISCLOSURE_GATE.md) for ongoing disclosure guardrails.

---

## 1. Problem & Impact Summary

Large All-Payer Claims Database (APCD) archives are typically stored as flat partitioned files, making multi-hop `patient → drug → gene → diagnosis → provider` exploration slow and expensive on always-on graph clusters.

This architecture executes a **zero-copy cutover** into compact partitioned **Parquet property-graph snapshots** overlaid with standardized **OHDSI OMOP + CPIC** ontologies, queried on demand via **serverless DuckDB + DuckPGQ** (with automatic SQL fallback) inside a closed **4,096 MB** container Lambda—achieving **`2.2–5.3 s`** warm cross-year rollups (`2016–2019`, `2020` excluded) with zero idle cluster cost.

**Key outcomes:**
- Zero-copy partitioned Parquet node/edge snapshots leaving Bronze/Gold source lakes untouched
- **`2.2–5.3 s`** warm latency across 4-year rollups (`903 MB` peak RAM / `4.5×` headroom on 4,096 MB Lambda; `1.5–2.3 s` single-year)
- Supports **6 graph scenarios** including `cohort_builder` handoff for reproducible ML pipelines
- 100% synthetic contract fixtures across all 6 scenarios with zero real claims or private infrastructure strings

---

## 2. High-Level Architecture & Serverless Graph Workflow

```mermaid
flowchart TD
  subgraph P1["1 · Claims Lake & Zero-Copy Projection"]
    A1["Flat Claims Archives<br/>(Bronze / Gold · 2016–2019)"] --> A2["Zero-Copy Graph Projector<br/>(Immutable Manifests)"]
    A3["OHDSI OMOP + CPIC<br/>Ontology Overlay"] --> A2
  end

  subgraph P2["2 · Partitioned Parquet Property Graph"]
    A2 --> B1["Nodes (7 types)<br/>person · diagnosis · procedure · drug<br/>provider · concept · gene"]
    A2 --> B2["Edges (8 types · event_year)<br/>has_diagnosis · dispensed_drug ·<br/>treated_by · maps_to_concept · cpic_drug_gene"]
  end

  subgraph P3["3 · Serverless Query Runtime (Closed Boundary)"]
    UI["Web Workbench / API Client"] --> GW["API Gateway<br/>(Rate Limiting & CORS)"]
    GW --> FN["Container Lambda (4,096 MB)<br/>DuckDB + DuckPGQ + SQL Fallback"]
    B1 --> FN
    B2 --> FN
  end

  subgraph P4["4 · Black-Box Causal Discovery (Private Core)"]
    FN --> C1["Causal Discovery Engine<br/>(proprietary graph ranking,<br/>ontology weighting & scoring)"]
  end

  subgraph P5["5 · 6 Graph Scenarios, Slides & Contract QA"]
    C1 --> D1["patient_drug_diagnosis_pgx · cohort_cooccurrence<br/>ontology_rollup · provider_network<br/>patient_timeline · cohort_builder"]
    D1 --> D2["GraphRVA Slides + In-Repo Tutorial<br/>+ OpenAPI & Hygiene Gate (pytest)"]
  end

  style P1 fill:#eef4ff,stroke:#3b5b92
  style P2 fill:#fff6ea,stroke:#c27803
  style P3 fill:#eefaf4,stroke:#2e7d5b
  style P4 fill:#f3f4f6,stroke:#6b7280,stroke-dasharray: 5 5
  style P5 fill:#f5efff,stroke:#6b3fa0
```

*Encapsulated private component:* **Causal Discovery Engine** (proprietary graph ranking, ontology weighting, scoring formulas, production IaC, AWS deployment scripts, and real claims snapshots).

---

## 3. Public Stack vs. Private Core Boundary

| Layer | Documented Publicly | Private Core Boundary |
| :--- | :--- | :--- |
| **Parquet Property-Graph Layout** | Zero-copy snapshot schema (`7` node types, `8` year-partitioned edge types), OHDSI + CPIC overlay concept, 6 query scenarios | Real S3 bucket paths, manifest catalogs, and projection ETL credentials |
| **Serverless DuckDB + DuckPGQ Runtime** | On-demand container Lambda (`4,096 MB`), SQL fallback pattern, verified memory/latency benchmarks (`2.2–5.3 s` warm, `903 MB` peak) | ECR deploy scripts, ARNs, IAM roles, basic-auth SSM sync, and CloudFront routing |
| **Discovery & Ranking** | Standardized `POST /v1/graph/query` JSON I/O contract covering all 6 scenarios on synthetic nodes | Proprietary causal ranking heuristics, signed graph scoring formulas, and unpublished evaluation reports |

---

## 4. Training Tutorials, Presentation Slides & Walkthroughs

| Resource | Status | Link / Notes |
| :--- | :--- | :--- |
| **GraphRVA Meetup Slides (Feb 8, 2027)** | **Public (Live)** | [mushinsolutions.com/presentations/graphRVA/](https://mushinsolutions.com/presentations/graphRVA/) — CRISP-DM × APCD Graph Lake interactive deck |
| **DuckDB + DuckPGQ Workflow Tutorial** | **Public (In-Repo)** | [`docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md`](docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md) — snapshot layout, 6 scenarios, and 3 copy-paste DuckDB SQL queries |
| **YouTube Workbench Video Tutorial (4K)** | **Pending Review** | Recorded `4m 35s` tutorial (`Serverless Graph Databases with DuckDB/S3` playlist) is currently Private for review before publishing; link will be added once public |

### 60–90 Second Synthetic Demo Walkthrough

1. Run `python examples/sandbox_demo.py` to execute contract validation across all 6 synthetic graph scenarios.
2. Inspect each scenario record (`patient_drug_diagnosis_pgx` through `cohort_builder`) confirming `synthetic: true` and zero real patient keys.
3. Open the live GraphRVA slides (`mushinsolutions.com/presentations/graphRVA/`) for the visual architecture walkthrough (zero IDE tabs, private configs, or real claims payloads).

---

## 5. General Engineering Trade-offs

- **Serverless DuckDB + DuckPGQ vs. always-on graph database:** Eliminates idle cluster spend for bursty analytical workloads while keeping warm multi-year queries in `2.2–5.3 s`.
- **Zero-copy partitioned Parquet vs. duplicating raw lakes:** Preserves immutable source archives and enables fast year-partition pruning across `2016–2019`.
- **DuckPGQ with automatic SQL fallback:** Adopts standards-aligned SQL/PGQ pattern matching while maintaining deterministic execution reliability on large aggregations.

---

## 6. Sandbox Contract & Quickstart

- **API Contract (I/O only):** [`openapi.yaml`](openapi.yaml) (`POST /v1/graph/query`)
- **Public Workflow Tutorial:** [`docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md`](docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md)
- **Synthetic Fixture:** [`fixtures/synthetic_sample.json`](fixtures/synthetic_sample.json)
- **Runnable Sandbox Demo:** [`examples/sandbox_demo.py`](examples/sandbox_demo.py)
- **Domain-Agnostic Engineering Sample:** [`examples/resilient_client.py`](examples/resilient_client.py)
- **Automated Hygiene Gate:** [`scripts/hygiene_scan.py`](scripts/hygiene_scan.py) + [`.github/workflows/hygiene-gate.yml`](.github/workflows/hygiene-gate.yml)

```bash
# Run synthetic 6-scenario graph query demo
python examples/sandbox_demo.py

# Run hygiene leak scanner (must exit 0)
python scripts/hygiene_scan.py

# Run unit & contract tests
pytest -q
```
