# Review triage

Code reviews (for example Matt Pocock's `code-review` skill) always find something: code smells, naming, judgement calls. Chasing a clean report never ends.

This skill takes a review report and asks one question about each finding: **if this merges as is, what concretely breaks, and for whom?** Only findings with a real answer get fixed. The rest become GitHub issues, questions for you, or one-line dismissals.

## Install

```sh
npx skills add bagiicpp/skills --skill review-triage
```

## Use

Run your review, then call the skill yourself (it never triggers on its own):

```text
/review-triage
```

It reads the project's `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`, `GLOSSARY.md`, `PRODUCT.md` and similar docs, sends 2–5 read-only verifier sub-agents (Sonnet 5.5 high in Claude Code, Sol 6.2 high in Codex) to check each finding against the code, re-checks the risky ones itself, sorts each into **FIX / ASK / FOLLOW-UP / IGNORE**, shows you a table and waits. After your OK it opens the follow-up issues and fixes the FIX items (with worker sub-agents when there are 4 or more in separate files, each diff reviewed by the main agent), one commit per finding, then says `READY TO MERGE` or `NOT READY`.

## The ledger

Each branch gets a ledger of decided findings at `.git/review-ledger/<branch>.md`. It is never committed. When you re-run the review, findings already decided are not argued again, unless the code they point at has changed since. Ledgers for branches that are deleted, or whose PR is merged or closed, are removed on the next run.

Each triage ends with the next round: either `No further review needed.` or the exact `/code-review <sha>` to run in a fresh session. That review covers only the fix commits, not the whole branch again.

## Requirements

Git, and the `gh` CLI for creating issues and pruning ledgers of merged PRs. Without `gh`, follow-ups come out as ready-to-paste text.

## Testing

Manual cases in [`tests/scenarios.md`](tests/scenarios.md).
