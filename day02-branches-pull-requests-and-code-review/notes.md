---
day: 2
core: C16
title: Branches, Pull Requests & Code Review
module: Git & GitHub
summary: Stop pushing straight to main. Make every TE Kart change on its own branch, send it through a pull request that a teammate reviews, choose between merge and rebase, resolve a conflict on purpose, and lock main with a GitHub ruleset so nobody can skip the review.
minutes: 55
free_questions: 3
---

# Notes

At the end of C15 your TE Kart scripts were in Git and on GitHub. You edited, committed and pushed straight to `main`. With one person, that works.

Now picture two people. Asha raises the health check's timeout because the store is slow during a sale. On the same morning Ravi makes the timeout configurable. Both edit the same line. Both push to `main`. Somebody's change wins, nobody reviewed either one, and the health check that pages the on-call engineer at night is now whatever was pushed last.

Today you fix that. From today, **nobody pushes to `main`**. Every change goes on its own branch, through a pull request, past a reviewer, and only then into `main`.

## What you will be able to do

- Make every change on a short-lived feature branch with a clear name, and push that branch to GitHub.
- Open a pull request, write a description a reviewer can act on, and respond to review comments.
- Review someone else's pull request: comment, request changes or approve, and say why.
- Explain what a fast-forward and a merge commit are, and what GitHub's merge button really does.
- Bring a branch up to date with `main` by merging or by rebasing, and know when rebasing is not allowed.
- Cause a merge conflict, read the conflict markers, resolve it, and prove the result is correct.
- Protect `main` with a GitHub ruleset that requires a pull request and an approving review.
- Prove that a change was reviewed and that a conflict was resolved, from the history itself.

