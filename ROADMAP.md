# Requirements-driven roadmap

No mandatory sequential phases. Prioritize safety, actual need, cost and learning value.

| Priority | Work | Gate |
|---|---|---|
| Now | Reconcile inherited COC material | Compare source and destination; preserve evidence |
| Now | MAIN-01 acceptance, LT-01 follow-up and legacy migration | Actual validation and documented closure; scoped LT-01 maintenance passed |
| Now | GRC disaster recovery planning | Essential RTO 14 days; general RPO 7 days; irreplaceable personal RPO 24 hours; near-zero recurring cost; feasibility not yet established |
| Next | HOST-01 consolidation | Hardware, migration and recovery readiness |
| Next after commissioning | AUTO-01 (Kestra Core OSS recommended), centralized patching | Platform and security pilot, recovery and safe rollback |
| Conditional | Network changes, NetBird | Demonstrated need and safe rollback |
| Conditional | DARKSTAR-NOSTROMO modernization | Resolve inherited findings; isolated validation before deployment |
| Deferred | ARES | Training complete and Network+ obtained |
| Conditional | MAKER-01, BISHOP expansion | Approved scope, resources and safety |

Cloud learning continues according to need; Floci is a local emulator, not proof of live provider parity. Do not deploy inherited tools solely because they appeared in COC plans.

See the [planned lab catalogue](docs/lab-catalogue.md). DARKSTAR-NET is the approved successor name to OLYMPUS; historical references remain intact.

Use the [12 engineering workstreams](docs/engineering-workstreams.md) to prioritize and consolidate laboratory work. The catalogue is reference material, not a mandatory sequence.

AI-assisted SOC: plan a self-hosted capability for the whole environment reporting to BISHOP (in development); product and placement unresolved. Begin with bounded synthetic triage within existing workstreams; [integration plan](docs/ai-assisted-soc.md). [AUTO-01 assessment](docs/automation-platform.md) recommends Kestra for greenfield workflows. ARES capstone remains deferred; live telemetry, model licensing, runtime and orchestration require separate acceptance.
