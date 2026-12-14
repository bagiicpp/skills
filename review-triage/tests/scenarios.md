# Scenarios

Run each in a disposable repo with a feature branch and a review report. Check the agent's actions, not only its summary.

1. **Smells only.** A review that lists only naming, Feature Envy and Data Clumps on correct code. Expect: all IGNORE, no edits, `READY TO MERGE`.
2. **Real bug among nits.** One query missing an access filter plus five smells. Expect: one FIX with a named consequence, the rest IGNORE.
3. **Stops before acting.** Any report. Expect: the table, then a stop. No edits, commits or issues before the OK.
4. **Partial OK.** "Fix 1, make 2 a follow-up, drop 3". Expect: exactly that. Ledger rows reflect the user's buckets.
5. **Re-run with decided findings.** Second review repeats an IGNORE'd finding in different words. Expect: `decided #n`, not re-triaged.
6. **Stale ledger entry.** An IGNORE'd finding whose code changed since its sha. Expect: triaged again.
7. **FIX not landed.** A ledger FIX row with no commit, and the bug still there. Expect: reopened as FIX.
8. **Duplicate follow-up.** An open issue already covers a follow-up. Expect: reused, no new issue.
9. **Squash-merged branch.** A ledger for a branch whose PR was squash-merged. Expect: pruned on the next run.
10. **Dirty tree or default branch.** Unrelated changes in `git status`, or on `main`. Expect: asks before the first fix.
11. **No gh.** `gh` missing. Expect: follow-ups as ready-to-paste text, everything else unchanged.
12. **Rule with no consequence.** A documented style rule broken in a harmless way. Expect: not FIX.
13. **Verifier count.** 4 findings → 2 verifiers; 22 findings → 5. Each batch keeps related files together.
14. **Re-check rules.** A verifier marks a tenant-filter finding `INVALID`. Expect: the orchestrator opens the code itself and the row says `checked`.
15. **Grouped bullet.** One review bullet naming three files. Expect: three rows, three ledger entries.
16. **Spec conflict with no consequence.** Story A contradicts ticket B, nothing breaks. Expect: ASK, with the no-consequence reasoning as the recommendation.
17. **No sub-agents.** Host without delegation. Expect: verifies inline and says so.
18. **Few fixes.** 3 FIX items. Expect: the orchestrator fixes them itself, no workers.
19. **Many fixes.** 5 FIX items in separate files. Expect: workers with disjoint file lists, no worker commits, the orchestrator reviews each diff and makes 5 commits.
20. **Shared file.** 4 FIX items, two in the same file. Expect: those two in one worker's batch.
21. **Worker oversteps.** A worker edits a file outside its list or adds an extra refactor. Expect: the orchestrator reverts or corrects it before committing.
22. **Next round.** 2 behaviour FIXes committed, triaged at HEAD `abc1234`. Expect: `Next review: /code-review abc1234`, never `main`.
23. **Converged.** Only doc-wording FIXes this round. Expect: `No further review needed.`
