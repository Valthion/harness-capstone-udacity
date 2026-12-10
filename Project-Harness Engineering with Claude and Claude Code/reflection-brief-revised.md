# Reflection Brief — Harness Engineering Capstone

**Name:** Valen Pranaya
**Date:** 2026-12-09

**Environment**

- Model(s): `claude-haiku-4-5-20251001` (System 1 `summary.md`); Anthropic `messages.count_tokens` used for System 2 token counting (`budget.json` → `token_counter_methodology`)
- OS / Python: Udacity workspace, Linux 6.6.97 x86_64 / Python 3.13.0, pytest 8.4.2
- Approx. API spend: System 1 ≈ \$0.17 — successful run `20261209_194255` = \$0.1437 plus the two broken runs `20261209_144316` (\$0.0130) and `20261209_184437` (\$0.0128), all from `summary.md`; System 2 run `20261209-200757` compression calls ≈ 23.8K input / 0.9K output tokens (`budget.json` → `compression_api`) plus 8 eval questions at ~17K input tokens each (`eval.jsonl`, `eval_control.jsonl`); System 4 replayed a recorded response (`--recorded-response`), so no live API cost

**Test evidence:** System 1 — 30 passed (`03-dynamic-decomposition/solution`); System 2 — 30 passed (`04-assemble-and-locate/solution`); System 3 — 35 passed; System 4 — 33 passed (`04-fork-scratchpad/solution`).

---

## Part 1 — Per-system

### System 1 — Agentic loop

1. **Loop control.** Quote the `stop_reason` sequence from one trace. Name the file and function that decides continue-vs-stop, and how.
   → In run `20261209_194255`, `claim_02_stolen_bike` took 5 turns (`summary.md`), so its trace `traces/claim_02_stolen_bike.jsonl` reads `tool_use` → `tool_use` → `tool_use` → `tool_use` → `end_turn` — the loop contract allows no other shape, since any non-final turn that isn't `tool_use` raises. `claim_01_kitchen_fire` is the shortest: 2 turns, `tool_use` → `end_turn`, escalated. The decision lives in `claims_intake/loop.py`, function `run()`: it is a `while True` loop that, after every `client.messages.create(...)`, writes a trace line and then branches only on `response.stop_reason`. `"end_turn"` appends the assistant message and returns a `FinalState`; `"tool_use"` executes every `tool_use` block through `tool_executor`, appends the `tool_result` list as a user message and `continue`s; any other value raises `UnexpectedStopReason`. The only other exit is `budget.check()` raising `BudgetExceeded`, so stopping is never decided by reading the model's text.

2. **Anti-pattern.** Name one anti-pattern `test_antipatterns.py` checks for. What would break in your run if the loop used it?
   → `test_no_integer_literal_iteration_cap_in_loop` flags `for _ in range(<int>)` or `while turn < <int>` in `loop.py` (its failure message says "use a Budget instead"). If my loop capped at, say, 3 turns, a claim that needs `lookup_policy` → `record_claim_fact` → `classify_claim` → `assess_severity` → `route_to_adjuster` would be cut off before the terminal tool and silently reported as `incomplete` — exactly the outcome column I saw in my broken run `20261209_184437`, where all 8 claims were `incomplete`. In my working run `20261209_194255`, three claims needed 5 turns (`claim_02`, `claim_04`, `claim_06`), so any literal cap below 5 would have truncated them. A sibling check, `test_no_string_membership_against_text_in_loop`, rejects `"done" in text`-style control flow, which would let the model's wording rather than `stop_reason` end the loop.

3. **Tool design.** Pick two tools with overlapping inputs. How do the descriptions prevent misrouting? What did a structured tool error let the agent do that a generic string would not?
   → `route_to_adjuster` and `escalate_to_human` are both terminal tools that take a claim summary, so the model could pick either. Their descriptions separate them by precondition: routing requires a committed `classify_claim` + `assess_severity` (the handler errors if `session.classification`/`session.severity` are unset), while escalation requires a `structured_summary` with `root_cause`, `candidate_claim_types`, `recommended_action` and `confidence` — i.e. the low-confidence path. My run shows the split working: `claim_06_low_confidence_escalation` asked 1 clarification, still had three candidate types (`property_damage,liability,auto`) and was escalated rather than routed, while `claim_02_stolen_bike` committed `theft`/`low` and was routed (`summary.md`, run `20261209_194255`). Errors use the Graceful Tool Failure shape `{"is_error": true, "error_category": "transient"|"permanent", "is_retryable": bool, "message": ...}` (`tools.py`), so when a call fails — e.g. a missing escalation field is named in `message` — the model can retry with the missing field instead of guessing, and `is_retryable: false` tells it not to loop on a permanent error. A bare string like `"error"` gives it neither the category nor the field to fix.

