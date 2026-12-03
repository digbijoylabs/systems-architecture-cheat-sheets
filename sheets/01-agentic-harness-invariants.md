# 01 · Agentic Harness Invariants

**Companion Monograph:** *Beyond the Prompt: The Architecture of Autonomous Systems* by Jay Thorne  
- Book Overview: https://digbijoylabs.com/books/beyond-the-prompt/  
- Amazon Edition (`B0HJZ1BY9P`): https://www.amazon.com/dp/B0HJZ1BY9P  
- Companion Repo: https://github.com/digbijoylabs/beyond-the-prompt  
- Interactive Workbench: https://digbijoylabs.github.io/systems-architecture-cheat-sheets/

---

## Core Architectural Invariants

1. **Bounded Statecharts Over Unbounded Loops**
   - Every agent loop must terminate in a finite state set (`PLAN -> ACT -> VERIFY -> COMPACT | HALT`).
   - Enforce hard ceilings on wall-clock latency, turn count, and per-tool retry budgets.

2. **Context Window Conservation & Compaction**
   - Reserve >= 20% headroom below model context limits to prevent attention-sink degradation.
   - Persist deterministic state summaries (decisions, verified counts, failures) before evicting raw tool outputs.

3. **Capability Isolation & Blast-Radius Caps**
   - Separate untrusted perception channels (web/DOM/API payloads) from privileged execution tools.
   - Gate irreversible side effects (writes, payments, auth mutations) behind explicit verification invariants.

4. **Idempotency & Replayable Traces**
   - Key external tool invocations by `(run_id, step_index, action_hash)` so retries never duplicate mutations.
   - Log every state transition with inputs, post-action DOM/API verification, and failure reason codes.
