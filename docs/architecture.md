# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `equipment_fault_isolation_planner/server.py` | FI-01 | Loopback entry point and static resource allowlist. |
| `equipment_fault_isolation_planner/model.py` | FI-01 | Define the component and conflict input. |
| `equipment_fault_isolation_planner/diagnosis.py` | FI-02 | Find minimal hitting sets. |
| `equipment_fault_isolation_planner/selection.py` | FI-03 | Rank the next check. |
| `equipment_fault_isolation_planner/oracle.py` | FI-04 | Compare with exhaustive subsets. |
| `equipment_fault_isolation_planner/browser.py` | FI-05 | Build the observation and diagnosis view. |
| `equipment_fault_isolation_planner/verification.py` | FI-06 | Connect offline review and replay. |

The input module freezes data shapes used by the engine. The reference code in tests reads those shapes and computes expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
