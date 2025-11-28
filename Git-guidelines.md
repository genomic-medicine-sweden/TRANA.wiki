Below are a couple of guidelines or "rules" to how to manage merges of branches while avoiding creating complicated situations with merge conflicts, diverged histories and more.

## Rule 1: Squash-merge (or Rebase) all PR branches into `dev`

When you want to merge a Pull Request branch to the `dev` branch, and if dev has progressed since you created your branch from it, you will need to either:

1. "Squash and merge" your PR into dev
  - That is, choose "Squash and merge" in the GitHub interface, when merging.
  - There is a drop-down on the merge-button where you can choose this.
2. Rebase your branch on dev again before merging to dev
  - This will potentially rewrite the history of your PR branch, meaning you will need to force-push it to the remote counterpart of the branch, so this option is only for if you are 100% certain of what you are doing.

## Rule 2: Only get things into main via dev

Never merge PR branches directly into main, as this will make main and dev diverge.

## Rule 3: Merge dev into main often

We encourage to merge dev into main frequently and making new patch releases, rather than piling up a lot of changes, as this otherwise makes people want to merge certain things directly to main (see Rule 2).

## Rule 4: Only do normal merge from dev to main - not rebase - and no squashing

Since main and dev will be up to date, they can be updated with a normal merge without even resulting in a merge-commit.

Do not rebase dev on main, since this introduces the risk that the committer field of the commits might change slightly, causing the commits to get different hashes, which in turn leads to diverged history between dev and main (even though the same code changes are in both).

Note: It is also very important NOT to do squashing between dev and main, since this causes potential history rewrite, which will make main and dev diverge.