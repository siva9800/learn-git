# Undoing Changes - `git revert` and `git reset`

> A focused page from [Day 4](notes.md). Something went wrong and you want to undo a commit. Git has two very different tools for that. This page shows when to use which, what each one does to your files, and which one is safe after you have pushed.

---

## Objective

By the end of this page you will be able to:
- Undo a commit with `git revert` and read what it created
- Use `git reset --soft`, `--mixed` and `--hard`, and say exactly what each one changes
- Choose the safe undo for commits that are already on GitHub
- Revert a merge commit with `-m 1`, and avoid the "merge it again" trap

---

## 1. Two Ways to Undo

### Analogy
- **Revert** is a correction notice in a newspaper. Yesterday's paper had a wrong price. You cannot take back every printed copy, so today's paper prints a notice: "the price in yesterday's article was wrong". Both are on record.
- **Reset** is tearing pages out of your own rough notebook before anyone has seen them. Quick and clean, but only fair while the notebook is still yours alone.

| | `git revert` | `git reset` |
|---|---|---|
| What it does | Adds a **new** commit that does the opposite of an old one | **Moves the branch** back to an older commit |
| History | Kept. The bad commit and its undo are both visible | Rewritten. Later commits drop out of the branch |
| Safe on pushed / shared commits? | Yes. A normal `git push` works | No. You would need a force push, and teammates' copies break |
| Typical use | Undo something already on `main` or on GitHub | Clean up local commits you have not pushed |

```mermaid
flowchart LR
    subgraph Revert["revert: add an undo commit"]
        direction LR
        a1[Add cart page]-->a2[Add sale banner]-->a3[Add help page]-->a4["Revert 'Add sale banner'"]
    end
    subgraph Reset["reset: move the branch back"]
        direction LR
        b1[Add cart page]-->b2[Add sale banner]-->b3[Add help page]
        mn(["main"]) -.->|"now points here"| b1
    end
```

### Which one? One question decides

```mermaid
flowchart TD
    Q{"Has the commit been pushed<br/>(or does anyone else have it)?"}
    Q -- yes --> R["git revert COMMIT<br/>then git push"]
    Q -- no --> W{"What do you want to keep?"}
    W -- "the changes, staged" --> S["git reset --soft HEAD~1"]
    W -- "the changes, not staged" --> M["git reset HEAD~1<br/>(--mixed)"]
    W -- "nothing, throw it away" --> H["git reset --hard HEAD~1"]
    style R fill:#238636,color:#fff
    style H fill:#8b1a1a,color:#fff
```

---

## 2. `git revert`: the Safe Undo

`git revert <commit>` looks at what a commit changed and makes a new commit that changes it back. Nothing is deleted from history.

### Example: the wrong sale banner on TE Kart

The TE Kart team pushed a banner that says "50% OFF EVERYTHING". That was a mistake. The history:

```text
$ git log --oneline
f2cfe71 Add help page
2d40262 Add sale banner
a8b0066 Add cart page
ed14f68 Add home page
```

The banner is not the last commit; "Add help page" came after it. With revert that does not matter. You undo exactly that one commit:

```text
$ git revert 2d40262
[main 79b8912] Revert "Add sale banner"
 Date: Sat Dec 26 21:10:05 2026 +0530
 1 file changed, 1 deletion(-)
 delete mode 100644 banner.html
```

(Git opens your editor with a ready message. Save and close to accept it. Add `--no-edit` to skip the editor.)

```text
$ git log --oneline
79b8912 Revert "Add sale banner"
f2cfe71 Add help page
2d40262 Add sale banner
a8b0066 Add cart page
ed14f68 Add home page
```

The bad commit is still there. A new commit on top undoes it. "Add help page" is untouched. Look at the message Git wrote:

```text
$ git log -1
commit 79b8912d8589e02790c1f23adb1c436666a0c06f
Author: Developer A <a@example.com>
Date:   Sat Dec 26 21:10:05 2026 +0530

    Revert "Add sale banner"

    This reverts commit 2d40262e5f6a9af07ca776995808baaadffbecce.
```

Months later, anyone can see what was undone and find the original commit from that ID.

Because history only moved forward, a normal push works:

```text
$ git push
To https://github.com/your-username/te-kart-frontend.git
   f2cfe71..79b8912  main -> main
```

