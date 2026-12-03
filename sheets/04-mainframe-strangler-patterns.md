# 04 · Mainframe Strangler Patterns

**Companion Monograph:** *The Iron–Silicon Bridge* by Jay Thorne  
- Book Overview: https://digbijoylabs.com/books/the-iron-silicon-bridge/  
- Amazon Edition (`B0HRP64YPB`): https://www.amazon.com/dp/B0HRP64YPB  
- Companion Repo: https://github.com/digbijoylabs/iron-silicon-bridge  
- Interactive Workbench: https://digbijoylabs.github.io/systems-architecture-cheat-sheets/

---

## Core Modernization Invariants

1. **Exact Fixed-Point & `COMP-3` Parity**
   - COBOL `COMP-3` packed decimals store two BCD digits per byte plus a trailing sign nibble (`C` positive, `D` negative, `F` unsigned).
   - Never map `PIC S9(13)V99 COMP-3` to binary floating point; preserve exact base-10 arithmetic and EBCDIC-to-UTF-8 collation order.

2. **Four-Phase Hybrid Read/Write Airlock (4HRA)**
   - **Phase 1 (Shadow Read):** Mirror CICS/Db2 reads to cloud microservices and prove parity via automated Z3 / differential assertions.
   - **Phase 2 (Dual-Write Airlock):** Route writes through an idempotent CDC/MQ outbox with deterministic conflict reconciliation.
   - **Phase 3 (Canary Cutover):** Shift traffic slices with instant circuit-breaker rollback to z/OS.
   - **Phase 4 (Decommission):** Retire batch JCL steps and VSAM datasets after zero-diff soak windows.

3. **Identity & Security Airlocks (OIDC-to-RACF)**
   - Translate short-lived OIDC/JWT workload claims to scoped RACF/Top Secret surrogate identities at the boundary without leaking static mainframe credentials.
