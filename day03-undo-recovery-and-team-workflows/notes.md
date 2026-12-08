---
day: 3
core: C17
title: Undo, Recovery & Team Workflows
module: Git & GitHub
summary: Undo any Git mistake without making it worse. Choose between restore, reset and revert by asking whether the commit is shared, recover "lost" commits with the reflog, move a fix with cherry-pick, tag and publish a release, and see how real teams organise branches and repositories.
minutes: 55
free_questions: 3
---

# Notes

Everyone who uses Git makes mistakes with it. You commit the wrong file, delete the wrong branch, or push a change that breaks TE Kart's health check at 6 p.m. on a Friday. The mistake is rarely the problem. The problem is the panicked "fix" that comes next: a `reset --hard` that throws away a teammate's work, or a `push --force` that rewrites history everyone else already has.

Today you learn to undo calmly. You will learn one question to ask before every undo, the right command for each answer, and how to get back work you thought was gone. Then you will learn how teams organise branches, tags and repositories so that undoing is rarely needed.

You arrive with your `tekart-ops` repository on GitHub from C15, and with feature branches, pull requests, merges and conflicts from C16. Those are not repeated here.

## What you will be able to do

- Ask the one question that decides every undo: **has anyone else got this commit?**
- Discard or unstage changes with `git restore`, and bring back an older version of a file.
- Explain what `git reset --soft`, `--mixed` and `--hard` each change, and when each one is dangerous.
- Find and recover a "lost" commit with `git reflog`.
- Undo a pushed commit safely with `git revert`, and recover when someone force-pushed a shared branch.
- Park unfinished work with `git stash`, and copy one fix to another branch with `git cherry-pick`.
- Compare trunk-based development with GitFlow, write useful commit messages, and tag and publish a release.
- Explain why TE Kart has stage tags, and why its app code and infrastructure live in separate repositories.

