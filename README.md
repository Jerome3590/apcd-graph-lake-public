        # APCD Graph Lake — Public Showcase

        > **Boundary notice:** This repository is a **sanitized public-ready showcase** built with zero shared Git history from its private core repository. All fixtures are 100% synthetic, and proprietary algorithms are abstracted as a labeled black box. See [`PATENT_DISCLOSURE_GATE.md`](PATENT_DISCLOSURE_GATE.md) before flipping visibility to Public.

        ---

        ## 1. Problem & Impact Summary

        Large healthcare claims datasets are routinely stored as flat partitioned files that make multi-hop patient-drug-diagnosis-provider exploration slow and expensive on always-on graph servers. This system projects compact Parquet property-graph snapshots queried serverlessly on demand, eliminating idle cluster spend while supporting interactive sub-second analytical lookups.

        **Key outcomes:**
        - Zero-copy partitioned Parquet projection without duplicating raw analytical archives
- Serverless on-demand query execution with strict rate limiting and zero idle container cost
- Standardized OpenAPI contract for multi-hop pathway, co-occurrence, and cohort exploration

        ---

        ## 2. High-Level Architecture (Black-Box View)

        ```mermaid
        flowchart LR
  UI["Static Web Client<br/>(Synthetic Demo)"] --> GW["API Gateway<br/>(Throttling & CORS)"]
  GW --> FN["Serverless Query Handler<br/>(Closed Boundary)"]
  FN --> ENG["Black-Box:<br/>Causal Discovery Engine"]
  FN --> STORE["Partitioned Parquet Store<br/>(Read-Only Snapshots)"]
        ```

        *Encapsulated private component:* **Causal Discovery Engine (signed ranking heuristics, ontology weighting, and scoring formulas)**.

        ---

        ## 3. 60–90 Second Demo Walkthrough (Synthetic Data)

        1. Open the synthetic cohort selector and pick a fictional pathway scenario.
2. Run a multi-hop drug → target → outcome query on synthetic graph nodes.
3. Inspect ranked summary metrics and evidence counts without exposing raw logs, IDE windows, or config tabs.

        *(Screen recordings and screenshots added here must use synthetic data only, skipping IDE views, config files, and raw payload/header tabs.)*

        ---

        ## 4. General Engineering Trade-offs

        - **Serverless functions vs. always-on graph database:** Minimizes idle infrastructure cost for bursty analytical workloads at the expense of occasional cold-start latency.
- **Columnar Parquet snapshots vs. transactional row stores:** Optimizes analytical scans and ontology joins while simplifying immutable versioning.
- **Strict API contract boundary:** Keeps internal graph projection and ranking logic encapsulated behind a versioned JSON schema.

        ---

        ## 5. Sandbox Contract & Quickstart

        - **API Contract (I/O only):** [`openapi.yaml`](openapi.yaml)
        - **Synthetic Fixture:** [`fixtures/synthetic_sample.json`](fixtures/synthetic_sample.json)
        - **Runnable Sandbox Demo:** [`examples/sandbox_demo.py`](examples/sandbox_demo.py)
        - **Domain-Agnostic Engineering Sample:** [`examples/resilient_client.py`](examples/resilient_client.py)
        - **Automated Hygiene Gate:** [`scripts/hygiene_scan.py`](scripts/hygiene_scan.py) + [`.github/workflows/hygiene-gate.yml`](.github/workflows/hygiene-gate.yml)

        ```bash
        # Run synthetic sandbox contract demo
        python examples/sandbox_demo.py

        # Run hygiene leak scanner (must exit 0)
        python scripts/hygiene_scan.py

        # Run unit & contract tests
        pytest -q
        ```
