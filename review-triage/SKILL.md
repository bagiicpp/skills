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

Open the cited file and line on the current HEAD and confirm the problem is real. A finding that is stale or wrong is `INVALID`, with one line of evidence. Never fix a finding you have not confirmed.

Then check it against the ledger. A finding that matches an entry (same place, same problem, wording may differ) takes that entry's ruling, marked `decided #n`, unless `git diff <entry's sha> -- <file>` touches the cited code. If it does, the old ruling is stale: triage the finding again.

## 4. Triage

For every finding still open, answer the **consequence** question: *if this merges as is, what concretely breaks, and for whom?* A real consequence names a failure a user, the data, or the next developer will actually hit. "Harder to read", "could be cleaner" and "might matter later" are not consequences.

Put each finding in exactly one bucket:

- **FIX**: it has a consequence. Typical cases: wrong or lost data, a security or access-control hole, a broken build, setup or migration, behaviour that contradicts the spec or `PRODUCT.md` in a way users see, a destructive capability nobody asked for, or a hard rule from step 1 whose breach has a consequence.
- **ASK**: only the user can decide. Two sources of truth disagree (spec vs ADR, spec vs glossary), business or legal wording, renaming something other code or clients depend on.
- **FOLLOW-UP**: a real consequence, but too big for this PR. Use it when the fix is over ~30 lines or reaches files outside the diff. Also for refactors, duplication and performance work that is not yet user-visible.
- **IGNORE**: no consequence. One line saying why. This is the default for code smells ("possible Feature Envy", naming, data clumps, middle man and so on) and for anything the review itself calls minor. A smell moves to FIX only when it hides an actual bug, and then the bug is the finding.

A documented rule does not make a finding FIX by itself: a breach with no consequence is FOLLOW-UP or IGNORE.

## 5. Show the plan and stop

Output one table:

`# | finding | where | bucket | consequence or reason | est. size`

Mark ledger matches `decided #n` and leave them out of the counts. Under the table, list each ASK with its options and your recommendation.

Stop and wait for the user's OK. They may approve part of it ("fix 1 and 3, make 2 a follow-up"); their changes win. Nothing in steps 6–7 happens before the OK, including creating issues.

## 6. Apply the approved plan

1. Write every decision into the ledger, with the current HEAD sha: FIX, IGNORE, INVALID, FOLLOW-UP, and the user's answer to each ASK.
2. **Follow-ups**: one GitHub issue each, with the finding, where it is, and why it was deferred. Run `gh issue list --search "<key words>" --state all` first and reuse an existing issue instead of opening a duplicate. Record the issue number in the ledger. Without `gh` or a GitHub remote, output ready-to-paste issue text instead.
3. **Fixes**: before the first edit, check that `git status` has no unrelated changes and that you are not on the default branch; if either fails, ask. Then, for each FIX in turn:
   - make the smallest change that removes the consequence;
   - add or update a test when the fix changes behaviour;
   - stage only that fix's files and commit, with a message that names the finding;
   - put the commit sha in the ledger.
4. Run the project's own checks (the scripts in `package.json`, `Makefile` or similar, or whatever `AGENTS.md` names). Report the real output, including failures.

## 7. Verdict

End with exactly one of:

- `READY TO MERGE`: every FIX is committed, checks pass, and no ASK is left open that blocks.
- `NOT READY`: list exactly what remains.

Then list the follow-up issues you created, with links.

One review, one triage, one fix pass. If the user re-runs the review, triage it the same way: the ledger keeps decided findings decided, and READY TO MERGE stands once no new FIX appears.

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