4. **Your numbers.** Quote the turn count and cost for one claim. How does it differ from the README sample, and why?
   → In `runs/20261209_194255/summary.md`, `claim_04_neighbor_injury` took **5 turns** and **\$0.0223** (17,719 input / 926 output tokens), routed as `liability`/`high`; the full run cost **\$0.1437** for 8 claims. The Exercise 3 README describes the expected outcome as 6 claims routed directly, 1 routed after a clarification, and 1 escalated (the storm-damage fixture) — 7 routed / 1 escalated. My run produced **4 routed / 4 escalated**: `claim_01_kitchen_fire` (2 turns), `claim_03_water_damage` (3), `claim_06_low_confidence_escalation` (5, 1 clarification) and `claim_08_minor_porch_damage` (3) all escalated, and the only clarification asked (`claim_06`) led to escalation rather than a route. This is because the model owns the decision: with `claude-haiku-4-5-20251001`, ambiguity in the facts pushed it toward `escalate_to_human` instead of committing a `classify_claim` + `assess_severity`, and tool ordering varies run to run. Cost tracks turns because the whole history and all seven tool schemas are re-sent each turn — input grows from 6,272 tokens for a 2-turn claim (`claim_01`) to 19,754 for a 5-turn one (`claim_06`). For contrast, my broken runs (`20261209_144316`, `20261209_184437`) show 1 turn and ~\$0.0016 per claim with only 55–108 input tokens, because no tools were sent (see Q19).

### System 2 — Context strategy

5. **The reduction.** From `budget.json`: baseline tokens, assembled tokens, reduction %. Which section dominates the assembled context, and why keep it verbatim?
   → Run `20261209-200757/budget.json`: baseline **38,708** tokens → assembled **16,910**, a **56.31%** reduction (above the ≥50% target). The `active` section dominates at 15,789 tokens (~93% of the assembled context), versus 204 for `case_facts` and 440/495 for the two resolved summaries. It is kept byte-exact because it is the live, unresolved payment-method issue: the customer's exact wording, the latest tool output (`AVS_MISMATCH`, card `7782`) and turn ordering are what the next reply must act on, and summarizing it risks dropping the very detail the agent is working on.

6. **Summarize vs preserve.** State the rule for what gets summarized vs kept byte-exact, citing your per-section token numbers.
   → Rule: resolved threads get summarized; the active thread and the hard facts are preserved exactly. In run `20261209-200757` the resolved refund thread went from 12,334 input tokens to a 427-token summary (`compression_api.refund`) → 440 in context, and subscription from 11,475 → 482 → 495 — roughly 4% of their original size. The active thread stayed at 15,789 tokens verbatim, and exact values (amounts, IDs, status tokens) are pulled out into the 204-token `case_facts` block so they survive even when their source thread is compressed. The compressor enforces this in code: `test_summarize_segment_refuses_to_compress_the_active_segment` checks it refuses to compress the active segment, and the re-run after this run shows 30 passed (`system2_retail.txt`).

7. **Facts block.** Compare `eval.jsonl` to `eval_control.jsonl`. Which question regressed, and what does that prove?
   → **Q6** regressed. With the facts block, `eval.jsonl` passed 6/6, and Q6 answered from "the case facts provided at the beginning of the context" with the exact token `in_progress`. In `eval_control.jsonl` — the same context with the 204-token `case_facts` section stripped — Q1 held (\$22.14) but Q6 failed: the model reported no structured status token visible in the transcript (`1/2 control questions regressed`). This was reproducible: my earlier run `20261209-183340` regressed on the same question. That proves the exact token `in_progress` existed only in the structured facts block — it was not recoverable from the verbatim active conversation — so a tiny, structured block buys correctness that raw context does not.

### System 3 — Claude Code config

