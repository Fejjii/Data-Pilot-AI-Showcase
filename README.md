<p align="center"><img src="screenshots/00-banner.png" alt="Data Pilot AI: Data pipelines that show their work." width="100%"></p>

<p align="center">
<img alt="Python" src="https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white">
<img alt="Snowflake" src="https://img.shields.io/badge/Snowflake-29B5E8?logo=snowflake&logoColor=white">
<img alt="dbt Core" src="https://img.shields.io/badge/dbt%20Core-1.11-FF694B?logo=dbt&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white">
<img alt="sqlglot" src="https://img.shields.io/badge/sqlglot-SQL%20parsing-555555">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
<img alt="GitHub Actions" src="https://img.shields.io/badge/CI-GitHub%20Actions-2088FF?logo=githubactions&logoColor=white">
</p>

<p align="center"><b>A controlled workflow that builds, tests and repairs dbt pipelines, with stored evidence for every step.</b></p>

> [!NOTE]
> This is the **showcase** of Data Pilot AI: what it does and how it is built. For a code walkthrough in an interview or technical review, reach out on LinkedIn.

---

## What it is

Data teams spend hours on repetitive work and on fixing broken pipelines: finding the right tables, writing models and tests, then tracing a renamed column through a failed build. I built Data Pilot AI to run that loop on top of tools companies already use, Snowflake and dbt, and to keep evidence for every step.

For one fixed customer-revenue request, it maps 10 source tables, builds and tests the dbt models, detects a schema break, repairs it once and hands back an evidence pack with a PASS or FAIL verdict. It is a controlled workflow on purpose, not a free-roaming agent. Every tool call to Snowflake or dbt passes a policy check, and code, not a model, decides PASS or FAIL.

| | What to look at |
| --- | --- |
| 🛡️ **Governance** | One gateway for every Snowflake and dbt call, a deny-by-default policy engine with 19 deny rules, and a stored decision for each step |
| 🔧 **Bounded repair** | One allowed fix type, hard limits in code, and a syntax-tree diff that blocks anything broader |
| ✅ **Verification** | An independent, read-only verifier with 22 checks. No model grades its own work |
| 🧪 **Testing** | 648 automated tests in CI, 48 evaluation scenarios (47 passed), and a correctness check that caught a real double-counting bug |

## Architecture

```mermaid
flowchart LR
  R(["Request<br/>CLI or API"])
  subgraph CP["Control plane"]
    SV["Supervisor<br/>state machine"] -->|each step| PE{"Policy check<br/>19 deny rules"}
    PE -->|allowed| GW["Governed gateway<br/>the only door"]
    SV -->|pins| TW["Digital twin<br/>pinned snapshot"]
    GW --> QT["dbt tests and<br/>quality checks"]
    QT -->|break| RP["Bounded repair<br/>one allowed fix"]
    RP -->|re-check| PE
    QT -->|evidence| VF["Verifier<br/>independent, read-only"]
  end
  R --> SV
  GW -->|run| SF[("Snowflake")]
  GW -->|build| DBT["dbt Core"]
  TW --> PG[("PostgreSQL<br/>control record")]
  VF --> EV(["Evidence pack<br/>PASS or FAIL"])
```

- **A state machine, not a tool loop.** The supervisor walks 20 workflow states with a table of legal transitions. It advances only from stored, typed outcomes.
- **One door to the outside.** Every call to Snowflake or dbt goes through the governed gateway. The gateway asks the policy engine first, records the intent before it runs anything, and reconciles an unclear result before any retry.
- **A pinned view of the warehouse.** Before anything is built, the workflow pins a snapshot of the warehouse metadata in PostgreSQL. Later steps refer to that snapshot, so a schema change is detected against a known state.
- **A verifier that cannot change anything.** The verdict comes from a pure function over the evidence pack. A CI rule forbids it from importing any code that can execute or write.
- **Recorded design, checked by code.** The model-design step replays a recorded design that code validates, so every run is reproducible.

More detail: [docs/architecture.md](docs/architecture.md)

## Tech stack

| Layer | Technology |
| --- | --- |
| Interface | Typer CLI, FastAPI |
| Backend | Python 3.12, uv, SQLAlchemy, Alembic, sqlglot |
| Data | Snowflake, dbt Core 1.11, DuckDB (offline runs), PostgreSQL 16 (control record) |
| Approach | Controlled workflow, model design validated by code, no AI self-grading |
| Deploy and quality | Docker, GitHub Actions, mypy strict, ruff, gitleaks |

## How a run works

