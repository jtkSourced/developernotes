# Engineering library

Reference and working experiments on low-level software and architecture, with a bias towards financial systems.

## Layout

| Folder | Holds |
|---|---|
| `labs/` | Runnable projects that test ideas |
| `notes/` | One topic per file, written from `TEMPLATE.md` |
| `references/` | Books, specifications and articles, by topic |
| `decisions/` | One page per design choice: options, trade-offs, what would change my mind |

## Rules

1. A claim needs evidence: a test, a benchmark or a primary source.
2. Record the machine, JDK and settings with every number.
3. Write what surprised you, not what the documentation already says.
4. Mark anything unverified as unverified.

## Backlog

| Area | Topics | Lab |
|---|---|---|
| Concurrency | Java Memory Model, locks, lock-free structures, false sharing | 01 |
| Performance | GC, allocation, CPU caches, tail latency, coordinated omission | 01 |
| Data | Isolation levels, write-ahead log, indexes | 02 |
| Distributed systems | Idempotency, outbox, ordering, unknown outcomes | 02 |
| Finance | Double entry, order matching, settlement, reconciliation | 01, 02 |

## Index

Add a line here for each finished note or decision.

- [Finance: algorithms and patterns by use case](notes/finance-algorithms-and-patterns.md) (survey, untested)
