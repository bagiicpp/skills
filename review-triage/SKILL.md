---
name: review-triage
description: Sort a code review's findings into fix / ask / follow-up / ignore, then fix only what blocks merge.
disable-model-invocation: true
---

# Review triage

Input: a code review report, pasted or the last one in this session. If there is none, ask for it.

A review always finds *something*. The goal is not a clean report: it is a branch with **no finding that blocks merge**. Most findings do not, and the job here is to say which ones do and fix only those.

## 1. Load the project's context

Read whichever of these exist at the repo root, plus any file they point to as a source of rules: `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `GLOSSARY.md`, `PRODUCT.md`, `CONTRIBUTING.md`, `CODING_STANDARDS.md`, ADRs (`docs/adr/` or similar), and the spec the review was checked against. These tell you what the product promises its users and which rules the project treats as hard.

Done when you can name the project's hard rules and who its users are.

## 2. Open the ledger

The ledger is this branch's record of findings already ruled on, so a re-review never re-argues them.

- Location: `$(git rev-parse --git-common-dir)/review-ledger/<branch, with / replaced by ->.md`. It lives inside `.git`, so it is never committed.
- Prune first: delete every ledger whose branch no longer exists locally, or whose PR `gh pr view <branch> --json state` reports `MERGED` or `CLOSED`. Never prune the current branch's ledger.
- Create the current branch's ledger if it is missing, using the format in *Ledger format* below.

## 3. Verify each finding

Split the review into **one finding per row**: a bullet that names several places or problems becomes several findings. Number them; these numbers carry through the table and the ledger.

Hand verification to **verifier** sub-agents, run in parallel:

- **How many**: one per ~5 findings, at least 2 and at most 5. Give each a cohesive batch (findings in the same files or feature), so it reads related code once.
- **Model**: in Claude Code, Sonnet 5.5 at high effort. In Codex, Sol 6.2 at high effort. Elsewhere, the host's closest equivalent. Without sub-agents, do the verification yourself and say so.
- **Brief**: the branch, the base ref, the HEAD sha, the paths of the context files from step 1, its findings quoted verbatim, and the *Verifier brief* below. Verifiers read and report; they never edit, commit or run anything that changes state.

When the reports come back, decide per finding whether to **trust** the verifier or **re-check** it yourself by opening the cited code. Re-check when any of these holds:

- the verdict is `UNSURE`, or the evidence lacks a `file:line` and a quote;
- the verdict is `INVALID`, or the consequence would make it FIX;
- the finding touches security, access control, data or money;
- the verifier's claim contradicts the review, or another verifier.

Trust the rest. In the table, mark each finding `checked` (you re-checked) or `verifier` (trusted). Never fix a finding nobody has confirmed.

Then check each finding against the ledger. A finding that matches an entry (same place, same problem, wording may differ) takes that entry's ruling, marked `decided #n`, unless `git diff <entry's sha> -- <file>` touches the cited code. If it does, the old ruling is stale: triage the finding again.

## 4. Triage

For every finding still open, answer the **consequence** question: *if this merges as is, what concretely breaks, and for whom?* A real consequence names a failure a user, the data, or the next developer will actually hit. "Harder to read", "could be cleaner" and "might matter later" are not consequences.

Put each finding in exactly one bucket:

- **FIX**: it has a consequence. Typical cases: wrong or lost data, a security or access-control hole, a broken build, setup or migration, behaviour that contradicts the spec or `PRODUCT.md` in a way users see, a destructive capability nobody asked for, or a hard rule from step 1 whose breach has a consequence.
- **ASK**: only the user can decide. Two sources of truth disagree (spec vs spec, spec vs ADR, spec vs glossary), the code deliberately departs from the spec, business or legal wording, renaming something other code or clients depend on. A spec conflict is ASK even when you see no consequence: put that reasoning in your recommendation.
- **FOLLOW-UP**: a real consequence, but too big for this PR. Use it when the fix is over ~30 lines or reaches files outside the diff. Also for refactors, duplication and performance work that is not yet user-visible.
- **IGNORE**: no consequence. One line saying why. This is the default for code smells ("possible Feature Envy", naming, data clumps, middle man and so on) and for anything the review itself calls minor. A smell moves to FIX only when it hides an actual bug, and then the bug is the finding.

A documented rule does not make a finding FIX by itself: a breach with no consequence is FOLLOW-UP or IGNORE.

## 5. Show the plan and stop

Output one table:

`# | finding | where | bucket | consequence or reason | checked by | est. size`