> [!TIP] Undo commands move changes between the same areas you met in C15: working tree, staging area and repository. Keep the [Git three trees simulator](https://siva9800.github.io/devops-animations/git/git-three-trees.html) open to picture which area each command touches.

## An analogy first: the packing desk, part two

Go back to the TE Kart packing desk from C15. Sealed boxes (commits) sit on your shelf in order, and copies go to the central warehouse (GitHub), where other desks pick them up.

Now something is wrong. What you can do depends on where the mistake is:

| The mistake | At the packing desk | In Git |
|---|---|---|
| A wrong item is on your workbench, not boxed yet | Put the item back the way it was | `git restore` |
| You sealed a wrong box, but it has not left your desk | Take the label off the box and repack | `git reset` |
| The wrong box already went to the warehouse and other desks copied it | You cannot take it back from every desk. Ship a new "return" box that cancels it, with a note saying which box it cancels | `git revert` |
| You threw away a label and now cannot find the box | Check the desk's logbook, which records every move you made | `git reflog` |
| You must stop half-way to handle something urgent | Slide the half-packed items onto a tray under the desk | `git stash` |
| One item in another box is needed on a different shelf today | Make an exact copy of that one item and box it on the other shelf | `git cherry-pick` |
| This box is the one that shipped as "version 1.0" | Stick a permanent label on it | `git tag` |

Where the analogy breaks: when you "take the label off" a box with `git reset`, Git does not destroy the box straight away. The commit stays in the repository with no branch pointing at it, until Git's cleanup removes it weeks later. That gap is why the logbook, the reflog, can find it.

## 1. A safe place to practise

Undo commands are best learned by breaking things on purpose. Do it in a practice copy, never in your real repository.

Make a practice "GitHub" (a bare repository, as in C15) from your own `tekart-ops`, then clone it twice: one copy for you, and one for a pretend teammate called Ravi.

```bash
rm -rf ~/practice
mkdir -p ~/practice/remote
git clone --bare ~/tekart-ops ~/practice/remote/tekart-ops.git
git clone ~/practice/remote/tekart-ops.git ~/practice/tekart-ops
git clone ~/practice/remote/tekart-ops.git ~/practice/ravi/tekart-ops
git -C ~/practice/ravi/tekart-ops config user.name "Ravi Kumar"
git -C ~/practice/ravi/tekart-ops config user.email ravi@example.com
```

- `git clone --bare` copies your whole history into a bare repository, the same kind of copy GitHub keeps.
- `git -C <folder>` runs a Git command in another folder without `cd`.
- `git config` **without** `--global` saves the setting in that one repository only, so Ravi's clone commits as Ravi.

Look at your copy:

```bash
cd ~/practice/tekart-ops
git log --oneline
```

```text
1d3d0a1 Add README
7d0a5e7 Add nightly backup script and .gitignore
86cd93c Give the health check 10 seconds before it fails
ea5998d Add TE Kart health-check script
```

Your messages and hashes will be different: this is your own history from C15. Everything in sections 1 to 9 happens inside `~/practice`. Nothing you do there can touch your real repository or GitHub.

## 2. Undo before you commit: git restore

`git restore` works on **files**, before anything is committed. It has three uses.

### Throw away an edit you have not staged

Make a bad edit on purpose. This changes the health check's timeout from 10 seconds to 1 (or edit any line by hand):

```bash
sed -i 's/--max-time 10/--max-time 1/' scripts/healthcheck.sh
git status --short
```

```text
 M scripts/healthcheck.sh
```

`M` in the second column means "modified in the working tree, not staged". Throw the edit away:

```bash
git restore scripts/healthcheck.sh
git status --short
```

`git status --short` now prints nothing: the file is back to the version in the last commit.

> [!WARNING] This is permanent. The edit was never in a commit, so Git never saved it, and no command, not even the reflog, can bring it back. Before you discard, run `git diff` and read what you are about to lose.

### Unstage, but keep the edit

```bash
sed -i 's/--max-time 10/--max-time 15/' scripts/healthcheck.sh
git add scripts/healthcheck.sh
git status --short
```

```text
M  scripts/healthcheck.sh
```

`M` in the **first** column means "staged". To take it out of the staging area without losing the edit:

```bash
git restore --staged scripts/healthcheck.sh
git status --short
```

```text
 M scripts/healthcheck.sh
```

The `M` moved to the second column: still edited, no longer staged. This is safe, because the edit is still in the file. Run `git restore scripts/healthcheck.sh` to clean up before you go on.

### Bring back an older version of one file

`--source` takes a file from any commit. `HEAD` means "the commit you are on", and `HEAD~3` means "three commits before it". In your own history, choose a commit from `git log --oneline -- scripts/healthcheck.sh`, which lists only the commits that changed that file:

```bash
git restore --source=HEAD~3 scripts/healthcheck.sh
git diff
```

```text
diff --git a/scripts/healthcheck.sh b/scripts/healthcheck.sh
index 1df3dbb..68431dc 100755
--- a/scripts/healthcheck.sh
+++ b/scripts/healthcheck.sh
@@ -3,7 +3,7 @@ set -euo pipefail
 
 url="${TEKART_URL:-http://localhost/ready}"
 
-if curl -fsS --max-time 10 "$url" > /dev/null; then
+if curl -fsS --max-time 5 "$url" > /dev/null; then
   echo "$(date -Is) OK $url"
 else
   echo "$(date -Is) FAIL $url" >&2
```

The working tree now holds the old 5-second version. History did not change at all. If you wanted the old version back for good, you would commit it as a new commit. Here you do not, so restore the current version:

```bash
git restore scripts/healthcheck.sh
```

One surprise: if the file did not exist yet in the commit you name, `git restore --source` deletes it from your working tree, because that is what the file looked like then.

## 3. Two commits to experiment with

The next sections need some commits that exist only on your machine. You are going to add a script that deletes old backups, on a feature branch:

```bash
git switch -c feature/backup-retention
cat > scripts/prune-backups.sh <<'EOF'
#!/bin/bash
set -euo pipefail

backup_dir="${BACKUP_DIR:-/var/backups/tekart}"
keep_days="${KEEP_DAYS:-7}"

find "$backup_dir" -name 'tekart-*.sql.gz' -mtime +"$keep_days" -print -delete
EOF
chmod +x scripts/prune-backups.sh
git add scripts/prune-backups.sh
git commit -m "Add prune-backups.sh: delete backups older than 7 days"
```

```text
Switched to a new branch 'feature/backup-retention'
[feature/backup-retention 743de06] Add prune-backups.sh: delete backups older than 7 days
 1 file changed, 7 insertions(+)
 create mode 100755 scripts/prune-backups.sh
```

- `cat > file <<'EOF' ... EOF` writes the lines between the two `EOF` markers into the file. The quotes around the first `EOF` stop the shell from expanding `$` inside.
- `find ... -mtime +7` matches files last changed more than 7 days ago; `-print` lists each one and `-delete` removes it.
- `${KEEP_DAYS:-7}` means "use the variable `KEEP_DAYS` if it is set, otherwise 7". Use your own backup folder and file name pattern from C07.

Now a second commit that you will soon regret. `sed -i '2i set -x'` inserts `set -x` as line 2 of the health check, which makes bash print every command it runs. Useful for debugging, noisy in logs:

```bash
sed -i '2i set -x' scripts/healthcheck.sh
git commit -am "Print debug output in the health check"
git log --oneline -4
```

```text
[feature/backup-retention 5f0027d] Print debug output in the health check
 1 file changed, 1 insertion(+)
5f0027d Print debug output in the health check
743de06 Add prune-backups.sh: delete backups older than 7 days
1d3d0a1 Add README
7d0a5e7 Add nightly backup script and .gitignore
```

`git commit -a` stages every change to files Git already tracks, then commits. It never adds new, untracked files.

## 4. The one question: has anyone else got this commit?

Before you undo a commit, ask: **is it only on my machine, or does someone else have it?**

- **Local only.** The commit exists only in your repository. You can rewrite it, remove it or rebuild it. Nobody will notice.
- **Shared (pushed).** The commit is on a remote branch that other people pull from. Others may already have it, and may have built new commits on top of it. If you remove it from the shared branch, their history and the remote's history no longer agree, and someone's work gets lost.

How do you check? First, which of my commits are not on `origin/main`?

```bash
git log --oneline origin/main..HEAD
```

```text
5f0027d Print debug output in the health check
743de06 Add prune-backups.sh: delete backups older than 7 days
```

Second, for one commit, which remote branches contain it?

```bash
git branch -r --contains HEAD
git branch -r --contains HEAD~2
```

```text
  origin/HEAD -> origin/main
  origin/main
```

The first command printed nothing: no remote branch contains your newest commit, so it is local. The second printed `origin/main`: that older commit is shared.

> [!NOTE] Both checks read `origin/main`, which is your **memory** of the remote (C15). Run `git fetch` first if you have not talked to the remote recently. And if you pushed a branch, even your own feature branch, assume someone may have fetched it.

## 5. Undo local commits: git reset

`git reset <commit>` moves the branch you are on so that it points at `<commit>`. The commits after it are no longer on the branch. Then, depending on the mode, it also resets the staging area and the working tree:

| Mode | Moves the branch | Staging area | Working tree (tracked files) | Typical use |
|---|---|---|---|---|
| `--soft` | Yes | Kept | Kept | Redo the last commit: new message, or add a forgotten file |
| `--mixed` (the default) | Yes | Reset to match the commit | Kept | Uncommit and unstage, then rebuild the commits differently |
| `--hard` | Yes | Reset | **Reset: uncommitted changes are destroyed** | Throw commits and changes away completely |

### --soft: uncommit, keep everything staged

```bash
git reset --soft HEAD~1
git status
git log --oneline -3
```

```text
On branch feature/backup-retention
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   scripts/healthcheck.sh

743de06 Add prune-backups.sh: delete backups older than 7 days
1d3d0a1 Add README
7d0a5e7 Add nightly backup script and .gitignore
```

The commit is gone from the branch, but its change is still staged, ready to commit again. Commit it again so you can try the next mode:

```bash
git commit -m "Print debug output in the health check"
```

```text
[feature/backup-retention 7c5d148] Print debug output in the health check
 1 file changed, 1 insertion(+)
```

The same change got a new hash, `7c5d148`, because it is a new commit made at a new time.

### --mixed: uncommit and unstage

```bash
git reset HEAD~1
```

```text
Unstaged changes after reset:
M	scripts/healthcheck.sh
```

Without a mode, `reset` uses `--mixed`. The change is still in the file but no longer staged, as `git status` confirms with `Changes not staged for commit`. Commit it once more:

```bash
git commit -am "Print debug output in the health check"
```

```text
[feature/backup-retention e827d34] Print debug output in the health check
 1 file changed, 1 insertion(+)
```

### --hard: the dangerous one, and a typical accident

You decide the debug commit should go. You mean to type `HEAD~1`, but you type `HEAD~2`:

```bash
git reset --hard HEAD~2
git log --oneline -3
ls scripts
```

```text
HEAD is now at 1d3d0a1 Add README
1d3d0a1 Add README
7d0a5e7 Add nightly backup script and .gitignore
86cd93c Give the health check 10 seconds before it fails
backup.sh  healthcheck.sh
```

Both commits left the branch, and `prune-backups.sh` vanished from the folder. This is exactly how people "lose" work.

```mermaid
flowchart RL
    D["e827d34<br/>Print debug output"] --> P["743de06<br/>Add prune-backups.sh"] --> R["1d3d0a1<br/>Add README"]
    BEFORE(["feature/backup-retention<br/>before the reset"]) -.-> D
    AFTER(["feature/backup-retention<br/>after reset --hard HEAD~2"]) -.-> R
```

The diagram shows what really happened: the two commits still exist. Only the branch name moved. Nothing points at them any more, so `git log` does not show them. The next section finds them.

When is `reset` dangerous?

- **`--hard` with uncommitted changes:** edits to tracked files that were never committed are destroyed and cannot be recovered. Untracked files are left alone. Run `git status` first; stash or commit anything you want to keep.
- **Any mode on shared commits:** the commits leave your branch, but your teammates still have them. You can then only push with `--force`, which is the mistake in section 7.

> [!NOTE] To change only the **last** commit while it is still local, for example its message or a forgotten file, `git commit --amend` is the shortcut: stage the fix, then run `git commit --amend`. It also replaces the commit with a new one, so the same rule applies: local commits only.

## 6. Find lost commits: git reflog

The **reflog** (reference log) is your repository's private diary. Every time `HEAD` or a branch moves, through a commit, switch, reset, merge or rebase, Git writes a line: where it pointed and which command moved it.

```bash
git reflog
```

```text
1d3d0a1 HEAD@{0}: reset: moving to HEAD~2
e827d34 HEAD@{1}: commit: Print debug output in the health check
743de06 HEAD@{2}: reset: moving to HEAD~1
7c5d148 HEAD@{3}: commit: Print debug output in the health check
743de06 HEAD@{4}: reset: moving to HEAD~1
5f0027d HEAD@{5}: commit: Print debug output in the health check
743de06 HEAD@{6}: commit: Add prune-backups.sh: delete backups older than 7 days
1d3d0a1 HEAD@{7}: checkout: moving from main to feature/backup-retention
1d3d0a1 HEAD@{8}: clone: from /home/asha/practice/remote/tekart-ops.git
```

How to read it:

- The newest entry is at the top. `HEAD@{0}` is now, `HEAD@{1}` is one move ago, and so on.
- The first column is the commit `HEAD` pointed at **after** that move.
- The text after the colon is what moved it. Every reset you just did is there, including the accident at the top.

You want the branch back at the prune-backups commit, without the debug commit. The entry `commit: Add prune-backups.sh...` gives its hash, `743de06`. Move the branch back to it:

```bash
git reset --hard 743de06
ls scripts
```

```text
HEAD is now at 743de06 Add prune-backups.sh: delete backups older than 7 days
backup.sh  healthcheck.sh  prune-backups.sh
```

The script is back. The recovery itself is now in the diary, which is your proof:

```bash
git reflog -3
```

```text
743de06 HEAD@{0}: reset: moving to 743de06
1d3d0a1 HEAD@{1}: reset: moving to HEAD~2
e827d34 HEAD@{2}: commit: Print debug output in the health check
```

> [!TIP] If you are not sure which entry you need, do not reset straight away. Run `git branch rescue <hash>` first. This puts a branch on the commit, so it cannot get lost again while you look at it with `git log rescue` and decide.

Each branch also has its own reflog: `git reflog show feature/backup-retention` lists only the moves of that branch.

### A deleted branch

Deleting a branch that was never merged needs `-D`, and Git prints the hash it pointed at:

```bash
git branch -D experiment
```

```text
Deleted branch experiment (was 43503d3).
```

To bring it back, create it again at that hash: `git branch experiment 43503d3`. If the message has scrolled away, search `git reflog` for commits you made on that branch.

### What the reflog cannot do

- **It is local.** It records moves in **your** repository only. It is never pushed, and a fresh clone starts with a single `clone:` entry.
- **It expires.** By default, `git gc` removes reflog entries older than 90 days, and entries for commits that are no longer on any branch after 30 days. After that, Git can delete those commits for good.
- **It only knows commits.** Changes you never committed were never in the reflog. That is why `git restore <file>` and `reset --hard` on uncommitted work are permanent.
- **A deleted branch takes its own reflog with it.** `HEAD`'s reflog still remembers the commits you made while you were on that branch.

## 7. Undo a pushed commit: git revert, and the wrong way first

Now a mistake that is already shared. Switch to Ravi's clone. Ravi silences the health check during maintenance by adding `exit 0` as line 2, so the script stops before it checks anything, and pushes:

```bash
cd ~/practice/ravi/tekart-ops
sed -i '2i exit 0' scripts/healthcheck.sh
git commit -am "Skip the health check during maintenance"
git push
```

```text
[main 6cba777] Skip the health check during maintenance
 1 file changed, 1 insertion(+)
To /home/asha/practice/remote/tekart-ops.git
   1d3d0a1..6cba777  main -> main
```

From now on, the health check reports OK even when TE Kart is down. Meanwhile you pull and push a commit of your own on top of Ravi's:

```bash
cd ~/practice/tekart-ops
git switch main
git pull
printf '\nOn call this week: Asha (platform team).\n' >> README.md
git commit -am "Add on-call contact to README"
git push
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
From /home/asha/practice/remote/tekart-ops
   1d3d0a1..6cba777  main       -> origin/main
Updating 1d3d0a1..6cba777
Fast-forward
 scripts/healthcheck.sh | 1 +
 1 file changed, 1 insertion(+)
[main 70924a4] Add on-call contact to README
 1 file changed, 2 insertions(+)
To /home/asha/practice/remote/tekart-ops.git
   6cba777..70924a4  main -> main
```

The practice remote has no branch protection, so these examples push straight to `main` to stay short. On GitHub, each of these would be a reviewed pull request (C16).

### The wrong way: reset --hard and force-push a shared branch

Ravi realises his change silenced alerts. He has not pulled since his push, so he does not know your commit exists. He "deletes" his commit the way he deletes local ones:

```bash
cd ~/practice/ravi/tekart-ops
git reset --hard HEAD~1
git push
```

```text
HEAD is now at 1d3d0a1 Add README
To /home/asha/practice/remote/tekart-ops.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to '/home/asha/practice/remote/tekart-ops.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Git is protecting your commit. The rejection says: the remote has work you do not have. Ravi reads it as an obstacle and forces it:

```bash
git push --force
```

```text
To /home/asha/practice/remote/tekart-ops.git
 + 70924a4...1d3d0a1 main -> main (forced update)
```

The `+` and `(forced update)` mean the remote's `main` was moved **backwards**, from `70924a4` to `1d3d0a1`. Ravi's bad commit is gone from the remote, and so is **your** commit, which Ravi never saw. Anyone who clones now gets neither.

### Recovering from a force push

On your side, the next pull shows the clue:

```bash
cd ~/practice/tekart-ops
git pull
git status
```

```text
From /home/asha/practice/remote/tekart-ops
 + 70924a4...1d3d0a1 main       -> origin/main  (forced update)
Already up to date.
On branch main
Your branch is ahead of 'origin/main' by 2 commits.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```

"Ahead by 2 commits" when you made only one, plus `(forced update)`: someone moved the remote branch backwards. Your reflog for `origin/main` shows the moment:

```bash
git reflog show origin/main
```

```text
1d3d0a1 refs/remotes/origin/main@{0}: pull: forced-update
70924a4 refs/remotes/origin/main@{1}: update by push
6cba777 refs/remotes/origin/main@{2}: pull: fast-forward
```

Your local `main` still has both commits, because a force push only changes the remote. The remote's `main` (`1d3d0a1`) is an ancestor of your `main` (`70924a4`), so a **normal** push puts everything back. No force is needed:

```bash
git push
```

```text
To /home/asha/practice/remote/tekart-ops.git
   1d3d0a1..70924a4  main -> main
```

Check with `git ls-remote origin refs/heads/main`: it prints `70924a4...` again. The shared history is whole again, including Ravi's bad commit, which still needs undoing the right way.

### The right way: git revert

`git revert <commit>` makes a **new** commit that does the exact opposite of `<commit>`. Nothing is removed from history, so nobody's copy disagrees with the remote, and a normal push works.

```bash
git revert 6cba777
```

Git opens your editor with a ready-made message. Save and close it (in nano: Ctrl+O, Enter, Ctrl+X). To accept the message without the editor, add `--no-edit`.

```text
[main f11b2d1] Revert "Skip the health check during maintenance"
 Date: Tue Dec 8 09:55:30 2026 +0000
 1 file changed, 1 deletion(-)
```

```bash
git show HEAD
```

```text
commit f11b2d1ed9b4a6642343d75e159cfbbaeb0d9526
Author: Asha Rao <asha@example.com>
Date:   Tue Dec 8 09:55:30 2026 +0000

    Revert "Skip the health check during maintenance"
    
    This reverts commit 6cba7775c6b5477d172e75c4e8a52f22220b91ae.

diff --git a/scripts/healthcheck.sh b/scripts/healthcheck.sh
index cacf886..1df3dbb 100755
--- a/scripts/healthcheck.sh
+++ b/scripts/healthcheck.sh
@@ -1,5 +1,4 @@
 #!/bin/bash
-exit 0
 set -euo pipefail
 
 url="${TEKART_URL:-http://localhost/ready}"
```

The revert removes the `exit 0` line, and its message records exactly which commit it cancels. Push it normally:

```bash
git push
```

```text
To /home/asha/practice/remote/tekart-ops.git
   70924a4..f11b2d1  main -> main
```

Ravi now runs `git pull` and gets a plain fast-forward. History tells the honest story:

```text
f11b2d1 Revert "Skip the health check during maintenance"
70924a4 Add on-call contact to README
6cba777 Skip the health check during maintenance
1d3d0a1 Add README
```

What Ravi should have done from the start: `git pull`, `git revert 6cba777`, `git push`. Three commands, nobody's work at risk.

### More about revert

- **Reverting a merge commit** (for example a merged pull request) needs `-m 1`, which tells Git to keep the side of the merge that was `main` (the first parent). Without it Git stops with `error: commit <hash> is a merge but no -m option was given.`
- **On GitHub**, a merged pull request has a **Revert** button near the bottom of the page. It opens a **new** pull request that reverts the merge, so the undo is reviewed like any other change. You need write access to the repository.
- **Changed your mind?** Revert the revert commit. That puts the original change back, again as a new commit.
- **Prevention:** branch protection, which you set up in C16, blocks force pushes to a protected branch by default. That one setting would have stopped Ravi.

> [!WARNING] `git push --force-with-lease` is safer than `--force` only on **your own** branches, for example after tidying your feature branch. It refuses the push if the remote moved since your last fetch (Git reports `(stale info)`), so here it would have refused Ravi's push. But if Ravi had run `git fetch` first, it would have overwritten your commit just the same. It does not make force-pushing a shared branch safe.

## 8. The decision guide: which undo do I need?

Every undo in this lesson comes from two questions: **where is the mistake**, and **has anyone else got it**?

```mermaid
flowchart TD
    START{"Where is the mistake?"} -- "Edited, not staged" --> W["git restore file<br/>Permanent: read git diff first"]
    START -- "Staged, not committed" --> S["git restore --staged file<br/>Safe: the edit stays in the file"]
    START -- "Committed" --> SHARED{"Pushed to a branch<br/>others use?"}
    SHARED -- "No, only on my machine" --> KEEP{"Keep the changes?"}
    KEEP -- "Yes, redo the commit" --> SOFT["git reset --soft HEAD~1<br/>or git commit --amend"]
    KEEP -- "No, throw it away" --> HARD["git reset --hard HEAD~1<br/>after git status: stash anything you need"]
    SHARED -- "Yes, or not sure" --> REV["git revert hash<br/>then a normal git push"]
    LOST{"Commits gone after a reset,<br/>rebase or branch -D?"} --> RL["git reflog<br/>then git branch rescue hash"]
```

The same guide as a table:

| Situation | Shared? | Command | What can go wrong |
|---|---|---|---|
| Bad edit in a file, not staged | No | `git restore <file>` | The edit is gone for good |
| Staged a file by mistake | No | `git restore --staged <file>` | Nothing: the edit stays |
| Need an old version of one file | Either | `git restore --source=<commit> <file>`, then commit | Nothing until you commit |
| Last commit has a typo or a missing file | No | `git commit --amend` or `git reset --soft HEAD~1` | Rewrites the commit: local only |
| Local commits you want to throw away | No | `git reset --hard <commit>` | Destroys uncommitted changes too |
| Committed on `main` instead of a branch, not pushed | No | `git branch <new-branch>`, then `git reset --hard origin/main` | Only safe because nothing was pushed |
| A pushed commit broke something | Yes | `git revert <commit>`, push | Nothing is lost; history shows both |
| A merged pull request broke something | Yes | GitHub's **Revert** button, or `git revert -m 1 <merge>` | Needs review like any change |
| A commit "disappeared" | Either | `git reflog`, then `git branch rescue <hash>` | Entries expire; local only |
| Someone force-pushed a shared branch | Yes | Whoever still has the commits pushes them back; then revert properly | Acting before you know which commits were removed: read `git status` and `git reflog show origin/main` first |

If you cannot answer "has anyone else got it?", treat the commit as shared. A revert you did not need costs one extra commit. A force push you should not have done costs someone's work.

## 9. Park work with stash, move a fix with cherry-pick

### git stash: a tray under the desk

You are half-way through a change on your feature branch: you raised the retention to 14 days and started a notes file. Neither is ready to commit.

```bash
cd ~/practice/tekart-ops
git switch feature/backup-retention
sed -i 's/KEEP_DAYS:-7/KEEP_DAYS:-14/' scripts/prune-backups.sh
mkdir -p docs && printf 'Backups are kept for 14 days.\n' > docs/retention.md
git status --short
```

```text
 M scripts/prune-backups.sh
?? docs/
```

Ravi asks you to look at something on `main` right now:

```bash
git switch main
```

```text
error: Your local changes to the following files would be overwritten by checkout:
	scripts/prune-backups.sh
Please commit your changes or stash them before you switch branches.
Aborting
```

Git refuses because `prune-backups.sh` does not exist on `main`, and switching would throw your edit away. A **stash** saves your uncommitted changes in a temporary, local storage area and cleans your working tree:

```bash
git stash push -u -m "wip: keep backups 14 days"
git status --short
git stash list
```

```text
Saved working directory and index state On feature/backup-retention: wip: keep backups 14 days
stash@{0}: On feature/backup-retention: wip: keep backups 14 days
```

- `push` saves a new stash, and `-m` gives it a name you will recognise later.
- `-u` (`--include-untracked`) also stashes untracked files. Without it, `docs/` would stay in your working tree and follow you to `main`.
- `git status --short` printed nothing: the tree is clean.

Now switch, do what Ravi needs, and come back:

```bash
git switch main
git switch feature/backup-retention
git stash pop
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Switched to branch 'feature/backup-retention'
On branch feature/backup-retention
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   scripts/prune-backups.sh

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	docs/

no changes added to commit (use "git add" and/or "git commit -a")
Dropped refs/stash@{0} (2b7748384d66805e1a6936e358183665d0af3d5d)
```

`pop` puts the changes back and then deletes the stash. `git stash apply` puts them back but keeps the stash, which is useful if you want to apply it on two branches. If `pop` hits a conflict, Git keeps the stash (`The stash entry is kept in case you need it again.`); resolve the conflict, then delete the stash with `git stash drop`.

Commit the work so it is safe:

```bash
git add .
git commit -m "Keep backups for 14 days and document it"
```

> [!NOTE] Use stash for interruptions measured in minutes. Stashes are local, never pushed, and easy to forget. For anything longer, commit to your branch (you can tidy it later) and push it. Older tutorials use `git stash save "message"`; the Git documentation marks it deprecated in favour of `git stash push -m "message"`.

### git cherry-pick: copy one commit to another branch

While testing pruning, you notice a real bug in the backup script from C07. It pipes `pg_dump` into `gzip`. A pipeline's exit status is the status of its **last** command, so when `pg_dump` fails, `gzip` still succeeds and the script reports a good backup. Prove it:

```bash
bash -c 'false | gzip > /dev/null; echo "status $?"'
bash -c 'set -o pipefail; false | gzip > /dev/null; echo "status $?"'
```

```text
status 0
status 1
```

`false` is a command that always fails. Without `pipefail`, the failure is hidden (`status 0`). With `pipefail`, the pipeline fails if any part fails. You fix it on the branch you are on. (If your C07 script already says `set -euo pipefail`, the `sed` below changes nothing; read along, and the lab gives you another fix to make.)

```bash
sed -i 's/^set -eu$/set -euo pipefail/' scripts/backup.sh
git diff
git commit -am "Make backup.sh fail when pg_dump fails"
git log --oneline main..feature/backup-retention
```

```text
diff --git a/scripts/backup.sh b/scripts/backup.sh
index 6290910..5601877 100755
--- a/scripts/backup.sh
+++ b/scripts/backup.sh
@@ -1,5 +1,5 @@
 #!/bin/bash
-set -eu
+set -euo pipefail
 
 backup_dir="${BACKUP_DIR:-/var/backups/tekart}"
 
[feature/backup-retention f86ef90] Make backup.sh fail when pg_dump fails
 1 file changed, 1 insertion(+), 1 deletion(-)
f86ef90 Make backup.sh fail when pg_dump fails
d8b4058 Keep backups for 14 days and document it
743de06 Add prune-backups.sh: delete backups older than 7 days
```

Now the problem. The fix must reach production tonight: backups could be silently empty. But the pruning feature is not reviewed yet, and merging the branch would ship all three commits. You need **one** commit, not the branch.

**Cherry-pick** takes the change made by one commit and applies it on your current branch as a new commit. Start a fix branch from `main` and pick the fix:

```bash
git switch main
git switch -c fix/backup-pipefail
git cherry-pick -x f86ef90
git log -1
```

```text
[fix/backup-pipefail 5111ddc] Make backup.sh fail when pg_dump fails
 Date: Tue Dec 8 10:12:46 2026 +0000
 1 file changed, 1 insertion(+), 1 deletion(-)
commit 5111ddc356004e0622374d9b62c2e9ec2d2d60ec
Author: Asha Rao <asha@example.com>
Date:   Tue Dec 8 10:12:46 2026 +0000

    Make backup.sh fail when pg_dump fails
    
    (cherry picked from commit f86ef906657b22ddd9ad51731aaabfca109c4077)
```

- The new commit has a **new hash** (`5111ddc`) but the same change, the same message and the same author.
- `-x` adds the line `(cherry picked from commit ...)`. Always use it when you pick from a branch others can see: it links the copy to the original, so anyone can trace where the fix came from.

On GitHub you would push `fix/backup-pipefail` and open a pull request. In the practice remote, merge it yourself and push:

```bash
git switch main
git merge fix/backup-pipefail
git push
```

```text
Updating f11b2d1..5111ddc
Fast-forward
 scripts/backup.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
To /home/asha/practice/remote/tekart-ops.git
   f11b2d1..5111ddc  main -> main
```

The fix is on `main`. The pruning feature is not. Later, when the feature branch is merged, Git sees the same one-line change on both sides and merges it without a conflict.

If the picked change does not fit the new branch, cherry-pick stops with a conflict, exactly like a merge in C16:

```text
CONFLICT (content): Merge conflict in prune.conf
error: could not apply 9e290c7... keep 14
hint: After resolving the conflicts, mark them with
hint: "git add/rm <pathspec>", then run
hint: "git cherry-pick --continue".
hint: You can instead skip this commit with "git cherry-pick --skip".
hint: To abort and get back to the state before "git cherry-pick",
hint: run "git cherry-pick --abort".
```

Resolve, `git add`, `git cherry-pick --continue`; or `git cherry-pick --abort` to go back to where you started.

> [!WARNING] Cherry-pick is for moving a **few** commits, usually fixes. It is not a way to merge branches: picking dozens of commits leaves the same changes twice in history under different hashes, and nobody can tell which branch has what.

## 10. Team workflows: trunk-based development and GitFlow

A **branching strategy** is a team's agreement about which branches exist, how long they live, and how changes reach production. Two are worth knowing.

**Trunk** is the old name for the one main line of development; today that is `main`.

### Trunk-based development

Everyone integrates into `main`, often. Each change lives on a **short-lived branch**: one person, a day or two at most, reviewed in a pull request and tested by CI, then merged and deleted. `main` must always be releasable, so releases are simply tags on `main`. Unfinished features can still be merged safely behind **feature flags**, settings that keep new code switched off in production until it is ready.

**GitHub flow** is the simple form of this that you used in C16: branch from `main`, pull request, review, merge, deploy.

```mermaid
gitGraph
    commit id: "add health check"
    branch fix/backup-pipefail
    commit id: "backup fails loudly"
    checkout main
    merge fix/backup-pipefail tag: "v1.0.0"
    branch feature/prune
    commit id: "prune old backups"
    checkout main
    merge feature/prune
    branch fix/timeout
    commit id: "timeout 15s"
    checkout main
    merge fix/timeout tag: "v1.1.0"
```

### GitFlow

GitFlow keeps **two permanent branches** and three kinds of temporary ones:

| Branch | Lives | Purpose |
|---|---|---|
| `main` | Forever | Only released code; every release is tagged here |
| `develop` | Forever | Where finished features are integrated |
| `feature/*` | Temporary | Built from `develop`, merged back into `develop` |
| `release/*` | Temporary | Cut from `develop` to stabilise a version; merged into `main` **and** `develop` |
| `hotfix/*` | Temporary | Cut from `main` for an urgent production fix; merged into `main` **and** `develop` |

```mermaid
gitGraph
    commit id: "v0"
    branch develop
    checkout develop
    commit id: "setup"
    branch feature/cart
    checkout feature/cart
    commit id: "cart"
    checkout develop
    merge feature/cart
    branch release/1.0
    checkout release/1.0
    commit id: "polish"
    checkout main
    merge release/1.0 tag: "v1.0"
    checkout develop
    merge release/1.0
    checkout main
    branch hotfix/payment
    checkout hotfix/payment
    commit id: "urgent fix"
    checkout main
    merge hotfix/payment tag: "v1.0.1"
    checkout develop
    merge hotfix/payment
```

Every release and hotfix must be merged into two branches. Forget the second merge and the bug comes back in the next release.

### Which one, and why

| | Trunk-based | GitFlow |
|---|---|---|
| Long-lived branches | `main` only | `main` and `develop` |
| Branch life | Hours to a couple of days | Features can live for weeks |
| Releases | Tags on `main`, as often as you like | Planned, through `release/*` branches |
| Conflicts | Small and frequent | Fewer but larger, at merge time |
| Needs | Good automated tests, review, feature flags | More process and discipline |
| Fits | Web apps and services deployed often | Software shipped in versions, several versions supported at once |

The author of GitFlow added a note to his original article in 2020: for teams doing continuous delivery of software, he suggests a much simpler workflow such as GitHub flow instead. The lesson is not "GitFlow is bad". It is: pick the strategy that matches **how you release**.

TE Kart is a web store that the course deploys again and again, so in this course TE Kart works trunk-based: `main` is always deployable, every change arrives through a short-lived branch and a reviewed pull request, and versions are tags on `main`. When a fix must go out while `main` holds work that is not ready, you do what you did in section 9: a short fix branch and a cherry-pick, not a permanent `develop` branch.

## 11. Commit messages people can use

Commit messages are the only documentation every change is guaranteed to have. During an incident, `git log` is the first place someone looks for "what changed?".

The Git documentation's convention:

- A **subject line** of no more than 50 characters that summarises the change. Write it as a command: "Add", "Fix", "Make", not "Added" or "Fixes". C15's test still works: it should complete "If applied, this commit will...".
- A **blank line**, then a **body** that explains **why**, when the reason is not obvious. The diff already shows what.

`-m` twice gives a subject and a body:

```bash
git commit -m "Make backup.sh fail when pg_dump fails" -m "Without pipefail, a failed pg_dump still exits 0 because gzip succeeds, so the nightly backup reported success while writing an empty file."
```

| Weak | Better |
|---|---|
| `fix` | `Make backup.sh fail when pg_dump fails` |
| `changes` | `Give the health check 15 seconds before it fails` |
| `wip` | (do not push it: squash or amend it first while it is local) |
| `Fixed the thing Ravi said` | `Revert "Skip the health check during maintenance"` |

Some teams use **Conventional Commits**, a convention that adds a type at the front: `fix: make backup.sh fail when pg_dump fails` or `feat: add prune-backups.sh`. Tools can then build changelogs and choose version numbers: `fix:` means a patch release, `feat:` a minor release, and `!` after the type or a `BREAKING CHANGE:` footer means a major release. Use it when your team agrees to; consistency matters more than the style.

Notice the messages Git writes for you: `Revert "..."` with `This reverts commit <hash>.`, and `(cherry picked from commit <hash>)`. Leave those lines in. They are how the next person traces what happened.

## 12. Tags and releases

A **tag** is a name for one commit that, unlike a branch, does not move when you make new commits. Teams use tags to mark what was released: "version 1.0.0 is exactly this commit".

### Annotated and lightweight tags

Git has two kinds:

- An **annotated** tag is a real object in the repository, with its own message, the tagger's name and email, and a date. The Git documentation says annotated tags are meant for releases.
- A **lightweight** tag is only a name pointing at a commit, like a branch that never moves. The documentation says it is meant for private or temporary labels.

Tag the commit that now has the backup fix. `-a` makes it annotated and `-m` gives its message:

```bash
git tag -a v1.0.0 -m "tekart-ops 1.0.0: health check, nightly backup, backup failures now reported"
git tag
git show --no-patch v1.0.0
```

```text
v1.0.0
tag v1.0.0
Tagger: Asha Rao <asha@example.com>
Date:   Tue Dec 8 10:20:47 2026 +0000

tekart-ops 1.0.0: health check, nightly backup, backup failures now reported

commit 5111ddc356004e0622374d9b62c2e9ec2d2d60ec
Author: Asha Rao <asha@example.com>
Date:   Tue Dec 8 10:12:46 2026 +0000

    Make backup.sh fail when pg_dump fails
    
    (cherry picked from commit f86ef906657b22ddd9ad51731aaabfca109c4077)
```

`git show` prints the tag (who tagged, when and why) and then the commit it points at. `--no-patch` leaves out the diff. You can see the difference between the two kinds with `git cat-file -t`, which prints the type of an object:

```bash
git tag just-a-name
git cat-file -t just-a-name
git cat-file -t v1.0.0
git tag -d just-a-name
```

```text
commit
tag
Deleted tag 'just-a-name' (was 5111ddc)
```

The lightweight tag is just the commit; the annotated tag is a `tag` object of its own.

### Tags are not pushed by default

```bash
git ls-remote --tags origin
git push
```

```text
Everything up-to-date
```

The remote has no tags, and `git push` did not send yours: a plain push sends your branch, not tags. Push the tag by name:

```bash
git push origin v1.0.0
git ls-remote --tags origin
```

```text
To /home/asha/practice/remote/tekart-ops.git
 * [new tag]         v1.0.0 -> v1.0.0
38b71ec6a27bad327ecf8df74497c07b9150cdce	refs/tags/v1.0.0
5111ddc356004e0622374d9b62c2e9ec2d2d60ec	refs/tags/v1.0.0^{}
```

Two lines for one tag. The first is the tag object. The second, ending in `^{}`, is the commit the tag points at. Only annotated tags show that second line.

Other ways to push tags:

- `git push --follow-tags` pushes your branch plus any **annotated** tags on the commits being pushed that the remote does not have yet.
- `git push --tags` pushes **every** tag you have, including temporary lightweight ones. Avoid it.

### Never move a published tag

If you tag the wrong commit **before** pushing, delete the tag (`git tag -d v1.0.0`) and create it again. Once it is pushed, other people and pipelines may already have fetched it, and Git does not quietly update a tag that someone already has. `git tag -a v1.0.0` again fails with `fatal: tag 'v1.0.0' already exists`, and pushing a changed tag is rejected with `(already exists)`. The Git documentation's advice: do not move it, release a new version such as `v1.0.1` instead.

### Version numbers: semantic versioning

Most teams name releases with **semantic versioning** (SemVer): `MAJOR.MINOR.PATCH`, for example `1.4.2`.

- **MAJOR** goes up for changes that break compatibility, so users must change something.
- **MINOR** goes up when you add functionality that does not break anything.
- **PATCH** goes up for bug fixes that do not break anything.

The `v` in a tag such as `v1.0.0` is a common naming habit; the version itself is `1.0.0`.

### Using a tag: detached HEAD

To look at the code exactly as it was released:

```bash
git switch --detach v1.0.0
git status
```

```text
HEAD is now at 5111ddc Make backup.sh fail when pg_dump fails
HEAD detached at v1.0.0
nothing to commit, working tree clean
```

**Detached HEAD** means `HEAD` points straight at a commit instead of at a branch. You can look around and run things. If you commit here, no branch records the new commits, and they become reflog-only once you switch away. To work from a tag, create a branch at it instead: `git switch -c redo-from-v1 v1.0.0`. Go back with `git switch main`. (Plain `git switch v1.0.0` refuses: `fatal: a branch is expected, got tag 'v1.0.0'`.)

### GitHub releases

A **GitHub release** is a page on GitHub built on top of a tag: a title, release notes, and downloadable files. The tag marks the commit; the release explains it to people. To publish one from the tag you pushed:

1. On your repository's main page, click **Releases**, to the right of the file list.
2. Click **Draft a new release**.
3. Open **Choose a tag** and pick the existing tag, `v1.0.0`.
4. Type a **Release title**, for example `tekart-ops 1.0.0`.
5. Write the description, or click **Generate release notes** to have GitHub list the merged pull requests since the previous release, then edit it.
6. Click **Publish release**.

GitHub automatically adds **Source code (zip)** and **Source code (tar.gz)** downloads of the repository at that tag. Anyone with read access can see releases; only people with write access can manage them. A release does not change your Git history: deleting a release does not delete its tag.

## 13. Why TE Kart has stage tags

TE Kart grows through the course: a Linux service, then containers, then a CI/CD pipeline, Kubernetes and GitOps. Each stage ends with a tag in `tekart-backend` and `tekart-frontend`, for example `stage-1-linux` or `stage-5-docker`.

Stage tags solve a real problem in any long project: **a known-good starting point**. If your copy of a lab breaks beyond repair, or you join a module late, you do not need to rebuild everything that came before. You start from the tag:

```bash
cd ~/tekart/backend
git fetch --tags
git tag -l 'stage-*'
git switch -c my-docker-lab stage-5-docker
```

- `git fetch --tags` makes sure you have every tag from the remote.
- `git tag -l 'stage-*'` lists only tags whose names match the pattern.
- `git switch -c my-docker-lab stage-5-docker` creates your own branch at that stage, so your lab work has a branch and is never left on a detached `HEAD`.

Tags also let you ask "what changed in this stage?": `git diff --stat stage-1-linux stage-5-docker` lists every file that changed between the two stages. Real teams use version tags the same way: to deploy a known version, to roll back to the previous one, and to compare two releases.

## 14. Why app code and infrastructure live in separate repositories

TE Kart is organised like many real companies. The **app team** owns `tekart-frontend` and `tekart-backend`: the code customers use. The **platform team** owns `tekart-infra`: Terraform for AWS, Kubernetes manifests, the Helm chart, Argo CD settings and policies. You will work in all three later in the course.

Why not one repository for everything?

- **Different owners, different permissions.** A repository is the unit of access on GitHub: who can push, who must review, what branch protection applies. A change in `tekart-infra` can alter production networking or the database, so it needs platform reviewers. A storefront text change should not need them, and app developers do not need write access to production infrastructure.
- **Different rhythms.** App code changes many times a day. Infrastructure changes less often, and each change is checked differently: a Terraform plan is reviewed before anything is applied.
- **Different pipelines.** The app repositories' pipelines test code and build images. The infra repository records what runs where. Later in the course, deploying a new app version becomes a small commit in `tekart-infra` that says "run image version X", reviewed like any other change.
- **A clean history for undo.** Because each deployment is a commit in the infra repository, "what is running in production, and what changed?" is answered by `git log` there, and rolling back a bad deployment can be a `git revert` of one commit: the same tool you learned today.

```mermaid
flowchart LR
    subgraph APP["App team"]
        FE["tekart-frontend"]
        BE["tekart-backend"]
    end
    subgraph PLAT["Platform team"]
        INFRA["tekart-infra<br/>Terraform, Kubernetes, Helm, Argo CD"]
    end
    FE -- "CI builds a versioned image" --> REG[("Image registry")]
    BE -- "CI builds a versioned image" --> REG
    REG -- "pull request: deploy this version" --> INFRA
    INFRA -- "applied to" --> ENV["TE Kart environments"]
```

Separate repositories also cost something:

- A change that needs both, such as a new environment variable the app reads, takes two pull requests in the right order: infrastructure first, then the app that uses it.
- Versions must be matched across repositories, which is one more thing to track.

Some companies choose one large repository (a **monorepo**) and give folders different owners instead. Both are valid. The decision follows **who owns what and how it is released**, which is the same thinking as choosing a branching strategy.

## 15. Prove it

"I recovered it" and "I released it" are claims. Here is the evidence for today.

**The reflog entry used for the recovery:** the branch's own reflog, filtered to resets.

```bash
git reflog show feature/backup-retention | grep 'reset: moving to'
```

```text
743de06 feature/backup-retention@{2}: reset: moving to 743de06
1d3d0a1 feature/backup-retention@{3}: reset: moving to HEAD~2
743de06 feature/backup-retention@{5}: reset: moving to HEAD~1
743de06 feature/backup-retention@{7}: reset: moving to HEAD~1
```

Read it from the bottom up: the two `HEAD~1` lines are the soft and mixed resets from section 5, `HEAD~2` is the accident, and `moving to 743de06` is the recovery.

**The cherry-picked commit:** the copy on `main` names its original, and the original is still only on the feature branch.

```bash
git log -1 --format=%B 5111ddc
git branch --contains f86ef90
```

`--format=%B` prints only the full commit message. `git branch --contains` lists the local branches that include a commit.

```text
Make backup.sh fail when pg_dump fails

(cherry picked from commit f86ef906657b22ddd9ad51731aaabfca109c4077)

  feature/backup-retention
```

**The tagged release:** the remote has the annotated tag, and it points at the commit you meant.

```bash
git ls-remote --tags origin
git rev-parse v1.0.0^{commit}
```

```text
38b71ec6a27bad327ecf8df74497c07b9150cdce	refs/tags/v1.0.0
5111ddc356004e0622374d9b62c2e9ec2d2d60ec	refs/tags/v1.0.0^{}
5111ddc356004e0622374d9b62c2e9ec2d2d60ec
```

`v1.0.0^{commit}` means "the commit this tag points at". The `^{}` line from `ls-remote` must equal the hash from `rev-parse`, and `git cat-file -t v1.0.0` must print `tag`. On GitHub, the release page shows the tag, the notes and the source code downloads.

## Common mistakes and how to diagnose them

| You see | What it means | Check with | Fix |
|---|---|---|---|
| Work "disappeared" after `reset`, a rebase or `branch -D` | The branch moved; the commits still exist | `git reflog` | `git branch rescue <hash>`, then look |
| Edits gone after `git restore` or `reset --hard` | Uncommitted changes were discarded | `git reflog` will not show them | Not recoverable from history. Staged content can sometimes be found with `git fsck --lost-found` |
| `! [rejected] main -> main (fetch first)` after a reset | You removed commits the remote still has | `git fetch`, then `git status` says you are behind | Do not force. `git pull` brings the commits back, then `git revert` the bad one |
| `+ ... (forced update)` in your fetch or pull output | Someone rewrote the remote branch | `git reflog show origin/main`, `git status` | If you are ahead, `git push` restores the commits; then tell the team |
| `error: Your local changes ... would be overwritten by checkout` | Uncommitted changes conflict with the target branch | `git status` | `git stash push -u -m "..."`, switch, later `git stash pop` |
| Untracked files followed you to another branch | Plain `git stash` skips untracked files | `git status --short` shows `??` | Use `git stash push -u` |
| `The stash entry is kept in case you need it again.` | `stash pop` hit a conflict | `git status` shows `both modified` | Resolve, `git add`, then `git stash drop` |
| `error: commit <hash> is a merge but no -m option was given.` | You are reverting a merge commit | `git show <hash>` shows two parents on the `Merge:` line | `git revert -m 1 <hash>` |
| CONFLICT during `git cherry-pick` | The change does not fit the target branch | `git status` | Resolve and `git cherry-pick --continue`, or `--abort` |
| The tag is not on GitHub | Tags are not pushed by plain `git push` | `git ls-remote --tags origin` | `git push origin <tag>` |
| `fatal: tag 'v1.0.0' already exists` / `(already exists)` on push | The tag name is taken | `git show --no-patch v1.0.0` | Not pushed yet: `git tag -d` and recreate. Pushed: release a new version |
| `HEAD detached at ...` | You switched to a tag or commit, not a branch | `git status` | `git switch -c <branch>` to keep work, or `git switch main` |

## Go deeper

These lessons on the `main` branch of this repository go further than this day:

- [git revert, complete guide](https://github.com/siva9800/learn-git/blob/main/day4-advanced-git/revert.md): reverting ranges into one commit, reverting merges, a production rollback walk-through.
- [Collaboration workflow and essential commands](https://github.com/siva9800/learn-git/blob/main/day4-advanced-git/notes.md): squashing, interactive rebase and safe force-pushing of your own branches.
- [Branching strategies and release management](https://github.com/siva9800/learn-git/blob/main/day5-branching-strategies/notes.md) and the [GitFlow deep dive](https://github.com/siva9800/learn-git/blob/main/day5-branching-strategies/branching-strategy.md).
- [Git power tools](https://github.com/siva9800/learn-git/blob/main/day6-power-tools/notes.md): `git bisect`, which finds the commit that introduced a bug by testing the middle of a range again and again, plus hooks and `git add -p`.
- [Git and GitHub interview question bank](https://github.com/siva9800/learn-git/blob/main/interview-questions.md): the real-world scenarios section matches today.

Official references: [Pro Git: Undoing things](https://git-scm.com/book/en/v2/Git-Basics-Undoing-Things), [Pro Git: Reset demystified](https://git-scm.com/book/en/v2/Git-Tools-Reset-Demystified), [Pro Git: Tagging](https://git-scm.com/book/en/v2/Git-Basics-Tagging), [git reflog](https://git-scm.com/docs/git-reflog), [GitHub: about releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases), [Semantic Versioning](https://semver.org/), [Trunk-based development](https://trunkbaseddevelopment.com/).

## Recap

- Before every undo, ask: **has anyone else got this commit?** If you are not sure, treat it as shared.
- **Not committed:** `git restore <file>` discards (permanently); `git restore --staged <file>` unstages (safely).
- **Committed, local only:** `git reset` moves the branch. `--soft` keeps changes staged, `--mixed` keeps them unstaged, `--hard` destroys them.
- **Committed and shared:** `git revert <commit>` adds a new commit that cancels the old one. Push normally. Never `reset` and `--force` a shared branch.
- **Lost commits:** `git reflog` is your local diary of every move; `git branch rescue <hash>` saves what you find. It cannot bring back changes you never committed.
- **Force-pushed branch:** whoever still has the commits can usually push them back with a normal push, then revert properly.
- **Stash** parks unfinished work for a few minutes (`-u` for untracked files). **Cherry-pick -x** copies one fix to another branch and records where it came from.
- **Trunk-based** (short branches, `main` always releasable) suits TE Kart; **GitFlow** suits planned, versioned releases.
- **Annotated tags** mark releases; push them by name; never move a published tag. A **GitHub release** adds notes and downloads to a tag.
- **Stage tags** give everyone a known-good starting point. **Separate repositories** follow team ownership and release rhythm.

This completes the Git & GitHub days. The next module of the DevOps Core, Application & Data, shows how TE Kart itself works, end to end.

# Members

## Interview questions with model answers

### 1. What is the difference between `git revert` and `git reset`, and how do you choose?

`git reset` moves the current branch pointer back to an earlier commit, so later commits leave the branch: it rewrites history. `git revert` creates a new commit that applies the inverse of an earlier commit: history only grows. The choice depends on whether the commit is shared. For local, unpushed commits, reset is fine and keeps history tidy. For anything pushed to a branch others use, revert, because a reset would force everyone else's copy out of step and needs a force push that can delete other people's work.

### 2. Explain `git reset --soft`, `--mixed` and `--hard`.

All three move the current branch to the target commit. `--soft` stops there: the staging area and working tree keep the changes, so they show as staged. `--mixed`, the default, also resets the staging area, so the changes remain in the files but unstaged. `--hard` also resets tracked files in the working tree, so uncommitted changes are destroyed; untracked files are left alone. Typical uses: soft to redo a commit, mixed to split or regroup commits, hard to throw work away completely, after checking `git status`.

### 3. A colleague ran `git reset --hard` and says a day of work is gone. What do you do?

First ask whether the work was committed. If it was, it is almost certainly recoverable: `git reflog` lists every position `HEAD` had, with the command that moved it. Find the entry from before the reset, create a branch there (`git branch rescue <hash>`), check it with `git log rescue`, then move or merge as needed. If the work was never committed, the reflog cannot help. Content that was staged with `git add` may still exist as dangling objects, which `git fsck --lost-found` can write out to `.git/lost-found`. Edits that were never staged are gone. The lesson to share: commit early on a branch, even messy commits, because commits are recoverable and uncommitted edits are not.

### 4. What is the reflog, and what are its limits?

The reflog is a local log of where `HEAD` and each branch pointed over time, and which command moved them. It is how you recover from resets, bad rebases and deleted branches. Its limits: it exists only in your local repository and is never pushed or cloned; entries expire (by default 90 days, and 30 days for entries no longer reachable from the branch); it records commits only, never uncommitted changes; and deleting a branch deletes that branch's own reflog, although `HEAD`'s reflog still remembers the commits.

### 5. Someone force-pushed `main` and commits disappeared from GitHub. How do you recover, and how do you prevent it?

Stop others from pulling and pushing blindly, then find someone who still has the commits: any clone that pulled before the force push still has them on its local `main`, and `git fetch` there shows `(forced update)`. If the remote branch is now an ancestor of that local branch, a normal `git push` restores it; otherwise, merge the two histories and push. Then undo the original bad change properly with `git revert`. GitHub's activity view for the repository can be filtered to force pushes, which helps establish what happened and when. Prevention: branch protection on `main`, which blocks force pushes by default, required pull requests, and a team rule that shared branches are only ever changed by adding commits.

### 6. When do you use `git stash`, and when is it the wrong tool?

Stash is for short interruptions: you have uncommitted changes and must switch branches or pull now. `git stash push -u -m "name"` saves tracked and untracked changes, and `git stash pop` brings them back and deletes the stash, while `apply` keeps it. It is the wrong tool for anything long-lived: stashes are local, not pushed, not backed up, and easy to forget in a list of anonymous entries. For longer work, commit on a branch and push it; you can tidy the commits before the pull request.

### 7. When is `git cherry-pick` the right tool, and what can go wrong?

When one specific commit must reach another branch without the rest of its branch: a fix needed in production while the feature it was written with is not ready, or a fix that must also go to an older release branch. Use `-x` so the new commit records its source. What can go wrong: the change may conflict on the target branch; cherry-picking many commits creates duplicate changes under different hashes and makes it hard to know what is where; and a picked commit may depend on an earlier commit that was not picked, so build and test after picking.

### 8. Trunk-based development or GitFlow: which would you choose for a web store like TE Kart?

Trunk-based. TE Kart is deployed often, as a single running version, so long-lived `develop` and `release` branches add merges and delay without solving a real problem. Short branches with pull requests, CI on every change, `main` always releasable, releases as tags, and feature flags for unfinished work keep changes small and conflicts small. GitFlow fits software released in planned versions where several versions are supported at once, such as installed desktop or mobile apps. Even GitFlow's author now recommends something simpler for continuously delivered software.

### 9. What is the difference between an annotated and a lightweight tag, and how do tags reach GitHub?

An annotated tag is an object with its own message, tagger and date; the Git documentation recommends it for releases. A lightweight tag is just a name for a commit, meant for private or temporary labels, and some commands such as `git describe` ignore lightweight tags by default. Tags are not sent by a plain `git push`: push one with `git push origin <tag>`, or use `--follow-tags` to send annotated tags on the commits you push. A published tag should never be moved; release a new version instead.

### 10. Why would a company keep application code and infrastructure code in separate repositories?

Because repositories are the unit of ownership and access. Infrastructure changes can affect production networking, data and security, so they need different reviewers and stricter controls than app changes. The two also change at different rhythms and go through different pipelines: app CI builds and tests images, while the infra repository describes what runs where. Keeping deployments as commits in the infra repository also gives a clear audit trail and simple rollback by revert. The cost is coordination: changes that span both need two pull requests in the right order, and versions must be matched. A monorepo with per-folder owners is a valid alternative; the decision should follow team boundaries and release flow.

## Production scenarios

### Scenario 1: a merged pull request broke the health check

On Friday evening a pull request to `tekart-ops` was merged and installed on the servers. Since then the health check has never failed, even during a test outage. `git log` shows the merged change added an early `exit 0`.

What to do, in order:

1. **Restore safety first.** Open the merged pull request on GitHub and click **Revert**. Review and merge the revert pull request it creates. Alternatively, on a branch: `git revert -m 1 <merge-commit>`, push, pull request.
2. **Deploy the revert** and prove it: run the health check against a stopped test service and see it print `FAIL` and exit 1.
3. **Do not** reset `main` and force-push. Other people and the servers have already pulled the bad commit; rewriting history would break their copies, and branch protection should reject it anyway.
4. **Fix forward later.** If the original change had a valid purpose (maintenance windows), build it properly, for example a flag file that the script reports clearly, in a new reviewed pull request.

### Scenario 2: a hotfix while `main` has unreleased work

Production runs `v1.3.0` of a script set. `main` already contains two merged changes that are not ready to deploy. A critical bug is found in `v1.3.0`.

```bash
git fetch --tags
git switch -c hotfix/1.3.1 v1.3.0
```

Fix the bug on this branch, commit, and push it for review. After approval, tag the hotfix commit `v1.3.1` (annotated), push the tag, and deploy `v1.3.1`. Then bring the fix to `main` so it is not lost in the next release: open a pull request from the hotfix branch, or `git cherry-pick -x <fix>` onto a branch from `main`. The tag is what makes this possible: you could branch from exactly what production runs.

### Scenario 3: committed to `main` locally by mistake

You made three commits on your local `main` that should have been a feature branch. `git status` says `Your branch is ahead of 'origin/main' by 3 commits.` Nothing is pushed.

```bash
git branch feature/my-change
git reset --hard origin/main
git switch feature/my-change
```

The first command puts a branch on your current commit, so the three commits are kept. The second moves `main` back to match the remote. This is safe **only** because nothing was pushed; check `git log --oneline origin/main..main` first, after a `git fetch`. If the commits had been pushed to `main`, you would leave them and revert instead.

### Scenario 4: a password committed, not yet pushed

You committed `backup.sh` with a password in it, two commits ago, and have not pushed. Because the commits are local, you can rewrite them: `git reset --soft HEAD~2` puts both commits' changes back in the staging area. Remove the password (read it from `~/.pgpass` as in C15), `git add`, and commit again. Before pushing, search what you are about to publish: `git log -p origin/main..HEAD | grep -i passw`. If it had already been pushed, this would be the C15 scenario: rotate the password first, because every clone already has it.

### Scenario 5: the tag points at the wrong commit

You pushed `v2.0.0` and the release pipeline built from it, then noticed the tag was created one commit too early. Do not delete and re-push `v2.0.0`: pipelines and people may have fetched it, and Git will not quietly update a tag someone already has, so different machines would disagree about what `v2.0.0` is. Tag the correct commit as `v2.0.1`, publish a release with a note explaining the mistake, and mark the `v2.0.0` release clearly in its notes.

# Quiz

## You edited `scripts/healthcheck.sh` but did not stage or commit it. Which command throws the edit away?
- [ ] `git revert HEAD`
- [x] `git restore scripts/healthcheck.sh`
- [ ] `git restore --staged scripts/healthcheck.sh`
- [ ] `git reset --soft HEAD~1`
> `git restore <file>` replaces the working-tree file with the last staged or committed version. It is permanent, because the edit was never committed. `--staged` would only unstage.

## You pushed a commit to `main` an hour ago and teammates have pulled it. Now you find it is broken. What is the safe undo?
- [ ] `git reset --hard HEAD~1`, then `git push --force`
- [ ] Delete the commit on GitHub
- [x] `git revert <commit>`, then a normal `git push`
- [ ] `git restore --source=HEAD~1 .` and then delete the branch
> Revert adds a new commit that cancels the old one, so nobody's history is rewritten. Reset plus force push deletes the commit from the shared branch and can delete other people's commits too.

## What does `git reset --soft HEAD~1` do?
- [x] Moves the branch back one commit and keeps that commit's changes staged
- [ ] Deletes the last commit and all its changes
- [ ] Creates a new commit that undoes the last one
- [ ] Unstages files but keeps the last commit
> `--soft` only moves the branch. The changes stay staged, ready to commit again, for example with a better message.

## After `git reset --hard HEAD~2` you realise you needed one of those commits. Where do you find its hash?
- [ ] `git log`
- [ ] `git status`
- [x] `git reflog`
- [ ] On GitHub, if you never pushed it
> `git log` only shows commits reachable from your branch, and the commits left the branch. The reflog records every position `HEAD` had, including the commits from before the reset.

## Which of these can the reflog NOT help you recover?
- [ ] A commit removed from a branch by `git reset --hard`
- [ ] A branch deleted with `git branch -D`
- [x] Edits that were never committed, discarded with `git restore <file>`
- [ ] The commit a branch pointed at before a rebase
> The reflog records where `HEAD` and branches pointed, so it only knows commits. Uncommitted edits were never in any commit.

## Your fetch prints `+ 70924a4...1d3d0a1 main -> origin/main (forced update)` and `git status` says you are ahead by 2 commits, but you made only one. What happened?
- [ ] Your last push failed
- [x] Someone force-pushed `main` backwards, removing commits that you still have locally
- [ ] Git detected a merge conflict
- [ ] Your local repository is corrupted
> A forced update means the remote branch was rewritten. Your local branch still has the removed commits; a normal push can usually restore them. Then the original problem should be fixed with a revert.

## You have uncommitted changes and a new untracked file, and must switch branches for five minutes. Which command parks both?
- [ ] `git stash`
- [x] `git stash push -u -m "wip"`
- [ ] `git reset --hard`
- [ ] `git restore .`
> Plain `git stash` does not include untracked files. `-u` includes them. `reset --hard` and `restore .` would destroy the changes instead of parking them.

## A fix is committed on your unfinished feature branch, and production needs only that fix today. What do you do?
- [ ] Merge the whole feature branch into `main`
- [ ] Copy the file by hand into `main` and commit it as your own change
- [x] Create a branch from `main` and run `git cherry-pick -x <fix-commit>`, then open a pull request
- [ ] Rebase `main` onto the feature branch
> Cherry-pick applies just that commit's change as a new commit. `-x` records the original commit's hash in the message, so the copy can be traced.

## You created the annotated tag `v1.0.0` and ran `git push`. GitHub shows no tag. Why?
- [ ] Annotated tags cannot be pushed
- [x] A plain `git push` does not push tags; you need `git push origin v1.0.0`
- [ ] GitHub only shows tags after a release is created
- [ ] The tag must be lightweight to appear on GitHub
> Tags are pushed explicitly, by name, or with `--follow-tags` for annotated tags on the commits you push. `git ls-remote --tags origin` shows what the remote really has.

## Why does TE Kart keep `tekart-infra` separate from `tekart-backend` and `tekart-frontend`?
- [ ] Git cannot store Terraform and application code in one repository
- [ ] GitHub limits each repository to one programming language
- [x] Different teams own them, they need different permissions and reviews, and they change and deploy at different rhythms
- [ ] Separate repositories make cloning faster, which is the main reason
> Repositories are the unit of access and review. Infrastructure changes can affect production directly, so the platform team owns and reviews them, while the app team ships code often. A monorepo with per-folder owners is a valid alternative with different trade-offs.

# Lab: Recover, backport and release tekart-ops
time: 90 min
points: 40

You will lose a commit on purpose and recover it with the reflog, fix a real bug in your backup script, move only that fix to `main` with cherry-pick, tag and publish your first release, and then work with a partner on parallel branches with reviews and a conflict.

Work in your WSL Ubuntu terminal (or the course Linux VM) on the machine with your `~/tekart-ops` repository from C15. Every `check:` command can be run from any folder.

You need: your `tekart-ops` repository on GitHub with your C07 scripts (C15), the pull request skills from C16, and a **partner** from your batch for the last step. Exchange GitHub usernames before you start.

> [!NOTE] The checks look for exact branch names (`feature/backup-retention`, `fix/backup-pipefail`) and the tag `v1.0.0`. Use these names, and do not delete `feature/backup-retention` during the lab: it holds the original of your fix.

## Start clean, in sync, with your partner invited
Make sure you start from a clean copy that matches GitHub:
```bash
cd ~/tekart-ops
git switch main
git pull
git status
```
Then invite your partner to your repository: on GitHub, open `tekart-ops`, click **Settings**, then **Collaborators** in the Access section, then **Add people**, and pick your partner's username. Your partner accepts the invitation from the email GitHub sends. Accept theirs too.
check: git -C ~/tekart-ops fetch -q && test -z "$(git -C ~/tekart-ops status --porcelain)" && test "$(git -C ~/tekart-ops rev-parse main)" = "$(git -C ~/tekart-ops rev-parse origin/main)"
hint: If `git status` lists changed files, commit them on a branch or stash them (`git stash push -u -m "before C17"`). If your `main` is ahead of `origin/main`, you committed on `main` directly: move those commits to a branch (Members, scenario 3) and open a pull request.

## Make a commit, lose it, and recover it with the reflog
Create the branch:
```bash
cd ~/tekart-ops
git switch -c feature/backup-retention
```
Create `scripts/prune-backups.sh` with the `cat > ... <<'EOF'` command from section 3 of the notes, using your own backup folder and file name pattern. Then commit it, and make the throwaway debug commit:
```bash
chmod +x scripts/prune-backups.sh
git add scripts/prune-backups.sh
git commit -m "Add prune-backups.sh: delete backups older than 7 days"
sed -i '2i set -x' scripts/healthcheck.sh
git commit -am "Print debug output in the health check"
```
Now make the classic mistake on purpose: run `git reset --hard HEAD~2` and confirm with `ls scripts` that `prune-backups.sh` is gone. Then recover: run `git reflog`, find the `commit: Add prune-backups.sh` entry, and `git reset --hard <its hash>`. The debug commit must stay gone. Copy the output of `git reflog -3` into your assignment notes.
check: git -C ~/tekart-ops reflog show feature/backup-retention | grep -q 'reset: moving to HEAD~' && git -C ~/tekart-ops ls-tree feature/backup-retention scripts/prune-backups.sh | grep -q '^100755' && ! git -C ~/tekart-ops log --format=%s feature/backup-retention | grep -qx 'Print debug output in the health check'
hint: The check needs three things: the `reset: moving to HEAD~2` entry in the branch's reflog, an executable `prune-backups.sh` on the branch (`chmod +x`, then commit), and no debug commit on the branch. If you recovered to the debug commit by mistake, run `git reset --hard HEAD~1` to drop it.

## Fix the backup bug on the feature branch
First prove the bug with the two `bash -c` lines from section 9 of the notes. Then open `scripts/backup.sh` and make sure its `set` line reads `set -euo pipefail` (if yours says `set -eu`, the `sed` command from the notes does it). Check `git diff`, then commit with the message `Make backup.sh fail when pg_dump fails`. Do not push or merge this branch: the pruning feature is not ready.
If your script already had `pipefail` from C07, make a different real fix to `backup.sh` instead, for example exiting with an error message when the backup folder does not exist, and commit it with a clear message. The fix commit must change only `scripts/backup.sh`.
check: test "$(git -C ~/tekart-ops diff-tree --no-commit-id --name-only -r feature/backup-retention)" = scripts/backup.sh && ! git -C ~/tekart-ops merge-base --is-ancestor feature/backup-retention origin/main
hint: The check looks at the newest commit on `feature/backup-retention`: it must change `scripts/backup.sh` and nothing else, and the branch must not have been merged into `main`. If you committed other files with it, `git reset --soft HEAD~1`, unstage the extra files with `git restore --staged <file>`, and commit again.

## Ship only the fix with cherry-pick
Copy the fix, and only the fix, to a new branch from `main`:
```bash
git switch main
git pull
git switch -c fix/backup-pipefail
git cherry-pick -x <hash of your fix commit>
git log -1
git push -u origin fix/backup-pipefail
```
On GitHub, open a pull request from `fix/backup-pipefail` into `main`, ask your partner to review it, and merge it. Keep the `(cherry picked from commit ...)` line in the commit message. Then update your local `main` with `git switch main` and `git pull`, and confirm with `ls scripts` that `prune-backups.sh` is not on `main`.
check: git -C ~/tekart-ops fetch -q && c=$(git -C ~/tekart-ops log origin/main --grep='cherry picked from commit' --format=%H -n1) && test -n "$c" && h=$(git -C ~/tekart-ops log -1 --format=%B "$c" | sed -n 's/.*cherry picked from commit \([0-9a-f]\{40\}\).*/\1/p' | head -n1) && test -n "$h" && git -C ~/tekart-ops merge-base --is-ancestor "$h" feature/backup-retention && ! git -C ~/tekart-ops cat-file -e "$c:scripts/prune-backups.sh" 2>/dev/null
hint: Find the fix hash with `git log --oneline main..feature/backup-retention`. If the check finds no `cherry picked from` line, you forgot `-x` or edited the line away while merging. If the pull request is not merged yet, redo the pick on your own fix branch: `git reset --hard main`, `git cherry-pick -x <hash>`, then `git push --force-with-lease` (acceptable here because only you use this branch). If it is already merged, ask your instructor. If `main` requires an approval, your partner (now a collaborator) can give it; you cannot approve your own pull request.

## Tag v1.0.0 and publish a GitHub release
Tag the `main` commit that contains the fix with an annotated tag, look at it, and push it:
```bash
git switch main
git pull
git tag -a v1.0.0 -m "tekart-ops 1.0.0: health check and nightly backup; backup failures are now reported"
git show --no-patch v1.0.0
git push origin v1.0.0
git ls-remote --tags origin
```
Then publish the release on GitHub: **Releases**, **Draft a new release**, **Choose a tag** `v1.0.0`, title `tekart-ops 1.0.0`, click **Generate release notes**, edit the text so it says what the release contains in plain words, and **Publish release**. Take a screenshot of the release page for the assignment. The check below proves the tag; the screenshot proves the release.
check: git -C ~/tekart-ops fetch -q && test "$(git -C ~/tekart-ops cat-file -t v1.0.0 2>/dev/null)" = tag && git -C ~/tekart-ops merge-base --is-ancestor 'v1.0.0^{commit}' origin/main && test "$(git -C ~/tekart-ops ls-remote origin 'refs/tags/v1.0.0^{}' | cut -f1)" = "$(git -C ~/tekart-ops rev-parse 'v1.0.0^{commit}')" && git -C ~/tekart-ops log --format=%B 'v1.0.0^{commit}' | grep -q 'cherry picked from commit'
hint: `cat-file -t` must print `tag`: if it prints `commit`, you made a lightweight tag. Fix it while it is minutes old, before you create the GitHub release and before anybody depends on it: `git tag -d v1.0.0`, `git push origin --delete v1.0.0` if you pushed it, then create it again with `-a` and push. If the last part fails, you tagged a commit from before the fix was merged: run `git pull` first.

## Team exercise: parallel branches, reviews and a conflict
Agree whose `tekart-ops` the pair will use; that person is the **owner**. The partner clones it next to their own work:
```bash
mkdir -p ~/team && cd ~/team
git clone git@github.com:OWNER-USERNAME/tekart-ops.git
```
1. **Owner:** add a changelog through a pull request. On a branch `docs/changelog`, create the file with `printf '## Unreleased\n\n## v1.0.0\n\n- backup.sh now fails when pg_dump fails, so a broken backup is reported.\n' > CHANGELOG.md`, commit, push, open a pull request; the partner reviews and the owner merges.
2. **Both, at the same time:** `git switch main`, `git pull`, then `git switch -c changelog/YOUR-NAME`. Make one small, real improvement to a script or the README, and add one line describing it directly under `## Unreleased` in `CHANGELOG.md`, starting with `- `. Commit with a clear message, push, open a pull request, and request a review from the other person.
3. **Review each other:** read the diff, leave at least one useful comment, and approve when you are satisfied. If you are in the middle of other changes when your partner needs you, stash them first.
4. **Merge one pull request.** The other now shows a conflict in `CHANGELOG.md`, because both of you added a line in the same place. Its author fixes it locally: `git switch changelog/YOUR-NAME`, `git fetch`, `git merge origin/main`, keep **both** lines, delete the conflict markers, `git add CHANGELOG.md`, `git commit`, `git push`. The reviewer checks again and approves; merge it.
5. **Both:** `git switch main`, `git pull`, and `git log --oneline --graph -10` to see both branches in the history.
check: r=~/tekart-ops; test -d ~/team/tekart-ops/.git && r=~/team/tekart-ops; git -C "$r" fetch -q && test "$(git -C "$r" log --no-merges v1.0.0..origin/main --format=%ae | sort -u | wc -l)" -ge 2 && test "$(git -C "$r" show origin/main:CHANGELOG.md | sed -n '/^## Unreleased/,/^## v/p' | grep -c '^- ')" -ge 2 && ! git -C "$r" grep -qE '^(<<<<<<<|>>>>>>>)' origin/main
hint: The check uses `~/team/tekart-ops` if it exists, otherwise `~/tekart-ops`. It needs commits from two different email addresses after `v1.0.0`, at least two entries under `## Unreleased`, and no conflict markers anywhere on `main`. No partner available? Clone your own repository again into `~/team/tekart-ops`, set a different email there with `git config user.email`, and play both roles; GitHub does not let you approve your own pull request, so leave review comments instead.

# Assignment: Undo, recover and release with evidence
due: 2
rubric: Decision guide in your own words 25 | Revert of a merged change 20 | Force-push drill and recovery 20 | Release v1.1.0 15 | Commit messages and evidence quality 10 | Reflection 10

Show that you can choose the right undo, recover from the worst one, and release, with real output for every claim.

1. **Your decision guide.** Write a table of six situations you could really meet in `tekart-ops` (at least two not committed, two local commits, two shared). For each: is it shared, which command you would use, why, and the command that proves it worked afterwards.
2. **Revert a merged change.** With your partner, pick one change merged in the team exercise and agree to undo it. Undo it with GitHub's **Revert** button, or on a branch with `git revert -m 1 <merge-commit>` (plain `git revert <commit>` if the pull request was squash-merged), through a reviewed pull request. Paste `git show --no-patch` of the revert commit (the line `This reverts commit ...` must be visible) and show the file content proving the change is gone.
3. **Force-push drill, in `~/practice` only.** Reproduce section 7 of the notes: Ravi resets and force-pushes, you notice and recover without `--force`, then you revert the bad commit. Paste the `(forced update)` lines, `git reflog show origin/main`, and `git ls-remote origin refs/heads/main` before and after the recovery. Never run this against GitHub.
4. **Release v1.1.0.** Work in the repository your pair used for the team exercise: one of you makes the release, the other reviews the pull request and the release notes, and both submit the evidence with your role stated. Through a pull request, move the `## Unreleased` entries in `CHANGELOG.md` under a new `## v1.1.0` heading (update or remove the line for anything you reverted in part 2). Decide with SemVer whether this release is a minor or a patch release and explain why in two sentences (rename the tag if your answer is not 1.1.0). Create the annotated tag, push it, and publish a GitHub release whose notes come from the changelog. Paste `git ls-remote --tags origin` and add a screenshot of the release page.
5. **Reflect (5 to 8 sentences).** A teammate proposes moving the Terraform for TE Kart's production database into `tekart-backend`, "so everything is in one place". Using today's notes, give one real benefit, one real risk, and your recommendation.

Submit one Markdown file, `docs/c17-assignment.md`, added to your `tekart-ops` repository through a pull request. Paste every command and its output as text, and include the lab's `git reflog -3` output and the screenshot of your `v1.0.0` release. Share the link with your instructor.