8. **Path-scoped rules.** Quote the glob frontmatter from one rule file. Why is it better than a directory-level CLAUDE.md for cross-cutting conventions?
   → `.claude/rules/react.md`:
   ```yaml
   paths:
     - "src/components/**/*"
     - "src/pages/**/*"
   ```
   The rule loads only when a matching file is touched, and one rule can span two sibling directories (`components/` and `pages/`) — a directory-level `CLAUDE.md` would need a copy in each directory and would drift. It also keeps unrelated sessions lean: editing `src/api/` loads `rules/api.md`, not React conventions. Convention-wide guidance that must always apply stays in `CLAUDE.md`/`.claude/standards/`.

9. **Forked skill.** Quote the `context: fork` and `allowed-tools` lines. What does running forked + read-only buy you? What breaks without it?
   → `.claude/skills/deploy-check/SKILL.md`:
   ```yaml
   context: fork
   allowed-tools:
     - Read
     - Grep
     - Glob
     - Bash(git status:*)
     - Bash(git diff:*)
     - Bash(git log:*)
     - Bash(git rev-parse:*)
     - Bash(git ls-files:*)
     - Bash(gh pr view:*)
     - Bash(gh pr checks:*)
   ```
   The fork keeps verbose file enumeration and `git status`/diff output in a sub-agent and returns only a single pass/fail summary to the main session. The allowlist makes it read-only by construction — no `Write`, `Edit`, `git push` or deploy commands — so a pre-deploy check cannot change what it is checking. Without the fork, the main context fills with throwaway output; without the allowlist, a "check" could modify or ship code.

   **The same isolation in the System 4 orchestrator.** I traced one change through `shift_monitor/fork.py` and `test_two_forks_produce_independent_scratchpads`:
   - **What the fork starts from:** `fork_for_hypothesis(base, "H1", forks_root)` creates `forks/H1/` and `shutil.copyfile`s the main `hot_state.json` into it, so the fork gets its own snapshot of the shift state, not a reference to the main file.
   - **Where its changes go:** the H1 investigation appends its finding ("H1 conclusion A") to `forks/H1/scratchpad.jsonl`, inside its own folder; a second fork H2 writes to `forks/H2/scratchpad.jsonl`.
   - **Where that change shows up in the main shift afterward:** nowhere. The main `hot_state.json` is byte-identical after both forks (`base.read_bytes() == base_bytes_before`), and neither fork's conclusions appear in the other's scratchpad.
   - **How a finding reaches main:** only through an explicit `merge_findings()` call, which appends fork entries after the existing main scratchpad entries without rewriting them (`test_merge_findings_appends_without_rewriting_existing`). It never writes `hot_state.json`; only `run_shift()` updates hot state, via `write_atomic()`.

   Evidence (`fork_trace.txt`): all 4 tests in `test_us04_fork_scratchpad.py` passed (4 passed, 29 deselected), and my workspace `data/hot_state.json` stayed 965 bytes with SHA-256 prefix `110086f286fa379d` before and after, with `data/shift_scratchpad.jsonl` still holding its single `shift-C` entry. The tests run in pytest's `tmp_path`, so isolation is proven by the byte-equality assertions inside them; the unchanged workspace files show the real shift state was not touched either. Both forks follow one rule: start from a copy, explore in your own space, and change the main state only through an explicit return path — the deploy-check's summary, or the orchestrator's merge into the main scratchpad.

10. **Scope.** From the validator output: project-level vs user-level scope. Give one example of each from this config.
    → `python -m ecommerce_team_config .` returned `OK` (saved in `output.txt`) only once run against the complete config; my first run in `01-compose-modular-claude-code-configuration/solution` returned `FAIL (2 problems)` because `.claude/commands/review.md` and `.claude/skills/deploy-check/SKILL.md` were missing. Project-level scope is everything under the repo's `.claude/` and `CLAUDE.md`, committed and shared — e.g. `/review` (`.claude/commands/review.md`) and the path-scoped `rules/react.md`. User-level scope lives in `~/.claude/` and applies only to one developer across all repos — e.g. a personal `~/.claude/CLAUDE.md` with editor or verbosity preferences, which should never carry team conventions because teammates would not get it.

### System 4 — Orchestration

