# mgruesbeck.sh

## Branches, roadmap tabs and disk (standard workflow, all projects)

Disk space is critical: the dev machine is a 256 GB MacBook Air, and finished-but-unmerged branches and leftover worktrees have filled it before (Dec 2026: 41 worktrees here and in sibling projects held ~35 GB). Treat cleanup as part of shipping, not a chore for later.

Roadmap canvas: none yet. When this project gets one, put its link here.

- **One feature = one git branch = one tab on the roadmap canvas.** Give the branch and the tab the same name.
- **When a feature is approved and built**, in the same sitting: merge its branch into `master` and push; delete the branch locally and on GitHub (`git branch -d <b> && git push origin --delete <b>`); remove its worktree (`git worktree remove <path>`, then `git worktree prune`); and update the canvas so its mockups show the current state of the product, then delete that feature's tab.
- **Ready to merge** means the owner approved the feature and the project's checks and tests pass. Merge ready branches without waiting to be asked. If you can't tell whether a branch is ready, ask the owner, and don't let it sit.
- **Never lose work.** Never delete a branch or worktree that has unmerged commits or uncommitted changes. If it looks superseded, commit it and tag it `archive/<branch>-<YYYY-MM-DD>` first, then delete the branch.
- **Worktrees are expensive**: each one carries its own `node_modules` (~1 GB). Remove a worktree as soon as the agent using it finishes; don't leave detached-HEAD copies behind.
- **Before ending a session**, `git worktree list` and `git branch -a` should show only `master` plus work that's actually in progress, and `master` shouldn't be far ahead of `origin/master`.
