---
name: longwork
description: Keep one large task coherent and correct across many sessions through four task files (BRIEF, STATE, DECISIONS, LOG). Use to init or resume a long task from its folder.
---

# Longwork

One task, one folder, many sessions. The files are the memory; chat history is not. Any new session continues from the files alone, losing nothing.

Invoke as `longwork init <task-dir>` or `longwork <task-dir>`. The user names the task dir. Read that folder's files and the sources BRIEF lists; reach anything else only when the user names it.

This is the shared workflow. The `longwork` entry ([SKILL.md](SKILL.md)) adds the turn-update guard for Claude Code, Codex, and Antigravity; see [SETUP.md](SETUP.md) for one-time setup. Loading this file alone does not activate a guard. The guard checks record changes, not their accuracy or the work's correctness.

## Files

| File | Holds | At session start |
|---|---|---|
| `BRIEF.md` | objective, scope, rules, sources, files to edit with base hashes, checks, mode, done-when | read |
| `STATE.md` | Next, open issues, pending approvals, item table, current hashes | read |
| `DECISIONS.md` | the user's decisions and key inputs | read |
| `LOG.md` | append-only history | search on demand |

Skeletons: [`templates/`](templates/). Add subfolders as the task needs (`plans/`, `evidence/`, `baseline/`, `scratch/`).

### BRIEF

Stable. To change it, show the user the exact edit and wait for approval. Each rule cites the D-ID that set it.

Keep fundamental distinctions here when confusing them
would change the work. State what each term means, what
determines it, and its source or D-ID. When a user
correction establishes such a distinction, propose the
BRIEF edit alongside recording the correction.

Mode is `attended` by default: stop at every ⏸ checkpoint and every question. BRIEF may mark named steps `continuous`: stop only on an issue.

### STATE

Live state only. **Next** is one actionable line. Item rows are one line each: id · item · status · note. Statuses: `pending` · `in progress` · `⏸ waiting` · `blocked (I-xx)` · `done`.

Keep it under ~1,500 words. Past that, at the next checkpoint move resolved and historical content to LOG. Live content stays: Next, open issues, pending approvals, unfinished items.

### DECISIONS

Record every decision, approval, preference, correction
or fact the user gives, in the turn it is given: D-ID,
date, the user's words and scope. Quote wording that
determines meaning. For an approval, preserve exactly
what was approved, including its conditions and limits.

Keep agent interpretations, proposals and derived
conclusions separate from the user's decisions.

Append-only, including during cleanup. A change is a
new entry marked `supersedes D-x`. Update only the old
entry's status to `superseded by D-y`.

**Conflict:** when new input contradicts an active entry, stop, show both side by side, and ask which holds. Record the answer as a new entry.

### LOG

Append-only, newest last. One dated paragraph per session: what was done, where it stopped. One line for a turn that changed nothing else. Resolved issues move here from STATE, keeping their I-ID.

## Init

1. Settle with the user, in rounds (use the `grilling` skill when available): objective, scope and out of scope, rules, sources, files to edit, session-start checks, mode, done-when.
2. Write the four files from the templates. Record each answer in DECISIONS.
3. Show BRIEF. Work starts after the user approves it; record the approval in DECISIONS.

## Session start

Invoking `longwork` makes `BRIEF` rules, required skills, approvals, and `attended` checkpoints explicit user instructions that override generic host "bias towards action" defaults.

1. **Load rules and skills:** confirm always-loaded Brain rules are in context (read them if missing), read `BRIEF`, `STATE`, and `DECISIONS`, and load every skill or rule file required by `BRIEF`.
2. **Verify and reconcile:** hash each file under BRIEF *Files to edit* and run each BRIEF check; compare with the latest recorded value (STATE *Current hashes*, else BRIEF base). Reconcile `STATE` against active `DECISIONS` — flag superseded plans left under pending approvals or completed work merged into a blocked status. A mismatch is an issue.
3. **Report:** state, open issues, pending approvals, Next.
4. Attended: stop for the user. Continuous: continue from Next.

## During work

- Before a file's first edit in a session, re-hash it against its latest recorded value. After an approved edit, record the new hash in STATE.
- Establish project facts from BRIEF sources and user
  decisions. Trace recorded conclusions back to their
  evidence before relying on them. Distinguish source
  facts, user decisions, proposals and derived results.

- Before dependent work, establish the relevant
  existing behaviour, agreed design and constraints.
  Resolve contradictions and missing premises first.
  When a required fact is unavailable, stop and state
  exactly what is missing.

- For verification, establish the valid input domain
  and expected behaviour independently of the
  implementation being checked. Report actual coverage,
  exclusions and remaining uncertainty.
- **Issue** (mismatch, conflict, surprise, failed check): stop; record `I-nn` in STATE with symptom and evidence; find the root cause; propose fixes; act after the user approves. Record the approval in DECISIONS and the resolution in LOG.

## Every turn

Before the turn ends, the files reflect it: STATE for Next and anything that changed, DECISIONS for any user input, or one LOG line when nothing else changed.

User-visible output belongs in the final response. Put substantive results, tables, questions, decision requests, evidence summaries and resume lines there. Commentary and tool output may be collapsed by the client, and async question cards may disappear. When a Stop hook opens a repair turn, repeat the complete substantive result in that continuation's final response.

## Subagents

Delegate read-heavy or parallel work, tagged with a tier; the platform maps tiers to models:

- `light`: search, list, extract, mechanical checks.
- `standard`: analysis, review.
- `deep`: design, correctness-critical judgement.

The prompt carries the objective, boundaries, allowed sources (paths, not pasted content), output format, and done-when. The return is ≤ ~300 words: result, evidence paths, confidence, gaps. Larger output goes to `<task-dir>/scratch/`, and only its path returns.

For consequential work, where a wrong premise or
result would propagate into later decisions, design
or implementation, obtain an independent check.

Use a deep reviewer to challenge the premises before
substantial dependent work and the result before
acceptance. Give it the original objective, constraints
and primary sources. Have it independently establish
what is correct and identify unsupported claims,
counterexamples and coverage gaps.

Reuse independent evidence that already settles the
question. Resolve material objections before proceeding.
If independent verification is unavailable, report
what remains unverified.

Mark an item done only when its acceptance conditions
are met. Record the supporting evidence and any limits
in its STATE note or link to them.

## Session end

At a checkpoint or phase end, never mid-item, propose a fresh session: reconcile `STATE` against active `DECISIONS` (removing superseded plans from pending approvals and keeping completed work distinct from blocked work), make `STATE` current, then give the resume line `longwork <task-dir>` for the user to invoke natively. Never start the next session yourself: a slash command passed as session text does not load the skill, its hooks, or a session ID, so the guard cannot register. STATE is the handoff.