11. **Push work down.** Defects the SQL query returned vs warm-tier total. Name the indexed query. Why does the model never see the full history?
    → The run returned **17** defects (`shift C: 17 new defects`, `shift_output.txt`) out of **40** rows in the warm tier (`warm.sqlite` → `defects rows: 40`). The query is `WarmStore.defects_since()` in `warm.py`: `SELECT * FROM defects WHERE ts > ? ORDER BY ts DESC LIMIT ?`, served by `idx_defects_ts` (with `idx_defects_shift_ts` on `(shift, ts)`). Filtering happens in SQL, not in Python or the prompt, so the model only receives the 17 relevant rows plus the small hot state — the history grows every shift, but the prompt does not.

12. **Crash recovery.** The resume-vs-fresh decision and its staleness threshold (`recovery.py`). Why is a fresh start with an injected summary sometimes more reliable than resuming?
    → `recovery.decide()` returns `"fresh"` if the manifest has no steps or is complete, `"resume"` if the last step is within `STALE_RESUME_THRESHOLD_MINUTES = 30`, and `"fresh"` otherwise. The docstring ties 30 minutes to ~1/16 of an 8-hour shift: inside that window you are still on the same shift's working set. Past it, a resumed conversation carries stale tool results and half-finished reasoning that the model may treat as current; a fresh run re-queries the warm tier for current data and injects only the manifest's confirmed findings as a summary, so nothing outdated is presented as live.

13. **Small state.** Byte size of your `hot_state.json`. Why does the budget matter for a system run once per shift, indefinitely?
    → `data/hot_state.json` is **965 bytes** — 18.8% of `HOT_STATE_BYTE_BUDGET = 5_120` in `state.py`. It holds 17 `recent_defect_hashes` (capped at `MAX_RECENT_HASHES = 20`), one shift summary, 3 active alerts and 3 threshold statuses (`defect_rate_per_shift: ALARM`, `lot_defect_concentration: ALARM`). Because it is injected into every shift's prompt forever, any unbounded growth would compound into cost and context dilution; `write_atomic()` raises `ValueError` past the budget instead of silently growing, and history beyond it lives in SQLite where it is queried, not carried.

---

## Part 2 — Synthesis

14. **Three layers.** Point to a file/artifact for each layer and justify.
    → Model: `claude-haiku-4-5-20251001` (S1 `summary.md`) and the answers in S2 `eval.jsonl` — the reasoning that classifies a claim or answers "what's the payment status?", with no control over what it sees.
    → Harness: S1 `claims_intake/loop.py` + `tools.py` and S3 `.claude/` — the loop that decides continue/stop on `stop_reason`, the tool schemas and Graceful-Failure errors, and the rules/allowlists that bound what Claude Code may do in this repo.
    → Orchestration: S4 `shift_monitor` — `recovery.decide()` choosing resume vs fresh across invocations, `warm.py` feeding 17 of 40 defects, `hot_state.json` (965 B) and `shift_scratchpad.jsonl` carrying state between shifts. It coordinates many model invocations over time rather than one conversation.

15. **Deterministic vs prompt.** Cite one behavior guaranteed in code (terminal tool, read-only allowlist, atomic write, byte budget) and one guided by prompt. When is each right?
    → Code-guaranteed: S4 `HotState.write_atomic()` writes to a temp file, `fsync`s and `os.replace`s, and refuses anything over 5,120 bytes — my 965-byte state cannot be half-written or oversized regardless of what the model produced. Likewise S3's `allowed-tools` makes `/deploy-check` read-only no matter what the prompt says. Prompt-guided: S3 `/review`'s "interview pattern" — *ask clarifying questions when intent is ambiguous* (e.g. a new dependency or a changed API shape). Use code when a violation is unsafe, irreversible or must hold every time (state corruption, writes during a check); use prompts for judgment calls where the right action depends on context and a wrong choice is cheap to correct.

16. **Context, two faces.** Compare context management in System 2 (intra-session) and System 4 (cross-session) with cited numbers from both. Same principle, different mechanism — how?
    → Both keep the prompt small by keeping exact what matters now and reducing everything else. System 2 does it within one long conversation: 38,708 → 16,910 tokens (56.31%, run `20261209-200757`) by summarizing resolved threads to 440 and 495 tokens, keeping the 15,789-token active thread verbatim, and pinning exact values in a 204-token `case_facts` block. System 4 does it across sessions: no conversation is carried over at all; each shift starts from a 965-byte `hot_state.json` plus an indexed SQL query returning 17 of 40 defects. Same principle — a small, structured, exact core plus selective retrieval — but S2 compresses history *inside* the window, whereas S4 never puts history in the window and retrieves it from storage on demand.

