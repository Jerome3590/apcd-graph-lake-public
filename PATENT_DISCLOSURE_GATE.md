# Patent & Public Disclosure Gate — `apcd-graph-lake-public`

**Current visibility posture:** **PUBLIC REPOSITORY** (updated **2027-01-01** with 5-stage serverless DuckDB + DuckPGQ diagram, sanitized tutorial, live GraphRVA slides link, and 6-scenario synthetic contract).

## Publicly Documented (Architecture, Tutorials & Slides)

- Zero-copy Parquet property-graph snapshot layout (`7` node types, `8` edge types) and 6 analytical query scenarios
- Sanitized workflow tutorial ([`docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md`](docs/DUCKDB_DUCKPGQ_WORKFLOW_TUTORIAL.md)) and live GraphRVA Feb 8 slides
- `POST /v1/graph/query` OpenAPI contract and 100% synthetic 6-scenario fixture

## Encapsulated Private Core (Must Remain Private)

- **Causal Discovery Engine** (proprietary graph ranking, ontology weighting, scoring formulas)
- Real claims datasets, production S3 bucket names, AWS ARNs/IAM roles/ECR deploy scripts, and private YouTube tutorial (pending review before publishing)

## Pre-Merge Sign-Off Checklist (Required for Every Future PR)

- [x] Verified that `README.md`, tutorial Markdown, `openapi.yaml`, diagrams, and fixtures do **not** disclose proprietary ranking heuristics, ARNs, bucket names, or real claims records.
- [x] Confirmed Causal Discovery Engine internals remain encapsulated inside the private core repository.
- [x] Verified `python scripts/hygiene_scan.py` exited `0` with zero findings.
- [x] Verified `pytest -q` passed on synthetic fixtures.
- [x] Completed manual fresh-eye check on `git log --stat` and any newly added screenshots/recordings.
