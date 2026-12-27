# 01 — Agentic Harness & Context Invariants

Reference sheet from ***Beyond the Prompt*** by **Jay Thorne** ([Amazon](https://www.amazon.com/dp/B0HJZ1BY9P) · [Book Page](https://digbijoylabs.com/books/beyond-the-prompt/)).

## 1. Why Unbounded Agent Loops Fail After Turn 5
| Failure Mode | Root Cause | Deterministic Fix |
| :--- | :--- | :--- |
| **Context Drift** | Tool outputs push system constraints out of effective attention window | Pin invariant policy block outside rolling compaction; summarize tool traces into typed state |
| **Duplicate Side Effects** | Timeout on downstream write triggers LLM retry without idempotency | Mint deterministic `idempotency_key` from business intent at `PLAN` time before `EXECUTE` |
| **Infinite Tool Oscillation** | Agent alternates between two read/write tools without progress | Enforce bounded statechart transitions + `(tool, args_hash)` repetition budget (`max <= 2`) |
| **Uncontained Subprocess Hang** | Child process leaks after timeout | Run with `start_new_session=True` and terminate process group via `os.killpg(..., SIGKILL)` |

## 2. Production Agent Statechart Contract
```text
IDLE -> PLAN (mint intent_id + idempotency_key)
     -> POLICY_GATE (schema + blast-radius + budget check)
     -> EXECUTE (sandboxed tool call with hard wall-clock timeout)
     -> VERIFY (read-after-write invariant check, separate from EXECUTE)
     -> COMMIT | COMPENSATE | ESCALATE_HUMAN
```

## 3. Zero-Trust Tool Sandbox Checklist
- **Network**: Default-deny egress (`unshare --net` or allow-listed proxy); block cloud metadata endpoints (`169.254.169.254`).
- **Filesystem**: Read-only root mount; writable scratch scoped strictly to ephemeral workspace.
- **Credentials**: Short-lived scoped tokens; never inject raw secrets into LLM prompt context.
- **Observability**: Emit structured span per state transition (`intent_id`, `state_from`, `state_to`, `token_budget_remaining`, `latency_ms`).

---
*Part of the [Digbijoy Labs Systems Architecture Library](https://digbijoylabs.com/).*
