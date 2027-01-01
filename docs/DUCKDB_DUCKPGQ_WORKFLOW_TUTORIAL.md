# Serverless DuckDB + DuckPGQ Graph Lake — Public Workflow Tutorial

> **Sanitized reference guide:** Illustrates the zero-copy Parquet property-graph snapshot layout, 6 analytical query scenarios, and serverless execution patterns using placeholder local paths only. Production bucket names, ARNs, deployment configs, and proprietary causal ranking heuristics remain encapsulated in the private core repository.

---

## 1. Zero-Copy Parquet Graph Layout (`data/graph/`)

```text
data/graph/
  ontology/
    concept.parquet                   # Standardized clinical concept lookup
    concept_relationship.parquet      # Hierarchical & mapping edges
    cpic_drug_gene.parquet            # Drug -> pharmacogene seed mappings
  snapshots/<snapshot_id>/published/
    nodes/node_type={person,diagnosis,procedure,drug,provider,concept,gene}/data.parquet
    edges/edge_type={has_diagnosis,received_procedure,dispensed_drug,treated_by,prescribed_by,maps_to_concept,ontology_relation,cpic_drug_gene}/event_year=YYYY/data.parquet
```

---

## 2. Six Analytical Graph Scenarios

| Scenario | Priority | Question Answered |
| :--- | :--- | :--- |
| **`patient_drug_diagnosis_pgx`** | Primary | Multi-hop `Person -> Drug -> RxNorm -> PGx Gene` paired with `Person -> ICD-10 -> SNOMED` diagnoses |
| **`cohort_cooccurrence`** | Secondary | Distinct patient counts per `(gene_symbol, drug_label, diagnosis_code, snomed_label)` |
| **`ontology_rollup`** | Secondary | Multi-hop `1..N` ontology hierarchy rollups (`ICD-10 -> SNOMED -> Parent` or `Drug -> RxNorm -> ATC`) |
| **`provider_network`** | Secondary | Care & prescriber network rollups (`treated_by`, `prescribed_by`) with cost and days-supply summaries |
| **`patient_timeline`** | Secondary | 360-degree chronological 1–2 hop neighborhood for one synthetic patient ID |
| **`cohort_builder`** | Secondary | Leakage-free ML cohort construction with reproducible `train` / `test` splits |

---

## 3. Three Sample DuckDB Analytical Queries (Placeholder Paths)

```sql
-- 1. Count nodes by node_type inside a published snapshot
SELECT node_type, COUNT(*) AS node_count
FROM read_parquet('data/graph/snapshots/SYN-2027/published/nodes/*/*.parquet', hive_partitioning = true)
GROUP BY node_type
ORDER BY node_count DESC;

-- 2. Year-partitioned edge rollup (prunes unneeded event_year partitions)
SELECT edge_type, event_year, COUNT(*) AS edge_count
FROM read_parquet('data/graph/snapshots/SYN-2027/published/edges/*/*/*.parquet', hive_partitioning = true)
WHERE event_year BETWEEN 2016 AND 2019
GROUP BY edge_type, event_year
ORDER BY event_year, edge_count DESC;

-- 3. Multi-hop drug -> gene join over synthetic Parquet edges
SELECT d.drug_label, g.gene_symbol, COUNT(DISTINCT e.src_id) AS cohort_count
FROM read_parquet('data/graph/snapshots/SYN-2027/published/edges/edge_type=dispensed_drug/*/*.parquet') AS e
INNER JOIN read_parquet('data/graph/ontology/cpic_drug_gene.parquet') AS g
  ON e.dst_id = g.drug_id
INNER JOIN read_parquet('data/graph/snapshots/SYN-2027/published/nodes/node_type=drug/*.parquet') AS d
  ON e.dst_id = d.node_id
GROUP BY d.drug_label, g.gene_symbol
ORDER BY cohort_count DESC
LIMIT 20;
```

---

## 4. Synthetic Contract Demo

```bash
python examples/sandbox_demo.py
pytest -q
```