No force push, nobody's copy breaks. Teammates get the undo with a normal `git pull`.

### Reverting several commits

```bash
git revert HEAD~2..HEAD                  # one revert commit per commit, newest first
git revert --no-commit HEAD~2..HEAD      # undo them all, but don't commit yet
git commit -m "Roll back the last 2 changes"
```

`HEAD~2..HEAD` means "the last two commits" (the commits after `HEAD~2`, up to `HEAD`). With `--no-commit` the undo is only staged, so you get one rollback commit instead of several:

```text
$ git revert --no-commit HEAD~2..HEAD
$ git status -s
A  banner.html
D  help.html
```

Here the last two commits were "Add help page" and the revert of the banner, so undoing both removes `help.html` and brings `banner.html` back. Check `git status` before you commit, then `git commit`, or `git revert --abort` to cancel.

### If a revert conflicts

If later commits changed the same lines, Git cannot undo cleanly and stops with a conflict, like a merge. Fix the file, `git add` it, then `git revert --continue`. To give up: `git revert --abort`.

---

## 3. The Three Places Git Keeps Your Work

To understand reset, remember the three places from [Day 1](../day1-fundamentals/notes.md):

| Place | Also called | What it is |
|---|---|---|
| HEAD / branch | the last commit | What your branch points to |
| Index | staging area | What will go into the next commit (`git add` puts things here) |
| Working tree | your files | The files you see and edit in the folder |

Reset always moves the branch (and HEAD with it) to the commit you name. The `--soft`, `--mixed` and `--hard` options decide how many of the other two places are made to match.

| Command | Branch / HEAD | Index (staging) | Working tree (your files) |
|---|---|---|---|
| `git reset --soft HEAD~1` | moves back | not touched | not touched |
| `git reset HEAD~1` (`--mixed`, the default) | moves back | reset to match | not touched |
| `git reset --hard HEAD~1` | moves back | reset to match | reset to match: changes are gone |

Want to see this happen box by box? Open the [Three Trees animation](../animations/git-three-trees.html).

---

## 4. `git reset` Step by Step

Same starting point for all three. The last commit changed the price from 499 to 449, and it is **not pushed**:

```text
$ git log --oneline
9bd2c6c Change price to 449
b871092 Add price
```

### `--soft`: undo the commit, keep everything staged

```text
$ git reset --soft HEAD~1
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   price.txt
```

```text
            before                          after --soft
HEAD    ->  Change price to 449        HEAD -> Add price
index:      449                        index:  449   (still staged)
files:      449                        files:  449
```

Use it when the commit message was wrong, or you want to add one more file to the same commit: fix things, then `git commit` again.

### `--mixed` (the default): undo the commit and the staging, keep the files

```text
$ git reset --mixed HEAD~1
Unstaged changes after reset:
M	price.txt
$ git status -s
 M price.txt
```

```text
            before                          after --mixed
HEAD    ->  Change price to 449        HEAD -> Add price
index:      449                        index:  499   (unstaged)
files:      449                        files:  449   (your edit is still here)
```

`git reset HEAD~1` with no option does the same. Use it when you want to redo the commit differently, for example split it into two commits.

### `--hard`: undo the commit and throw away the changes

```text
$ git reset --hard HEAD~1
HEAD is now at b871092 Add price
$ git status
On branch main
nothing to commit, working tree clean
$ cat price.txt
Price: 499
```

```text
            before                          after --hard
HEAD    ->  Change price to 449        HEAD -> Add price
index:      449                        index:  499
files:      449                        files:  499   (your edit is gone)
```

`--hard` also throws away any uncommitted changes in your folder, not only the commit. Run `git status` before you use it. If you lose a commit this way, [reflog on Day 6](../day6-power-tools/notes.md) can usually find it again. Uncommitted changes that were never committed cannot be recovered by Git.

`git reset --hard origin/main` (after a `git fetch`) is the same idea with a different target: "make my branch exactly like GitHub's". You used it on [Day 4](notes.md) after moving an accidental commit to a branch.

---

## 5. Why Reset Is Not Safe on Pushed Commits

The revert commit `79b8912` is already on GitHub. Suppose you try to remove it with reset instead:

