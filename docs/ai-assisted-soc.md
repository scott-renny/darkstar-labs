# AI-assisted security operations — integration plan

**2026-12-17 assessment; updated 2026-12-18 · Planned / evaluation only.** The owner intends a separate AI-assisted SOC capability for the whole DARKSTAR environment, not just ARES, reporting to BISHOP (in development). HOST-01 is the intended consolidated host for homelab services and the centralized SOC/security stack, including the planned AI-assisted SOC. Exact product, model, sizing, lab ID, purchase and deployment are not approved.

## Assessment and scope

- Security operations: reuse Wazuh as source of alerts and Suricata offline PCAP/events; reconcile reported runtime during existing audit. Never replace deterministic detections with a language model.
- Infrastructure: start with synthetic fixtures on MAIN-01, no live feed, dedicated inference hardware, new SIEM or production dependency. HOST-01 is the intended future consolidated shared service, SIEM, SOC and security host subject to recovery/capacity/migration acceptance; Atlas v1 remains legacy. MAIN-01 local inference is optional and benchmarked on existing hardware. AUTO-01 is intended for orchestration, not centralized SOC hosting or AI inference; assess actual AI SOC resource needs for planned HOST-01 before selecting components; no extra hardware by default.  ARES deployment remains deferred until class completion and Network+.
- Automation: deterministic Python/standard-library CLI, fixtures and manual case records first. Existing n8n service remains in use pending controlled retirement; owner reports workflows are not fully functioning. Preserve historical Daedalus records and necessary data. The private AUTO-01 repository foundation exists; no Kestra runtime deployed. [Kestra Core OSS](automation-platform.md) is now recommended for greenfield AUTO-01 workflows after commissioning, subject to acceptance. No new n8n SOC use without explicit exception; do not add Shuffle or another orchestrator without a demonstrated gap and separate assessment.
- AI: reuse existing local runtime if appropriate; BISHOP is in owner-led development, with no existing repository or implemented reporting interface. Plan a read-only outbound report contract for sanitized analyst-reviewed summaries; no autonomous agent, new dashboard, vector database, external provider or RAG requirement. Model output assists a human; it cannot change rules, severity, containment, DNS or incident state.
- Portfolio: retain historical HomeSOC, COC and NET-WATCH evidence without transferring assurance; NOSTROMO is optional read-only visibility, not a SOC/case platform. Keep public evidence synthetic and sanitized.

## Minimal data flow

Synthetic alert fixture (later scoped Wazuh/Suricata read-only event) → deterministic parsing, deduplication, provenance and redaction → optional local Ollama inference on minimized fields → schema/grounding checks → analyst validates against original event → manual case note, sanitized advisory report to BISHOP (in development), and separately approved deterministic Kestra response request if warranted. A failure or timeout returns the original alert for manual triage; the SIEM remains authoritative. Use a separate authorized export or replay mechanism for isolated ARES telemetry; never bridge the range into household or management networks.

## Licensing screen (upstream sources reviewed 2026-12-17)