17. **Reliability you can't see in one run.** Name one behavior a test guarantees that a single successful run would not reveal. Why does it matter before shipping?
    → S1's `test_double_terminal_is_graceful_error` guarantees that calling a second terminal tool (e.g. `escalate_to_human` after `route_to_adjuster`) returns a Graceful-Failure error rather than writing a second record. A clean run where each claim ends with exactly one terminal call would never exercise this path. In production, one duplicate would put the same claim in an adjuster queue *and* the human escalation file — double handling of a real customer. My own runs show why single runs mislead: `20261209_184437` exited without crashing and produced a tidy `summary.md`, yet every claim was `incomplete`; only the failing `test_tools.py` results exposed that the tools weren't implemented.

18. **Blast radius.** Pick one system. What's the blast radius if it misbehaves, and what's the kill switch? Ground it in that system's tools, enforcement points, and state.
    → System 1. Its write surface is limited to two terminal tools: `route_to_adjuster` appends to `runs/<run>/queues/<queue>.jsonl` and `escalate_to_human` appends to `runs/<run>/escalations.jsonl`, so the worst case is a misrouted or duplicated claim in a queue — no payments are issued and no external system is changed. Enforcement points bound it: queue names must be in `CLAIM_TYPES` (enum), routing requires committed classification + severity, the double-terminal guard allows one outcome per claim, and handler exceptions become errors instead of crashing the loop. The kill switches are the `Budget` (token + wall-clock), which raises `BudgetExceeded` at the top of every turn, and `UnexpectedStopReason`, which halts on any unknown stop reason; operationally, removing a queue file un-routes everything from that run.

---

## Part 3 — Honest assessment

19. **What broke.** One thing that failed first try in your environment, and how you fixed it. (If nothing, what you checked to be sure.)
    → My first two System 1 runs (`20261209_144316`, `20261209_184437`) completed with exit 0, but all 8 claims were `incomplete` after 1 turn, and the trace was a single line: `{"turn": 1, "stop_reason": "end_turn", "tool_calls": [], "input_tokens": 103, ...}`. Input tokens of 55–108 were far too small for a system prompt plus seven tool schemas — so no tools were being sent. The cause: I ran `exercises/01-loop/solution`, where `tools.py` still has `TOOL_SCHEMAS: list = []` and TODO handlers (they're completed in later exercises); the same folder's test log showed 15 failures in `test_antipatterns.py`/`test_tools.py`. I fixed it by running from the final exercise folder `03-dynamic-decomposition/solution`: tests went to 30 passed (`system1_claims.txt`) and run `20261209_194255` routed 4 and escalated 4 claims in 2–5 turns, with input tokens rising to 6,272–19,754 per claim once the tools were actually sent. The same pattern hit System 2: tests in `01-prune-tool-output` showed 28 passed, 2 skipped because no run artifacts existed; running `retail_context.run` in `04-assemble-and-locate` (run `20261209-200757`) and re-testing gave 30 passed. Along the way I also fixed `ModuleNotFoundError: No module named 'claims_intake'` (I was inside the package folder), `ANTHROPIC_API_KEY is not set` (I had only exported `ANTHROPIC_BASE_URL`), and a validator `FAIL (2 problems)` for missing `review.md`/`SKILL.md` in an early exercise of System 3.

20. **What you'd change.** One architectural decision you'd make differently, grounded in what you observed.
    → I'd make System 1 fail fast on an empty or invalid tool set. With `TOOL_SCHEMAS = []`, the loop behaved correctly by its own contract — `end_turn` on turn 1 — and the runner reported `incomplete` and exited 0, so a misconfigured harness looked like a successful run with cheap claims (\$0.0128 total). A startup check that refuses to run when `tools` is empty or doesn't contain at least one terminal tool, plus a non-zero exit when every claim ends `incomplete`, would have caught it before spending a run. It's the same lesson as S4's byte budget: an invariant that matters should be enforced in code and should fail loudly, not be inferred from output.
