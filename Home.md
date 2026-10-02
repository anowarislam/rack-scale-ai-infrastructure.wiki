# Rack-scale AI infrastructure

**Read the current [course website on GitHub Pages](https://anowarislam.github.io/rack-scale-ai-infrastructure/).** The website is the primary reading edition, with search, chapter navigation, and a mobile layout. This wiki preserves the earlier publication.

Learn how CPUs, GPUs, memory, networks, storage, workload platforms, and fleet operations fit together. Start with **theory, worked examples, and reasoned answers**; use practical exercises to test your explanations.

Begin with [the learning guide](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Learning-Guide), then [the fundamentals bridge](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/00-Fundamentals-Bridge) and [month 1](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/01-System-Map). The course has 24 scheduled months and 30 teaching chapters, including the bridge and both platform tracks. Select one primary platform and one specialty. The calendar is a pacing guide; progress depends on demonstrated understanding.

## Read here; run from the source repository

This wiki is the reading edition. **[Clone the source repository](https://github.com/anowarislam/rack-scale-ai-infrastructure) for all code, fixtures, configurations, and runnable exercises.** Run lesson commands from that clone's root directory.

```bash
git clone https://github.com/anowarislam/rack-scale-ai-infrastructure.git
cd rack-scale-ai-infrastructure
git checkout 5b8bc68ae110a34eb09a244af79d0caf9d709a84
```

This edition corresponds to [source commit 5b8bc68ae110](https://github.com/anowarislam/rack-scale-ai-infrastructure/commit/5b8bc68ae110a34eb09a244af79d0caf9d709a84). Files that are not wiki pages link to that committed snapshot. Make corrections in the source repository and regenerate the wiki.

## Follow the course

Read the common foundations first. For months 8-12, study Kubernetes or Slurm in depth and use the other track's secondary route. Continue through fleet operations, one specialty, and the integrated practicum. Reading or passing local tests does not complete a learner assessment; keep evidence of what you can explain and demonstrate.

### Start here

- [How to use this course](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Learning-Guide)
- [The 24-month study calendar](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Study-Calendar)
- [Bridge: the minimum systems toolkit](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/00-Fundamentals-Bridge)

### Systems foundations and workload contracts

- [Month 1: map the system and bound a failure](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/01-System-Map)
- [Month 2: know which server you are changing](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/02-Server-Control)
- [Month 3: understand what the GPU is being asked to do](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/03-GPU-Runtime)
- [Month 4: move the right data and recover the right state](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/04-Fabric-and-Storage)
- [Month 5: decide whether the evidence is trustworthy](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/05-Power-Telemetry-and-Security)
- [Month 6: turn computation into useful work](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/06-Workloads)
- [Month 7: Write the workload contract before choosing the scheduler](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/07-Workload-Contract)

### Kubernetes: months 8-12

- [Kubernetes: months 8-12](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-Track)
- [Month 8: From a declarative request to a running process](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-08-Reference-Environment)
- [Month 9: Explain why work is waiting](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-09-Placement-and-Fairness)
- [Month 10: Recover useful state, not merely a green Pod](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-10-Workload-Recovery)
- [Month 11: Make the platform explainable and changeable](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-11-Operability)
- [Month 12: Defend a complete platform result](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-12-Integration-and-Comparison)

### Slurm: months 8-12

- [Slurm: months 8-12](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-Track)
- [Month 8: A job allocation is not a container replica](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-08-Reference-Environment)
- [Month 9: Queue policy, allocation shape, and useful backfill](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-09-Placement-and-Fairness)
- [Month 10: Requeue is a new execution of the batch script](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-10-Workload-Recovery)
- [Month 11: Trust, accounting, persistent state, and safe upgrades](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-11-Operability)
- [Month 12: Defend the allocation-to-result evidence chain](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-12-Integration-and-Comparison)

### Fleet operations: months 13-18

- [Month 13: Establish fleet truth before acting](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/13-Fleet-Truth)
- [Month 14: Measure reliability without fooling yourself](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/14-Reliability)
- [Month 15: Restore service and make the next change safer](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/15-Incidents-and-Change)
- [Month 16: Make lifecycle automation safe under retries and races](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/16-Lifecycle-Automation)
- [Month 17: Decide what the fleet can safely promise](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/17-Capacity-and-Readiness)
- [Month 18: Prove one intervention and hand it over](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/18-Specialty-Integration)

### Specialties: choose one

- [Choose one specialty, then finish its operating loop](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Specialties)
- [Specialty: current qualification before rack promotion](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Specialty-Rack-Lifecycle)
- [Specialty: stagger one workload's checkpoint starts](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Specialty-Performance)
- [Specialty: bound one tenant's GPU admission](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Specialty-Workload-Platform)
- [Specialty: make retry intent safe against changed state](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Specialty-Fleet-Automation)

### Practicum: months 19-24

- [Months 19-24: investigate, recover, and defend an unfamiliar fleet](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Practicum)
- [Month 19: inherit Meridian without inheriting its assumptions](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/19-Inherit-and-Baseline)
- [Month 20: find the layer that is making useful work wait](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/20-Cross-Layer-Performance)
- [Month 21: recover the workload, then prove hidden health](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/21-Compound-Recovery)
- [Month 22: make a rack readiness decision at the right fidelity](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/22-Rack-Readiness)
- [Month 23: make one portfolio decision and follow it through](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/23-Portfolio-Decision)
- [Month 24: reproduce the work and defend the claim](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/24-Final-Defense)

### Assessment and capstones

- [Four gates: what you must demonstrate](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Assessment-Gates)
- [My course progress](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Progress-Template)
- [Evidence packet template](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Evidence-Template)
- [Choose one role-family capstone](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Capstones)
- [Engineer or principal capstone: put the invariant at the correct boundary](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Capstone-Engineer)
- [Aspiring leader capstone: close a cross-team readiness cycle](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Capstone-Aspiring-Leader)
- [Manager or director capstone: align commitments with capacity and evidence](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Capstone-Manager)

### Practical work and evidence

- [Systems labs: make a prediction, change one thing, verify](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Systems-Labs)
- [Hardware workbook: turn L0 reasoning into bounded physical evidence](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Hardware-Workbook)
- [Platform labs: evidence before claims](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Platform-Labs)
- [Kubernetes CPU sandbox runbook](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Kubernetes-Lab)
- [Slurm CPU reference on one dedicated Linux VM](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Slurm-Lab)
- [Laptop fleet exercises](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Fleet-Labs)
- [Sources and evidence](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Sources-and-Evidence)
- [L2 extension: recover two replicated CPU tasks on two hosts](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Two-Host-Recovery-Runbook)

### Instructor keys: open after your attempt

- [Month 19 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-19-Key)
- [Month 20 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-20-Key)
- [Month 21 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-21-Key)
- [Month 22 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-22-Key)
- [Month 23 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-23-Key)
- [Month 24 instructor key - sealed by convention](https://github.com/anowarislam/rack-scale-ai-infrastructure/wiki/Instructor-24-Key)

The instructor keys are publicly readable and sealed only by convention. Attempt a scenario before opening its key; label key-assisted work honestly.

## Source records and scope

The [recorded validation results](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/validation/RESULTS.md) distinguish executed checks from untested environments. The [delivery status](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/DELIVERY-STATUS.md) records the source snapshot's delivered state. Environment fidelity and authorization limits remain in each lesson and runbook.

The [delivery decision](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/decisions/0005-deliver-the-course.md) and [original charter](https://github.com/anowarislam/rack-scale-ai-infrastructure/blob/5b8bc68ae110a34eb09a244af79d0caf9d709a84/course-charter.md) are project history. The source repository is authoritative for course changes; this generated edition does not confer certification, equipment access, or permission to change shared systems.