One row per finding; several follow-ups may still share one GitHub issue. Mark ledger matches `decided #n` and leave them out of the counts. Under the table, list each ASK with its options and your recommendation.

Stop and wait for the user's OK. They may approve part of it ("fix 1 and 3, make 2 a follow-up"); their changes win. Nothing in steps 6–7 happens before the OK, including creating issues.

## 6. Apply the approved plan

1. Write every decision into the ledger, with the current HEAD sha: FIX, IGNORE, INVALID, FOLLOW-UP, and the user's answer to each ASK.
2. **Follow-ups**: one GitHub issue each, with the finding, where it is, and why it was deferred. Run `gh issue list --search "<key words>" --state all` first and reuse an existing issue instead of opening a duplicate. Record the issue number in the ledger. Without `gh` or a GitHub remote, output ready-to-paste issue text instead.
3. **Fixes**: before the first edit, check that `git status` has no unrelated changes and that you are not on the default branch; if either fails, ask. Each fix is the smallest change that removes the consequence, with a test added or updated when it changes behaviour.
   - **Up to 3 FIX items, or fixes that share files**: make them yourself.
   - **4 or more FIX items in separate files**: hand them to **worker** sub-agents, same model rule as the verifiers. Give each worker a batch of fixes whose files no other worker touches, with the finding, the verifier's evidence and consequence, the context file paths, and the exact files it may edit. Workers edit only those files and never commit, stage, switch branches or spawn agents. Fixes that share files stay in one worker's batch.
   - **Review every worker diff yourself** against its finding: it removes the named consequence, stays inside its files, and adds nothing else. Correct it yourself, or send it back once with what is wrong.
   - **Commit one finding at a time**, yourself: stage only that fix's files (or hunks), commit with a message that names the finding, and put the commit sha in the ledger.
4. Run the project's own checks (the scripts in `package.json`, `Makefile` or similar, or whatever `AGENTS.md` names). Report the real output, including failures.

## 7. Verdict

End with exactly one of:

- `READY TO MERGE`: every FIX is committed, checks pass, and no ASK is left open that blocks.
- `NOT READY`: list exactly what remains.

Then list the follow-up issues you created, with links.

Last, print the next round, so a fresh session can pick it up:

- **No behaviour FIX this round** (none, or only docs, comments and wording): `No further review needed.` Another full review would only sample new smells from the same diff.
- **Otherwise**: `Next review: /code-review <sha>`, where `<sha>` is the HEAD this round was triaged at (the ledger's `sha` for these rows). It covers only this round's fix commits, which is where new bugs come from. Never suggest re-reviewing from the base branch: a large diff never comes back clean, because each review reports only a sample of it.

One review, one triage, one fix pass. If the user re-runs the review, triage it the same way: the ledger keeps decided findings decided, and READY TO MERGE stands once no new FIX appears.

## Verifier brief

> You are verifying code review findings on the current HEAD; you do not decide what gets fixed. Read the context files first. For each finding, open the cited code and its callers, and answer:
>
> - **verdict**: `REAL`, `INVALID` (stale or wrong) or `UNSURE`.
> - **evidence**: `file:line` and a short quote of the code that settles it. For `INVALID`, the code that disproves it.
> - **consequence**: if this merges as is, what concretely breaks, and for whom, traced through the code (for example, the earlier query that already filters by company, or the caller that passes bad input). "None found" is a valid answer; say what you checked.
> - **spec conflict**: yes or no. Yes when the code departs from the spec, or two sources of truth disagree; quote both.
>
> Read only: never edit, commit, or run anything that changes state. One block per finding, in the order given. Under 150 words per finding.

## Ledger format

```markdown
# Review ledger: <branch>

| # | finding | where | bucket | decision | sha |
| --- | --- | --- | --- | --- | --- |
| 1 | Invoice query skips company filter | server/invoices.ts:42 | FIX | fixed in a1b2c3d | 9f8e7d6 |
| 2 | `data` is a vague name | server/export.ts:10 | IGNORE | local var, 3 lines | 9f8e7d6 |
| 3 | CSV helper duplicated | server/export.ts, reports.ts | FOLLOW-UP | #142 | 9f8e7d6 |
| 4 | Spec says "delete", ADR says "scrap" | spec §3 | ASK | user: keep "scrap" | 9f8e7d6 |
```

`sha` is HEAD when the decision was made. Append rows; never rewrite earlier ones, except to add a fix commit to a FIX row.
