# Data Pilot AI

Builds, tests and repairs a dbt pipeline under policy controls, then verifies the result against run evidence.

![Original showcase banner](screenshots/00-banner.png)

## What it is

Data Pilot AI takes a customer-revenue request, maps the warehouse, builds and tests dbt models, and repairs a renamed source column. A separate read-only verifier checks the run evidence and gives a PASS or FAIL verdict.

## The problem

Even with Snowflake and dbt in place, data engineers still find source tables, build models, write tests and diagnose broken pipelines. Data Pilot runs those steps under policy controls and keeps evidence for review.

## Key features

| Feature | What it does |
| --- | --- |
| Pinned warehouse metadata | Maps available assets and records a read-only schema snapshot for the run. |
| Governed execution | Checks typed inputs and policy before every gateway dispatch and stores the decision. |
| Data quality checks | Checks uniqueness, money totals and reconciliation alongside dbt tests. |
| Bounded repair | Applies one allowed column-reference fix. A syntax-tree comparison constrains the change and prevents it from weakening tests. |
| Independent verdict | Read-only verification checks required evidence and its digests before returning PASS or FAIL. |
| Operator interfaces | Provides a Typer CLI, a signed-in browser console for the fixed scenario and FastAPI session and workflow endpoints. |

## Results / highlights

- **21 data models generated** in the recorded offline customer-revenue benchmark.
- **36 policy-checked tool actions, 0 human interventions and 100% evidence completeness** in that benchmark.
- **23 dbt tests and 25 quality checks.** The workflow detected the planted column rename, applied the allowed repair and reran validation.
- **Two runs matched** after normalizing run IDs and timings.
- **648 automated tests passed** in the recorded repository baseline. Live Snowflake tests require credentials.

## How it works

### From a request to verified data

1. **Snapshot.** Pin a read-only snapshot of the warehouse schema and available assets.
2. **Build.** Generate and run the dbt models in a development sandbox.
3. **Validate.** Run dbt tests, data quality checks and totals reconciliation.
4. **Repair.** Detect the renamed column, apply the allowed fix and re-test.
5. **Verify and report.** The read-only verifier returns PASS or FAIL with an evidence bundle.

## Architecture

```mermaid
flowchart LR
  subgraph group0["Control plane"]
    supervisor["Supervisor<br/>Runs the steps<br/>State machine"]
    policy{"Policy check<br/>Every gateway dispatch"}
    gateway["Safe gateway<br/>The only door<br/>Governed tools"]
    twin[("Digital twin<br/>Pinned snapshot<br/>of warehouse metadata")]
    repair["Safe repair<br/>One allowed fix"]
    tests["Tests and quality<br/>dbt tests, checks"]
    control[("Control record<br/>PostgreSQL")]
    verifier{"Verifier<br/>Independent,<br/>read-only"}
  end
  subgraph group1["Warehouse and dbt"]
    snowflake["Snowflake<br/>Read raw, write dev<br/>Warehouse"]
    dbt["dbt<br/>Builds models<br/>dbt Core"]
  end
  request["Request<br/>Business ask<br/>CLI or API"]
  evidence[("Evidence pack<br/>PASS or FAIL")]

  request --> supervisor
  supervisor -->|"each step"| policy
  policy -->|"allowed"| gateway
  gateway -->|"run"| snowflake
  gateway -->|"build"| dbt
  supervisor -->|"pins"| twin
  twin -->|"stored"| control
  gateway -->|"test"| tests
  tests -->|"break"| repair
  repair -->|"re-check"| policy
  tests -->|"evidence"| verifier
  verifier -->|"verdict"| evidence
```

- **Supervisor and control record.** The supervisor runs the workflow as a state machine. It pins a snapshot of warehouse metadata and stores it in PostgreSQL.
- **Policy and gateway.** The gateway checks and records policy decisions before dispatching Snowflake and dbt operations, then passes results to the testing and quality stage.
- **Repair and verification.** A detected break can trigger the bounded repair, which returns through policy checks. The independent verifier reads the evidence and reports PASS or FAIL.

## Security and human control

- Execution is limited to development. Production and staging actions are disabled. Snowflake uses separate read-only and development-write roles, and the write role is limited to run-scoped development objects.
- The gateway records a policy decision for each operation. A separate sqlglot classifier checks for a single read-only query and fails closed when parsing or classification is uncertain.
- The verifier has read-only access. Missing evidence or a digest mismatch fails the run. The verifier cannot dispatch tools or write workflow state.

## Tech stack

| Layer | Technologies |
| --- | --- |
| Core | Python 3.12, FastAPI, Typer CLI, Pydantic |
| Data | Snowflake, dbt Core 1.11, DuckDB, PostgreSQL 16, SQLAlchemy 2, Alembic, sqlglot |
| Model gateway | Recorded output replay |
| Quality | pytest, Hypothesis, mypy strict, Ruff, import-linter, gitleaks |
| Delivery | uv, Docker / Compose, GitHub Actions, Railway demo |

## Status / honest scope

The full run covers one synthetic customer-revenue scenario using a fixed offline workflow and replayed model output. The benchmark exercises the bounded repair for a renamed source column.

## About

A personal project designed, built and run end to end by [Sofien Fejji](https://sofienfejji.com).

## Source code available on request

Contact Sofien Fejji to request access.