```text
$ git reset --hard HEAD~1
HEAD is now at f2cfe71 Add help page
$ git status -sb
## main...origin/main [behind 1]
$ git push
To https://github.com/your-username/te-kart-frontend.git
 ! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'https://github.com/your-username/te-kart-frontend.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

GitHub refuses, because your push would delete a commit that is already there. The only way through is a force push, and then:
- teammates who already pulled that commit have history that no longer matches GitHub
- on a protected `main` (Day 4 ruleset with "Block force pushes") the force push is refused anyway

So the rule is simple:

| The commit is... | Use |
|---|---|
| Only on your laptop | `reset` (any mode) is fine |
| Pushed, on your own feature branch, nobody else uses it | `reset` + `git push --force-with-lease` is acceptable |
| Pushed to `main` or any shared branch | `revert` |

To get back to normal after the experiment above: `git reset --hard origin/main`.

---

## 6. Reverting a Merge Commit (`-m 1`)

A feature branch `feature/wallet` was merged into `main` with a merge commit, and the wallet turned out to be broken. You want to undo the whole feature.

```text
$ git log --oneline --graph -4
*   ce1147b Merge branch 'feature/wallet'
|\
| * eaf287c Add wallet balance
| * 1830df1 Add wallet page
|/
* 79b8912 Revert "Add sale banner"
```

Try a normal revert:

```text
$ git revert ce1147b
error: commit ce1147b8621bd01ee74af935da4d93e8aa23452c is a merge but no -m option was given.
fatal: revert failed
```

### Why Git needs `-m`

A normal commit has one parent, so "undo it" is clear: go back to how the parent looked. A merge commit has **two** parents:
- parent 1: `79b8912`, the commit `main` was on before the merge
- parent 2: `eaf287c`, the tip of `feature/wallet`

"Undo the merge" could mean "go back to how `main` looked" or "go back to how the feature branch looked". Git refuses to guess. `-m` (mainline) tells it which parent to keep.

```mermaid
flowchart LR
    P1["parent 1<br/>79b8912<br/>main before the merge"] --> M["merge commit<br/>ce1147b"]
    P2["parent 2<br/>eaf287c<br/>feature/wallet"] --> M
    M --> R["git revert -m 1 ce1147b<br/>= make main look like parent 1 again"]
```

When you merge a feature into `main` (on your laptop or with GitHub's merge button), parent 1 is `main`. So to undo a feature, it is almost always `-m 1`:

```text
$ git revert -m 1 ce1147b
[main cba1a2a] Revert "Merge branch 'feature/wallet'"
 Date: Sat Dec 26 21:10:08 2026 +0530
 1 file changed, 2 deletions(-)
 delete mode 100644 wallet.html
```

The message says which side it kept:

```text
$ git show --stat HEAD
commit cba1a2ad42a80a4f3e4ea167f4703cfdcb550e5b
Author: Developer A <a@example.com>
Date:   Sat Dec 26 21:10:08 2026 +0530

    Revert "Merge branch 'feature/wallet'"

    This reverts commit ce1147b8621bd01ee74af935da4d93e8aa23452c, reversing
    changes made to 79b8912d8589e02790c1f23adb1c436666a0c06f.

 wallet.html | 2 --
 1 file changed, 2 deletions(-)
```

"reversing changes made to 79b8912" means: `main` is back to how it was at parent 1.

To check the parents yourself before you revert: `git log -1 --format=%P <merge-commit>` prints both parent IDs, first one first.

### The trap: merging the feature again does nothing

The wallet is fixed on the branch later and someone tries to merge it again:

```text
$ git merge feature/wallet
Already up to date.
```

Why? The commits of `feature/wallet` are still in `main`'s history (the revert did not remove them, it only undid their effect). Git sees they are already merged, so there is nothing to bring in. The fix is to revert the revert:

```text
$ git revert cba1a2a
[main 3dad696] Reapply "Merge branch 'feature/wallet'"
 Date: Sat Dec 26 21:10:09 2026 +0530
 1 file changed, 2 insertions(+)
 create mode 100644 wallet.html
