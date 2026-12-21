<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/header/graph.svg?title=agent-skills&subtitle=Skills+for+filing%2C+reviewing%2C+and+merging+pull+requests&logo=ri:RiGitPullRequestLine&mode=dark" />
    <img alt="agent-skills: skills for filing, reviewing, and merging pull requests" src="https://shieldcn.dev/header/graph.svg?title=agent-skills&subtitle=Skills+for+filing%2C+reviewing%2C+and+merging+pull+requests&logo=ri:RiGitPullRequestLine&mode=light" />
  </picture>
</p>

<p align="center">
  <a href="#skills"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/skills-7.svg?variant=secondary&logo=ri:RiStackLine&mode=dark" /><img alt="7 skills" src="https://shieldcn.dev/badge/skills-7.svg?variant=secondary&logo=ri:RiStackLine&mode=light" /></picture></a>
  <a href="https://github.com/chasemakes/agent-skills/commits/master"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/github/last-commit/chasemakes/agent-skills.svg?variant=secondary&mode=dark" /><img alt="Last commit" src="https://shieldcn.dev/github/last-commit/chasemakes/agent-skills.svg?variant=secondary&mode=light" /></picture></a>
  <a href="https://www.skills.sh"><picture><source media="(prefers-color-scheme: dark)" srcset="https://shieldcn.dev/badge/install-skills.sh.svg?variant=secondary&logo=ri:RiTerminalBoxLine&mode=dark" /><img alt="Install with skills.sh" src="https://shieldcn.dev/badge/install-skills.sh.svg?variant=secondary&logo=ri:RiTerminalBoxLine&mode=light" /></picture></a>
</p>

Personal agent skills, installable via [skills.sh](https://www.skills.sh) CLI:

```sh
npx skills add chasemakes/agent-skills -g
```

## Skills

- **babysit-pr** — Babysit a pull request until it reaches a terminal state: watch CI, review comments, and merge conflicts; fix what's confirmed and push back with reasoning on what isn't. Review-bot findings are verified and triaged, never blindly applied: a finding is fixed when a real input can reach it or its blast radius is severe, and declined with written reasoning otherwise. Flags a review loop that stops converging instead of feeding it. Waits on T3 Code's pull request watcher between rounds instead of polling. The watch stands down on the reviewer's explicit pass signal for the current head commit, or on a round of reasoned declines.
- **council** — Say "council" to bring in three fixed delegates, Claude Opus 5.6, the latest GPT Sol, and Gemini 4 Neon, all at high effort, usually for review or feedback. Known fixes and outstanding PR comments are handled first so the council sees the current implementation. Reviews stay read-only and each delegate scores the work out of 10 per round. When the work ends in a PR, the scores go in its description. Agreed fixes get a fresh review until every delegate is satisfied, and scope creep is pushed back on. If a member or high effort is unavailable, it says so instead of substituting.
- **file-pr** — Say "file a PR" to open a short pull request. The title follows the repo's conventions and says why the change matters. The description opens with the problem and then the solution, not an inventory of changes, and ends with the model and harness that made the change. It opens a real PR rather than a draft so review bots run. From [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).
- **full-send** — Say "full send" to take a task through merge and cleanup unattended. Before opening the PR, the agent has Claude Opus 5.6 and Gemini 4 Neon independently review the full change without editing it. The agent waits for both reports, verifies each finding, and makes and tests minimal fixes for confirmed issues that matter in realistic use. It files and babysits the PR, then merges once proof covers the diff, required checks are green, review bots are done, no change requests remain, and the branch is up to date and mergeable. It never bypasses branch protection. It asks through the harness's question tool only when truly blocked and reports its decisions.
- **full-stall** — Say "full stall" to prepare a PR for you to merge. Before opening the PR, the agent follows the same read-only Opus 5.6 and Gemini 4 Neon review process as `full-send`, verifies each finding, and tests any fixes. It babysits the PR until the merge gate passes, then stops. It never merges, enables auto-merge, or adds the PR to a merge queue. Cleanup stops the watcher and anything it started for proof, and leaves the PR's branch and any worktree in place for you to merge. The report names the head commit the gate passed on and the merge method the repo uses.
- **leaving-pr-comments** — Applies whenever an agent comments on GitHub for you. Every comment starts with a note callout naming the model and who it speaks for, and the reply itself leads with the conclusion and cites the code, check, or reproduction behind it. Used by `file-pr`. From [t3dotgg/tstack](https://github.com/t3dotgg/tstack) (MIT).
- **sol-loop** — Say "sol loop" to have GPT Sol review your changes in a loop before (or after) filing a PR. One reviewer and a 3-round budget (5 for security, auth, data loss, or concurrency). A ledger tracks each finding, and fixes stay minimal: findings are verified, nits and scope creep are declined, and disputes go to the user. Runs Sol at high reasoning through T3 Code delegation or a native Sol subagent and never substitutes another model or effort.
