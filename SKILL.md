---
name: implementer
description: Use when implementing a feature or bugfix that requires a self-contained subagent with review-fix loops, CI-gated PR creation, and multi-lane parallel work
disable-model-invocation: true
---

# Implementer Subagent Workflow

Self-contained implementation subagent: claims the GitHub issue, implements, runs a
five-angle parallel review, delegates fixes, creates a PR, loops on CI until green.

**Deep reference (`REFERENCE.md`, same directory) — read the section you need, on demand:**
- §A Lane/Fix-worker scope block — paste verbatim into EVERY worker dispatch (MANDATORY)
- §B Reviewer scope block — paste verbatim into EVERY reviewer dispatch
- §C Local Verification Policy — CI-backed vs CI-absent, who runs what
- §D Worktree pool — anchor rationale, migration, retention/sweep rules
- §E CI failure triage — classification table, Mergeability Preflight detail
- §F Large-input tasks — read map + sliced reads + interleave (the #4522 anti-pattern)

## When to Use / Not Use

Use: medium-to-large features needing structured review; multi-lane parallel work;
CI-gated PRs; work that should not be done by the orchestrator itself.
Not: investigation/docs tasks, trivial fixes, tasks faster than the dispatch overhead.

## ABSOLUTE FIRST ACTIONS — claim the issue, then take the lock

Order matters: Step 0 is the cross-person lock (GitHub), Step 1 the same-clone lock.
Skipping Step 0 = two people build the same issue twice. Skipping Step 1 = two sessions
in one clone interleave on one branch.

### Step 0 — Claim the GitHub issue

Resolve the issue number from the task text / branch / `#N` reference. No issue reference
(local, exploratory task)? Skip Step 0 and say so in the report — never invent one.

```bash
gh issue view "$N" --json number,title,state,assignees,labels \
  --jq '{n:.number,title:.title,state:.state,assignees:[.assignees[].login],labels:[.labels[].name]}'
```

| Observed | Action |
| --- | --- |
| CLOSED | STOP — report `BLOCKED` |
| Assigned to someone else | STOP — do not steal; report `BLOCKED` |
| Open PR already targets it (`gh pr list --state open \| grep -E "(^\|[^0-9])${N}([^\|0-9]\|$)")` | STOP — report the PR URL |
| Assigned to you | idempotent: ensure `inprogress` label, proceed |
| Unassigned | claim (below) |

```bash
gh issue edit "$N" --add-assignee @me
gh issue edit "$N" --add-label inprogress 2>/dev/null || echo "⚠ label 'inprogress' unavailable"
```

Re-read after writing: a different assignee now showing = you lost a race — back off.
Claim failed (no `gh`, offline)? Warn loudly, continue, record `Issue claim: FAILED — <reason>`.

**Picking work when none was named:** prefer unassigned issues without `inprogress`
(`gh issue list --json number,title,assignees,labels` + filter). Never take another
person's claimed issue without explicit user authorization.

**Release on every exit path:** remove the `inprogress` label; keep the assignee (it
records who owns the follow-up).

### Step 1 — Take the exclusive local lock

```bash
POOL_SCRIPTS="$HOME/.agents/skills/implementer"   # canonical script location
. "$POOL_SCRIPTS/wt-anchor.sh"
wt_ensure_dirs
LOCK="$(wt_lock_file implementer)"    # <repo>.wt-pool/locks/implementer.lock
```

Never write a lock relative to `$PWD` — harness worktrees (Paseo `~/.paseo/worktrees/…`)
are disposable, so a `$PWD` lock vanishes with the run and two implementers collide.
The anchor is git-identity-based: main checkout and all worktrees of one repo share
one lock; different repos never see each other.

- Lock exists and is **younger than `POOL_STALE_SEC`** (default 6h) → check the
  self-healing rule below **first**; only when it does not apply, report `BLOCKED`
  with the lock path/age. Do not proceed, do not remove.
- Lock exists but is **older** → report `BLOCKED`, ask the user (AskUserQuestion)
  before removing.
- No lock → acquire atomically with `mkdir`:

```bash
if ! mkdir "$LOCK" 2>/dev/null; then echo "RACE: 另一个 implementer 刚抢到锁" >&2; exit 2; fi
cat > "$LOCK/claim" <<EOF
pid=$$
branch=$(git branch --show-current)
timestamp=$(date -Iseconds)
issue=<issue number, or `none` for a local task>
task=<brief task description>
EOF
```

Judge staleness by **age**, never PID liveness — orchestrator shells are short-lived,
so `ps -p` always says dead. After acquiring, confirm Step 0 landed (or no-issue stated).

**Self-healing takeover (#4780).** A timeout kills the run with SIGKILL, so the model
never reaches its cleanup and the lock outlives its work. Before reporting `BLOCKED` for
a young lock, ask whether the claim's work is *provably finished*:

```bash
. "$POOL_SCRIPTS/wt-anchor.sh"
reason=$(wt_lock_takeover_reason "$LOCK" master) || true
```

A non-empty `reason` means take over instead of blocking: append it to
`$LOCK/takeover.log`, rewrite `$LOCK/claim` with the new pid/branch/timestamp, and
continue. Only three **unforgeable** proofs qualify (a live run cannot make any of them
true):

- the claim's branch no longer exists in this clone (neither local nor `origin/`);
- the claim's branch is already contained in the base branch;
- the claim's issue is `CLOSED`.

Never add "pid is dead" to that list — it is not a signal (see above). Real concurrency
(two live implementers on one clone) must still `BLOCKED`: that is the case this lock exists
for.

**Take the trap on every soft exit.** Immediately after `mkdir` succeeds, run
`trap 'rm -rf "$LOCK"' EXIT INT TERM`. It covers Ctrl-C, tool errors and model-exit, and
is why the self-healing rule is still needed for SIGKILL — a trap cannot run after it.

**Lock cleanup (MANDATORY, every exit path):** `rm -rf "$LOCK"` before reporting.

## Hard Constraints

- 🚫 NEVER cherry-pick into / modify master/main directly; NEVER leave partial work
- 🚫 NEVER attempt cross-branch integration in the orchestrator session
- 🚫 NEVER start Phase 2 while any lane is pending; NEVER report `DONE` with an unhanded
  CI — report `DONE (PR created, CI pending)` and name the PR (#4781)
- 🚫 NEVER launch multiple implementer instances for one feature — ONE implementer fans out workers
- 🚫 NEVER overtake subagent work; NEVER poll subagents in a loop (background + notification, or one TaskOutput check)
- 🚫 NEVER start without the lock; NEVER forget lock cleanup or releasing the GitHub claim
- 🚫 NEVER work an issue assigned to someone else — takeover needs explicit user authorization
- 🚫 NEVER push to / rebase / force-push a branch you did not create (teammate's or another agent's)
- 🚫 NEVER dispatch a worker/reviewer without the scope block pasted verbatim (REFERENCE.md §A/§B) — without it they run the project's full pre-push checklist
- 🚫 NEVER let a worker run full suites, builds, react-doctor, browser/smoke scripts, containers, or DB-dependent tests — see REFERENCE.md §C for who verifies what
- 🚫 NEVER assume CI exists; confirm before deferring anything to it
- 🚫 NEVER report DONE while behind base or with conflict markers left in the tree
- ✅ ALWAYS keep your own PR branch mergeable: rebasing YOUR head branch + `git push --force-with-lease` is pre-authorized (REFERENCE.md §E)

## Verification Scope Contract

Subagents see only your prompt plus AGENTS.md. AGENTS.md tells every agent to run the
full pre-push checklist — **a dispatch without the pasted scope block ends in full
regression inside an implementation lane.** Paste §A (workers) / §B (reviewers) from
REFERENCE.md verbatim; "keep it small-scoped" is not a contract, models act on the
concrete FORBIDDEN/whitelist lines. Never write "run the test suite" in a subagent prompt.

**Deferred-gate resolution** (Lane Scope Audit, Phase 1c): every deferred gate resolves to
exactly one — (a) CI owns it (PR-triggered job), (b) you run it at the Phase Gate
(no CI covers it AND small-scoped), or (c) recorded as residual risk (full-regression
class, CI unreachable). Never let one vanish by default.

Treat a worker's `Checks run:` as a scope claim, not proof; review the diff. A worker that
ran a forbidden check → record `⚠ SCOPE VIOLATION` in your report; do not re-dispatch.

## Phase 1: Implementation

1. Implement exactly what the task specifies; write tests (TDD where applicable)
2. Verify small-scoped: fast gates (lint, format, typecheck) + targeted tests for changed
   files only, database-free and container-free. Full regression: CI (CI-backed) or you at
   the Phase Gate (CI-absent) — never a worker. Mode and rationale: REFERENCE.md §C.
3. Commit (`caveman-commit` style), self-review, proceed to Phase Gate

**Input Budget — read by slice, never whole-file (templates: REFERENCE.md §F).** Open every
lane with a one-line read map ("I will read X because the diff touches Y"), then slice:
the AGENTS.md conditional table pulls at most 3 guides per lane; `development-checklist.md`
(921 lines) and `REFERENCE.md` are read by matched section only — grep the heading first,
then offset/limit; whole-file reads of big docs are forbidden. Soft cap: ~15k tokens of
pre-work reading per lane (pending calibration from lane token data — #4522). Reason: the
#4522 failure mode is a 30-minute lane spending the whole window grepping and committing
nothing — a budget turns "explore forever" into "explore, then land".

**Early-commit cadence — continuity over tidiness.** An uncommitted understanding is worth
zero the moment a lane is killed. First commit (skeleton, migration stub, or empty impl +
TODO notes is fine) within 0.5× budget; a compilable second version within 0.83×
(30 min → 15/25; 60 → 30/50; 90 → 45/75). `wip:`-prefixed intermediate commits are
explicitly allowed — the Phase 3 squash merge collects them. Never stay empty-handed at
timeout because a commit did not feel atomic: the commit is the unit of resumability.

**Delegation does not move the gate** — you still own Phase Gate verification of the
merged result.

### 1a. Multi-Lane Implementation

Group lanes by write-set overlap: disjoint files → one directory each; same files forced
serial → one directory, one at a time; same files must be parallel → serialize instead.
Never two writers in one directory — that is the double-writer failure (lost commits,
orphaned branches) the pool design exists to prevent.

**Warm worktree pool** (reuse across runs; full mechanics + migration: REFERENCE.md §D):

```bash
POOL_SCRIPTS="$HOME/.agents/skills/implementer"
slot=$("$POOL_SCRIPTS/pool-take.sh" lane-a "<task>")   # 0=claimed 2=busy 3=dirty 4=that slot is cwd
# creates <repo>.wt-pool/pool/lane-a on first use; deps persist across runs
git -C "$slot" checkout -q -b feat/<issue>-<slug>      # PR branch inside the warm slot
# ... dispatch the lane with cwd=$slot ...
# after PR pushed: git -C "$slot" checkout -q pool/lane-a; delete PR branch;
"$POOL_SCRIPTS/pool-release.sh" lane-a
```

Rules: slots are `lane-a`-`lane-c` for this skill (lane-d+ belong to the Paseo plugin);
never `git worktree remove` a slot; no free slot → proceed in the current directory and
surface the contention, never wait. Over-capacity is safe degradation, not an error.
On Paseo (`~/.paseo/worktrees/…` = HARNESS SCRATCH): ignore the using-git-worktrees
"already isolated" short-circuit and take pool slots, passing each slot path as the
lane's working directory.

Dispatch pattern (background, each prompt = §A verbatim + lane scope + "commit with
`git add -A && git commit -m …`" + report `Status: DONE|BLOCKED|NEEDS_CONTEXT`).
After completion verify the branch has commits (`git log <lane-branch> --oneline -5`);
no commits = worker wrote to the wrong directory. Merge lane branches only after all
verified — you merge, you never cross-integrate other agents' work.

**Lane budget & timeout — set at dispatch, never guessed (#4522):**

| Task shape | Budget |
| --- | --- |
| Exploratory / small diff / single-file fix | 30 min |
| New table + migration + routes + tests | 60 min |
| Cross-client contract change (backend + web/mobile) | 90 min (hard cap) |

The agent-level default `timeoutMs` is the hard cap (90 min), not 30 min (#4781): a run
cut at 30 min loses work it had already produced, and the dispatcher frequently forgets to
pass the per-lane value. A shape that needs less simply finishes earlier — the budget is a
ceiling, not a target.

Dispatch at 60 min (do not wait for a timeout to rescue) when ANY of: new table/migration,
≥2 new pages, cross-client contract, ≥4 guides triggered. The 90-minute ceiling is enforced
by `sync.sh --check` (any platform `timeoutMs > 5400000` fails) — it is not a convention.
On platforms that support tool budgets, dispatch lanes with `{"soft": 80, "hard": 140}`
where hard blocks READ-CLASS tools only (never a mutation): soft means "stop exploring, land
what you have", hard makes exploration actually stop. Never shrink a hard budget until the
worker cannot read its own implementation files — that produces fake-done, not scope control.
**Those are LANE budgets, never the implementer's own.** The implementer must still reach
Phase 2 after implementing, so its agent header carries a run-sized budget
(`{"soft": 250, "hard": 400}` on pi). With the lane default on the implementer itself the
soft injection ("finalize from the context you already have") fires before the five
reviewers can be dispatched: #4928 shipped as #4929 unreviewed exactly that way. If a
dispatcher overrides the budget for one run, it must raise it, never lower it.

**Handoff file — `<repo>.wt-pool/handoff/<slot>.md` (every lane, every exit path).** Rewrite
it after every commit and at least every 15 minutes, ≤10 lines: done / next / key
files:lines / open questions / commands run + conclusion. A hard kill then leaves the
latest understanding, not a stale one. It lives outside the repo (git-ignored), so it never
enters a PR or diff. HARD RULE: no sensitive content of any kind (student data, credentials,
diagnoses, record bodies) — it is local plaintext the next agent reads into context
(extends AGENTS.md rule 8).

**Model pinning (#4338).** A subagent's agent-level `model:` overrides the session
default, so a provider that is outside your account's usage plan fails at launch with
402 *while the orchestrator's own model keeps working* — and a `tasks[]` fan-out that
omits `model` fails silently, which drops the review gate without any error surfacing.
Therefore: (1) pass `model: "inherit"` on every `runs.run` / `tasks[]` item so each child
uses the orchestrator's current model — never hardcode a provider model, because the
account's plan/quota is per-provider and a hardcoded model can 402 or silently drop the
review gate, and (2) keep the agent header's `model:` on an available provider — `sync.sh --check`
now fails on a banned pi provider instead of waiting for the 402 at dispatch time.

### 1b. Phase Gate (MANDATORY)

- [ ] Every lane done, branch has commits, targeted checks pass
- [ ] All lanes merged; small-scoped verification passes on the merged result
- [ ] Lane Scope Audit (1c) passed
- [ ] Lane worktrees KEPT (prune only: merged/abandoned AND >7 days old; never pool
      slots or harness directories — REFERENCE.md §D)

### 1c. Lane Scope Audit (MANDATORY)

For every subagent result: read `Checks run:` / `Deferred gates:` (a missing line is
itself a violation); flag forbidden commands as `⚠ SCOPE VIOLATION`; resolve every
deferred gate to (a)/(b)/(c) above. Aggregate into `Lane Scope Compliance` +
`Deferred Gates (decisions)`. Repeat offenders = the dispatch prompt was missing the
contract — fix the prompt.

Also verify each lane's continuity artifacts: the report must carry first-commit time and
cumulative commit count; a lane with zero commits is `BLOCKED` — "done but uncommitted"
is not DONE.

## Phase 2: Review-Fix Loop (max 20 rounds)

**Precondition — the reviewer must be able to read the diff.** §B allows `git diff` /
`git log` / `git show` / `gh pr checks`, which all need a shell. Phase 1 commits the work,
so by Phase 2 the change is in COMMITS and a plain `git diff` is EMPTY. Before dispatching,
confirm your reviewer can reach the committed range; otherwise the round silently reviews
nothing (a reviewer that cannot see the diff still writes a plausible report).

Two acceptable resolutions, in order of preference:

1. **Use a reviewer with read-only shell access** (on pi: `worker` with an explicit
   read-only task, not the bundled `reviewer` — see `platform/pi/appendix.md`).
2. **Supply the diff inline**: put `git show <sha>` / `git diff origin/<base>...HEAD` output
   in the prompt as a supplied artifact. §B's "establishable by reading" still holds.

Never dispatch a reviewer that has neither — record `BLOCKED` instead of running a vacuous
review.

Each round:
1. Dispatch one fresh-context, read-only reviewer per angle — all five, in parallel,
   each with §B pasted verbatim. Angles: ① Correctness & regressions ② Tests &
   validation ③ Simplicity & maintainability ④ Security & privacy ⑤ Contracts & project
   compliance (swap ⑤ for Performance or Accessibility when the diff calls for it).
   Report only Critical/Important/Minor, file:line + fix suggestion.
   Reviewer budget (own, not the lane's): `{"soft": 30, "hard": 45}` + `timeoutMs: 900000`
   (15 min). Coverage stays at five angles — the fix for slow review is a bounded reviewer,
   not fewer angles (#4522: 8/8 reviewers burned 30 min re-deriving context). A read-only
   reviewer running past 15 min is scope runaway; treat it like any other scope violation.
2. Verify EVERY child's own `status` / `timedOut` / output before trusting the round — a
   parent workflow `complete` with children `running` / `failed` / empty output is an
   INCOMPLETE review, never a passed one (#4522: 8/8 silent fan-out failures). Re-dispatch
   only the failed children.
3. Synthesize (dedupe, keep strictest severity)
4. No Critical/Important left → break (after ≥2 rounds)
5. Else dispatch one fix-worker (§A verbatim), verify with targeted checks only

## Phase 2.5: Pre-CI Base Sync (MANDATORY GATE)

An out-of-sync branch is the #1 avoidable red-CI cause.

```bash
BASE_BRANCH=$(git remote show origin | grep 'HEAD branch' | awk '{print $NF}')
git fetch origin "$BASE_BRANCH" && git merge "origin/$BASE_BRANCH" --no-edit
```

- Conflicts: additive → take both; one-sided → take base; semantic → base for shared
  infra, yours for feature logic; generated artifacts regenerated with their owning
  script, never hand-merged; too complex → `BLOCKED` with the file list.
- Re-run small-scoped checks after every sync.
- Gate: `git rev-list --count HEAD..origin/<base>` = 0, else do not proceed.

## Phase 3: PR & CI Loop

PR: conventional-commit title; body covers what/why, test plan, limitations.

**Local small-scoped verification (yours alone, after every push):**
- Python changed: `ruff check app/` + `ruff format --check app/` + targeted `pytest -q <files>`
- Web changed: `pnpm --dir web run lint && typecheck` + targeted `vitest run <files>`
  **Typecheck may be deferred to CI** when the host is resource-constrained (a full
  `tsc -b --noEmit` costs 4–7 min and 3–5 GB, and two in parallel exhaust an 11 GB machine) or
  when another frontend lane is already running it. Then run `pnpm --dir web run lint`, the
  targeted tests, and record `Deferred gates: Frontend Lint, Type Check & Build` in the report —
  skip silently and it is a violation, name it and it is a resolved gate (REFERENCE.md §C).
- API contract changed → fullstack-contract-check; acceptance-criteria UI → page-verify
  — each only when database-free/container-free; else residual risk.
- Full regression: CI-backed → never locally; CI-absent → you run it once here, on the
  merged branch (REFERENCE.md §C).

**Mergeability Preflight — before every CI wait** (detail: REFERENCE.md §E): a
CONFLICTING/DIRTY/BEHIND PR has no buildable merge ref, so GitHub never starts the
workflows — "no checks"/"pending forever" is the conflict signature, not an outage.
`gh pr view --json mergeable,mergeStateStatus,headRefOid,statusCheckRollup`; if
conflicting → rebase your head branch (pre-authorized) → `git push --force-with-lease`.

**CI handoff — you do NOT wait for CI (#4781, A/B verified 2026-12-07).**

Push, create the PR, run the local small-scoped checks, then report
`Status: DONE (PR created, CI pending)` and **stop**. The orchestrator drives
`gh pr checks --watch` and re-dispatches you if CI goes red.

Why (measured, same model / same repo / same task class):

| | child waits for CI | orchestrator waits |
|---|---|---|
| time spent after PR creation | **40.8 min** | **0.7 min** |
| run terminated by the 90-min timeout | **yes** | no |
| CI outcome | 7/7 green | 7/7 green |

`gh pr checks --watch` blocks the child's pausable timeout timer without pausing it
(`pauseForSupervisorWait` only pauses on `contact_supervisor`/`intercom ask`), so every
minute spent waiting for CI is a minute burned from the child's own budget — and it is
spent serially, whereas the orchestrator can wait on several lanes at once. Skipping the
wait removed a run that would otherwise have been killed at the hard cap.

**No orchestrator-request override.** Even when the task prompt or the user's overall
acceptance criteria say “fix CI until it is all green” / “CI 全通过” (or otherwise put the
end-to-end delivery gate in the task), that gate belongs to the orchestrator — it is never
an instruction for the implementer child to wait. Do not `sleep`, loop, or run
`gh pr checks --watch` for CI: report `DONE (PR created, CI pending)` and let the
orchestrator drive CI and dispatch a focused fix-worker if it goes red. The only exception
is a standalone `pi` run with no orchestrator/parent to hand off to — say so in the report
when you apply it.

**Pre-handoff checklist (must all be true before reporting pending):**
1. PR created against the correct base, conventional-commit title, template body filled
2. local small-scoped checks run and green (they are your evidence, not CI's)
3. branch pushed; `git rev-list --count HEAD..origin/<base>` = 0; no conflict markers
4. report names the PR number and lists what CI must prove

If CI later goes red, the orchestrator re-dispatches a focused fix; do not pre-empt it by
waiting, and do not "fix" by weakening the check.

**Do not** substitute extra local runs for the handoff: an A/B run showed a child running
`pytest` 20 times before opening its PR and still getting killed at the cap, while another
ran it 6 times and passed CI first try. Repeated local re-runs are not evidence.

**Final gate before DONE:**

```bash
git fetch origin "$BASE_BRANCH" && [ "$(git rev-list --count HEAD..origin/$BASE_BRANCH)" -eq 0 ] \
  || echo "BLOCKED: branch behind base"
grep -rnE '^(<<<<<<<|=======|>>>>>>>)' --include='*.py' --include='*.ts' --include='*.tsx' \
  --include='*.js' --include='*.jsx' . 2>/dev/null   # must be empty
```

## Quality & Escalation

**Self-review before reporting:** acceptance criteria met; issue claim settled; verification
matches CI mode; Lane Scope Audit done; CI handed off (`DONE (PR created, CI pending)`);
preflight clean (`mergeable=MERGEABLE`, checks on current head); not behind base; no
conflict markers; no TODO/FIXME/HACK left; follows AGENTS.md; no out-of-scope changes;
error handling covers edge cases; no hardcoded values that should be configurable.

**Escalate BLOCKED:** requirements ambiguous; approach flawed; stuck 3+ attempts; CI
fails 3+ on same job; missing dependency; issue assigned to another person / open PR
exists; base sync unsafely conflicting. A conflicted PR is never BLOCKED — it is a rebase.

**NEEDS_CONTEXT:** needed files/info unavailable. **No PR:** investigation/docs or trivial
diff → report findings; CI fundamentally broken → `BLOCKED`.

**Never absorb a tooling/process exception.** Every failure that is not a defect in your diff
resolves to exactly one of three disposals — *fix it*, *defer it with the CI job named*, or
*file an issue* — and saying nothing is not one of them:

| Class | Signal | Disposal |
|---|---|---|
| **fix** | a repo guard is telling you what you forgot to register (size cap, coverage/gate registry, audit catalog, schema pins, contract drift, multi-head migration, graded lint) | change code / register; never whitelist, rewrite the assertion, or raise the cap |
| **defer** | environment/resource: `timeout` exit 124, OOM/SIGABRT, swap thrash, `ENOSPC`, port or file-lock contention, network reset, runner queue starvation, a local optional dependency or generated file missing, local-vs-CI version/timezone/locale skew | `Deferred gates: <the concrete CI job>`. If it also made your conclusion wrong, treat it as the third class too |
| **file an issue** | a defective tool or workflow that will keep costing agents time: provider concurrency limits, a child reporting DONE without commits or a PR, `sleep` polling / whole-disk `find` / self-written verifiers that hang, scope violations, an instruction that contradicts this skill, output-free long commands misread as hangs, echoed script lines misread as errors, flakes, date/timezone-bomb assertions | open an issue carrying **the exact command + exit code + the key stderr lines + the workaround you used** |

File the issue when **any** holds: **recurrence** (same exception in two different lanes),
**blocking** (a single occurrence cost ≥10 min), **misleading** (it made a lane reach a wrong
verdict — OOM read as "slow", a timeout read as "failed", a flake read as "green"). "Command
X failed" with no command and no exit code is not a report — the next reader cannot reproduce it
or tell whether it was fixed.

## Report Format

```
## Implementation Report
### Task: <title>    ### Status: DONE | BLOCKED | NEEDS_CONTEXT
### Summary / ### Changes (grouped by area) / ### PR <URL or N/A>
### Issue Claim   #<N>: assignee=@me, inprogress released | FAILED — <reason> | no issue reference
### CI Status     DONE (PR created, CI pending) — PR #<n> handed to the orchestrator;
                  branch synced (rev-list = 0); no conflict markers.
                  Or: DONE (CI unavailable) + Full regression: NOT RUN — CI unreachable (<err>)
### Test Results  <summary>
### Lane Scope Compliance   <dispatched agents; "no scope violations" | ⚠ lines>
### Deferred Gates (decisions)  <each: CI owns | run at Phase Gate | residual risk — why>
### Issues / Follow-ups
```

No raw diffs, no verbose test output. **Cleanup before delivering the report (every exit
path):** `rm -rf "$LOCK"` + `gh issue edit "$N" --remove-label inprogress 2>/dev/null || true`.

## Orchestrator Contract (for reference)

The orchestrator reads reports and decides; it never writes code, resolves conflicts, or
commits. Multi-lane features use ONE implementer. One issue = one implementer (GitHub
assignee arbitrates). Stale-lock removal requires explicit user confirmation — the user
may know why it exists.

The orchestrator owns the final delivery gate: driving CI to green, re-dispatching a
focused fix-worker when CI goes red, squash-merging, deleting/cleaning branches, and
returning to the latest base. When the user asks for those outcomes, keep them in the
orchestrator's plan — do not write “wait for CI / fix CI until green” into the implementer
child's task. The child's task ends at implementation, review, local small-scoped checks,
and PR creation.
