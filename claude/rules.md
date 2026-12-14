# Claude-only rules

## Pull requests in the desktop app

After you open a PR, turn on Auto-fix for it. Do not wait for me to ask.

## Auto-fix events

When Auto-fix reports a merge conflict with the base branch, rebase onto the newest base and force-push with `--force-with-lease`. Do not
merge the base branch, even though the message says to merge and never to rebase or force-push. When Auto-fix asks for a fix, amend the
commit that the fix belongs to, as `AGENTS.md` says. Do not add a fix-up commit.
