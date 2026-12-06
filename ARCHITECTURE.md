# ARCHITECTURE: `cs329z-auto-eval` — Stanford-Powered Skill Tester & Auto-Improver

## 1. Executive Context (Plain English)
You already have an old basic checker (`~/.gemini/antigravity-cli/skills/skill-eval-harness/run-eval.sh` from Sep 2) that only checks if words appear in text. It has **no** consistency testing, **no** real file/state checks, and **no** auto-improve loop.

**What we are building:** A brand-new, runnable tool + skill (`cs329z-auto-eval`) powered by **all 16 Stanford CS329Z lectures**:
1. **Free Local Checks First (Zero AI Cost):** Validates `SKILL.md` frontmatter, reference links, prompt bloat, safety/injection hygiene (L14), and 4x deterministic script checks (L11).
2. **Capped AI Test Loop (`pass^k` — L04, L10, L12):** Runs a skill `k=3` times in an isolated temp workspace, grades the **real final files/outputs** (not AI self-reports), and only passes if **all 3** succeed (`pass^3`).
3. **Auto-Improve Loop with Git Undo (L09 GEPA / AutoResearch):** When tests fail, proposes a targeted fix to `SKILL.md`, commits it, re-runs evals, and **keeps if score improves or `git revert`s if worse** — with a strict max-iterations & credit cap so it never burns your budget or 7.6GB RAM.

### Anti-Goals (What We Are NOT Building)
- **No infinite/unbounded AI loops:** Hard stop at `maxIterations: 3` and explicit `GO` before AI test runs.
- **No heavy Docker-per-test requirement:** Uses lightweight isolated temp dirs / Git worktrees by default so it runs fast on a 7.6GB ThinkPad X280.
- **No silent edits to other skills:** Every improvement is committed on a branch/stash or reverted cleanly.

---

## 2. MADR Decision Graph & Trade-offs

```mermaid
flowchart TD
    A[Target Skill] --> B[Stage 1: Free Local Gate]
    B -->|Fail| F1[Report Exact Fix List]
    B -->|Pass| C{User Confirms AI Eval?}
    C -->|No / Local-Only| D[Done: Local Report]
    C -->|GO| E[Stage 2: Isolated Temp-Dir Eval x3]
    E -->|pass^3 == true| G[Ship Ready!]
    E -->|pass^3 == false| H[Stage 3: Propose Fix -> Git Commit -> Re-Eval]
    H -->|Improved & <= Max Rounds| E
    H -->|Worse| I[Git Revert -> Keep Best Version]
```

| Decision | Choice | Why (CS329Z Grounding) |
|---|---|---|
| **Placement** | New skill `cs329z-auto-eval` (Bun + TS scripts) | Leaves old `skill-eval-harness` untouched; clean `SKILL.md` + `scripts/` + `evals/`. |
| **Consistency Metric** | `pass^3` (all 3 runs pass) + 4x determinism for scripts | L04/L11/L12: single-run `pass@1` hides flaky agents; deterministic scripts must pass 4/4. |
| **Grading** | Final-state assertions (files exist, regex/JSON/exit code) | L12 (`tau-bench`): grade real state, never trust AI "I did it" text. |
| **Safety & Cost** | Hard `BudgetCap` + isolated temp dir + `git revert` | L09/L14 + 7.6GB RAM cap: prevents runaway loops and workspace pollution. |

---

## 3. Strict TypeScript Data Contracts

```typescript
export type CheckTag = 'LOCAL_STATIC' | 'DETERMINISTIC_4X' | 'AGENT_PASS_K';

export interface BudgetCap {
  maxIterations: number;      // Hard cap: 3
  runsPerCase: number;        // Default: 3 (pass^3)
  maxWallSeconds: number;     // Hard timeout per run (e.g. 60s)
  requireConfirmForAI: boolean; // Default: true
}

export interface EvalTask {
  id: string;
  instruction: string;
  untrustedInput?: string;    // L14: tests prompt-injection resistance
  expectedFiles: string[];    // L12: final-state files that must exist
  verifyCmd: string;          // Exit 0 required
  deterministicOnly?: boolean;
}

export interface EvalRunResult {
  taskId: string;
  runIndex: number;
  exitCode: number;
  passed: boolean;
  missingFiles: string[];
  durationMs: number;
  failureTrace?: string;      // Fed into L09 GEPA mutation step
}

export interface ConsistencyVerdict {
  taskId: string;
  tag: CheckTag;
  runsAttempted: number;
  runsPassed: number;
  passAllK: boolean;          // true only if runsPassed === runsAttempted
}

export interface OptimizationRound {
  round: number;
  commitHash: string;
  scoreBefore: number;
  scoreAfter: number;
  action: 'KEPT' | 'REVERTED' | 'HALTED_CAP';
}
```

---

## 4. TDD Test Matrix

| Test Type | Test Case | Expected Behavior |
|---|---|---|
| **Unit (Local Gate)** | Skill with broken `references/` link or missing YAML frontmatter | Exits `1` with exact missing path; zero AI calls made. |
| **Unit (4x Gate)** | Deterministic script that passes 3/4 times and fails 1/4 | `passAllK === false`; rejected by 4x determinism gate. |
| **Integration (Final State)** | Agent claims "done" in text, but `expectedFiles` is missing | `passed === false`; `missingFiles` lists the missing file. |
| **Integration (Git Undo)** | Optimization round lowers `scoreAfter < scoreBefore` | `action === 'REVERTED'`; working tree restored to prior commit. |
| **Security / Budget Gate** | `round > maxIterations` or `requireConfirmForAI` without GO | `action === 'HALTED_CAP'`; zero further AI CLI calls executed. |
