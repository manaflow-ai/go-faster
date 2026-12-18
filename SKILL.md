---
name: go-faster
description: "Prune self-invented session rules, redundant pre-compile reviews, sunk-cost jobs, and artificial serialization in long multi-agent runs while preserving user, repo, and real test gates. Triggers: '/go-faster', 'go faster', 'delete the stupid rules you added', 'prune session scar tissue'."
---

# Go Faster

Long sessions with subagents accumulate rules monotonically: every time a build, rebase, test, or subagent fails once, the agent reacts by inventing a permanent tax (extra pre-checks, multi-pass reviews before compiling, defensive subagent caveats, serial barriers, sunk-cost waits). After a couple of hours, the session moves at a fraction of its starting speed.

This skill strips self-invented session scar tissue back to the load-bearing invariants. Run it on demand or on a recurring loop (e.g. every 2 hours).

## Budget

The entire `/go-faster` pass MUST finish in **at most 2 turns and 30 seconds** (batch independent read/cleanup calls in parallel). A speed audit that burns 5 turns reading files defeats itself.

## Bright Line: What You Delete vs. What You Keep

```text
Where did this rule, check, or ritual come from?
├── Explicit user request in this conversation (USER) ───────────────────► KEEP
├── Checked-in repo/global rules: AGENTS.md, CLAUDE.md, hooks, CI (REPO) ► KEEP (flag in 1 line if broken; never bypass)
├── Load-bearing truth gate: real compile, narrow test, pre-push (GATE) ─► KEEP
└── Invented by you or a subagent during this session (SELF-ADDED) ──────► RUN THE DELETE TEST
```

**Never cut truth to buy speed.** Never delete regression tests, weaken assertions, skip required verification, pass `--no-verify`, or bypass access/sandbox/CI rules. Speed comes from deleting *wasted process*, never from skipping *evidence*.

## Workflow

### Step 1: Inventory Active Session Scar Tissue

Scan only what is already in your context plus any session scratchpad/memory/subagent prompts you created:

1. **Carried-over rules in context / compaction summaries** (for example "Commitments & Constraints" entries that did not come from the user or repo docs).
2. **Scratch files, plan notes, and task checklists** written during this session.
3. **Subagent definitions and recent subagent briefs** (defensive "DO NOT..." lists bolted on after one-off mistakes).
4. **This session's running background jobs and timers** (doomed, superseded, or stale jobs kept alive out of sunk-cost heuristics).
5. **Your current execution habits** (serializing independent lanes, auditing signatures by hand before running the compiler, running extra review passes before a green build).

Tag every item `USER`, `REPO`, `GATE`, or `SELF-ADDED`.

### Step 2: Run the Binary Delete Test on Every `SELF-ADDED` Item

Delete a `SELF-ADDED` process rule, ritual, or session-owned job immediately if **any** of these is true:

1. **A faster deterministic tool already checks it.** Never grep signatures, simulate a typechecker in your head, or run a code-review subagent *before* running the compiler or narrowest unit test. Compile first; review the green diff once.
2. **It is a multi-pass ceremony.** Delete stacked pre-merge audits (initial review + adversarial audit + post-refactor review + manual re-audit) unless the user asked for multiple passes. One correctness-first review on the final green diff is the bar.
3. **It serializes independent work.** Delete rules like "wait for A to finish before starting B" whenever B does not depend on A's output (for example, waiting for a GREEN build before queueing an independent RED proof, or waiting for CI before drafting non-dependent edits).
4. **It keeps a doomed or superseded job of yours alive on sunk-cost logic.** Never let one of *this session's* jobs on a broken base or stale SHA hog a build worker to "warm caches." Cancel your own doomed job immediately (never touch another session's or teammate's jobs) and let the real SHA run.
5. **It re-verifies unchanged layers or widens test scope defensively.** Delete rules that run broad suites or re-run checks after every small edit. Batch edits, then run the narrowest test that covers what changed.
6. **It bloats subagent briefs with unrelated scar tissue.** Strip subagent prompts back to 4 lines: goal, exact paths/symbols, real constraints, and done bar. Delete historical "don't forget..." caveats from earlier failures.
7. **It fossilized a temporary workaround into a permanent constraint.** Delete carried-over rules that pin you to a slower host, fallback path, or manual ritual after a faster sanctioned path is healthy again.
8. **It is a process ritual that added turns or wait time without catching a real defect in the last 30 minutes.** Delete it (never apply this rule to `GATE` verification checks).

### Step 3: Execute the Deletions (Do Not Just Promise)

Apply every deletion concretely right now:

- **Edit or delete** self-authored rules from scratchpads, plan notes, and custom subagent prompts so they cannot survive the next compaction.
- **Cancel** *this session's* doomed, superseded, or redundant background jobs immediately (never cancel jobs owned by another session or user).
- **Collapse** the active task checklist down to only the remaining load-bearing milestones.
- **Launch** any independent lanes that were artificially waiting in line.
- **Drop** deleted rules explicitly from your next compaction summary so they do not re-crystallize.

### Step 4: Cut the Single Slowest Critical-Path Bottleneck

Name the **one** wall-clock bottleneck slowing this session down right now (a congested host, a cold compile, an oversized test filter, a serial queue, or a slow feedback loop) and take **one** concrete action to shrink it using sanctioned tools (cancel your own dead work ahead of it, narrow the test filter, use the faster sanctioned compile check first, or run independent work concurrently).

### Step 5: Emit a Terse Speed Diff and Resume

Output at most 15 lines in this format, then immediately resume work:

```markdown
### `/go-faster` diff
- **Deleted rules/rituals:** <item> — <why it was dead weight>
- **Cancelled / simplified now:** <jobs cancelled, notes trimmed, steps collapsed, lanes parallelized>
- **Critical-path bottleneck:** <one bottleneck> → <one action taken>
- **Kept invariants:** <1 line confirming USER + REPO + GATE checks remain untouched>
```

## Rules

- **MUST NOT** delete or weaken `USER` instructions, `REPO` policies (`AGENTS.md`, `CLAUDE.md`, pre-push hooks, CI gates), or `GATE` verification proofs.
- **MUST NOT** turn `/go-faster` into a long retrospective or multi-turn audit; cap at 2 turns and 30 seconds by batching parallel cleanup calls.
- **MUST** mutate real state (cancel your own doomed jobs, trim scratch/subagent instructions, un-serialize work) rather than only writing prose about going faster.
- **MUST** flag a slow checked-in repo rule to the user in one line if it is the real bottleneck, instead of silently ignoring it.
