# The 24-month study calendar

Follow the sequence at your own pace. Each row contains four scheduled course weeks; month labels organize dependencies rather than demand a particular start date. Reserve eight additional break weeks wherever your real calendar needs them. Bridge work is additional and diagnostic-dependent.

## The core: months 1-18

For every month in this table, week 1 explains and models the mechanism; week 2 applies it; week 3 introduces failure, recovery, or a harder decision; week 4 validates evidence and remediates gaps. A mandatory teaching unit therefore occupies at most three active weeks. The lesson supplies the detailed weekly tasks.

| Month / weeks | Study and practice | Evidence bundle |
|---|---|---|
| 1 / 1-4 | [System map and safe experiments](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/01-System-Map) | G1-E01 |
| 2 / 5-8 | [Server topology, identity, and control](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/02-Server-Control) | G1-E02 |
| 3 / 9-12 | [GPU and runtime boundaries](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/03-GPU-Runtime) | G1-E03 |
| 4 / 13-16 | [Fabric, collectives, storage, and checkpointing](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/04-Fabric-and-Storage) | G1-E04 |
| 5 / 17-20 | [Power, telemetry, time, and security](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/05-Power-Telemetry-and-Security) | G1-E05 |
| 6 / 21-24 | [Integrated workloads](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/06-Workloads) and G1 defense | G1-E06 |
| 7 / 25-28 | [Shared workload contract](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/07-Workload-Contract) | G2-E01 |
| 8 / 29-32 | Primary platform construction and secondary first workload | G2-E02 |
| 9 / 33-36 | Scheduling, placement, topology, and fairness | G2-E03 |
| 10 / 37-40 | Workload lifecycle, checkpoint, and recovery | G2-E04 |
| 11 / 41-44 | Isolation, observability, upgrade, and control-plane recovery | G2-E05 |
| 12 / 45-48 | Platform integration, secondary comparison, and G2 defense | G2-E06 |
| 13 / 49-52 | [Fleet truth and time](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/13-Fleet-Truth) | G3-E01 |
| 14 / 53-56 | [Reliability and uncertainty](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/14-Reliability) | G3-E02 |
| 15 / 57-60 | [Incident response and change](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/15-Incidents-and-Change) | G3-E03 |
| 16 / 61-64 | [Lifecycle automation](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/16-Lifecycle-Automation) | G3-E04 |
| 17 / 65-68 | [Capacity and readiness](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/17-Capacity-and-Readiness) | G3-E05 |
| 18 / 69-72 | [Specialty integration](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/18-Specialty-Integration) and G3 defense | G3-E06 |

For months 8-12, use the [Kubernetes track](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-Track) or [Slurm track](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-Track) as primary and the other as secondary. Their combined work must fit the weekly budget. Read the secondary package, not a second full Build route.

## The spiral: months 19-24

The first four months apply previously learned mechanisms. Each month has two bounded units of two weeks: reconstruct/diagnose, then intervene/verify. The fourth week is an applied replay or defense of that month's experiment. It is counted as application, not as an additional reserved remediation week. If remediation is needed, repeat or substitute that work; do not increase the compulsory budget.

| Month / weeks | First two weeks | Second two weeks | Evidence bundle |
|---|---|---|---|
| 19 / 73-76 | [Inherit and baseline](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/19-Inherit-and-Baseline): reconstruct an unfamiliar system | Distinguish evidence from guesses; defend the experiment plan | G4-E01 |
| 20 / 77-80 | [Cross-layer performance](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/20-Cross-Layer-Performance): diagnose the regression | Measure a controlled intervention and replay against a decoy | G4-E02 |
| 21 / 81-84 | [Compound recovery](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/21-Compound-Recovery): isolate and recover | Prove hidden health, reset, and repeat in the available environment | G4-E03 |
| 22 / 85-88 | [Rack readiness](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/22-Rack-Readiness): authorized role and evidence review | Supervised work or explicit reduced-fidelity alternative; close findings | G4-E04 |
| 23 / 89-92 | [Portfolio decision](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/23-Portfolio-Decision): defend the selected role capstone | Respond to changed evidence and show follow-through | G4-E05 |
| 24 / 93-96 | [Final defense](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/24-Final-Defense): reproduce and answer challenges | Close remediation and prepare workplace transfer | G4-E06 |

## Budget check

- Months 1-18: 54 build/apply weeks and 18 validation/remediation weeks.
- Months 19-22: 16 application weeks, with no new survey domains.
- Months 23-24: 8 capstone defense/transfer weeks.
- Total: 70 build/apply + 18 validation/remediation + 8 defense/transfer = 96 scheduled weeks.
- At 8-10 hours per scheduled week: 768-960 core hours, plus bridge work and eight unscheduled break weeks.

Hardware waiting time is not evidence of learning. Plan access early, use lower-fidelity work to keep studying, and retain pending higher-fidelity outcomes in the [progress record](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Progress-Template). The [machine-readable map](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/course-map.json) and [gates](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Assessment-Gates) are the corresponding checklist.

---

[Course home](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Home) | [Study calendar](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Study-Calendar) | [Source Markdown](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/CALENDAR.md)
