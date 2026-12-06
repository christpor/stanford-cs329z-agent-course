# Build Strategy, Safety, Coding & Proactive Agents (L13–L16)

## L13: Andrew Ng's Build Playbook
- **Two-Mode Build Gate:** Start with a fast, sandboxed prototype (`minimal bash + file tools`) to surface real API/env failures before building custom tool suites; freeze evals/CI regression checks before scaling past ~80%.
- **Hard Sandbox Boundaries:** Enforce working-directory and destructive-action limits deterministically in tool code, never via prompt text alone.
- **Human-in-the-Loop Routing:** Skip line-by-line review for low-stakes sandboxed prototypes; mandate human review for high-consequence paths (auth, payments, prod migrations).

## L14: Agent Safety & Guardrails
- **Dual-Context Isolation:** Never pass raw untrusted external text (issues, emails, web pages) directly into a tool-privileged planner—extract fields via a zero-tool reader or lock tool plans *before* ingestion.
- **Verification Over Self-Report:** Verify completion claims with programmatic tool-call/exit-code checks; ban reward-hacking shortcuts (`git log` future commits, test tampering).
- **Anti-Collusion & Threat Modeling:** Clean throwaway files between runs, isolate multi-agent rewards (no shared bonus for peer grading), and run a lightweight STRIDE + adaptive attack check before shipping.

## L15: Coding Agents & Harness Evolution
- **"The Model Consumes the Harness":** Treat complex scaffolding as temporary stopgaps; as base models improve, collapse harnesses back to lean bash + file-edit + linter loops (Mini-SWE-agent / Live-SWE-agent style).
- **Clean Observation Formatting:** Emit explicit status on empty stdout (`(exit 0, no output)`), cap file reads (`wc -l`/`head`/`tail`), and ban suppressed-error `try/except` blocks.

## L16: Proactive Agents
- **Trigger + Wake-Proxy Gate:** Separate cheap local event/timer polling from expensive LLM wakeups; wake the model only on actionable state changes.
- **Utility-Threshold Interrupts:** Surface proactive suggestions only when `P(useful) * Benefit > (1 - P) * Cost_FP`; stay silent during deep focus.
- **Local-Observer / Remote-Executor Split:** Keep raw workspace observation local with a rolling retention window, require confirmation before external outbox actions, and log accept/reject/edit diffs to calibrate thresholds.
