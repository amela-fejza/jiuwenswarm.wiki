# Pilot-20: MACRO Auto vs Forced Agent / Forced Cluster on SWE-bench Verified

## Summary

We ran a small **A/B/C experiment** to measure whether **MACRO Auto** (route each task to Agent or Cluster) is competitive with **forcing Agent** or **forcing Cluster**, on a 20-instance slice of **SWE-bench Verified**.

**Headline results**

| Arm | Resolve rate | Mean latency | Notes |
|-----|--------------|--------------|-------|
| Forced Agent | **75%** (15/20) | 290.5 s | Baseline |
| Forced Cluster (Team) | **70%** (14/20) | 262.7 s | More timeouts (4) |
| Auto | **75%** (15/20) | 310.0 s | Always chose Agent; MACRO overhead ~**1.5 s** / **~$0.003** total |

On this sample, Auto matched Forced Agent quality, with small classifier cost. The “Auto +19.5 s mean latency” gap is mostly **coding-run variance**, not MACRO (median Auto−Agent ≈ **−1.1 s**).

---

## Definitions (read this if you are new to the setup)

### What is SWE-bench?

[SWE-bench](https://www.swebench.com/) is a benchmark of real GitHub issues from popular Python repos. For each **instance**, the agent gets:

- a **problem statement** (the issue),
- a **codebase** checked out at a known commit,
- and must produce a **patch** that fixes the issue.

**SWE-bench Verified** is a curated subset where humans checked that the issue is solvable and the tests are reliable.

### Instance / arm / resolve

| Term | Meaning |
|------|---------|
| **Instance** | One SWE-bench bug (e.g. `django__django-13449`). |
| **Arm** | One experimental setting we compare: Forced Agent, Forced Cluster, or Auto. |
| **Prediction** | The model’s generated git patch for that instance. |
| **Graded** | We ran the official Docker evaluator on that prediction. |
| **Resolved** | The patch **passes** the instance’s fail-to-pass tests and **does not break** pass-to-pass tests. |
| **Resolve rate** | `resolved / graded` for that arm. |

Evaluation is **not** “does the patch look right?” — it is **run the project’s tests in Docker** via the official `swebench eval` pipeline.

### Product modes (JiuwenSwarm MACRO)

| Mode | What the user / harness requests | What runs |
|------|----------------------------------|-----------|
| **Forced Agent** | `mode=agent` (+ coding profile) | Single-agent coding path (`code.normal`) |
| **Forced Cluster / Team** | `mode=team` (+ coding profile) | Multi-agent / team coding path (`code.team`) |
| **Auto** | `mode=auto` | MACRO **classifies** the task → `agent` or `team`, then the same coding profile is composed |

**MACRO** = top-level router that chooses Agent vs Cluster. In this experiment the classifier strategy was **`llm`**: every Auto query calls a small scheduler model before coding starts.

### Metrics we report

| Metric | Definition |
|--------|------------|
| **Resolve rate** | Share of graded instances marked `resolved: true` by SWE-bench Docker eval. |
| **E2E latency** | Wall time from sending the task to the Gateway until the run finishes (includes MACRO wait on Auto). |
| **Classifier latency** | Time from send until Gateway emits `macro.routing` (Auto only). |
| **Classifier cost** | Token cost of the MACRO scheduler call only. |
| **Coding cost** | Token cost of the main coding run. |
| **Timeout / empty patch** | Harness status: hit time limit, or finished with no patch. |

---

## What we changed in the product (why the eval is fair)

### How a request is turned into a runtime (two knobs)

Every chat request has two independent knobs:

| Knob | Examples | Role |
|------|----------|------|
| **MACRO mode** | `agent`, `team`, `auto` | Who should work: one agent, a cluster, or “decide for me” |
| **work_mode / profile** | `work` vs `code` | *What kind* of agent: general Deep agent vs **coding** agent |

The server then **composes** them into a concrete runtime mode, for example:

- `mode=agent` + `work_mode=code` → **`code.normal`** (Coding Agent / CodeAdapter)
- `mode=team` + `work_mode=code` → **`code.team`** (coding cluster)

Our SWE-bench runs always used **`work_mode=code`**, so Forced Agent was meant to be the **coding** path — not the generic Deep Agent chat path.

### Problem we fixed (unfair Auto vs Forced Agent)

Previously, Auto was special-cased to **keep** `mode=auto` through agent selection so the UI could stay on Auto and MACRO could run later inside DeepAdapter. That **skipped the compose step** that turns `agent`/`team` + `code` into `code.normal` / `code.team`.

```text
Request arrives
    │
    ▼
Look at params.mode
    │
    ├─ mode=agent  + work_mode=code ──► compose ──► code.normal ──► CodeAdapter ✅
    ├─ mode=team   + work_mode=code ──► compose ──► code.team   ──► Team coding ✅
    └─ mode=auto   ──────────────────► KEEP "auto" (special case)
                                              │
                                              ▼
                                    DeepAdapter runs MACRO later
                                    (never composed to code.*)
```

So for the **same** coding benchmark task:

| Arm | What you asked for | What actually ran |
|-----|--------------------|-------------------|
| Forced Agent | `agent` + `code` | **Coding Agent** (`code.normal`) |
| Auto | `auto` + `code` | **Deep Agent** with MACRO, still labeled `auto` |

Same instance, **different product stacks** → unfair A/B. Auto was not “Forced Agent + a ~1.5 s classifier”; it was a different adapter.

### Fix (classify, then compose)

1. **Early MACRO routing** in the agent WebSocket server: for `mode=auto`, call `route_macro_mode` **before** resolving the agent / composing the coding profile.
2. **Compose after routing**:
   - Auto → agent + `work_mode=code` → `code.normal`
   - Auto → team + `work_mode=code` → `code.team`
3. Session / UI can still show **Auto** stickiness, while execution uses the composed lane.
4. Emit **`macro.routing`** even when CodeAdapter would not re-run MACRO (so clients and the eval harness can see the decision).
5. MACRO vocabulary narrowed to **agent / team** (Cluster) as the two executable lanes under Auto.

```text
Request arrives (mode=auto, work_mode=code)
    │
    ▼
1) MACRO first  →  decide agent OR team
    │
    ▼
2) Rewrite mode to that lane (agent / team)
    │
    ▼
3) THEN compose with work_mode=code
    │
    ├─ agent + code → code.normal → CodeAdapter
    └─ team  + code → code.team   → Team coding
    │
    ▼
4) Session UI can still show "Auto", but execution is the composed lane
```

After the fix:

| Arm | Execution path |
|-----|----------------|
| Forced Agent | `code.normal` |
| Auto → agent | **same** `code.normal` (+ classifier first) |
| Auto → team | **same** `code.team` as Forced Team |

Related surface area: MACRO router/gate/scheduler, Gateway/CLI mode handling, TUI/Web mode UX, unit tests for early compose + macro routing.

### Choices locked for the experiment

| Choice | Value | Rationale |
|--------|-------|-----------|
| Dataset slice | First **20** of a seed-42 sample of Verified (`verified_20.jsonl`) | Small pilot before larger A/B |
| Arms | Agent / Team / Auto (same 20 instances × 3) | Paired comparison |
| Coding profile | `work_mode=code` | Real coding path, not chat-only |
| Coding model | `deepseek/deepseek-v4-flash` | Shared across arms |
| MACRO strategy | `llm` | Classify every Auto query |
| MACRO scheduler model | System default chat model (`gpt-4.1-nano-…` in this run) | Separate from coding model |
| Timeouts | Agent/Auto **1200 s**, Team **600 s** | Team capped shorter |
| Eval | Official Docker `swebench eval verified` | Same grading as public SWE-bench |

Eval harness lived **outside** the product git tree (sibling `swebench_macro_eval/`), talking to an **eval-only Gateway** (not the daily instance).

---

## How evaluation works (end-to-end)

```text
For each instance × each arm:
  1. Checkout / workspace for the instance
  2. Send problem to JiuwenSwarm Gateway (mode = agent | team | auto)
  3. Collect model patch → predictions/{arm}.jsonl
  4. Record latency, cost, routing event, status

After all coding runs:
  5. swebench eval verified -p predictions/{arm}.jsonl  (Docker)
  6. Mark each metrics record resolved=true|false
  7. Summarize resolve rate, latency, MACRO overhead
```

**Resolved** means: tests listed in `FAIL_TO_PASS` now pass, and `PASS_TO_PASS` stay green.

---

## Dataset: the 20 instances

Sample of SWE-bench Verified (seed 42 → first 20):

- `sympy__sympy-19954`
- `django__django-13821`
- `sympy__sympy-19783`
- `django__django-11333`
- `django__django-11211`
- `django__django-16560`
- `django__django-11299`
- `sympy__sympy-12481`
- `pylint-dev__pylint-6903`
- `django__django-14539`
- `psf__requests-1724`
- `django__django-16612`
- `sympy__sympy-15976`
- `django__django-13343`
- `scikit-learn__scikit-learn-14496`
- `django__django-13449`
- `matplotlib__matplotlib-25775`
- `scikit-learn__scikit-learn-13124`
- `django__django-15278`
- `pylint-dev__pylint-7080`

Repos are dominated by Django, plus SymPy, scikit-learn, matplotlib, pylint, requests — typical Verified mix, **not** a claim about full Verified (500).

---

## Results

### Main table

| Arm | Graded | Resolved | Resolve rate | Mean lat (s) | p50 | p95 | Cost total ($) | Timeouts | Empty patch |
|-----|--------|----------|--------------|--------------|-----|-----|----------------|----------|-------------|
| Forced Agent | 20 | 15 | **75%** | 290.5 | 139.9 | 1050.5 | 0.326 | 1 | 0 |
| Forced Cluster (Team) | 20 | 14 | **70%** | 262.7 | 186.4 | 600.0† | 0.387 | 4 | 0 |
| Auto | 20 | 15 | **75%** | 310.0 | 186.9 | 965.7 | 0.383 | 0 | 1 |

† Team p95 hits the **600 s** team timeout cap.

### MACRO overhead (Auto only)

| Metric | Value |
|--------|-------|
| Classifier mean / p50 / p95 | **1.53 s** / 1.42 s / 2.19 s |
| Classifier cost (20 runs) | **~$0.003** total |
| Chosen lane | **agent 20/20** |
| Scheduler source | `llm` 20/20 |
| Auto − Agent e2e (mean / median) | **+19.5 s / −1.1 s** |
| Share of mean gap from classifier | ~**1.5 s (~8%)** |
| Share of mean gap from coding variance | ~**18 s (~92%)** |

Classifier = remote nano LLM call (~1.3k in / ~40 out tokens). It is a real but small fixed cost. Mean “+19.5 s” is **not** “MACRO is slow”; median shows Auto ≈ Agent.

### Latency outliers (paired Auto vs Forced Agent)

Both arms resolved the same way on these (all resolved), except where noted in disagreements below. Outliers illustrate **LLM coding variance** on the same agent lane.

**Auto slower**

| Instance | Agent (s) | Auto (s) | Δ | Clf (s) |
|----------|-----------|----------|---|---------|
| `scikit-learn__scikit-learn-13124` | 218 | 1018 | **+800** | 1.3 |
| `django__django-13821` | 133 | 486 | **+354** | 2.2 |
| `django__django-11211` | 103 | 206 | **+103** | 1.8 |

**Auto faster**

| Instance | Agent (s) | Auto (s) | Δ | Clf (s) |
|----------|-----------|----------|---|---------|
| `sympy__sympy-19783` | 1043 | 646 | **−397** | 1.6 |
| `matplotlib__matplotlib-25775` | 1200 | 963 | **−237** | 1.9 |
| `django__django-13449` | 379 | 235 | **−143** | 1.4 |

Example tasks (for intuition — still SWE-bench Verified instances):

- **sympy-19783** — `Dagger(A) * Identity` should simplify like `A * Identity`.
- **matplotlib-25775** — add per-`Text` antialias get/set (enhancement).
- **django-13449** — `Lag()` on `DecimalField` crashes on SQLite.

### Resolve disagreements

| Comparison | Instance | Winner |
|------------|----------|--------|
| Auto vs Agent | `django__django-16560` | Auto only |
| Auto vs Agent | `django__django-16612` | Agent only |
| Team vs Agent | `django__django-11211`, `django__django-16612` | Agent (Team timed out / failed) |
| Team vs Agent | `psf__requests-1724` | Team only |

Team timeouts: `django-11211`, `django-16560`, `matplotlib-25775`, `pylint-7080`.

---

## Interpretation / caveats

1. **n = 20** — directional pilot, not a full Verified leaderboard claim.
2. **Auto never chose Team** on this slice — so Auto ≈ “Agent + 1.5 s classifier”, which matches the 75% = 75% result.
3. We cannot yet say whether Auto would help on tasks that **should** be Cluster; this sample may be mostly single-agent-shaped.
4. Latency means are **noisy**; prefer median / paired plots for MACRO overhead claims.
5. Team had a **shorter timeout (600 s)** than Agent/Auto (1200 s), which affects fairness on slow instances.
6. Coding model ≠ MACRO scheduler model by design (DeepSeek vs nano).

---

## Suggested follow-ups

- [ ] Larger sample (e.g. 50–100 Verified) and/or tasks expected to need Cluster.
- [ ] Compare MACRO `rules` / `hybrid` vs `llm` for classifier latency/quality.
- [ ] Align Team timeout with Agent for a cleaner Team vs Agent comparison.
- [ ] Report paired Wilcoxon / bootstrap CIs on latency deltas, not only means.
- [ ] Fix summarizer model label (it incorrectly echoed the scheduler model name in one summary header).

---

## Artifacts

- Product changes: staged in the JiuwenSwarm checkout (MACRO early compose, agent/team lanes, UI/CLI/tests).
- Eval tree (local, outside product git): `swebench_macro_eval/`
  - Predictions: `predictions/{agent,team,auto}.jsonl`
  - Per-run metrics: `metrics/{arm}/*.json`
  - Summary: `metrics/summary_pilot20.md`
  - Docker reports: `SWE-bench/jiuwenswarm-*.jiuwen-*-20.json`
