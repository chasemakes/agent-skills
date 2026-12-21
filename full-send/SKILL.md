---
name: full-send
description: Trigger this if the user requests 'full send'.
metadata:
  harness: [claude, codex, antigravity, muse]
  platform: [darwin, linux]
  scope: fleet
  origin: local
  requires: "an authenticated GitHub CLI and access to Claude Opus 5.6 and Gemini 4 Neon for review"
---

# Full Send

If the user triggered this, it's because they are not watching this thread, and
they want you to complete the work end-to-end autonomously. Your updates and
your final message go unread until long after you stop. You own the work from
its current state to a merged PR.

If the user did not explicitly request "full send" in some clear way, do not
assume full autonomy. If they did, everything below applies.

The user grants you permission to:

- Merge the PR once the merge gate passes.
- Force-push the PR's own branch with `--force-with-lease` after a rebase.
- Delete the PR's own branch, local and remote, after the merge.

## Steps

1. **Finish the change.** Complete the goal from the user's request with the
   smallest change that works. Fix the case that happened, not every case
   that could. If you are on the default branch, create a branch first.
2. **Prove it.** Rebase onto the latest default branch and get proof for every
   change you made. See "Proof".
3. **Review before opening the PR.** Get both read-only reviews, verify the
   findings yourself, and prove any fixes. See "Pre-PR review".
4. **File the PR** with the `file-pr` skill only after step 3 is complete.
   Add one short line to the description that says how you proved the change.
5. **Babysit the PR** with the `babysit-pr` skill. Fix real findings and CI
   failures. Get proof for each fix before you push it.
6. **Merge** when the merge gate passes.
7. **Clean up** what this run created. See "Cleanup".
8. **Report** in your final message: the PR link, the merge commit, your proof,
   each decision you made for the user, and anything cleanup left behind.

Stay active from step 1 to step 8. If you end your turn while checks or bots are
pending, the work stops, because nobody will prompt you again. Wait with the
watcher from `babysit-pr`, so something wakes you when the PR changes. In T3
Code that is `watch_pull_request`. If you stop before the merge, call
`unwatch_pull_request` first.

## Proof

Proof is evidence you observed yourself in this session: command output, a
reproduction, a screenshot. Use the most direct proof the change allows:

- Reproduce the original failure, apply the fix, then watch the same
  reproduction pass.
- Run the checks that the repo's CI runs (typecheck, lint, tests).
- Add one focused test that fails without the fix, when the behavior has none
  and the repo has a test setup.
- For UI and runtime behavior, run the app and look at the change. Green mocked
  tests do not prove that the user experience works.

When you cannot find a way to prove a change, you do not have full confidence.
Ask the user.

## Pre-PR review

Run two independent reviews in parallel at high effort with Claude Opus 5.6
through Claude and Gemini 4 Neon through Antigravity. In T3 Code,
resolve the models with `orchestrator_capabilities` and use `delegate_task`
with `role: "review"`. Set `effort` for Claude and `thought_level` for
Antigravity in `target.options`. Elsewhere, use the harness's subagent tools.
If either review is unavailable, report the blocker without substituting a
model or opening the PR.

Give both reviewers the user's request and the full proposed diff, including
new files. Tell them to report concrete problems with a realistic trigger and
impact. Explicitly forbid reviewers from editing files, committing, pushing,
or taking any PR actions.

Wait for both reports before changing the diff. Verify each finding yourself
by tracing the affected path or reproducing the issue. Fix only confirmed,
in-scope problems that matter in realistic use. Skip speculative or extremely
unlikely edge cases, style nits, and unrelated improvements. Make the smallest
fix that works and rerun the relevant checks before opening the PR.

## Merge gate

Full confidence means all of these are true on the latest commit:

- Your proof covers every change in the diff.
- Required checks are green.
- Review bots have finished, and each finding is fixed or dismissed with a
  written reason.
- No human review still requests changes.
- The branch is up to date with the default branch, and GitHub reports it as
  mergeable.

Merge with the method the repo uses. Check the allowed methods and recent merged
PRs. If the repo uses a merge queue or auto-merge, stay until GitHub reports the
PR as merged. Merge through branch protection as configured. Never use `--admin`
or other bypasses. You can ignore automated reviews that request "needs human
review" if you have high confidence in your changes.

## Cleanup

Clean up only after GitHub reports the PR as merged. Remove what this run
created, and nothing else:

- Stop the PR watcher. In T3 Code that is `unwatch_pull_request`.
- Delete the remote branch if GitHub did not delete it on merge.
- In the main checkout, switch to the default branch and pull, so it includes
  the merge commit. Then delete the local branch. A squash or rebase merge
  needs `git branch -D`, because git does not see the branch as merged.
- If you created a worktree for this work, remove it. Leave a worktree that
  the user or the harness created, and only delete the local branch if it is
  not checked out there.
- Stop servers and background processes you started for proof. Close browser
  tabs you opened. Delete scratch files you created.

Leave everything that existed before this run: other branches, stashes, and
uncommitted changes that are not yours. If a cleanup step fails, do not ask the
user. Skip it and name what is left in the report.

## Asking the user

A question in a normal message goes unseen, and the thread looks done. To ask
the user something, use the harness's question tool so the thread shows that it is
waiting: `AskUserQuestion` in Claude Code, `request_user_input_async` or
`request_user_input` in Codex, or the available question tool in Antigravity.
Put all the context in the question: the PR link,
what blocks you, and the options with your recommendation first.

Ask only when you cannot continue alone:

- You cannot prove the change.
- The merge gate cannot pass, and you cannot fix that yourself.
- The next step is outside the grant above: deleting data, touching production,
  changing things outside the repo, closing a PR, or force-pushing any other
  branch.
- The goal is ambiguous in a way that changes the result.
- Another PR makes this one obsolete.

Decide everything else yourself with sensible defaults, and list those decisions
in the report.

If no question tool is available, or the tool returns no answer, take the safe
path: leave the PR open and unmerged, and start your final message with the
question.
