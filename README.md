# Equipment Fault Isolation Planner

Service bench fault isolation planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8833/ in Chrome.

    python -m equipment_fault_isolation_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build a local diagnosis engine from conflict sets and exact minimal explanations through richer observed outcomes, bounded decision trees, and independently replayable test plans. Write the search and proof checks in the project.

**Score.** Count missing or extra minimal diagnoses and wrong best test choices against exhaustive diagnosis and partition checks. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find every minimal fault set and the best next check. Match every minimal diagnosis and best next check on 250 exhaustive reference cases. The worked case gives exactly {B} and {A,C}. | 78 | [#1](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/1) |
| 2 | Multi-valued outcomes. Sixty fixture tests reproduce every diagnosis partition. | 85 | [#9](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/9) |
| 3 | Adaptive test trees. Fifty small optimal trees match exhaustive worst-path cost. | 87 | [#10](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/10) |
| 4 | Reused observation history. One hundred revised bench histories replay with identical diagnoses. | 88 | [#11](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/11) |
| 5 | Component groups. Sixty grouped-model cases agree with flattened reference rules. | 89 | [#12](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/12) |
| 6 | Bounded search proof export. Fifty larger models export checked bounds and reproducible conclusion histories. | 90 | [#13](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/13) |

Phase 1 is estimated at 78 engineer hours. The full program is estimated at 517 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
