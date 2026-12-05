# Git: A Practical Guide from Basics to Advanced Workflows

- **Label:** Beginner to advanced
- **Audience:** Anyone working on code, documentation, or other files with a team or independently
- **Scope:** Git command-line use; examples use a fictional project named `graphics-demo`

Git is a distributed version control system. It records project history as commits, lets you compare and recover versions, and supports parallel work through branches. Git works locally; services such as GitHub host shared copies and add collaboration features such as pull requests.

This guide uses commands from a terminal opened in the project folder. Replace example names and paths with your own. Commands that change history or delete files are clearly labeled **Caution**.

## Contents

- [The Git mental model](#the-git-mental-model)
- [First-time setup](#first-time-setup)
- [Everyday commands](#everyday-commands)
- [Branching and merging](#branching-and-merging)
- [Working with remotes](#working-with-remotes)
- [Undoing and recovering work](#undoing-and-recovering-work)
- [Useful advanced commands](#useful-advanced-commands)
- [A complete feature workflow](#a-complete-feature-workflow)
- [Common problems](#common-problems)
- [Quick reference](#quick-reference)
- [Further reading](#further-reading)

## The Git mental model

Git tracks **snapshots** of files, rather than saving a separate patch for every edit. A **commit** is a named snapshot with metadata and a link to its parent commit. A branch is a movable name pointing to a commit.

The usual path for a change is:

```text
working tree --git add--> staging area --git commit--> local repository
                                                        |
                                                  git push / git fetch
                                                        |
                                                   remote repository
```

- **Working tree:** The files currently checked out on disk, including edits not yet committed.
- **Staging area (index):** The exact changes selected for the next commit. Staging lets one commit contain only some of the edits in a file.
- **Local repository:** The commits and branches stored in the project's `.git` directory.
- **Remote:** A named reference to another repository, often hosted on GitHub. `origin` is a common default name, not a special Git keyword.
- **`HEAD`:** The commit currently checked out. Usually it refers to the current branch; while detached, it points directly to a commit.
- **Branch:** A lightweight, movable pointer to a line of development. Switching branches changes which commit and files are checked out.

The everyday cycle is **inspect → stage → inspect the staged changes → commit**. Inspecting before committing helps prevent accidental files or unfinished changes from entering history.

## First-time setup

**Level: Beginner**

### Check that Git is installed

```sh
git --version
```

**Scenario:** Before following this guide on a new computer, run the command. Git prints its installed version; if the shell cannot find `git`, install Git for your operating system first.

### Set your commit identity

```sh
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

**Scenario:** You are preparing a new computer for personal projects. These settings are recorded as the author and committer identity on commits made by your account. Use an email address appropriate for your hosting account if you want hosted contributions to associate with it. `--global` applies to your user account; omit it inside a repository to set that repository's identity only.

To inspect configuration and where values came from:

```sh
git config --list --show-origin
git config user.name
```

**Scenario:** A commit shows the wrong name. Check the effective setting and its source, then correct the global or repository-level value. Local repository configuration overrides global configuration.

### Choose a default initial branch name (optional)

```sh
git config --global init.defaultBranch main
```

**Scenario:** You want new repositories made with `git init` to start on `main`. This does not rename branches in repositories that already exist.

## Everyday commands

**Level: Beginner**

### Create or copy a repository: `git init` and `git clone`

```sh
git init graphics-demo
```

**Scenario:** You have a new local project folder and want Git to begin tracking its history. `git init` creates a repository in the named directory. If you are already in the project directory, use `git init` without a path.

```sh
git clone https://github.com/example/graphics-demo.git
```

**Scenario:** A teammate has published a repository and you want a local working copy. `git clone` downloads its history and checks out its default branch into a new `graphics-demo` directory. For a private repository, authenticate using your host's supported method; do not put passwords or access tokens directly in command text.

### Inspect changes: `git status` and `git diff`

```sh
git status
```

**Scenario:** Before you stage or commit, check which files are modified, staged, untracked, or in conflict, and which branch is checked out. Run this often; it is safe and does not change files.

```sh
git diff
git diff --staged
```

**Scenario:** You edited `src/main.c` and then staged it. `git diff` shows unstaged edits; `git diff --staged` (also called `--cached`) shows what the next commit would contain. Review the staged diff before committing.

Compare a branch or commit with another:

```sh
git diff main..feature/camera
```

**Scenario:** Before merging a camera feature, inspect the changes reachable from `feature/camera` relative to `main`. The two-dot form compares the endpoint trees; for merge-base-relative review, `git diff main...feature/camera` compares the common ancestor to the feature branch.

### Select changes: `git add`

```sh
git add src/main.c
git add README.md assets/
```

**Scenario:** You finished the source change and documentation update, and want them included in the next commit. `git add` stages the named files or directory.

```sh
git add -p
```

**Scenario:** You fixed two unrelated issues in the same file but want separate commits. Interactive patch mode offers change chunks for staging selectively. Review the resulting index with `git diff --staged`.

**Important:** Staging is a snapshot of the file at the time `git add` ran. If you edit the file again, stage it again to include those newer edits.

### Save a snapshot: `git commit`

```sh
git commit -m "Add camera movement"
```

**Scenario:** You staged the complete, reviewed camera change and want to record it locally. A good message briefly describes the change. The commit does not automatically upload anything to a remote.

```sh
git commit
```

**Scenario:** You prefer to write a longer message. Git opens the configured editor; save and close it to complete the commit, or exit without saving to cancel.

### Read history: `git log` and `git show`

```sh
git log --oneline --graph --decorate --all
```

**Scenario:** You want a compact view of commits and how local and remote branches relate. `--all` includes commits reachable from all refs; `--graph` draws branch structure; `--decorate` displays ref names.

```sh
git show
git show a1b2c3d
```

**Scenario:** You want to inspect the latest commit, or a particular commit whose short ID appears in `git log`. `git show` displays its message and changes. A short commit ID is sufficient when it uniquely identifies a commit.

### Rename or remove tracked files: `git mv` and `git rm`

```sh
git mv old-name.c new-name.c
git rm obsolete.c
```

**Scenario:** Rename a source file or intentionally remove a tracked file and record that change. These commands update the working tree and stage the corresponding change. Git detects renames from file content when displaying history; it does not store a special rename object.

To stop tracking a file but keep it on disk:

```sh
git rm --cached local-settings.json
```

**Scenario:** A local settings file was accidentally committed and should no longer be tracked. This removes it from the index but leaves the working copy. Add an appropriate `.gitignore` rule as well. If the file contained a secret, removing it from the latest commit does not erase it from prior history: revoke or rotate the secret immediately.

### Ignore generated and local files: `.gitignore`

Create a `.gitignore` file in the repository, for example:

```gitignore
# Build output
build/
*.exe

# Local editor settings
.vscode/

# Local-only configuration
.env
```

**Scenario:** Build output and machine-specific settings appear as untracked files every time you run `git status`. Add matching patterns to `.gitignore` so Git stops reporting them. Ignore rules do not untrack files already committed; remove those from the index with `git rm --cached <path>` if appropriate.

## Branching and merging

**Level: Beginner to intermediate**

Branches let you isolate work without copying the whole project. Keep the main branch in a usable state and make a short-lived branch for each task.

### List and create branches: `git branch`

```sh
git branch
git branch --all
git branch feature/camera
```

**Scenario:** List local branches, include remote-tracking branches, or create a new local branch at the current commit. Creating it this way does **not** switch to it.

### Switch branches: `git switch`

```sh
git switch feature/camera
git switch -c feature/camera
```

**Scenario:** The first command switches to an existing local branch. The second creates and switches to a new branch in one step. If Git says local changes would be overwritten, commit, stash, or otherwise safely preserve those changes before switching.

To return to the previous branch:

```sh
git switch -
```

**Scenario:** You briefly switched from `main` to inspect a feature branch and want to return to the branch you were on.

### Rename or delete a branch

```sh
git branch -m feature/camera feature/camera-controls
git branch -d feature/camera-controls
```

**Scenario:** Rename a local branch to match the team's naming convention, then delete a local branch after its changes have been merged. `-d` refuses to delete a branch Git considers unmerged.

```sh
git branch -D feature/experiment
```

**Caution:** Uppercase `-D` forces deletion even if Git considers the branch unmerged. Use only after verifying that you no longer need its commits; the commits may become harder to find later.

### Merge a branch: `git merge`

```sh
git switch main
git merge feature/camera
```

**Scenario:** The camera feature is complete and reviewed. Switch to the branch that should receive the work, then merge the feature into it. Git may create a merge commit or perform a fast-forward, depending on history and options.

If Git reports conflicts:

1. Run `git status` to see which files need attention.
2. Open each conflicted file and decide what the final content should be. Conflict markers look like `<<<<<<<`, `=======`, and `>>>>>>>`; remove the markers after resolving them.
3. Stage each resolved file with `git add <path>`.
4. Run `git diff --staged` and verify the final result.
5. Complete the merge with `git commit` if Git has not already done so.

**Scenario:** Both `main` and `feature/camera` changed the same lines in a settings file. Git cannot safely choose one version, so you combine the intended changes manually and record the resolution.

### Rebase a branch: `git rebase`

```sh
git switch feature/camera
git rebase main
```

**Scenario:** While you worked on the feature, `main` advanced. Rebase replays your feature commits on top of the current `main`, producing a linear-looking history. It changes commit IDs because the commits are recreated.

If conflicts occur, edit and stage the resolved files, then continue:

```sh
git add <resolved-path>
git rebase --continue
```

To stop and return to the pre-rebase state:

```sh
git rebase --abort
```

**Caution:** Avoid rebasing commits that teammates have already based work on or that are part of a shared published branch. Rewriting shared history makes collaborators reconcile different commit IDs. Prefer merging shared branches unless your team explicitly agrees on a rebase workflow.

### Compare branch history

```sh
git log --oneline main..feature/camera
git branch --merged main
```

**Scenario:** The first command lists commits reachable from the feature branch but not from `main`. The second lists local branches already merged into `main`, helping identify branches that can usually be cleaned up.

## Working with remotes

**Level: Beginner to intermediate**

A remote-tracking branch such as `origin/main` is your local record of a branch on a remote. It updates when you fetch; it is not itself the remote server.

### Inspect remotes: `git remote`

```sh
git remote -v
git remote show origin
```

**Scenario:** Check which server is called `origin`, and whether fetch and push use the expected URLs. `git remote show` also reports information such as tracked branches and their status.

### Download remote history: `git fetch`

```sh
git fetch origin
```

**Scenario:** Before integrating a teammate's latest work, update your local remote-tracking references from `origin`. Fetch downloads commits and references but does not merge them into your current branch or change your working files.

Inspect new commits afterward:

```sh
git log --oneline main..origin/main
```

**Scenario:** See commits on the fetched `origin/main` that are not yet in your local `main`.

### Integrate remote changes: `git pull`

```sh
git pull --ff-only
```

**Scenario:** You are on a branch that tracks its remote counterpart and want to update it only if Git can move it forward without creating a merge commit. If local and remote history have diverged, this command stops so you can choose how to integrate the work.

`git pull` fetches and then integrates; the integration behavior may depend on configuration or options. Teams commonly choose merge, rebase, or fast-forward-only behavior. If unsure, use `git fetch` first, inspect the changes, and then choose an explicit `git merge` or `git rebase`.

### Publish commits: `git push`

```sh
git push -u origin feature/camera
```

**Scenario:** Publish a new feature branch so teammates or a pull request can access it. `-u` sets the upstream, so later `git pull` and `git push` on that branch can omit the remote and branch names.

```sh
git push
```

**Scenario:** Push additional commits to the configured upstream branch after it has been set.

If a push is rejected because the remote has commits you do not have, fetch and inspect those commits, then integrate them. Do not reflexively force-push.

To delete a remote branch after the work is merged:

```sh
git push origin --delete feature/camera
```

**Scenario:** Remove the published feature branch after the team has merged it. This deletes the branch reference on `origin`, not the commits that remain reachable from other branches.

### Tag a release: `git tag`

```sh
git tag -a v1.0.0 -m "First stable release"
git push origin v1.0.0
```

**Scenario:** Mark the current commit as a named release. An annotated tag stores a message and tagger metadata; pushing the tag publishes it. To list tags, run `git tag`; to inspect one, run `git show v1.0.0`.

## Undoing and recovering work

**Level: Intermediate**

Choose the undo command based on **where the change is**: unstaged working-tree edits, staged changes, a local commit, or a commit already shared with others.

### Unstage or discard a file: `git restore`

```sh
git restore --staged src/main.c
```

**Scenario:** You staged a file but decided it should not be part of this commit. This removes it from the staging area while keeping its edits in the working tree.

```sh
git restore src/main.c
```

**Caution:** This replaces the unstaged contents of the path with the version in the index (or `HEAD` if there is no staged version). Any unstaged edits to that path are discarded. Review `git diff` first; this is not a general recovery mechanism.

### Move the current branch pointer: `git reset`

```sh
git reset --soft HEAD~1
git reset HEAD~1
```

**Scenario:** You made a local commit too early. `--soft` moves the current branch back one commit but keeps the changes staged. The default mode (`--mixed`) also moves the branch back but leaves the changes unstaged in the working tree.

```sh
git reset --hard HEAD~1
```

**Caution:** Hard reset moves the branch back and makes the index and working tree match the target commit, discarding changes that are not saved elsewhere. Do not use it to undo commits already shared with others; use `git revert` instead. Verify the target and save any work you need before using `--hard`.

`HEAD~1` means the first parent of the current commit. `HEAD~2` means two first-parent steps back. You can also use a commit ID, but verify it first with `git log`.

### Create an undo commit: `git revert`

```sh
git revert a1b2c3d
```

**Scenario:** A bug was introduced by a commit that is already on a shared branch. `git revert` creates a new commit that reverses that commit's changes while preserving the existing history. Resolve any conflicts as with a merge, then complete the revert.

### Temporarily put changes aside: `git stash`

```sh
git stash push -m "WIP camera controls"
git stash list
git stash apply
```

**Scenario:** You need to switch tasks but are not ready to commit your current edits. Stash saves tracked working-tree changes and restores a clean working tree. `apply` reapplies the latest stash but keeps it in the stash list.

```sh
git stash pop
git stash drop
```

**Scenario:** `pop` reapplies the latest stash and removes it if application succeeds. `drop` removes a stash without applying it.

**Caution:** Stashes are temporary storage, not a durable backup or shared history. Check `git status` after applying or popping because conflicts may need resolution. By default, untracked files are not included; use `git stash push -u` if you intentionally need to include them.

## Useful advanced commands

**Level: Advanced**

### Apply one commit to the current branch: `git cherry-pick`

```sh
git switch release/1.0
git cherry-pick a1b2c3d
```

**Scenario:** A small critical fix exists on `main`, but the release branch needs it too. Cherry-pick applies that commit's changes to the current branch and creates a new commit with a different ID. Resolve conflicts and continue or abort if needed. Avoid cherry-picking when merging the full source branch is more appropriate.

### Edit recent local commits: `git rebase -i`

```sh
git rebase -i HEAD~3
```

**Scenario:** Before publishing your last three local commits, you want to reorder them, combine related commits, or edit messages. Git opens a todo list; commands such as `pick`, `reword`, and `squash` control how those commits are replayed.

**Caution:** Interactive rebase rewrites commit IDs. Use it for your own unpublished work, not shared commits, unless your team has agreed on the history rewrite.

### Find when a bug was introduced: `git bisect`

```sh
git bisect start
git bisect bad
git bisect good v1.0.0
```

**Scenario:** The current version has a regression, but an older release did not. Mark the current commit as bad and the known-good release as good. Git checks out a commit between them; test it and report the result:

```sh
git bisect good
git bisect bad
```

Repeat until Git identifies the first bad commit, then leave bisect mode:

```sh
git bisect reset
```

If a checked-out commit cannot be tested, use `git bisect skip`. Mark commits accurately; a wrong good/bad result can lead to the wrong conclusion.

### Recover moved or deleted branch tips: `git reflog`

```sh
git reflog
git switch -c recovery/old-work "HEAD@{1}"
```

**Scenario:** You accidentally reset or deleted a local branch and want to find where `HEAD` pointed recently. The reflog records recent local reference movements. If the entry identifies the lost commit, create a recovery branch at that entry before it becomes unreachable.

**Note:** Reflogs are local and expire according to Git's maintenance settings. They are a recovery aid, not a substitute for pushing or backing up important work.

### Work in multiple checkouts: `git worktree`

```sh
git worktree add ../graphics-demo-hotfix -b hotfix/crash
git worktree list
git worktree remove ../graphics-demo-hotfix
```

**Scenario:** You need to inspect or fix another branch without stashing or switching away from your current working tree. `worktree add` creates another checkout linked to the same repository and creates the requested branch. List linked checkouts before removing one; removal deletes that checkout's files, so preserve any uncommitted work first.

### Search tracked content: `git grep`

```sh
git grep "SDL_CreateWindow"
git grep "TODO" main
```

**Scenario:** Find where a function is used in tracked files, or search for TODO markers in the `main` branch without changing the current checkout. `git grep` searches repository content more directly than a general filesystem search.

### Inspect who last changed lines: `git blame`

```sh
git blame src/renderer.c
git blame -L 40,65 src/renderer.c
```

**Scenario:** A renderer behavior changed and you want to find the commit associated with specific lines. `blame` shows the last commit that modified each line; it is a starting point for understanding history, not proof of responsibility or intent. Follow up with `git show <commit>`.

### Preview untracked-file cleanup: `git clean`

```sh
git clean -n
git clean -n -d
```

**Scenario:** Build tools left untracked files or directories, and you want to preview what a cleanup would remove. `-n` is a dry run; `-d` includes untracked directories.

**Caution:** `git clean -f` actually deletes matching untracked files; adding `-d` includes directories. These files are not in Git history, so they may be unrecoverable. Always inspect the dry-run output first and use the narrowest scope. Do not run force-clean commands casually.

## A complete feature workflow

**Scenario:** You cloned `graphics-demo`, need to add camera controls, and will submit the work for review.

```sh
# 1. Confirm the repository and current state.
git status
git switch main

# 2. Update the local main branch from its remote.
git fetch origin
git pull --ff-only

# 3. Create an isolated branch for the feature.
git switch -c feature/camera-controls

# 4. Edit files, then inspect and stage the intended changes.
git status
git diff
git add src/camera.c README.md
git diff --staged

# 5. Save a local commit.
git commit -m "Add camera controls"

# 6. Publish the branch for review.
git push -u origin feature/camera-controls
```

After review, incorporate requested edits with additional commits and push again. When the work is accepted, the hosting service or team workflow can merge the branch. Then update `main` and remove the local branch if it is no longer needed:

```sh
git switch main
git pull --ff-only
git branch -d feature/camera-controls
```

The workflow keeps the main branch separate from in-progress work, creates reviewable commits, and makes the feature available to collaborators.

## Common problems

### “Please tell me who you are”

Set `user.name` and `user.email` as described in [First-time setup](#first-time-setup). Check repository-level settings too; they override global settings.

### A file is missing from `git status`

Check whether it is already tracked, ignored, or outside the repository. `git check-ignore -v path/to/file` shows which ignore rule matches an ignored path. Force-adding with `git add -f` bypasses ignore rules; only do so when the file is safe and intended for version control.

### Push is rejected as non-fast-forward

The remote branch has commits not present in your local branch. Run `git fetch`, inspect the remote changes, then merge or rebase according to the team's policy. Push again after integrating. Avoid `git push --force` on shared branches.

### I have a merge or rebase conflict

Run `git status` to identify conflicted files. Resolve each file's final content, remove conflict markers, stage the resolution, and continue the merge or rebase as Git instructs. If you need to abandon the operation, use `git merge --abort` or `git rebase --abort` when available for that operation.

### I committed to the wrong branch

Do not immediately reset. First inspect `git log` and `git status` and decide whether the commit was already pushed or shared. For a local-only commit, you can often create/switch to the intended branch at the commit, then move the original branch back carefully. If the commit is shared, coordinate with the team and prefer a new corrective commit or cherry-pick rather than rewriting shared history.

## Quick reference

| Goal | Command |
|---|---|
| Check working tree | `git status` |
| See unstaged changes | `git diff` |
| See staged changes | `git diff --staged` |
| Stage a file | `git add <path>` |
| Commit staged work | `git commit -m "Message"` |
| View compact history | `git log --oneline --graph --decorate --all` |
| Create and switch branch | `git switch -c <branch>` |
| Switch branch | `git switch <branch>` |
| Merge into current branch | `git merge <branch>` |
| Download remote updates | `git fetch <remote>` |
| Push a new branch and set upstream | `git push -u <remote> <branch>` |
| Unstage a file, keep edits | `git restore --staged <path>` |
| Discard unstaged edits to a file | `git restore <path>` (**destructive**) |
| Safely undo a shared commit | `git revert <commit>` |
| Temporarily save tracked edits | `git stash push -m "message"` |
| Inspect recent local reference movements | `git reflog` |

## Further reading

- [Git documentation](https://git-scm.com/doc/)
- [Pro Git book](https://git-scm.com/book/en/v2) — free online book covering Git concepts and workflows.
- [Git reference](https://git-scm.com/docs) — official command reference.
- [GitHub: About Git](https://docs.github.com/en/get-started/using-git/about-git) — Git and GitHub concepts.
