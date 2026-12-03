# 03 · Payment Rail Physics

**Companion Monograph:** *The Physics of Payments* (*The Anatomy of a Payment*) by Jay Thorne  
- Books Hub: https://digbijoylabs.com/books/  
- Amazon Edition (`B0HSFWVZ99`): https://www.amazon.com/dp/B0HSFWVZ99  
- Companion Repo: https://github.com/digbijoylabs/anatomy-of-a-payment  
- Interactive Workbench: https://digbijoylabs.github.io/systems-architecture-cheat-sheets/

---

## Core Payment Rail Invariants

1. **Authorization != Clearing != Settlement**
   - Card authorization (`ISO 8583 0100/0110`) reserves funds in milliseconds; clearing batches presentments; settlement moves central-bank / nostro balances at `T+1` or `T+2`.
   - Instant rails (UPI, Pix, SEPA Instant, FedNow) collapse auth and irrevocable clearing into seconds, shifting fraud checks pre-commit.

2. **Double-Entry Ledger Conservation**
   - Every monetary movement must preserve `SUM(debits) == SUM(credits)` per currency and minor-unit integer precision (zero IEEE-754 floats).
   - Model holds, captures, reversals (`0400/0420`), and chargebacks as append-only journal entries rather than in-place balance overwrites.

3. **IC++ Acquiring Fee Waterfall**
   - Decompose MDR into **Issuer Interchange** + **Card Network Assessments** + **Acquirer Markup** rather than opaque blended flat rates.
   - Track FX spread, cross-border basis points, and scheme downgrade penalties (missing AVS / L2 / L3 data).

4. **Wholesale RTGS Liquidity & Netting**
   - High-value RTGS rails trade intraday liquidity buffers for zero credit risk; deferred net settlement (DNS) compresses liquidity needs via bilateral/multilateral offsets.
