# Architecture

Data Pilot AI is a modular monolith in Python. One process holds the supervisor, the policy engine, the gateway, the repair module and the verifier. PostgreSQL is the only control-plane store. Snowflake and dbt are the only external tools.

## Supervisor

The supervisor runs the fixed customer-revenue workflow as a state machine. It is not an open tool loop: there is no dynamic tool selection.

- 20 workflow states, from `RECEIVED` through planning, discovery, profiling, design, generation, execution, validation and repair, to `COMPLETED`, `FAILED` or `CANCELLED`.
- A table of legal transitions. A state changes only from a stored, typed outcome.
- The `POLICY_CHECK` state is still a placeholder. The real policy control sits in the gateway, on every call.

I chose a custom state machine over an agent framework so every step is explicit, stored and replayable.

## Governed gateway

Every call to Snowflake or dbt goes through one gateway. In order, it:

1. Validates the request and who is asking.
2. Asks the policy engine: allow, require approval or deny.
3. Stores the decision and its risk.
4. Records the intent and the attempt.
5. Runs the call outside the database transaction.
6. If the result is unclear, reconciles it before any retry, so a call is never blindly repeated.
7. Stores the result and its evidence, then writes an audit record.

Callers never get a raw vendor client.

## The repair loop

```mermaid
sequenceDiagram
  participant SV as Supervisor
  participant GW as Gateway
  participant DBT as dbt
  participant RP as Repair validator
  participant VF as Verifier

  SV->>GW: build and test
  GW->>DBT: run in the dev area
  Note over SV: Benchmark renames a source column
  DBT-->>SV: schema mismatch
  SV->>RP: propose the one allowed fix
  RP-->>SV: syntax trees compared, fix approved
  SV->>GW: apply once, rebuild, re-test
  SV->>VF: evidence pack
  VF-->>SV: PASS or FAIL
```

The fix is checked before it is applied. Illustrative pseudo-code:

```text
if failure != SCHEMA_MISMATCH:            block
if repairs_applied >= 1:                  block   # second repair
if diff(before_tree, after_tree) is not
   "one column reference renamed":        block   # join, filter, test, target...
apply fix once, then re-validate once
```

The real validator has 25 block reasons.

## Verifier

- A pure function over the evidence pack. It cannot call the gateway, a connector or anything that writes.
- 22 checks, all decided by code. No model grades the result.
- The evidence pack has 29 required sections, each with a content digest.

## Module boundaries

13 import rules are checked in CI. Some of them:

- The verifier cannot import execution or writers.
- Repair cannot import the gateway or vendor execution.
- The API never imports persistence, connectors or the model layer.
- Orchestration never imports vendor connectors or model providers.

## Data access

| Role | Can do |
| --- | --- |
| Read-only | Read allow-listed raw and dev objects. No writes |
| Dev-write | Create objects in the dev area for the current run. No raw read or write |

Production and staging targets are disabled. Both roles sign in with a key pair.