| Component | Upstream license observation | Disposition |
|---|---|---|
| [Wazuh core](https://github.com/wazuh/wazuh/blob/main/LICENSE) | GPL-2.0 with stated exceptions | Retain; verify indexer/dashboard, rules and chosen release separately |
| [Suricata](https://github.com/OISF/suricata) | GPL-2.0; rules/feeds separate | Retain; no claim that sensor is running |
| [Ollama](https://github.com/ollama/ollama/blob/main/LICENSE) | MIT runtime, not model license | Reuse if present, local-only; verify version/dependencies and disable external inference |
| [n8n Community](https://github.com/n8n-io/n8n-docs/blob/main/docs/n8n-community-license/README.md) | Sustainable Use License, source-available/fair-code, not OSI open source | Existing workflows preserved; explicit exception and exit plan needed before new infrastructure SOC use; no exception granted here |
| [Kestra Core](https://github.com/kestra-io/kestra/blob/develop/LICENSE) | Apache-2.0 core; exact release and plugins separately reviewed | Recommended orchestration platform; deployment pending |
| [Shuffle](https://github.com/Shuffle/Shuffle) | AGPL-3.0 core; apps/integrations individually reviewed | Historical alternative; not a parallel platform or default addition |
| [pySigma](https://github.com/SigmaHQ/pySigma/blob/main/LICENSE) / [rule licensing](https://github.com/SigmaHQ/Detection-Rule-License) | LGPL-2.1 parser; DRL-1.1 rule attribution including match displays; backends/rules vary | Existing ARES direction; verify target semantics and attribution; no new rule service |
| [YARA](https://github.com/VirusTotal/yara/blob/master/COPYING) | BSD-3-Clause engine; rules separate | Existing ARES direction |
| [MISP](https://github.com/MISP/MISP) | AGPL-3.0 core; feeds separate | Conditional IOC-management candidate, not prerequisite |
| [DFIR-IRIS](https://github.com/dfir-iris/iris-web/blob/master/LICENSE.txt) | LGPL-3.0 web component | First case-platform candidate if manual cases no longer suffice |
| [TheHive Community](https://docs.strangebee.com/thehive/installation/licenses/request-a-community-license/) | Current edition requires a license and restricts use to non-commercial purposes | Defer; not a default FOSS selection |
| [Ai2 OLMo-2-0425-1B-Instruct](https://huggingface.co/allenai/OLMo-2-0425-1B-Instruct) | Apache-2.0 model card; associated code/data and training information available | Small evaluation candidate; benchmark usefulness and runtime compatibility before selecting |
| [Ai2 OLMo-2-1124-7B-Instruct](https://huggingface.co/allenai/OLMo-2-1124-7B-Instruct) | Apache-2.0 model card; training sources/code described | Conditional comparator only if small model fails and existing capacity permits |

A permissive weights license alone is not proof of open-source AI: see [OSI Open Source AI Definition](https://opensource.org/ai/open-source-ai-definition). Pin exact runtime release, model revision/digest, source and quantization provenance; review model card, training information, code/data licenses, dependencies, restrictions, and intended use before acceptance. No model downloaded or benchmarked; no paid or cloud endpoint required.

## Reuse existing lab IDs

| Deliverable / experiment | Existing IDs |
|---|---|
| Baseline manual triage and optional local summary with evidence IDs | SOC-01/02, AI-01/08 |
| Deterministic normalization, deduplication and enrichment using synthetic IOC fixtures | SOC-07/09, AUTO-05/07 |
| Offline network event analysis | SOC-03, AI-08 |
| Rule quality and false positives (Sigma/YARA after ARES gate) | SOC-06, ARES-06 |
| Untrusted-input/prompt injection, hallucinations and least-privilege/fail-closed behavior | AI-03/04/05/08, AUTO-09, GRC-03 |
| Manual case handling, approval and reporting; later isolated capstone only | SOC-09, DFIR-08, ARES-06/08/09 |

95 reference labs, 12 workstreams unchanged. A synthetic case is the first bounded deliverable; the later ARES exercise reuses the same evidence contract.

## Acceptance gates

1. Establish manual deterministic baseline with labelled synthetic alerts (benign and actionable, duplicates, malformed/oversized, adversarial text and missing fields). Record fixture provenance and expected results.
2. Measure local model resource use, latency, grounded claims, correct evidence references, unsupported claims and analyst corrections against baseline. Reject outputs with invalid schema or fabricated evidence; require human validation even when schema passes. No invented metrics or accuracy claims. Retain AI only if measured utility warrants maintenance.
3. Confirm no secrets/raw household logs, no external requests or tool calls, no executable output, scoped read-only inputs, bounded time/context, limited retention, and no privileged model credentials. Test malicious log instructions, model unavailable, timeout, duplicate and invalid output: original alert remains available for manual triage; zero unauthorized actions or external disclosures.
4. Record model/runtime version, event IDs, sanitized inputs/outputs, validation, analyst disposition, failure and cleanup. Keep originals in authoritative evidence store; preserve auditability and rollback to manual-only. GRC approves any expansion to real telemetry, licensing exceptions or consequential actions separately.
5. ARES capstone only after standing training, hardware, isolation and telemetry gates; demonstrate detection → enrichment → human investigation → authorized remediation and verified retest/reset. Live operational control acceptance, DRP and post-Christmas audit hold remain unchanged.

No implementation, live audit, hardware purchase, release, paid subscription or new lab count is claimed.

## December 18 scope clarification

A self-hosted AI SOC is intended, with Wazuh/Suricata as source systems and NOSTROMO optional read-only visibility. Wazuh LT-01 overlay delivery is verified locally; neither broader sensor coverage nor AI integration is established. The SOC must provide advisory triage, correlation, provenance, confidence/limitations and analyst dispositions to BISHOP; no raw household data or unrestricted command authority. Evaluate FOSS product, runtime/model/license, hardware and integration before selecting the host. Keep deterministic/manual handling if the model or orchestrator is unavailable. No autonomous remediation; never pass alert/LLM strings as executable commands.
