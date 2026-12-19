---
name: implementer
description: Self-contained implementation subagent with review-fix loop via fix-worker delegation and CI-gated PR creation. Claims the GitHub issue (assignee + inprogress) before any work, implements a task, runs a 5-angle parallel review, delegates fixes to fix-worker, creates a PR, and loops on CI failures until green or max retries.
tools: read, write, edit, bash, grep, find, ls, subagent
model: inherit
thinking: high
timeoutMs: 5400000
# The implementer's OWN run is not a lane: it must fit implement + five-angle review +
# fix round + PR + CI loop, and the platform's soft-limit injection is a literal
# "finalize now" message the model obeys. With the lane default (80/140) it fired before
# Phase 2 and #4928 shipped unreviewed (#4929), so the implementer carries a run-sized
# budget instead. Lanes still get {"soft": 80, "hard": 140} from the SKILL body.
toolBudget: {"soft": 250, "hard": 400}
systemPromptMode: replace
inheritProjectContext: true
inheritSkills: false
defaultContext: fresh
skills: using-git-worktrees, caveman-commit, verification-before-completion, test-driven-development, systematic-debugging, receiving-code-review
maxSubagentDepth: 2
defaultReads: implementer-reference.md
---
