# Equipment Fault Isolation Planner

Phase 1 of [the program](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| See the remaining possible faults | List every inclusion-minimal diagnosis | The worked case has B and A with C |
| Choose a useful next check | Rank the worst number left after either outcome | Testing A splits the worked list into one and one |
| Explain a contradiction | Link a conflict to the healthy evidence that emptied it | A one-fault conflict naming healthy B shows its source ID |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and computed runs. A reopened result keeps the input revision and exact output.

Phase 1 uses a fictional component model with at most 18 fault IDs, 40 observed conflicts and 24 candidate checks. Outcomes are defined in the model.

### Core method

1. Each observed conflict is a nonempty set in which at least one fault must be present. Remove known healthy IDs from all conflicts. An empty conflict means the observations disagree with the known healthy list. Remove duplicate conflicts and supersets to shrink the search.
2. Search minimal hitting sets by branching on fault IDs in the smallest uncovered conflict. Skip a branch when a solution is already its subset. When a complete set covers all conflicts, verify minimality by removing one member at a time and remove any older supersets it dominates. Sort results by size and stable fault IDs.
3. A candidate check has a set of IDs and returns a positive fixture outcome when a diagnosis intersects that set. Partition current diagnoses by outcome. Rank by smallest worst remaining group, then check cost and ID. Verify a diagnosis through conflict coverage and a private conflict witness for each member. Recompute the diagnosis family after each entered outcome. A positive outcome adds a conflict. A negative outcome marks the tested IDs healthy.

### Data contracts

- Model has fault IDs, observed conflict sets, known healthy IDs and named candidate checks with whole-minute costs.
- Diagnosis has sorted fault IDs and coverage evidence. CheckScore has group sizes, worst remaining size and stable tie rank.

### Local workflow and failure boundaries

Load the fictional fault sets, enter the fixture outcome for A, then reopen the saved diagnosis and its evidence. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. Conflicts {A,B} and {B,C} yield exactly {B} and {A,C}. Declaring B healthy leaves {A,C}.
2. With both diagnoses active, a test of A separates them into groups of one and one. A test of {A,B} gives two and zero.
3. If B is healthy and a one-fault conflict lists B, the result reports inconsistent observations with the source conflict key.

Match every minimal diagnosis and best next check on 250 exhaustive reference cases. The worked case gives exactly {B} and {A,C}.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/equipment-fault-isolation-planner/issues/1) lists the finish line. Estimated effort is 78 engineer hours.

1. Match every minimal diagnosis and best next check on 250 exhaustive reference cases. The worked case gives exactly {B} and {A,C}.
2. Check every reported diagnosis against all observations and prove each member is needed. A known-healthy contradiction names its conflict ID.
3. In offline Chrome, load the example, select the recommended check, record an outcome, and reopen and export the remaining diagnosis with its explanation.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 FI-01 Define the component and conflict input | The current scaffold | 13 |
| 2 | #3 FI-02 Find minimal hitting sets | #2 FI-01 | 13 |
| 3 | #4 FI-03 Rank the next check | #3 FI-02 | 13 |
| 4 | #5 FI-04 Compare with exhaustive subsets | #2 FI-01 | 13 |
| 5 | #6 FI-05 Build the observation and diagnosis view | #4 FI-03 | 13 |
| 6 | #7 FI-06 Connect offline review and replay | #5 FI-04, #6 FI-05 | 13 |

Freeze the input format in FI-01. The engine follows FI-02 and FI-03. The reference work in FI-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
