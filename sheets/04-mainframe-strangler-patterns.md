# 04 — Mainframe Strangler-Fig & Shadow-Ledger Parity

Reference sheet from ***The Iron–Silicon Bridge*** by **Jay Thorne** ([Amazon](https://www.amazon.com/dp/B0HRP64YPB) · [Book Page](https://digbijoylabs.com/books/the-iron-silicon-bridge/)).

## 1. Why "Big-Bang" Mainframe Rewrites Fail
- **Hidden Business Logic**: Decades of edge cases live inside COBOL `COMP-3` packed-decimal rounding, CICS `SYNCPOINT` boundaries, and JCL batch sort orders.
- **Zero-Downtime Constraint**: Core banking, insurance, and airline ledgers cannot freeze for a weekend cutover.

## 2. The Strangler-Fig & Shadow-Ledger Parity Pattern
```text
Client Traffic -> Routing Facade
                    |-- [Primary]  Mainframe CICS / Db2 (System of Record)
                    +-- [Shadow]   Cloud Microservice (Async Mirror)
                                        |
                                        v
                               Parity Comparator (0.00% Drift Gate)
                               -> Promote Cloud to System of Record -> Retire CICS Path
```

## 3. Non-Negotiable Modernization Invariants
| Invariant | Mainframe Reality | Cloud Target Requirement |
| :--- | :--- | :--- |
| **Numeric Precision** | `PIC S9(13)V99 COMP-3` exact decimal arithmetic | Fixed-point decimal types (`Decimal` / integer minor units); **never** IEEE-754 `float` |
| **Character Encoding** | EBCDIC sort order (`0-9` after `A-Z`) | Explicit collation contracts during dual-run parity diffing |
| **Transactional Atomicity** | CICS + Db2 two-phase commit (`SYNCPOINT`) | Outbox pattern + idempotent Saga compensation |
| **Batch Window Cutover** | Nightly JCL / VSAM / GDG pipelines | Event-driven CDC (Change Data Capture) with replayable watermarks |

---
*Part of the [Digbijoy Labs Systems Architecture Library](https://digbijoylabs.com/).*
