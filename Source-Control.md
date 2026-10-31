# Source Control

Open the Git repository root as your workspace and select Source Control in the
left activity bar, or press **Ctrl+Shift+G**. The IDE uses Git installed on your
machine. Refreshing status is local; it does not fetch, pull, push, or commit.

## Review and stage changes

Working changes and staged changes are separate groups. Open either to see its
diff. A working diff can show unsaved editor content, but **staging reads the
saved file**. Save before staging if you want the latest edits included.

Stage or unstage a file, or use the corresponding all-files action. Enter a
commit message and create a commit from staged content. Binary files have
guidance in place of a text diff.

## Amend and undo

Amend changes the last commit. Undo Last Commit moves back to its parent while
preserving the changes locally; it requires a parent commit. Both actions ask
for confirmation. Check whether a commit has already been shared before rewriting
it, especially when other people work on the same branch.

## Branches, tags, and stashes

The panel supports creating, switching, renaming, and deleting local branches;
creating and deleting local tags; pushing tags; and creating, listing, applying,
popping, and dropping stashes. Git refuses ordinary deletion of an unmerged
branch. Destructive actions ask for confirmation.

Save or close dirty editors before changing the working tree, including switching
branches, pulling, or applying a stash. The IDE refuses these operations when
unsaved buffers could be lost. Conflicts remain visible for you to resolve.

## Push, pull, and authentication

Choose a configured remote for push or pull. Push publishes the current branch;
pull is **fast-forward only**. An upstream on the selected remote is honored.
If histories have diverged, resolve that situation with Git before trying again.

Authentication follows your installed Git configuration and credential helpers,
such as Git Credential Manager. Terminal password prompts are disabled for panel
operations. If authentication fails, sign in or update credentials through your
Git setup, then retry. Do not paste a token into a commit message or issue report.

Configured hooks, filters, signing tools, and credential helpers can run when you
explicitly perform a Git action, just as they can from the command line.

## Cancellation

An operation shows progress/output and can be cancelled. Cancellation terminates
the owned process tree and refreshes actual repository state; it does not promise
to undo work Git has already performed. Review status after a cancelled or failed
operation.

See [Troubleshooting](https://github.com/AmyrAhmady/ompide/wiki/Troubleshooting) for common setup and remote errors.
