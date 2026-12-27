# 03 — Payment Rail Physics & Settlement Finality

Reference sheet from ***The Physics of Payments*** by **Jay Thorne** ([Amazon](https://www.amazon.com/dp/B0HSFWVZ99) · [Interactive Workbench](https://digbijoylabs.github.io/anatomy-of-a-payment/) · [Book Page](https://digbijoylabs.com/books/the-physics-of-payments/)).

## 1. The Three Laws of Payment Physics
1. **Messaging Speed != Settlement Finality**: A 400ms card authorization reserves credit; actual central-bank or correspondent settlement clears hours or days later.
2. **Sovereign Currencies Never Cross Borders**: Cross-border transfers debit/credit pre-funded Nostro/Vostro accounts across domestic ledgers, creating trapped liquidity and Herstatt settlement-window risk.
3. **Every Distributed Ledger Must Be Idempotent Under Ambiguous Timeouts**: When a network hop times out at 900ms, the caller cannot know whether the downstream ledger committed—only deterministic idempotency keys + reconciliation state machines prevent double-charging.

## 2. Rail Comparison Matrix
| Rail | Protocol | Clearing Model | Finality | Primary Failure Mode |
| :--- | :--- | :--- | :--- | :--- |
| **Card Networks** | ISO 8583 | Dual-message (Auth -> Batch Clearing) | T+1 to T+3 | Partial captures, chargebacks, silent 900ms auth timeouts |
| **FedNow / SEPA Inst / UPI / Pix** | ISO 20022 (`pacs.008` / `pacs.002`) | Real-time push | Seconds (Irrevocable) | Prefunded liquidity exhaustion, irreversible fraud, late `pacs.002` |
| **ACH / Direct Debit** | NACHA / SEPA SDD | Deferred net batch | T+1 to T+2 (Reversible) | `R01`/`R02`/`R03` asynchronous returns after optimistic payout |
| **Wholesale RTGS** | ISO 20022 (`pacs.009`) | Gross central-bank settlement | Immediate | Gridlock without Liquidity Saving Mechanisms (LSM) |

## 3. Double-Entry Invariant
Every state transition (`AUTHORIZED`, `IN_TRANSIT`, `SETTLED`, `RETURNED`) must write balanced `SUM(debits) == SUM(credits)` ledger entries—never mutate balances in place.

---
*Part of the [Digbijoy Labs Systems Architecture Library](https://digbijoylabs.com/).*