```mermaid
flowchart LR
  A["Request<br/>fixed customer-revenue ask"] --> B["Map the data<br/>twin of 10 tables"]
  B --> C["Build<br/>dbt models from a validated design"]
  C --> D["Test<br/>25 dbt tests, 33 quality checks"]
  D --> E["Detect and repair<br/>one safe fix"]
  E --> F(["Verify<br/>PASS or FAIL, with evidence"])
```

The benchmark renames a source column on purpose and watches what the workflow does:

1. **Detect.** The build fails with a schema mismatch.
2. **Diagnose.** The failure is compared with the pinned snapshot.
3. **Propose.** Only one fix type is allowed: a renamed column, in one file.
4. **Validate.** Before and after are compared as syntax trees.
5. **Apply once.** A second repair is not allowed.
6. **Re-run.** Tests, reconciliation, then the verifier.

## Safety and governance

**Policy engine**

- The default answer is no. Each decision is allow, require approval or deny, and it is stored with its reason.
- 19 deny rules and 23 reason codes.
- Per benchmark run there are 36 governed steps, each with a stored policy decision: 28 calls to Snowflake and dbt and 8 internal steps.
- A sqlglot SQL classifier rejects 15 adversarial statements in tests (multi-statement, `USE ROLE`, `COPY INTO` and others). It is not wired into the gateway yet.

**Repair with hard limits**

- Per run: 1 applied repair, 2 proposals, 1 re-validation, no recursive repair. The limits are fixed in code.
- The validator diffs the syntax trees and has 25 block reasons, so a fix cannot weaken a test or touch anything else.

**Least privilege on Snowflake**

- Two roles do the work. One can only read. The other can only create objects in the dev area for the current run. Nothing outside the dev area is enabled. Both sign in with a key pair.
- I checked the grants on a live Snowflake account: the read role holds no write grants, and the write role was denied a read of raw data.

**Evidence**

- The evidence pack has 29 required sections, each with a content digest. A missing or mismatched section fails the verdict.
- The verifier runs 22 checks, all decided by code. It checks the evidence, not every number in the data, which is why the correctness check below exists.

## Testing and CI

| Gate | What it enforces |
| --- | --- |
| **Lint and types** | ruff, ruff format, mypy strict, and 13 import rules (module boundaries) |
| **Secret scan** | gitleaks on every change |
| **Tests and migrations** | Alembic upgrade and drift check, then the full pytest suite against PostgreSQL |
| **Docker** | The image builds and a Docker Compose smoke test runs |

- **648 automated tests passing in CI.** Eight more need a live Snowflake account and are skipped in CI.
- **48 evaluation scenarios, most of them adversarial; 47 passed.** Tampering, provenance, repeat-repair and failure-injection cases, plus the normal path. The 48th needs a live warehouse and is listed as not tested.
- **Repeatability.** The benchmark runs twice, and both runs must match once run ids and timings are normalised.
- **A correctness check that caught a real bug.** Passing tests do not prove the numbers are right. An independent check recomputes revenue from the source files of the synthetic estate. It caught a join on plan versions that fanned out after every test had passed: the mart showed 98.8 million invoiced where the source held 50.2 million. I fixed the join.
- **Synthetic test estate.** A seeded generator builds up to 7.08 million rows with planted data problems.

## Live Snowflake

Most of the loop is proven offline with a fake Snowflake and DuckDB-backed dbt. I also ran mapping, build, tests and the access checks on a live Snowflake account.

Profiling the 10-table estate took 385 s at first. I cut it to 62 s, about 6x faster, with one reused read-only session instead of 129 connections, one pass fewer and batched queries (measured 22 Sep 2026).

## Limits and what's next

- **One scenario.** One locked customer-revenue request and one allowed repair type. This is a deliberately narrow slice, not a general data engineering agent.
- **Offline repair loop.** The schema break, the repair and the verifier run offline only. The live Snowflake run covers mapping, build, tests and access checks.
- **No live model.** The model-design step replays a recorded design that code validates. Connecting a live model provider is designed but not built.
- **Snowflake and dbt only.** Other warehouses and orchestrators are not implemented. Production and staging targets are disabled.
- **Evidence integrity** is enforced by the application and its database, not by cryptographic signatures.
- **No public live demo** at the moment.
- Next: grain-integrity gates and a request-scope gate, from my December audit.

## Read more

- [Architecture](docs/architecture.md)

---

<sub>© 2026 Sofien Fejji. All rights reserved. See <a href="LICENSE">LICENSE</a>.</sub>
