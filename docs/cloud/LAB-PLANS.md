# Planned laboratory specifications and tracker

**Ownership reconciliation — 2026-12-18:** Authoritative curriculum and lab procedures now live in DARKSTAR-LABS. Operational implementation and commissioning records remain in DARKSTAR-CLOUDS. [Original source at pinned commit](https://github.com/scott-renny/darkstar-clouds/blob/bd055946cbe294466d4b044a1a94200f25da14c1/multi-cloud/LAB-PLANS.md). No new execution or acceptance is implied.

All entries below are planned, not executed. CLD-01 has [execution instructions](labs/CLD-01/README.md). Apply each specification to AWS, Azure, GCP and OCI where supported. primary Linux workstation and Windows endpoint are the only lab clients. Before provider plan/apply, enforce the CLD-01 endpoint and egress gate. Use synthetic data, independent state, Terraform where supported, and verified cleanup. Record provider/version, exact operation, expected and actual result, evidence and limitations. Unsupported operations are blocked, not passed. Certification mappings are thematic pending official objective review.

| Module | AWS | Azure | GCP | OCI |
|---|---|---|---|---|
| CLD-01 Foundations | Planned | Planned | Planned | Planned |
| CLD-02 Storage | Planned | Planned | Planned | Planned |
| CLD-03 Identity | Planned | Planned | Planned | Planned |
| CLD-04 Encryption and secrets | Planned | Planned | Planned | Planned |
| CLD-05 Networking | Planned | Planned | Planned | Planned |
| CLD-06 Compute | Planned | Planned | Planned | Planned |
| CLD-07 Databases | Planned | Planned | Planned | Planned |
| CLD-08 Serverless | Planned | Planned | Planned | Planned |
| CLD-09 Messaging | Planned | Planned | Planned | Planned |
| CLD-10 Containers | Planned | Planned | Planned | Planned |
| CLD-11 IaC | Planned | Planned | Planned | Planned |
| CLD-12 DevSecOps | Planned | Planned | Planned | Planned |
| CLD-13 Observability | Planned | Planned | Planned | Planned |
| CLD-14 Security | Planned | Planned | Planned | Planned |
| CLD-15 Governance | Planned | Planned | Planned | Planned |
| CLD-16 Recovery | Planned | Planned | Planned | Planned |
| CLD-17 FinOps | Planned | Planned | Planned | Planned |
| CLD-18 AI | Planned | Planned | Planned | Planned |

## CLD-02 — Storage

Objective and procedure: Create isolated buckets/containers; upload synthetic fixture; compare SHA-256; test versioning and lifecycle where supported; delete and verify absence.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Terraform Associate, SAA, AZ-104, ACE, OCI Architect.

## CLD-03 — Identity

Objective and procedure: Define reader and writer roles; test allowed and denied operations; document unsigned API limitations.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Security+, SC-300, AWS Security.

## CLD-04 — Encryption and secrets

Objective and procedure: Create test key and secret; exercise encryption/decryption and rotation where supported; ensure secrets absent from logs.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Security+, AWS Security.

## CLD-05 — Networking

Objective and procedure: Design nonoverlapping CIDRs; create networks, subnets and routes; test isolation only where data plane exists.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Network+, SAA, AZ-104, ACE, OCI Architect.

## CLD-06 — Compute

Objective and procedure: Provision disposable instance metadata and volumes; test lifecycle; distinguish actual execution from API simulation.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: SAA, AZ-104, ACE, OCI Architect.

## CLD-07 — Databases

Objective and procedure: Create test database; insert/query synthetic records; test backup and restore if supported.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: SAA, AZ-104, ACE.

## CLD-08 — Serverless

Objective and procedure: Implement small ticket API; test valid and invalid requests and function execution if supported.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: SAA, ACE.

## CLD-09 — Messaging

Objective and procedure: Send and receive synthetic events; test acknowledgement, retries and dead-letter handling.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: SAA, CloudOps.

## CLD-10 — Containers

Objective and procedure: Build local image; scan; test registry push/pull and workload lifecycle if supported.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: CloudOps, ACE, AZ-104.

## CLD-11 — IaC

Objective and procedure: Practice modules, imports, drift, state protection and representative OpenTofu portability.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Terraform Associate.

## CLD-12 — DevSecOps

Objective and procedure: Validate HCL in CI; scan secrets and IaC; require approval for deployment; test failure gate.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Terraform Associate, DevSecOps.

## CLD-13 — Observability

Objective and procedure: Generate synthetic logs and metrics; test queries and alerts where supported.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: CloudOps, SC-200.

## CLD-14 — Security

Objective and procedure: Inject synthetic findings; triage and document remediation; retest controls.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Security+, SC-200, AWS Security.

## CLD-15 — Governance

Objective and procedure: Audit synthetic resource configurations; map findings to NIST CSF and CIS; report exceptions.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Security+, ISO 27001.

## CLD-16 — Recovery

Objective and procedure: Back up synthetic data; restore to separate location; compare hashes and record local recovery times.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: SAA, CloudOps.

## CLD-17 — FinOps

Objective and procedure: Model resource costs using dated public pricing; test simulated budgets; distinguish estimates from actual bills.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: Cloud Practitioner, SAA.

## CLD-18 — AI

Objective and procedure: Use synthetic prompts and fixtures; test API integration and local inference; evaluate accuracy and security.

Acceptance: demonstrate the stated behavior with sanitized evidence, record unsupported operations and verify cleanup; compare provider differences. Certification alignment: AI Practitioner, Azure AI, OCI AI.

## Capstones (planned)

- **Enterprise landing zone** (CLD-03/04/05/11/15): Network and identity design, IaC and policy checks.
- **Secure application** (CLD-06/07/08/09/10): Authenticated ticket workflow, negative tests and teardown.
- **Cloud SOC** (CLD-13/14/15): Synthetic incident detection, triage and remediation evidence.
- **Disaster recovery** (CLD-02/04/16): Restore synthetic data and verify integrity; no off-site recovery claim.
- **DevSecOps** (CLD-11/12): Repeatable pipeline with failed-check gate and approved deployment.
- **AI-assisted security** (CLD-14/18): Human-reviewed synthetic incident summaries and evaluation.

## Execution and consolidation

Use the [prioritized workstreams](../engineering-workstreams.md) to select deliverables. The matrix records coverage, not a required count of separate deployments. Capstones reuse earlier work. No change to endpoint safety or evidence requirements.