```

Git calls a revert of a revert "Reapply". The wallet page is back. Now new fix commits on `feature/wallet` can be merged normally.

---

## 7. A Real Rollback, Calmly

The TE Kart site went live with a broken change on `main`. A calm and safe sequence:

```bash
git switch main
git pull                              # get exactly what is live
git log --oneline -10                 # find the bad commit or merge
git revert <bad-commit>               # or: git revert -m 1 <merge-commit>
git push                              # normal push, no force
```

On a protected `main` you cannot push directly, so push the revert on a branch and open a pull request for it (GitHub also offers a **Revert** button on a merged pull request, which does this for you).

No history is lost, teammates only need a normal pull, and the log shows what broke and when it was undone.

---

## Common Mistakes

1. Using `reset` on a pushed `main`, then trying to force push. Use `revert`.
2. `reset --hard` with uncommitted work in the folder. Those changes are gone. Run `git status` first.
3. Forgetting `-m 1` for a merge commit. Git stops with "is a merge but no -m option was given".
4. Expecting revert to delete the bad commit. It stays in history; the new commit cancels its effect. That is the point.
5. Merging a reverted feature again and wondering why nothing happens. Revert the revert first.
6. Mixing up `HEAD~1` and `HEAD`. `git reset --hard HEAD` only throws away uncommitted changes; `HEAD~1` also removes the last commit.

---

## Quick Self-Check

1. Does `git revert` delete the bad commit? What does it do instead?
2. The bad commit is three commits back. Can you revert only that one?
3. After `git reset --soft HEAD~1`, where are your changes? After `--mixed`? After `--hard`?
4. Why is `revert` safe on `main` but `reset` is not?
5. What does `-m 1` mean when reverting a merge commit?
6. You reverted a feature merge last week. Today the feature is fixed, but merging it says "Already up to date". What do you do?
7. When is `reset` the better choice?

<details>
<summary>Answers</summary>

1. No. It adds a new commit that undoes the changes of the bad commit. Both stay in history.
2. Yes. `git revert <that-commit-id>`. Later commits are not touched.
3. Soft: staged. Mixed: in your files, not staged. Hard: gone.
4. Revert only adds a commit, so a normal push works and nobody's history breaks. Reset removes commits from the branch, which needs a force push and breaks teammates' copies.
5. Keep parent 1 (the branch you merged into, usually `main`) and undo what the merge brought in.
6. Revert the revert commit ("Reapply"), then merge the new fix commits.
7. For local commits you have not pushed: fixing the last commit, splitting it, or throwing away experiments.

</details>

---

## Hands-On Lab

```bash
mkdir ~/undo-lab && cd ~/undo-lab
git init -b main
echo "home" > home.html     && git add . && git commit -m "Add home page"
echo "cart" > cart.html     && git add . && git commit -m "Add cart page"
echo "50% OFF" > banner.html && git add . && git commit -m "Add sale banner"
echo "help" > help.html     && git add . && git commit -m "Add help page"

# 1. Revert the banner (not the last commit)
git log --oneline
git revert --no-edit HEAD~1
git log --oneline          # 5 commits now; banner.html is gone from the folder

# 2. Try the three resets on a new commit
echo "Price: 449" > price.txt && git add . && git commit -m "Add price"
git reset --soft HEAD~1  && git status -s     # A  price.txt
git commit -m "Add price"
git reset HEAD~1         && git status -s     # ?? price.txt (it is a new file, so untracked)
git add . && git commit -m "Add price"
git reset --hard HEAD~1  && ls                # price.txt is gone

# 3. Revert a merge
git switch -c feature/wallet
echo "wallet" > wallet.html && git add . && git commit -m "Add wallet page"
git switch main
git merge --no-ff feature/wallet -m "Merge branch 'feature/wallet'"
git revert HEAD                # read the error
git revert -m 1 --no-edit HEAD
git merge feature/wallet       # Already up to date. Why?
git revert --no-edit HEAD      # Reapply
ls                             # wallet.html is back
```

---

## Summary

- `git revert` adds a commit that undoes another one. History is kept, a normal push works. Use it for anything already pushed or shared.
- `git reset` moves the branch back. `--soft` keeps changes staged, `--mixed` (default) keeps them in your files, `--hard` throws them away. Use it only for commits nobody else has.
- Reverting a merge needs `-m 1` to keep `main`'s side. To bring a reverted feature back, revert the revert.
- Lost something with reset? [Day 6: reflog](../day6-power-tools/notes.md) can usually find the commit.

Back to [Day 4](notes.md) | Recovery tools: [Day 6: reflog, bisect](../day6-power-tools/notes.md)