> [!TIP] Open the [Git branching simulator](https://siva9800.github.io/devops-animations/git/git-branching.html) in another tab. You can build branches and watch a merge and a rebase happen while you read.

## An analogy first: changing the TE Kart warehouse shelves

Go back to TE Kart's warehouse from C15. The main shelves are what the pickers use to fill real orders. If something on them is wrong, customers get the wrong parcel.

- **The side bay.** Nobody rearranges the main shelves directly. You take a trolley to a side bay and prepare your change there. If it goes wrong, the main shelves never noticed.
- **The change request form.** When your trolley is ready, you fill in a form: what you changed, why, and how you checked it.
- **The supervisor's check.** A second person walks over, looks at the trolley, asks questions, and signs the form, or sends you back to fix something.
- **Restocking.** Only a signed form lets the trolley onto the main shelves.
- **The lock on the shelf door.** The door to the main shelves only opens for a signed form. Even the warehouse manager cannot walk in with an unsigned trolley.
- **Two trolleys, one slot.** If two people prepared different items for the same shelf slot, someone has to decide what goes there. A machine cannot decide that for you.

| Warehouse | Git and GitHub | What it really is |
|---|---|---|
| Main shelves | **`main` branch** | The version that is deployed and that everyone builds on |
| Side bay with your trolley | **Feature branch** | A branch for one change, made from `main` |
| Change request form | **Pull request (PR)** | A request on GitHub to merge your branch into `main`, with a description and a discussion |
| Supervisor's check and signature | **Code review and approval** | A teammate reads the change and approves it or asks for changes |
| Restocking | **Merge** | Your branch's commits become part of `main` |
| Lock on the shelf door | **Branch protection (ruleset)** | A GitHub rule that blocks direct pushes to `main` and requires an approved PR |
| Two trolleys for one slot | **Merge conflict** | Two branches changed the same lines, and a person must choose the result |

Where the analogy breaks: preparing a trolley takes effort, but a Git branch costs almost nothing. As you saw in C15, a branch is only a name that points at a commit. That is why teams can make a new branch for every small change.

## 1. The wrong way: everyone pushes to main

Here is what goes wrong when a team shares one branch and pushes to it directly:

1. **Nobody reads a change before it is live.** A typo in the health check reaches the server the moment someone pulls.
2. **Changes collide.** Two people edit the same file. One push is rejected (you saw `! [rejected] main -> main (fetch first)` in C15), and the rushed fix-up is where mistakes happen.
3. **There is no record of why.** `git log` says what changed. It does not say what was discussed, what was tested, or who agreed.
4. **Half-finished work blocks everyone.** If your change needs two days, `main` is broken for two days, or you do not commit for two days.

The fix is a workflow, not a command: **branch, pull request, review, merge.** Git gives you branches and merges. GitHub adds pull requests, reviews and the rules that make the workflow compulsory.

## 2. Practice setup: two teammates, one remote

To see two people work at once, you need two copies of a repository and one shared remote. As in C15, a **bare** repository on your disk stands in for GitHub. Each person gets their own clone.

Work in your WSL Ubuntu terminal. Create the shared remote and Asha's clone:

```bash
mkdir -p ~/practice/c16 && cd ~/practice/c16
git init --bare remote/tekart-ops.git
git clone remote/tekart-ops.git asha
```

```text
Initialized empty Git repository in /home/asha/practice/c16/remote/tekart-ops.git/
Cloning into 'asha'...
warning: You appear to have cloned an empty repository.
done.
```

The warning is expected: the remote has no commits yet. Give Asha's clone the health-check script from C15 and a README, then push:

```bash
cd asha
mkdir scripts
cat > scripts/healthcheck.sh <<'EOF'
#!/bin/bash
set -euo pipefail

url="${TEKART_URL:-http://localhost/ready}"

if curl -fsS --max-time 10 "$url" > /dev/null; then
  echo "$(date -Is) OK $url"
else
  echo "$(date -Is) FAIL $url" >&2
  exit 1
fi
EOF
chmod +x scripts/healthcheck.sh
printf '# tekart-ops\n\nScripts and systemd units that keep TE Kart running.\n' > README.md
git add scripts/healthcheck.sh README.md
git commit -m "Add TE Kart health-check script and README"
git push -u origin main
```

`cat > file <<'EOF'` writes every line up to `EOF` into the file. The quotes around `'EOF'` stop the shell from expanding `$url` while writing, so the script is saved exactly as shown.

```text
[main (root-commit) 4da7db6] Add TE Kart health-check script and README
 2 files changed, 14 insertions(+)
 create mode 100644 README.md
 create mode 100755 scripts/healthcheck.sh
To /home/asha/practice/c16/remote/tekart-ops.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

Now Ravi's laptop. Clone the same remote into a second folder:

```bash
cd ~/practice/c16
git clone remote/tekart-ops.git ravi
cd ravi
git config user.name "Ravi Kumar"
git config user.email "ravi@example.com"
```

Without `--global`, `git config` writes to **this repository only** (into `ravi/.git/config`). So commits made in this folder say "Ravi Kumar", and commits in Asha's folder still say "Asha Rao". Check:

```bash
git config user.name
git log --format="%h %an %s"
```

```text
Ravi Kumar
4da7db6 Asha Rao Add TE Kart health-check script and README
```

`%h` is the short hash, `%an` the author name and `%s` the commit message's first line. Your hashes will differ from the ones in these notes: they include the date and time.

## 3. Feature branches in practice

A **feature branch** is a branch made from `main` for one piece of work: one fix, one feature, one config change. It lives for hours or days, not months. When the work is merged, the branch is deleted.

### Name branches so others can read them

Most teams use `type/short-description`, lowercase, with hyphens:

| Prefix | Use it for | Example |
|---|---|---|
| `fix/` | Something is broken or wrong | `fix/healthcheck-timeout` |
| `feature/` | New behaviour | `feature/configurable-timeout` |
| `docs/` | Documentation only | `docs/timer-readme` |
| `chore/` | Housekeeping that changes no behaviour | `chore/update-gitignore` |

A name like `test1`, `asha-branch` or `new` tells a reviewer nothing. The `/` is only part of the name; Git does not treat it as a folder you have to create.

### Always start from an up-to-date main

Asha's ticket: during sales, the store sometimes needs more than 10 seconds to answer, and the health check raises false alarms. She starts by making sure her `main` matches the remote:

```bash
cd ~/practice/c16/asha
git switch main
git pull
git switch -c fix/healthcheck-timeout
```

```text
Already on 'main'
Your branch is up to date with 'origin/main'.
Already up to date.
Switched to a new branch 'fix/healthcheck-timeout'
```

Why pull first? A branch starts from whatever commit you are on. If your `main` is a week old, your branch is a week old before you type a line, and you will meet conflicts that were never necessary.

### Change, look, commit

She edits the script (with nano or any editor) and changes `--max-time 10` to `--max-time 15`. Look before you commit, as in C15:

```bash
git diff
```

```text
diff --git a/scripts/healthcheck.sh b/scripts/healthcheck.sh
index 1df3dbb..66aa1c0 100755
--- a/scripts/healthcheck.sh
+++ b/scripts/healthcheck.sh
@@ -3,7 +3,7 @@ set -euo pipefail
 
 url="${TEKART_URL:-http://localhost/ready}"
 
-if curl -fsS --max-time 10 "$url" > /dev/null; then
+if curl -fsS --max-time 15 "$url" > /dev/null; then
   echo "$(date -Is) OK $url"
 else
   echo "$(date -Is) FAIL $url" >&2
```

One line changed, and it is the line she meant. Commit it:

```bash
git add scripts/healthcheck.sh
git commit -m "Give the health check 15 seconds during sale traffic"
git log --oneline --graph --all
```

```text
[fix/healthcheck-timeout aca9ce5] Give the health check 15 seconds during sale traffic
 1 file changed, 1 insertion(+), 1 deletion(-)
* aca9ce5 Give the health check 15 seconds during sale traffic
* 4da7db6 Add TE Kart health-check script and README
```

`--graph` draws the history as lines of `*` and `|`, and `--all` includes every branch, not only the one you are on. You will use this combination all day.

### Push the branch

```bash
git push -u origin fix/healthcheck-timeout
```

```text
To /home/asha/practice/c16/remote/tekart-ops.git
 * [new branch]      fix/healthcheck-timeout -> fix/healthcheck-timeout
branch 'fix/healthcheck-timeout' set up to track 'origin/fix/healthcheck-timeout'.
```

The branch now exists on the remote too, and `-u` links the local branch to it, exactly like `main` in C15. When you push a new branch to GitHub, GitHub also prints a link that opens a pull request for it:

```text
remote: Create a pull request for 'fix/healthcheck-timeout' on GitHub by visiting:
remote:      https://github.com/YOUR-USERNAME/tekart-ops/pull/new/fix/healthcheck-timeout
```

`git branch -vv` shows each local branch, its latest commit, and the remote branch it tracks:

```bash
git branch -vv
```

```text
* fix/healthcheck-timeout aca9ce5 [origin/fix/healthcheck-timeout] Give the health check 15 seconds during sale traffic
  main                    4da7db6 [origin/main] Add TE Kart health-check script and README
```

### Ravi works at the same time

Ravi has two tickets: document how often the health check runs, and make the timeout configurable. He keeps them on **separate** branches, so each can be reviewed and merged on its own:

```bash
cd ~/practice/c16/ravi
git switch -c docs/timer-readme
printf '\nThe health check runs every 5 minutes from systemd/healthcheck.timer.\n' >> README.md
git add README.md
git commit -m "Document how often the health check runs"
git push -u origin docs/timer-readme

git switch main
git switch -c feature/configurable-timeout
```

`>>` appends to the end of the file instead of replacing it. Note that Ravi switched back to `main` before creating his second branch. Otherwise `feature/configurable-timeout` would have started from the docs branch and carried the README change with it.

On the second branch he changes the same `curl` line, so the timeout comes from an environment variable with 10 as the default:

```text
-if curl -fsS --max-time 10 "$url" > /dev/null; then
+if curl -fsS --max-time "${TEKART_TIMEOUT:-10}" "$url" > /dev/null; then
```

`${TEKART_TIMEOUT:-10}` means "the value of `TEKART_TIMEOUT`, or 10 if it is not set". He commits and pushes:

```bash
git add scripts/healthcheck.sh
git commit -m "Make the health-check timeout configurable"
git push -u origin feature/configurable-timeout
git log --oneline --graph --all
```

```text
* 319cf55 Document how often the health check runs
| * 223cdcd Make the health-check timeout configurable
|/  
* 4da7db6 Add TE Kart health-check script and README
```

Two branches grow out of the same commit. Ravi's clone does not know about Asha's branch yet: he has not fetched since she pushed. Asha changed line 6, and Ravi's second branch changed line 6 too. Keep that in mind.

## 4. Pull requests

A **pull request** (PR) is a GitHub page that says: "please merge branch X into branch Y". It holds the commits, the full diff, a description, and a discussion. It is a GitHub feature, not a Git command. GitLab calls the same thing a **merge request**.

Two words you will see on every PR:

- **Base branch:** where the change will go. Almost always `main`.
- **Compare branch** (also called the **head** branch): where the change comes from. Your feature branch.

### The flow

```mermaid
sequenceDiagram
    participant A as Asha (author)
    participant G as GitHub
    participant R as Ravi (reviewer)
    A->>G: git push -u origin fix/healthcheck-timeout
    A->>G: Open a pull request: base main, compare fix/healthcheck-timeout
    G->>R: Review requested
    R->>G: Line comment: why 15 and not 30?
    A->>G: Reply in the thread (or push a new commit)
    R->>G: Approve
    A->>G: Merge pull request, then Delete branch
    A->>A: git switch main, git pull, git branch -d
```

Notice what does not happen: nobody runs `git push origin main`. The only way into `main` is the merge button on an approved PR.

### Opening a pull request on GitHub

1. Push your branch. On the repository page GitHub shows a yellow banner with **Compare & pull request**. Click it (or open the link from the push output).
2. Check the two branch boxes at the top: **base: main** and **compare:** your branch. GitHub says whether the branches can be merged automatically.
3. Write a **title** that says what the change does, like a good commit message.
4. Write a **description** (below).
5. On the right, under **Reviewers**, pick your reviewer.
6. Click **Create pull request**.

If the work is not ready for review yet, open the dropdown next to the button and choose **Create draft pull request**. A draft shows your progress without asking anyone to review it.

The PR page has tabs. **Conversation** holds the description and discussion. **Commits** lists the commits. **Files changed** shows the diff, and is where reviewers leave line comments.

### A description a reviewer can act on

The diff shows **what** changed. The description must say **why**, **how you checked it**, and **what happens if it goes wrong**. For operations changes, the last part matters most, because the change runs on a real server.

```text
Why
During sale traffic /ready sometimes takes 11-12 s to answer, and the
health check raises false alarms at 10 s.

What changed
scripts/healthcheck.sh: curl --max-time 10 -> 15.

How I tested it
bash -n scripts/healthcheck.sh (no syntax errors)
TEKART_URL=http://localhost/ready scripts/healthcheck.sh  -> OK
Against a stopped backend -> FAIL and exit code 1 after 15 s.

Risk and rollback
A real outage is now reported up to 5 s later.
Rollback: revert this PR.
```

GitHub fills the description box from a file called `.github/pull_request_template.md` if your repository has one, so the whole team uses the same headings.

> [!NOTE] A pull request updates itself. If a reviewer asks for a change, make it on the same branch, commit and push. The new commit appears in the same PR. Do not close the PR and open a new one: the discussion would be lost.

## 5. Code review

**Code review** means another person reads your change before it is merged. It is not a test of you. It is a second pair of eyes on something that will run in production.

### What a reviewer of a TE Kart change looks for

1. **Does it do what the description says, and nothing else?** A PR titled "raise the timeout" that also changes the backup script is two PRs.
2. **Is it correct?** For a script: quoting, exit codes, `set -euo pipefail`. Did the author run `bash -n` and `shellcheck` (C07)?
3. **What happens when it fails?** Does the health check still exit non-zero when the store is down? Will the timer notice?
4. **Is anything secret in it?** Passwords, tokens, internal addresses.
5. **Can it be rolled back?** Is it small enough to undo cleanly?

The best reviewers do not only read. They check: they fetch the branch, run the script, run `bash -n`. Reading a diff tells you what the author wrote. Running it tells you what it does.

### The three kinds of review

On the **Files changed** tab, click the `+` next to a line to comment on it. When you are done, click **Review changes**, write a summary, and choose one:

| Choice | Meaning |
|---|---|
| **Comment** | General feedback. Neither approves nor blocks. |
| **Approve** | "This is ready to merge." Counts towards required approvals. |
| **Request changes** | "This must be fixed before merging." |

Then click **Submit review**.

GitHub does not let the author approve their own PR. The Approve option is not available on your own pull request. That rule is the whole point of review: someone other than the author must agree.

### Writing comments people can act on

| Unhelpful | Helpful |
|---|---|
| "This is wrong." | "If `/ready` hangs, this waits 15 s. The timer runs every 5 min, so that is fine. Can you confirm the timer interval?" |
| "Why??" | "Why 15 and not 30? Is there a measurement behind it? Please add it to the description." |
| "Fix the style." | "`shellcheck` warns SC2086 on line 12: quote `$url`." |

Be specific, explain why, and ask questions rather than give orders. When you are the author, reply to every comment, even if only with "Done in 3f2a1c9".

## 6. Merging: fast-forward and merge commits

Ravi approves Asha's PR. What does merging actually do to the history? There are two shapes.

### Fast-forward

If `main` has not moved since the branch was made, the branch is simply `main` plus some commits. Git can merge by sliding the `main` label forward. No new commit is created. In Asha's clone, standing in for GitHub's merge button:

```bash
cd ~/practice/c16/asha
git switch main
git merge fix/healthcheck-timeout
```

```text
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
Updating 4da7db6..aca9ce5
Fast-forward
 scripts/healthcheck.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
```

`git merge X` means "bring branch X into the branch I am on". So you always switch to the receiving branch first. `Fast-forward` confirms the label just moved. She pushes `main`:

```bash
git push
```

```text
To /home/asha/practice/c16/remote/tekart-ops.git
   4da7db6..aca9ce5  main -> main
```

> [!WARNING] This local merge and push is only standing in for GitHub's merge button in the practice. On your real repository, from today, `main` changes only through a merged pull request. In section 9 you make GitHub enforce that.

### Merge commit (three-way merge)

If **both** sides have new commits, the branches have **diverged**. No label can slide forward to include both. Git then compares three commits: the **merge base** (the last commit both sides share) and the two tips. It combines the changes and records a **merge commit**: a commit with **two parents**, one from each side. You will make one in section 7.

### What GitHub's merge button does

The green button on a PR has a dropdown with three methods:

| Method | What happens to `main` | History afterwards |
|---|---|---|
| **Create a merge commit** (the default) | Always adds a merge commit, even when a fast-forward was possible (Git's `--no-ff`) | Every PR is visible as "Merge pull request #N from ..." with its commits underneath |
| **Squash and merge** | All the PR's commits become one new commit on `main` | Short and tidy; the individual commits are not on `main` |
| **Rebase and merge** | The PR's commits are copied onto the tip of `main`, one by one, with no merge commit | Straight line; the copied commits get new hashes |

In this course you use **Create a merge commit**. Each merged PR then leaves a "Merge pull request" commit, which is part of your proof that the change went through review.

## 7. Keeping a branch up to date: merge vs rebase

Ravi fetches and looks at where his docs branch stands:

```bash
cd ~/practice/c16/ravi
git fetch
git switch docs/timer-readme
git log --oneline --graph docs/timer-readme origin/main
```

```text
From /home/asha/practice/c16/remote/tekart-ops
 * [new branch]      fix/healthcheck-timeout -> origin/fix/healthcheck-timeout
   4da7db6..aca9ce5  main                    -> origin/main
Switched to branch 'docs/timer-readme'
Your branch is up to date with 'origin/docs/timer-readme'.
* 319cf55 Document how often the health check runs
| * aca9ce5 Give the health check 15 seconds during sale traffic
|/  
* 4da7db6 Add TE Kart health-check script and README
```

`main` moved on (Asha's fix), and his branch does not include it. They have diverged:

```mermaid
flowchart RL
    D["319cf55<br/>Document how often..."] --> A["4da7db6<br/>Add health check"]
    F["aca9ce5<br/>15 seconds"] --> A
    BR(["docs/timer-readme"]) -.-> D
    OM(["origin/main"]) -.-> F
```

Should he bring `main`'s new commits into his branch before merging? Often yes: so he can test his change together with what is already in `main`, and so that any conflict is resolved by him, on his branch, before review. There are two ways. Branches are cheap, so he makes a copy of his branch for each and compares:

```bash
git branch try-merge
git branch try-rebase
```

`git branch NAME` creates a branch at the current commit without switching to it.

### Option 1: merge main into your branch

```bash
git switch try-merge
git merge --no-edit origin/main
git log --oneline --graph
```

```text
Switched to branch 'try-merge'
Merge made by the 'ort' strategy.
 scripts/healthcheck.sh | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
*   28a0043 Merge remote-tracking branch 'origin/main' into try-merge
|\  
| * aca9ce5 Give the health check 15 seconds during sale traffic
* | 319cf55 Document how often the health check runs
|/  
* 4da7db6 Add TE Kart health-check script and README
```

- He merges `origin/main`, the fresh copy he just fetched, not his local `main`, which is still old.
- `--no-edit` accepts Git's suggested message for the merge commit. Without it, Git opens your editor with that message.
- `ort` is the name of Git's default merge algorithm. You do not need to choose it.

The new commit `28a0043` has two parents. Ask Git to print them (`%p` means "parent hashes"):

```bash
git log -1 --format="%h %p %s"
```

```text
28a0043 319cf55 aca9ce5 Merge remote-tracking branch 'origin/main' into try-merge
```

### Option 2: rebase your branch onto main

**Rebase** means: take my branch's commits, and replay them one by one on top of another commit, as if I had started my work from there.

```bash
git switch try-rebase
git rebase origin/main
git log --oneline --graph
```

```text
Switched to branch 'try-rebase'
Successfully rebased and updated refs/heads/try-rebase.
* 3e82cb8 Document how often the health check runs
* aca9ce5 Give the health check 15 seconds during sale traffic
* 4da7db6 Add TE Kart health-check script and README
```

A straight line, and no merge commit. But look closely at the hash: Ravi's commit was `319cf55`, and now it is `3e82cb8`. Same message, same change, **different commit**. A commit's hash covers its parent (C15), and this commit now has a different parent. Rebase does not move commits. It makes new copies and moves the branch label to them.

```mermaid
flowchart RL
    subgraph M["After merge: history kept, one extra commit"]
        direction RL
        M3["28a0043<br/>merge commit"] --> M1["319cf55"]
        M3 --> M2["aca9ce5"]
        M1 --> M0["4da7db6"]
        M2 --> M0
    end
    subgraph R["After rebase: straight line, new hash"]
        direction RL
        R2["3e82cb8<br/>copy of 319cf55"] --> R1["aca9ce5"] --> R0["4da7db6"]
    end
```

### Compare them

| | Merge | Rebase |
|---|---|---|
| Changes existing commits? | No | Yes: your branch's commits are replaced by copies with new hashes |
| History shape | Shows that work happened in parallel | A straight line, as if the work was done in order |
| Extra commit | One merge commit | None |
| Conflicts | Resolved once, in the merge commit | Resolved commit by commit, as each one is replayed |
| Safe on a branch other people have commits on? | Yes | No |

### The golden rule of rebase

> **Never rebase commits that other people already have and may have built on.**

Rebasing replaces commits. If a teammate has the old ones, their copy and yours now disagree about history, and the next push or pull turns into a mess of duplicate commits. In practice:

- Rebasing **your own feature branch**, which only you push to, is fine. Most teams do it to keep PRs tidy.
- **Never** rebase `main`, or a branch a teammate is also committing to.

### Pushing a rebased branch

Ravi decides to rebase his real docs branch. He deletes the experiments first:

```bash
git switch docs/timer-readme
git branch -d try-merge try-rebase
```

```text
error: the branch 'try-merge' is not fully merged.
If you are sure you want to delete it, run 'git branch -D try-merge'
error: the branch 'try-rebase' is not fully merged.
If you are sure you want to delete it, run 'git branch -D try-rebase'
```

`-d` is the safe delete: it refuses when the branch has commits that exist nowhere else. Here that is intended (they were experiments), so he uses the capital `-D`, which deletes anyway:

```bash
git branch -D try-merge try-rebase
git rebase origin/main
git status
```

```text
Deleted branch try-merge (was 28a0043).
Deleted branch try-rebase (was 3e82cb8).
Successfully rebased and updated refs/heads/docs/timer-readme.
On branch docs/timer-readme
Your branch and 'origin/docs/timer-readme' have diverged,
and have 2 and 1 different commits each, respectively.
  (use "git pull" if you want to integrate the remote branch with yours)
```

"Diverged" because the remote branch still has the old commit `319cf55`, while his branch now has Asha's commit plus the new copy: 2 commits on his side, 1 on the remote's. A normal push is refused:

```bash
git push
```

```text
To /home/asha/practice/c16/remote/tekart-ops.git
 ! [rejected]        docs/timer-readme -> docs/timer-readme (non-fast-forward)
error: failed to push some refs to '/home/asha/practice/c16/remote/tekart-ops.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Do not follow that hint here. `git pull` would merge the old commit back in, and the branch would contain the same change twice. He replaced the commit on purpose, so the remote must be told to accept the replacement:

```bash
git push --force-with-lease
```

```text
To /home/asha/practice/c16/remote/tekart-ops.git
 + 319cf55...1e07a57 docs/timer-readme -> docs/timer-readme (forced update)
```

`--force-with-lease` replaces the remote branch only if it is still where you last saw it. If a teammate pushed to it in the meantime, it refuses, instead of silently deleting their work the way a plain `--force` would. The `+` and `(forced update)` mark the replacement. Use it only on your own feature branch; in section 9 you make GitHub block force pushes to `main` completely.

(This rebased commit is `1e07a57`, not `3e82cb8` like the experiment: the copy was made at a different time, and the time is part of the hash.)

### When git pull asks you to choose

In C15 you met this message and were told C16 would explain it. A reviewer can add a commit to your PR branch on GitHub (for example by accepting a suggested change). That is what Asha did on Ravi's docs PR: she committed a wording change to `docs/timer-readme` from the PR page. Ravi, not knowing, added a line to the same README on his laptop:

```bash
printf 'Logs go to the journal: journalctl -u healthcheck.service\n' >> README.md
git add README.md
git commit -m "Say where the health-check logs go"
```

Now his branch and the remote branch both have a commit the other lacks. They have diverged, and `git pull` stops:

```bash
git pull
```

```text
From /home/asha/practice/c16/remote/tekart-ops
   1e07a57..eec4992  docs/timer-readme -> origin/docs/timer-readme
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.
```

The fetch part worked (the `From` lines), then Git stopped before changing your branch. It will not guess whether you want a merge or a rebase. You now know both:

- `git pull --no-rebase`: fetch, then **merge** the remote branch into yours.
- `git pull --rebase`: fetch, then **rebase** your local, unpushed commits on top of the remote branch. Your unpushed commits are only yours, so this is safe and keeps the branch straight.

Ravi's local commit was not pushed yet, so he rebases:

```bash
git pull --rebase
git push
```

```text
Successfully rebased and updated refs/heads/docs/timer-readme.
To /home/asha/practice/c16/remote/tekart-ops.git
   eec4992..2a1aa7e  docs/timer-readme -> docs/timer-readme
```

A normal push works this time, because his branch now contains the reviewer's commit plus his own on top. These notes pass `--rebase` or `--no-rebase` explicitly every time, so you always know which one you used.

## 8. Merge conflicts

A **merge conflict** happens when two branches changed **the same lines** (or lines right next to each other) of the same file, in different ways. Git can combine changes to different files, or to different parts of one file, on its own. When both sides changed the same lines, it cannot know which result is right, so it stops and asks you.

A conflict is not an error and nothing is broken. It is Git refusing to guess.

### Cause one on purpose

Ravi's `feature/configurable-timeout` branch changed line 6. Asha's merged fix changed line 6 too. On GitHub, his PR would now say **This branch has conflicts that must be resolved**. He resolves it on his own branch, by merging the latest `main` into it:

```bash
git switch feature/configurable-timeout
git fetch
git merge origin/main
```

```text
Switched to branch 'feature/configurable-timeout'
Your branch is up to date with 'origin/feature/configurable-timeout'.
Auto-merging scripts/healthcheck.sh
CONFLICT (content): Merge conflict in scripts/healthcheck.sh
Automatic merge failed; fix conflicts and then commit the result.
```

The merge has stopped halfway. Ask Git where you are:

```bash
git status
```

```text
On branch feature/configurable-timeout
Your branch is up to date with 'origin/feature/configurable-timeout'.

You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   scripts/healthcheck.sh
```

`both modified` names the file that needs you. Open it:

```bash
cat scripts/healthcheck.sh
```

```text
#!/bin/bash
set -euo pipefail

url="${TEKART_URL:-http://localhost/ready}"

<<<<<<< HEAD
if curl -fsS --max-time "${TEKART_TIMEOUT:-10}" "$url" > /dev/null; then
=======
if curl -fsS --max-time 15 "$url" > /dev/null; then
>>>>>>> origin/main
  echo "$(date -Is) OK $url"
else
  echo "$(date -Is) FAIL $url" >&2
  exit 1
fi
```

### Read the markers

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Start of **your** side: the branch you are on (`HEAD`) |
| `=======` | Divider between the two sides |
| `>>>>>>> origin/main` | End of **their** side: the branch you are merging in |

Everything outside the markers merged cleanly and needs no attention.

### The escape hatch: abort

If you are confused, or started the merge on the wrong branch, you can always go back to exactly where you were before the merge:

```bash
git merge --abort
git status
```

```text
On branch feature/configurable-timeout
Your branch is up to date with 'origin/feature/configurable-timeout'.

nothing to commit, working tree clean
```

Nothing is lost. Run `git merge origin/main` again when you are ready.

### Resolve it: decide, do not just pick a side

The tempting fix is to keep one side and delete the other. Ask what each side **meant**:

- Asha's side: "the default timeout should be 15 seconds".
- Ravi's side: "the timeout should be configurable".

Both are right, and neither side alone gives you both. Keeping "ours" loses the new default; keeping "theirs" loses the configurability. The correct result combines them:

```text
if curl -fsS --max-time "${TEKART_TIMEOUT:-15}" "$url" > /dev/null; then
```

Edit the file so the three marker lines and both old versions are gone, and only this line remains. If you cannot tell what a side meant, ask its author. That conversation is part of resolving a conflict.

### The wrong way: git add before you look

Here is a mistake that reaches production more often than you would think. Ravi is in a hurry, runs `git add` on the file **with the markers still in it**, and checks the status:

```text
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   scripts/healthcheck.sh
```

"All conflicts fixed." Git believes him. `git add` is how you **tell** Git a file is resolved; Git does not check the content. Committed and merged, the health check would fail with a syntax error on every run.

Git can check for leftover markers, if you ask:

```bash
git diff --cached --check
```

```text
scripts/healthcheck.sh:6: leftover conflict marker
scripts/healthcheck.sh:8: leftover conflict marker
scripts/healthcheck.sh:10: leftover conflict marker
```

`--check` reports leftover conflict markers and whitespace problems. `--cached` checks what is staged. (Before you stage, plain `git diff --check` checks your working files.)

### Verify, then finish the merge

After editing the file correctly, prove it before you commit:

```bash
grep -nE '^(<<<<<<<|=======|>>>>>>>)' scripts/healthcheck.sh || echo "no markers"
bash -n scripts/healthcheck.sh && echo "syntax OK"
```

```text
no markers
syntax OK
```

- `grep -nE` searches for any line starting with one of the three markers. `grep` exits with 1 when it finds nothing, so `|| echo` prints "no markers" only in that case.
- `bash -n` reads the script and checks its syntax without running it. Combined with `shellcheck` (C07), it catches most broken resolutions.

Now mark the file resolved and complete the merge:

```bash
git add scripts/healthcheck.sh
git commit --no-edit
git log --oneline --graph
```

```text
[feature/configurable-timeout 31c5f7a] Merge remote-tracking branch 'origin/main' into feature/configurable-timeout
*   31c5f7a Merge remote-tracking branch 'origin/main' into feature/configurable-timeout
|\  
| * aca9ce5 Give the health check 15 seconds during sale traffic
* | 223cdcd Make the health-check timeout configurable
|/  
* 4da7db6 Add TE Kart health-check script and README
```

`git commit` with no `-m` during a merge uses Git's prepared merge message; `--no-edit` accepts it without opening the editor. Then he pushes, and the PR on GitHub updates: the conflict warning disappears, and the reviewer can see exactly how it was resolved.

```bash
git push
```

```text
To /home/asha/practice/c16/remote/tekart-ops.git
   223cdcd..31c5f7a  feature/configurable-timeout -> feature/configurable-timeout
```

### Conflicts during a rebase

If Ravi had chosen `git rebase origin/main` instead, he would meet the same conflict, worded differently:

```text
CONFLICT (content): Merge conflict in scripts/healthcheck.sh
error: could not apply 223cdcd... Make the health-check timeout configurable
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
```

The steps are the same (edit, verify, `git add`), but you finish with `git rebase --continue` instead of `git commit`. Git may open your editor to confirm the commit message; save and close it. `git rebase --abort` is the escape hatch.

One trap: during a rebase the sides are swapped. `HEAD` in the markers is the branch you are rebasing **onto** (here `main`), and the other side is **your** commit being replayed. Git is building on top of `main`, so `main` is "where you are". Read the content, not only the labels.

### Resolve on GitHub or locally?

For simple conflicts, a PR page offers a **Resolve conflicts** button with a web editor. It works, but you cannot run `bash -n` or `shellcheck` in a browser. These notes resolve conflicts locally, so you can test the result before you push it.

### How to have fewer conflicts

- Keep branches short-lived and small. A two-hour branch rarely conflicts; a three-week branch always does.
- Pull `main` before you start, and bring it into long-running branches often.
- Do not mix unrelated changes in one branch, and do not reformat a whole file in the same PR as a real change.

## 9. Branch protection and required reviews

Everything so far is a habit. Habits break at 2 a.m. **Branch protection** makes GitHub enforce the workflow: `main` cannot be changed except through a pull request that someone else approved.

GitHub has two ways to set this up:

- **Rulesets** (newer, used in this course): named sets of rules you can switch on and off. Several can apply to the same branch, and anyone with read access to the repository can see them.
- **Classic branch protection rules** (older): one rule per branch pattern. Still supported, and you will meet them in existing repositories.

Both can exist on one repository. Where they overlap, the strictest rule wins.

> [!WARNING] Availability depends on your plan. With **GitHub Free**, rulesets and branch protection work on **public** repositories only. For **private** repositories you need GitHub Pro (verified students can get it free through GitHub Education), Team or Enterprise. On a free private repository the settings are not available to you.

### The rules that matter for TE Kart

In a branch ruleset these rules appear under **Branch rules**:

| Rule | What it does | For `main` |
|---|---|---|
| **Restrict deletions** | Only people on the bypass list can delete the branch | On (ticked by default) |
| **Block force pushes** | Nobody can force-push and rewrite the branch | On (ticked by default) |
| **Require a pull request before merging** | Every change must come through a PR | On |
| Required approvals | How many approving reviews a PR needs (0 to 10) | 1 |
| Dismiss stale pull request approvals when new commits are pushed | A new commit cancels earlier approvals, so the final version is what gets approved | Recommended for teams |
| Require review from Code Owners | Files listed in a `CODEOWNERS` file need their owner's approval | Later, for bigger teams |
| **Require status checks to pass** | Automated tests must pass before merging | Later, in the CI/CD module |
| Require linear history | No merge commits on the branch | Off: this course merges with merge commits |

Approvals count only from people with write access to the repository. On a personal repository that means you and the collaborators you invite. Since you cannot approve your own PR, a required approval always needs a second person.

A **CODEOWNERS** file (in `.github/`, the repository root or `docs/`) maps paths to the people who must review them, for example everything under `systemd/` to the platform team. You will not need it in this course's labs.

### Bypass: who may skip the rules

A ruleset has a **bypass list**, which is empty by default. With an empty list, the rules apply to everyone, including you as the repository owner. Keep it empty.

Classic branch protection behaves differently: by default its rules **do not apply to admins**, and the owner of a personal repository is an admin. Only the option **Do not allow bypassing the above settings** changes that. This difference is a common reason for "but we had branch protection" incidents.

### Creating the ruleset

1. On the repository, click **Settings**.
2. In the left sidebar, under **Code, planning, and automation**, open **Rulesets**.
3. Click **New ruleset**, then **New branch ruleset**.
4. **Ruleset name:** `protect-main`.
5. **Enforcement status:** change it from **Disabled** to **Active**. New rulesets start as Disabled, and a disabled ruleset protects nothing.
6. **Target branches:** **Add target**, then **Include default branch**.
7. Under **Branch rules**, keep **Restrict deletions** and **Block force pushes**, tick **Require a pull request before merging**, and set **Required approvals** to 1.
8. Click **Create**.

```mermaid
flowchart LR
    DP["git push origin main"] --> RS{"Ruleset protect-main"}
    RS -- "direct push" --> NO["Rejected: GH013<br/>changes must be made through a pull request"]
    BR["Push a branch, open a PR"] --> AP{"Approved by someone<br/>with write access?"}
    AP -- "not yet" --> WAIT["Merge blocked"]
    AP -- "yes" --> OK["Merge pull request<br/>(merge commit on main)"]
```

### What a blocked push looks like

With the ruleset active, a direct push to `main` is refused by GitHub:

```text
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/YOUR-USERNAME/tekart-ops/rules?ref=refs%2Fheads%2Fmain
remote:
remote: - Changes must be made through a pull request.
remote:
To github.com:YOUR-USERNAME/tekart-ops.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

`remote rejected` means Git sent the push and GitHub's rules turned it down. Nothing changed on GitHub. The fix is the workflow: push a branch and open a pull request.

On the PR page, until someone approves, GitHub shows that a review is required and the merge button is blocked. After an approval it turns green.

### Prove the protection is on

Do not trust a settings page you clicked through once. Test it. GitHub's API lists the active rules for a branch, and for a public repository anyone can read it:

```bash
curl -s https://api.github.com/repos/YOUR-USERNAME/tekart-ops/rules/branches/main | grep '"type"'
```

```text
    "type": "deletion",
    "type": "non_fast_forward",
    "type": "pull_request",
```

`deletion` is Restrict deletions, `non_fast_forward` is Block force pushes, and `pull_request` is Require a pull request. An empty list (`[]`) means no active ruleset covers `main`: usually because the enforcement status is still Disabled. The order of the lines may differ.

## 10. After the merge: clean up

When a PR is merged, the branch has done its job. GitHub shows a **Delete branch** button on the merged PR; click it. Then bring your clone up to date. In the practice, Ravi's two PRs have been merged (as PR 2 and PR 3) and their branches deleted on the remote. Asha syncs:

```bash
cd ~/practice/c16/asha
git switch main
git pull
```

```text
Already on 'main'
Your branch is up to date with 'origin/main'.
From /home/asha/practice/c16/remote/tekart-ops
   aca9ce5..c1ecfbd  main       -> origin/main
Updating aca9ce5..c1ecfbd
Fast-forward
 README.md              | 5 ++++-
 scripts/healthcheck.sh | 2 +-
 2 files changed, 5 insertions(+), 2 deletions(-)
```

Notice the first two lines: before the pull, Git said "up to date" about a remote that had moved. You know why from C15. `git pull` on `main` is always a fast-forward in this workflow, because nobody commits on `main` locally.

Delete the merged local branch, and the remote-tracking branches whose remote branch is gone:

```bash
git branch -d fix/healthcheck-timeout
git fetch --prune
git branch -a
```

```text
Deleted branch fix/healthcheck-timeout (was aca9ce5).
From /home/asha/practice/c16/remote/tekart-ops
 - [deleted]         (none)     -> origin/fix/healthcheck-timeout
* main
  remotes/origin/main
```

- `git branch -d` worked without complaint: the branch's commits are in `main`, so nothing is lost.
- `--prune` removes remote-tracking branches such as `origin/fix/healthcheck-timeout` when the branch no longer exists on the remote. Without it they stay in `git branch -a` forever.

When you are done with the practice, delete it: `rm -rf ~/practice/c16`.

## 11. Prove it: the review and the conflict are in the history

"It was reviewed" is a claim. Here is the evidence, from Asha's clone.

The full graph shows every branch and merge:

```bash
git log --oneline --graph -10
```

```text
*   c1ecfbd Merge pull request #3 from ravi/feature/configurable-timeout
|\  
| *   31c5f7a Merge remote-tracking branch 'origin/main' into feature/configurable-timeout
| |\  
| * | 223cdcd Make the health-check timeout configurable
* | |   4cfbe99 Merge pull request #2 from ravi/docs/timer-readme
|\ \ \  
| |_|/  
|/| |   
| * | 2a1aa7e Say where the health-check logs go
| * | eec4992 Apply suggestion from code review
| * | 1e07a57 Document how often the health check runs
|/ /  
* / aca9ce5 Give the health check 15 seconds during sale traffic
|/  
* 4da7db6 Add TE Kart health-check script and README
```

(In the practice, the "Merge pull request" commits were made with `git merge --no-ff` to imitate GitHub's button. On GitHub they are made for you, with exactly this message.)

A busy graph is normal. To see only `main`'s own story, follow the first parent of each commit:

```bash
git log --first-parent --oneline
```

```text
c1ecfbd Merge pull request #3 from ravi/feature/configurable-timeout
4cfbe99 Merge pull request #2 from ravi/docs/timer-readme
aca9ce5 Give the health check 15 seconds during sale traffic
4da7db6 Add TE Kart health-check script and README
```

The first parent of a merge commit is the branch that received the merge, so this lists one line per change that reached `main`. Every change after the first commit should be a "Merge pull request" line. `aca9ce5` is the one exception: it was merged in section 6 by a local fast-forward, not by a PR. On a protected `main`, that is impossible.

Find the conflict resolution:

```bash
git log --merges --oneline
```

```text
c1ecfbd Merge pull request #3 from ravi/feature/configurable-timeout
4cfbe99 Merge pull request #2 from ravi/docs/timer-readme
31c5f7a Merge remote-tracking branch 'origin/main' into feature/configurable-timeout
```

`--merges` lists only merge commits. `31c5f7a` is Ravi's update from `main`. Show it:

```bash
git show 31c5f7a
```

```text
commit 31c5f7af401add18eef3ba877beee3abe792f905
Merge: 223cdcd aca9ce5
Author: Ravi Kumar <ravi@example.com>
Date:   Tue Dec 8 10:00:06 2026 +0000

    Merge remote-tracking branch 'origin/main' into feature/configurable-timeout
    
    # Conflicts:
    #       scripts/healthcheck.sh

diff --cc scripts/healthcheck.sh
index 3a4031e,66aa1c0..8210c25
--- a/scripts/healthcheck.sh
+++ b/scripts/healthcheck.sh
@@@ -3,7 -3,7 +3,7 @@@ set -euo pipefai
  
  url="${TEKART_URL:-http://localhost/ready}"
  
- if curl -fsS --max-time "${TEKART_TIMEOUT:-10}" "$url" > /dev/null; then
 -if curl -fsS --max-time 15 "$url" > /dev/null; then
++if curl -fsS --max-time "${TEKART_TIMEOUT:-15}" "$url" > /dev/null; then
    echo "$(date -Is) OK $url"
  else
    echo "$(date -Is) FAIL $url" >&2
```

Three pieces of evidence in one commit:

- `Merge: 223cdcd aca9ce5`: two parents, Ravi's commit and Asha's.
- `Conflicts: scripts/healthcheck.sh`: because he used `--no-edit`, Git kept its note of which file conflicted in the message.
- `diff --cc` is a **combined diff**. It has two columns of `+` and `-`, one for each parent. A line starting with `++` exists in **neither** parent: it is the line the person resolving the conflict wrote. A reviewer can check the resolution here without reading the whole file.

On GitHub, the proof is on the PR page: the **Conversation** tab shows the reviewer's "approved these changes" and the purple **Merged** badge. Finally, the C15 check still applies: `git rev-parse HEAD` must equal `git ls-remote origin refs/heads/main`.

## Common mistakes and how to diagnose them

| You see | What it means | Check with | Fix |
|---|---|---|---|
| You committed, then noticed `git branch` says `* main` | You worked on `main` instead of a branch | `git status` says `Your branch is ahead of 'origin/main' by 1 commit.` | Do not push. Run `git switch -c fix/name` to keep the work on a branch; moving `main` back is covered in C17 |
| `fatal: Need to specify how to reconcile divergent branches.` | Your branch and its remote both have new commits | `git status` says "have diverged" | `git pull --rebase` if your extra commits are unpushed; otherwise `git pull --no-rebase` |
| `CONFLICT (content): Merge conflict in <file>` | Both sides changed the same lines | `git status` lists `both modified` | Edit, verify (`bash -n`, `git diff --check`), `git add`, then `git commit` (merge) or `git rebase --continue` (rebase) |
| `error: Merging is not possible because you have unmerged files.` | A merge or rebase is still in progress | `git status` | Finish it, or `git merge --abort` / `git rebase --abort` |
| `fatal: cannot switch branch while rebasing` | A rebase stopped on a conflict and is waiting for you | `git status` says `rebase in progress` | `git rebase --continue` after resolving, or `git rebase --abort` |
| `! [rejected] ... (non-fast-forward)` right after a rebase | The remote still has your old commits | `git status` says "have diverged" | On your own feature branch only: `git push --force-with-lease`. Never on `main` |
| `GH013: Repository rule violations found for refs/heads/main.` | The ruleset blocked a direct push | Read the `- ` line under it | Push a branch and open a PR. This is the protection working |
| Direct push to `main` still works after you created a ruleset | The ruleset is not enforced | Ruleset page shows **Disabled**; the API check above prints `[]` | Set **Enforcement status** to **Active**; on a free private repo, rulesets are not available |
| No Approve option on your PR | Authors cannot approve their own PRs | You are the PR author | Request a review from your partner |
| PR says **This branch has conflicts that must be resolved** | `main` changed the same lines since you branched | `git fetch`, then `git merge origin/main` on your branch | Resolve locally, verify, commit, push. The PR updates itself |
| Conflict markers in a merged file, script fails with a syntax error | Someone ran `git add` without removing the markers | `git grep -nE '^(<<<<<<<|>>>>>>>)'` | Fix in a new branch and PR; add `bash -n` to your checks before `git add` |
| `error: the branch '<name>' is not fully merged.` | The branch has commits that are not in `main` | `git log --oneline main..<name>` lists them | Merge them through a PR first, or use `-D` only if you are sure they are not needed |

## Go deeper

These lessons on the `main` branch of this repository go further than this day:

- [Branching and parallel development, in depth](https://github.com/siva9800/learn-git/blob/main/day2-branching-merging/notes.md): more branch diagrams, fast-forward and three-way merges.
- [Collaboration workflow and essential commands](https://github.com/siva9800/learn-git/blob/main/day4-advanced-git/notes.md): pull requests, forks, merge vs rebase, interactive rebase and squashing.
- [Remote repositories and GitHub](https://github.com/siva9800/learn-git/blob/main/day3-remote-github/notes.md): the fork-and-pull-request workflow for open-source projects.
- [Git and GitHub interview question bank](https://github.com/siva9800/learn-git/blob/main/interview-questions.md): sections 3, 4 and 7 match this day.
- [Git branching simulator](https://siva9800.github.io/devops-animations/git/git-branching.html): watch a merge and a rebase step by step.

Official references: [Pro Git: basic branching and merging](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging), [Pro Git: rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing), [GitHub: about rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets), [GitHub: about merge methods](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/about-merge-methods-on-github), [GitHub: about pull request reviews](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/reviewing-changes-in-pull-requests/about-pull-request-reviews).

## Recap

- **Nobody pushes to `main`.** Every change: pull `main`, `git switch -c type/short-name`, commit, `git push -u origin <branch>`, open a PR.
- A **pull request** asks to merge a compare branch into a base branch. Its description says why, how you tested, and how to roll back.
- **Review** means reading and checking. Comment, approve or request changes. Authors cannot approve their own PRs.
- **Fast-forward** moves the label; a **merge commit** has two parents. GitHub's default button always makes a merge commit.
- **Merge** keeps history and adds one commit. **Rebase** replays your commits as new copies on top. Never rebase commits others already have; after rebasing your own branch, push with `--force-with-lease`.
- A **conflict** means both sides changed the same lines. Read what each side meant, combine them, then verify with `bash -n` and `git diff --check` before `git add`. `--abort` always takes you back.
- A **ruleset** on `main` (Active, require a PR, 1 approval, block force pushes, restrict deletions) turns the habit into a rule. Free plan: public repositories only.
- **Prove it:** `git log --first-parent` shows one merge per PR; `git show` on the resolution merge shows the `++` lines you wrote; the PR page shows the approval.

Next, in C17: undoing mistakes (`revert`, `reset`, `reflog`), `stash` and `cherry-pick`, branching strategies, and tags for releases.

# Members

## Interview questions with model answers

### 1. What is the difference between `git merge` and `git rebase`? When do you use each?

Both integrate changes from one branch into another. Merge creates a merge commit with two parents and leaves existing commits untouched, so history shows that work happened in parallel. Rebase replays your commits on top of the other branch as new commits with new hashes, giving a straight history with no merge commit. I rebase my own feature branch onto `main` to keep it current and tidy before review, and I merge (through the PR button) to bring reviewed work into `main`. I never rebase commits other people already have.

### 2. What is the golden rule of rebase, and why does it exist?

Do not rebase commits that others already have. Rebase replaces commits with copies that have different hashes. Anyone holding the old commits now has a history that disagrees with the remote; when they pull, Git sees both versions and merges them, producing duplicate commits and confusing conflicts. On your own unshared feature branch the old commits exist only in your clone and on your branch's remote copy, so rebasing and then `git push --force-with-lease` is safe.

### 3. Why `--force-with-lease` instead of `--force`?

`--force` overwrites the remote branch unconditionally, deleting any commits a teammate pushed since you last fetched. `--force-with-lease` only overwrites if the remote branch still points where your remote-tracking branch says it does, so it refuses if someone else pushed in the meantime. It is still a rewrite: use it only on your own branches, and protect `main` with a rule that blocks force pushes for everyone.

### 4. Explain a fast-forward merge and why GitHub's default merge button does not do one.

A fast-forward happens when the receiving branch has no commits the other branch lacks; Git just moves the branch label forward and no merge commit is created. GitHub's "Create a merge commit" uses `--no-ff`, so every PR produces a merge commit even when a fast-forward was possible. That keeps a visible record of each PR (its number and branch in the message), lets `git log --first-parent main` list one entry per change, and lets you revert a whole PR by reverting one commit.

### 5. Walk me through resolving a merge conflict. How do you know your resolution is correct?

`git status` shows the `both modified` files. In each, I read both sides between the markers and work out what each change intended, asking the authors if unclear. I write the result that satisfies both intentions, which is often neither side as-is. Then I verify: no markers left (`git diff --check`), the file is valid (`bash -n` and `shellcheck` for scripts, `nginx -t` for nginx config, the test suite for code), and ideally I run it. Only then `git add` and `git commit`. I push so the resolution is visible in the PR, where the combined diff (`git show` on the merge) shows exactly the lines I wrote. If I get lost, `git merge --abort` returns me to the start.

### 6. How would you configure protection for the `main` branch of a production infrastructure repository?

A ruleset targeting the default branch, enforcement Active, an empty or minimal bypass list. Rules: require a pull request with at least one approval (two for critical repositories), dismiss stale approvals on new commits, require approval of the most recent push by someone other than the pusher, require review from code owners for sensitive paths, require status checks (lint, tests, security scan, `terraform plan`) to pass, block force pushes and restrict deletions. I would test it by trying a direct push and confirming GH013, and audit the bypass list regularly. With classic branch protection I would also enable "Do not allow bypassing the above settings", because by default admins are exempt.

### 7. Compare "Create a merge commit", "Squash and merge" and "Rebase and merge".

Merge commit keeps every commit and adds a merge commit: full history, PR boundaries visible, easy to revert a whole PR, but a busier graph. Squash and merge turns the PR into one commit on `main`: a clean one-line-per-change history, but individual commits and their authorship detail are lost from `main`, and continuing work on the same branch afterwards causes repeated conflicts. Rebase and merge copies each commit onto `main` without a merge commit: linear history with individual commits, but new hashes and no single commit to revert for the whole PR. Teams pick one and enforce it with the repository's merge settings or a ruleset.

### 8. A developer is the repository owner. Why can't they approve their own pull request, and why does that matter?

GitHub does not allow pull request authors to approve their own PRs, whatever their role. Required approvals exist so that a second person has looked at the change; self-approval would turn the rule into a checkbox. That is also why, on a personal repository, required reviews only work once you invite a collaborator with write access.

### 9. `git pull` fails with "Need to specify how to reconcile divergent branches". What happened and what are your options?

The local branch and its remote counterpart both have commits the other lacks, and current Git versions (Ubuntu 24.04 ships 2.43) refuse to choose between merging and rebasing for you. Options: `git pull --rebase` to replay my local, unpushed commits on top of the remote ones (linear and safe, since those commits are only mine); `git pull --no-rebase` to create a merge commit; or `git pull --ff-only`, which refuses unless no integration is needed. On `main` in a PR workflow this should never happen, because nobody commits there locally; if it does, someone committed to `main` by mistake.

## Production scenarios

### Scenario 1: "We had branch protection", but an unreviewed change broke the health check

One night someone pushed a change straight to `main` of the ops repository. It was installed on the servers, the health check started exiting 0 even when the store was down, and the next outage went unnoticed until customers complained. The repository had classic branch protection requiring one review.

Diagnose: `git log --first-parent --oneline main` shows the change as a plain commit, not a "Merge pull request" commit, so it never went through a PR. The protection rule did not have "Do not allow bypassing the above settings" ticked, and the person who pushed was a repository admin: by default, classic protection does not apply to admins.

Fix: revert the bad commit through a PR (C17), then move to a ruleset with an empty bypass list, or tick the bypass option. Prevent: add a status check that runs `bash -n` and `shellcheck`, and a test that runs the health check against a stopped backend and expects exit code 1. The lesson: test your protection by trying to break it.

### Scenario 2: a conflict resolution that kept both sides

After a conflict on the `curl` line, someone deleted only the marker lines and kept both versions. The script now runs two `curl` commands. It still passes `bash -n`, because it is valid Bash, but every health check takes twice as long and the first `curl` ignores `TEKART_TIMEOUT`.

Diagnose: `git log --merges` finds the resolution merge; `git show <merge>` shows two `++` lines where one was expected. Prevent: reviewers must read the combined diff of conflict-resolution merges, not only the PR's overall diff; authors must state in the PR that they resolved a conflict and how. Syntax checks catch broken resolutions, but only review catches wrong ones.

### Scenario 3: a teammate rebased the shared branch

Two engineers were both pushing to `feature/new-backup`. One rebased it onto `main` and force-pushed. The other pulled and saw their recent commits duplicated, then hit conflicts on changes they never touched.

What happened: the rebase replaced commits both people had, breaking the golden rule. `--force-with-lease` did not help because the person who rebased had fetched just before. Recovery: stop pushing, agree which version of the branch is correct, and have the second engineer re-apply their missing commits on top (C17 shows how to find "lost" commits with `reflog` and move them with `cherry-pick`). Prevent: shared branches are merged, never rebased; or each person works on their own branch and opens their own PR.

### Scenario 4: the three-week branch

A branch that rewrites all systemd units has been open for three weeks. Merging `main` into it now reports conflicts in most of the files it touches, and nobody remembers why half the changes were made.

Prevention is the only real fix: small PRs merged within a day or two, and `main` brought into long-running branches often so conflicts arrive one at a time. To rescue it: split the branch into several smaller PRs, merge the uncontroversial ones first, and resolve the rest with the original authors present.

### Scenario 5: an urgent fix and a required review

TE Kart's backup script is failing every night and the fix is one line. A senior engineer suggests temporarily disabling the ruleset to push it faster.

The right answer: keep the ruleset. Open a tiny PR with a clear description ("backup fails since 3 nights; one-line fix; tested by running the script manually; rollback: revert"), and ask a reviewer directly. A one-line PR can be reviewed in two minutes. Emergencies are exactly when unreviewed changes cause second incidents. If the organisation truly needs a break-glass path, define it in advance (a named bypass role, with every bypass logged and reviewed afterwards), not by switching protection off at 2 a.m.

# Quiz

## Asha's `main` has not moved since she created `fix/timeout`. She runs `git switch main` and `git merge fix/timeout`. What happens?
- [x] Git fast-forwards: it moves `main` to the branch's latest commit without creating a new commit
- [ ] Git creates a merge commit with two parents
- [ ] Git asks her to resolve a conflict
- [ ] Nothing, because merges only happen on GitHub
> When the receiving branch has no commits of its own since the branch point, Git only has to move the label forward. That is a fast-forward.

## Which statement about rebase is true?
- [ ] Rebase moves your existing commits; their hashes stay the same
- [x] Rebase creates new copies of your commits on top of another commit, with new hashes
- [ ] Rebase creates a merge commit with two parents
- [ ] Rebase is the same as `git pull --no-rebase`
> A commit's hash covers its parent. Replaying a commit on a new parent creates a different commit, and the branch label moves to the copies.

## After rebasing your own feature branch, `git push` is rejected with `(non-fast-forward)`. What do you do?
- [ ] Run `git pull`, as the hint suggests, then push
- [ ] Run `git push --force`
- [ ] Delete the branch on GitHub and open a new pull request
- [x] Run `git push --force-with-lease`, because you replaced the commits on purpose and only you push to this branch
> Pulling would merge the old commits back in and duplicate your work. `--force-with-lease` replaces the remote branch, but refuses if someone else pushed to it since your last fetch.

## Which branch must you never rebase and force-push?
- [ ] A local branch you have not pushed yet
- [ ] Your own feature branch that only you push to
- [x] `main`, or any branch teammates also commit to
- [ ] A branch you created five minutes ago
> Rebasing replaces commits. If other people already have the old commits, their history and the remote's no longer agree. This is the golden rule of rebase.

## A merge stops with `CONFLICT (content): Merge conflict in scripts/healthcheck.sh`. You edit the file. What should you do before `git add`?
- [ ] Nothing; `git add` checks that the conflict is fixed
- [ ] Run `git merge --abort` to save your resolution
- [ ] Push the branch so GitHub can check it
- [x] Check for leftover markers and test the file, for example `git diff --check` and `bash -n scripts/healthcheck.sh`
> `git add` is how you tell Git a file is resolved; it does not look at the content. Git will happily accept a file that still contains `<<<<<<<` markers.

## In a merge conflict, what is between `<<<<<<< HEAD` and `=======`?
- [x] Your side: the version on the branch you are on
- [ ] The version from the branch you are merging in
- [ ] The version from the last common commit
- [ ] Git's suggested resolution
> During a merge, HEAD is your current branch. The other side, after `=======`, comes from the branch you are merging in. During a rebase the two sides are the other way round.

## You created a ruleset that requires a pull request for `main`, but a direct push to `main` still succeeds. What is the most likely cause?
- [ ] Rulesets only apply to pushes made from the GitHub website
- [x] The ruleset's enforcement status is still Disabled, which is the default for a new ruleset
- [ ] Rulesets take 24 hours to start working
- [ ] You must also add yourself to the bypass list
> New rulesets start as Disabled. Set Enforcement status to Active. Adding yourself to the bypass list would do the opposite: let you skip the rules.

## On your personal GitHub Free account, why can't you turn on required reviews for a private repository?
- [x] On GitHub Free, rulesets and branch protection are available for public repositories only; private repositories need a paid plan such as GitHub Pro
- [ ] Required reviews only work in organisation accounts
- [ ] Private repositories cannot have pull requests
- [ ] You need at least three collaborators first
> GitHub documents rulesets and protected branches as available in public repositories with GitHub Free, and in public and private repositories with GitHub Pro, Team and Enterprise Cloud.

## You opened a PR and want to approve it yourself so you can merge it. What happens?
- [ ] It works, because you own the repository
- [ ] It works only if the ruleset allows 0 approvals
- [x] You cannot: GitHub does not let pull request authors approve their own pull requests
- [ ] It works, but GitHub sends an email to the other collaborators
> Required approvals must come from someone other than the author, with write access. That is the point of a review.

## Which command shows one line per change that reached `main`, when every PR was merged with a merge commit?
- [ ] `git log --all --oneline`
- [ ] `git branch -a`
- [x] `git log --first-parent --oneline main`
- [ ] `git log --merges --oneline --all`
> Following only the first parent of each merge commit walks `main`'s own line, so you see each "Merge pull request" commit and not the commits inside each branch. `--merges --all` would also list merges made on feature branches, such as conflict resolutions.

# Lab: Ship a small TE Kart change through a reviewed pull request
time: 90 min
points: 40

You will lock `main` of your `tekart-ops` repository with a ruleset, make a small TE Kart change to the health-check script on two branches that collide on the same line, get both through reviewed pull requests, and resolve the conflict between them on your own branch.

Work in your WSL Ubuntu terminal, in the `~/tekart-ops` repository you pushed to GitHub in C15. Every `check:` command can be run from any folder.

You need:

- Your `tekart-ops` repository from C15, with `scripts/healthcheck.sh` and SSH access to GitHub.
- **A partner** with a GitHub account, who will review your pull requests while you review theirs. If you have no partner, ask your instructor to be your reviewer.

> [!NOTE] GitHub only lets someone other than the author approve a pull request, and only collaborators with write access count. That is why this lab needs a second person. Four of the checks also read GitHub's public API, which allows about 60 requests an hour from one network address without logging in. If a whole class shares one connection and a check fails with `403`, wait a few minutes and run it again.

## Start from an up-to-date main
Go to your repository, switch to `main` and pull. Make sure there is nothing uncommitted.
```bash
cd ~/tekart-ops
git switch main
git pull
git status
```
check: (cd ~/tekart-ops && git fetch -q && test "$(git branch --show-current)" = main && test "$(git rev-parse main)" = "$(git rev-parse origin/main)" && test -z "$(git status --porcelain)")
hint: If `git status` lists changes, commit them or remove them first. If your branch is "ahead" of origin/main, you have local commits that were never pushed: push them before you start, because from this lab on, main only changes through pull requests.

## Make the repository public and add your partner
On GitHub Free, rulesets work on public repositories only. Before you make `tekart-ops` public, prove once more that its history has no secrets, using the same search as in C15: `git log -p --all | grep -inE 'passw(or)?d=.?[A-Za-z0-9]|://[^:/ ]+:[^@ /$]+@'` must print nothing. Also look at `git log --format='%an <%ae>' | sort -u`: the names and emails listed become public. Then on GitHub: **Settings**, **General**, scroll to **Danger Zone**, click **Change visibility** and choose public, then confirm. Next, **Settings**, **Collaborators**, **Add people**, and invite your partner. Your partner accepts the invitation from their email or GitHub notifications. Do the same in the other direction, so you can review your partner's pull requests.
check: curl -fsS "https://api.github.com/repos/$(git -C ~/tekart-ops remote get-url origin | sed -E 's#^.*github\.com[:/]##; s#\.git$##')" | grep -q '"private": false'
hint: The check asks GitHub's public API about the repository in your origin URL. If it fails, the repository is still private (the API answers 404 for private repositories it cannot see). If you have GitHub Pro (for example through GitHub Education) you may keep the repository private: this check and the two API-based checks later cannot see it, so put screenshots of the ruleset and approvals in your assignment instead.

## Protect main with a ruleset
Create a branch ruleset (section 9 of the notes): **Settings**, **Rulesets**, **New ruleset**, **New branch ruleset**. Name it `protect-main`, set **Enforcement status** to **Active**, add the target **Include default branch**, keep **Restrict deletions** and **Block force pushes**, tick **Require a pull request before merging** and set **Required approvals** to 1. Leave the bypass list empty. Click **Create**. Then look at the rules GitHub reports for `main`:
```bash
curl -s https://api.github.com/repos/YOUR-USERNAME/tekart-ops/rules/branches/main | grep '"type"'
```
check: r=$(curl -fsS "https://api.github.com/repos/$(git -C ~/tekart-ops remote get-url origin | sed -E 's#^.*github\.com[:/]##; s#\.git$##')/rules/branches/main") && echo "$r" | grep -q '"type": "pull_request"' && echo "$r" | grep -Eq '"required_approving_review_count": [1-9]' && echo "$r" | grep -q '"type": "non_fast_forward"' && echo "$r" | grep -q '"type": "deletion"'
hint: If the API returns `[]`, the ruleset is not active: open it and change Enforcement status from Disabled to Active. If `pull_request` is there but the check still fails, Required approvals is still 0.

## Make two branches that change the same line
Both branches start from the same `main`. On the first, change the timeout in the `curl` line of `scripts/healthcheck.sh` to 15 seconds (`--max-time 15`). On the second, starting again from `main`, make the same line read the timeout from a variable: `--max-time "${TEKART_TIMEOUT:-10}"`. If your `curl` line has no `--max-time` yet, add it in both branches, at the same place. Run `bash -n scripts/healthcheck.sh` before each commit.
```bash
git switch -c fix/healthcheck-timeout
nano scripts/healthcheck.sh
bash -n scripts/healthcheck.sh && git diff
git add scripts/healthcheck.sh
git commit -m "Give the health check 15 seconds during sale traffic"
git push -u origin fix/healthcheck-timeout

git switch main
git switch -c feature/configurable-timeout
nano scripts/healthcheck.sh
bash -n scripts/healthcheck.sh && git diff
git add scripts/healthcheck.sh
git commit -m "Make the health-check timeout configurable"
git push -u origin feature/configurable-timeout
git log --oneline --graph --all
```
check: (cd ~/tekart-ops && git fetch -q && git rev-parse -q --verify origin/fix/healthcheck-timeout >/dev/null && git rev-parse -q --verify origin/feature/configurable-timeout >/dev/null && git diff --name-only origin/main...origin/fix/healthcheck-timeout | grep -qx scripts/healthcheck.sh && git diff --name-only origin/main...origin/feature/configurable-timeout | grep -qx scripts/healthcheck.sh && { git merge-tree --write-tree origin/fix/healthcheck-timeout origin/feature/configurable-timeout >/dev/null; test $? -eq 1; })
hint: The last part of the check asks Git to try merging the two branches in memory (`git merge-tree`) and passes only if they conflict. If it fails there, the two branches changed different lines, or the second branch was created from the first instead of from main: `git log --oneline --graph --all` must show two separate lines starting at the same commit.

## Try to push straight to main, then open PR 1
Run this only after the ruleset check passed. First try to sneak the fix into `main` without a pull request. The command pushes your branch's commit to the remote's `main`, and GitHub must refuse it with `GH013` and `Changes must be made through a pull request.`:
```bash
git push origin fix/healthcheck-timeout:main
```
Then open a pull request on GitHub: base `main`, compare `fix/healthcheck-timeout`. Write a description with **Why**, **What changed**, **How I tested it** and **Risk and rollback** (section 4), and request a review from your partner.
check: (cd ~/tekart-ops && git fetch -q && t=$(git rev-parse -q --verify origin/fix/healthcheck-timeout) && git ls-remote origin 'refs/pull/*/head' | grep -q "^$t" && ! git merge-base --is-ancestor "$t" origin/main)
hint: GitHub keeps a hidden ref `refs/pull/N/head` for every pull request, and the check looks for one pointing at your branch. If the direct push was accepted instead of refused, your ruleset is not active: GitHub has just taken an unreviewed change, which is exactly what the ruleset is for. Fix the ruleset and tell your instructor (undoing a pushed commit is a C17 topic).

## Get PR 1 reviewed and merged
Your partner reviews the **Files changed** tab, leaves at least one line comment (for example asking how you chose 15 seconds), and submits the review with **Approve**. Reply to the comment. While you wait, review your partner's PR 1 the same way, in their repository. Then merge your PR with **Create a merge commit**, confirm, and click **Delete branch**. Look at your local graph afterwards with `git fetch` and `git log --oneline --graph --all`.
check: (cd ~/tekart-ops && git fetch -q && n=$(git log origin/main --merges --format=%s | sed -nE 's|^Merge pull request #([0-9]+) from [^/]+/fix/healthcheck-timeout$|\1|p' | head -1) && test -n "$n" && curl -fsS "https://api.github.com/repos/$(git remote get-url origin | sed -E 's#^.*github\.com[:/]##; s#\.git$##')/pulls/$n/reviews" | grep -q '"state": "APPROVED"')
hint: The check finds the "Merge pull request #N from ..." commit on origin/main and asks GitHub whether PR N has an approving review. If you chose Squash and merge or Rebase and merge, there is no such commit: use Create a merge commit, as the lab asks. If the merge button stays blocked, the review was a Comment, not an Approve.

## Open PR 2 and read the conflict
Open a pull request for `feature/configurable-timeout` into `main` and request your partner's review. GitHub reports **This branch has conflicts that must be resolved**: your merged PR 1 changed the same line. Do not use the web editor. Read the message, then go to the next step.
check: (cd ~/tekart-ops && git fetch -q && t=$(git rev-parse -q --verify origin/feature/configurable-timeout) && git ls-remote origin 'refs/pull/*/head' | grep -q "^$t" && { git merge-tree --write-tree origin/main origin/feature/configurable-timeout >/dev/null; test $? -eq 1; })
hint: If GitHub says the branches can be merged automatically, PR 1 is not merged yet, or the two branches do not change the same line. Check with `git log --oneline --graph --all` after a `git fetch`.

## Resolve the conflict on your branch
Merge the latest `main` into your branch and resolve the conflict so that both intentions survive: configurable, with 15 seconds as the default (`--max-time "${TEKART_TIMEOUT:-15}"`). Verify before you stage, then commit and push.
```bash
git switch feature/configurable-timeout
git fetch
git merge origin/main
git status
nano scripts/healthcheck.sh
git diff --check
bash -n scripts/healthcheck.sh && echo "syntax OK"
git add scripts/healthcheck.sh
git commit --no-edit
git push
```
check: (cd ~/tekart-ops && git fetch -q && b=origin/feature/configurable-timeout && git merge-base --is-ancestor origin/main $b && test "$(git rev-list --merges --count origin/main..$b)" -ge 1 && ! git grep -qE '^(<<<<<<<|=======$|>>>>>>>)' $b -- scripts/healthcheck.sh && git show $b:scripts/healthcheck.sh | grep -q 'TEKART_TIMEOUT:-15' && git show $b:scripts/healthcheck.sh | bash -n)
hint: The check needs four things on the pushed branch: it contains the latest main, it has a merge commit, the script has no conflict markers and passes `bash -n`, and the line contains `TEKART_TIMEOUT:-15`. If you pushed a file with markers, fix it, commit again and push: the PR updates itself. If `git merge` said "Already up to date", run `git fetch` first.

## Get PR 2 reviewed and merged
On the PR page the conflict warning is gone. Ask your partner to review it again, this time paying attention to the conflict resolution: on the **Commits** tab they can open your merge commit and see the combined diff. After their approval, merge with **Create a merge commit** and delete the branch.
check: (cd ~/tekart-ops && git fetch -q && n=$(git log origin/main --merges --format=%s | sed -nE 's|^Merge pull request #([0-9]+) from [^/]+/feature/configurable-timeout$|\1|p' | head -1) && test -n "$n" && git show origin/main:scripts/healthcheck.sh | grep -q 'TEKART_TIMEOUT:-15' && curl -fsS "https://api.github.com/repos/$(git remote get-url origin | sed -E 's#^.*github\.com[:/]##; s#\.git$##')/pulls/$n/reviews" | grep -q '"state": "APPROVED"')
hint: Same as PR 1: merge with Create a merge commit, and make sure the review was an Approve. The check also reads the script on origin/main, so the resolved line must have reached main.

## Clean up and prove it
Bring your local `main` up to date, delete the merged branches, prune the remote-tracking branches, and look at the evidence:
```bash
git switch main
git pull
git branch -d fix/healthcheck-timeout feature/configurable-timeout
git fetch --prune
git log --oneline --graph -10
git log --first-parent --oneline -5
git log --merges --oneline -5
```
Find the merge commit whose message starts with `Merge remote-tracking branch 'origin/main' into feature/configurable-timeout` and run `git show` on it: the `++` line is your resolution. Save these outputs for the assignment.
check: (cd ~/tekart-ops && git fetch -q --prune && test "$(git branch --show-current)" = main && test "$(git rev-parse HEAD)" = "$(git rev-parse origin/main)" && test -z "$(git branch --list 'fix/*' 'feature/*')" && test -z "$(git branch -r --list 'origin/fix/*' 'origin/feature/*')" && test "$(git log --merges --format=%s | grep -c '^Merge pull request #')" -ge 2 && test -z "$(git status --porcelain)")
hint: If `git branch -d` refuses with "not fully merged", run `git pull` on main first: your local main must contain the merged PRs. If remote branches are still listed, click Delete branch on each merged PR on GitHub, then run `git fetch --prune` again.

# Assignment: Review like a teammate, update with rebase, deploy from main
due: 2
rubric: Reviews given on your partner's PRs 25 | PR template and descriptions 15 | Rebase update with force-with-lease evidence 20 | Deployed from main with drift check 15 | Prove-it evidence 15 | Reflection 10

Use your protected `tekart-ops` repository and your partner from the lab.

1. **Review properly.** Review both of your partner's lab pull requests in their repository. Before approving, fetch their branch and check it yourself (for example `git fetch origin` and `git show origin/feature/configurable-timeout:scripts/healthcheck.sh | bash -n` in a clone of their repository). Leave at least two specific line comments in total, one of them on the conflict resolution. Paste the links to both PRs and quote your comments.
2. **Add a pull request template through a pull request.** On a branch `chore/pr-template`, add `.github/pull_request_template.md` with the four headings from section 4 (Why, What changed, How I tested it, Risk and rollback). Open the PR, but do not merge it yet.
3. **Update a branch with rebase.** From the same `main` (not from `chore/pr-template`), create `docs/configuration` and add a "Configuration" section to `README.md` that explains `TEKART_URL` and `TEKART_TIMEOUT`. Push it and open a PR: GitHub should fill the description from your template only after step 2 is merged, so note what you see. Now get the template PR approved and merged. Then bring `docs/configuration` up to date with `git fetch` and `git rebase origin/main`, and push with `git push --force-with-lease`. Show `git log --oneline --graph --all` before and after the rebase, and the push output with `(forced update)`. Explain in two sentences why the hash of your README commit changed, and why force-with-lease was safe here. Get the PR approved and merged.
4. **Deploy from main.** Install the merged health check from the repository (`sudo install -m 755 scripts/healthcheck.sh /usr/local/bin/healthcheck.sh`), run it once by hand, and prove there is no drift with `diff` between the repository copy and the installed copy. Show `journalctl -u healthcheck.service -n 5` after the next timer run.
5. **Prove it.** `git log --first-parent --oneline main` (every change since this lab must be a "Merge pull request" line), `git show` of your conflict-resolution merge, the output of the ruleset API command from the lab, and a screenshot of one PR's Conversation tab showing the approval and the Merged badge.
6. **Reflect (5 to 8 sentences).** One teammate says "always merge, rebase is dangerous". Another says "always rebase, merge commits are noise". For TE Kart's repositories, when is each of them right, and what single rule keeps rebasing safe?

Submit one Markdown file (in your `tekart-ops` repository, through a pull request, for example `docs/c16-assignment.md`) with every command and its output pasted as text, plus the screenshot and the PR links.
