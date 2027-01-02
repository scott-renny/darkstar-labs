# Four-cloud laboratory curriculum

**Ownership reconciliation — 2026-12-18:** Authoritative curriculum and lab procedures now live in DARKSTAR-LABS. Operational implementation and commissioning records remain in DARKSTAR-CLOUDS. [Original source at pinned commit](https://github.com/scott-renny/darkstar-clouds/blob/bd055946cbe294466d4b044a1a94200f25da14c1/multi-cloud/LAB-CURRICULUM.md). No new execution or acceptance is implied.

Status: planned, 2026-12-16. Scope: AWS, Azure, GCP and OCI only. Use the existing centralized Floci lab from primary Linux workstation and Windows endpoint. See [commissioning evidence](https://github.com/scott-renny/darkstar-clouds/blob/main/multi-cloud/floci/README.md). No new hardware or billable cloud resources required for planning. Live deployments require explicit approval.

The [reference lab completion register](../lab-completion-register.md) maps existing AWS and emulator evidence to partial module progress as of December 22. The provider-specific matrix below remains the execution baseline; no full module passed through this reconciliation.

## Curriculum and capability register

V = verified basic operation; U = unverified. A module is not complete until applicable exercises pass. Record unsupported operations separately, with evidence.

| ID | Module | Exercises | AWS | Azure | GCP | OCI |
|---|---|---|---|---|---|---|
| CLD-01 | Fundamentals | CLI/SDK endpoints, naming, tagging | U | U | U | U |
| CLD-02 | Storage | CRUD, integrity, versioning, lifecycle | V (CRUD only) | V (CRUD only) | V (CRUD only) | V (CRUD only) |
| CLD-03 | Identity | Roles, policies, positive/negative access tests | U | U | U | U |
| CLD-04 | Encryption and secrets | Keys, secrets, rotation | U | U | U | U |
| CLD-05 | Networking | Networks, subnets, routes, rules, DNS | U | U | U | U |
| CLD-06 | Compute | Instance and volume lifecycle | U | U | U | U |
| CLD-07 | Databases | SQL/NoSQL, queries, restore | U | U | U | U |
| CLD-08 | Serverless | Functions, APIs, triggers, errors | U | U | U | U |
| CLD-09 | Messaging | Queues, events, retries | U | U | U | U |
| CLD-10 | Containers | Registries, deployment, cleanup | U | U | U | U |
| CLD-11 | IaC | Terraform, OpenTofu, Ansible, state, drift, teardown | U | U | U | U |
| CLD-12 | DevSecOps | CI/CD, scans, deployment | U | U | U | U |
| CLD-13 | Observability | Metrics, logs, alerts | U | U | U | U |
| CLD-14 | Security | Findings, detection, response | U | U | U | U |
| CLD-15 | Governance | Auditing, NIST CSF/CIS mapping | U | U | U | U |
| CLD-16 | Recovery | Backup, restore, integrity, RTO/RPO | U | U | U | U |
| CLD-17 | FinOps | Cost models, budgets, optimization | U | U | U | U |
| CLD-18 | AI | APIs, inference integration, evaluation | U | U | U | U |

Azure Cosmos account API has prior basic verification, not database workload acceptance. Existing unsigned API behavior means production IAM enforcement is not established.

## Execution standard

Complete each applicable exercise horizontally across all four providers before moving on. Use synthetic data, dedicated dummy credentials and explicit local endpoints; fail closed if endpoint validation fails. Preserve existing resources and avoid production credentials. Prefer FOSS tooling. Record installed image/version, operation, expected behavior, actual behavior, evidence, limitations and cleanup. A successful HTTP response alone is insufficient. Do not infer real cloud performance, security enforcement or cost from emulation. Use the existing project template and publish sanitized evidence only.

## First execution gate

Inspect installed emulator capability inventories and client tooling on both workstations. Record exact supported operations and distinguish advertised support from tested behavior. Reuse commissioning evidence rather than repeating storage CRUD without reason. Start CLD-01 with endpoint safety and portable client configuration. No runtime capability audit or new lab execution is claimed by this document.


## Terraform and certification alignment

Terraform is the approved learning-tool exception to the FOSS infrastructure standard; OpenTofu remains preferred for DARKSTAR production. Introduce HCL and Terraform in CLD-01/02, not only CLD-11. Use manual implementation first where it teaches a new concept, then declarative implementation where supported. Avoid duplicating every exercise in OpenTofu; use representative portability checks. Verify provider compatibility, pin versions, isolate dummy credentials and state, and prevent public cloud API access before plan/apply. Never assume emulator compatibility from a provider name.

| Lab sequence | Practical deliverable | Certification alignment |
|---|---|---|
| 01 | Workstation tooling, local endpoint safety, HCL, init/validate/plan | A+, Terraform Associate, AZ-900, OCI Foundations |
| 02 | Four-cloud object storage lifecycle, variables, outputs, destroy | Terraform Associate, AWS SAA, AZ-104, GCP ACE, OCI Architect |
| 03 | Virtual networks, subnets, routes, DNS, segmentation | Network+, AWS SAA, AZ-104, GCP ACE, OCI Architect |
| 04 | Identity policies, access tests, secrets and encryption | Security+, AWS Security Specialty, SC-900, SC-300 |
| 05 | Compute and database lifecycle, dependencies, modules | AWS SAA, AZ-104, GCP ACE, OCI Architect |
| 06 | Serverless ticket application, queues, events | AWS SAA, GCP ACE, Azure administration |
| 07 | Container registry and workload lifecycle | CloudOps, GCP ACE, Azure administration |
| 08 | State, imports, drift, refactoring, representative OpenTofu portability | Terraform Associate, CloudOps |
| 09 | CI validation, secret scanning, deployment approvals | Terraform Associate, DevSecOps |
| 10 | Logging, alerts, incident investigation and response | Security+, AWS Security Specialty, SC-200, CloudOps |
| 11 | Compliance, recovery, integrity and cost modeling | AWS SAA, AWS Security Specialty, ISO 27001, CloudOps |
| 12 | AI API integration, local inference, evaluation and security | Azure AI Fundamentals, AWS AI Practitioner, Oracle Agentic AI Foundations |

Sequence groups the existing CLD modules by prerequisites; module IDs remain unchanged. Certification names are learning targets, not claims of exam readiness or current exam availability. Check official exam objectives and retirement dates before scheduling exams. Class-aligned A+, Network+ and Azure AI work takes priority when classes resume. Existing AWS formal training pauses remain unchanged. All labs use primary Linux workstation and Windows endpoint, with four existing emulators only. Unsupported provider operations are documented, not silently substituted or counted as passed. No new installations or runtime tests are claimed.

## Workstream consolidation

Follow the [DARKSTAR-LABS engineering workstreams](../engineering-workstreams.md). The 18 modules and six capstones are reference and integration targets, not independent mandatory deployments. Cover all applicable providers; combine overlapping exercises and reuse verified evidence. The earlier horizontal sequence is a learning guide, not a rigid gate for unrelated work. Repeat provider-specific implementation when differences or learning objectives warrant it; document any omitted or unsupported coverage explicitly.

## December 19 workstation tooling checkpoint

[primary Linux workstation commissioning](https://github.com/scott-renny/darkstar-main-01/blob/main/docs/build/commissioning-journal.md#entry-009--engineering-toolkit-and-final-commissioning-health-checkpoint-2026-12-19): Terraform 1.17.3, Ansible core 2.21.7 and Conftest 0.71.1 available; local Ansible ping and synthetic Conftest allow/deny tests passed. These are prerequisites for IaC, DevSecOps and governance work, not provider-specific lab acceptance. No IaC apply or live-cloud spend was authorized or performed. Existing module outcomes are unchanged.
