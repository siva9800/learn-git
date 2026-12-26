# Day 2 - Branching and Merging

> Goal of today: understand branches, the feature that lets many people work on one project at the same time without breaking each other's work. Then learn to bring that work back together with merges, and to handle merge conflicts calmly.

> Open while you read: [Branching: Merge vs Rebase](../animations/git-branching.html). Build a commit history visually and watch branches merge.

---

## Objective of Day 2

By the end of this session, you will be able to:

- Explain what a branch really is (a movable label on a commit, not a copy of your files)
- Explain how HEAD and branches work together
- Create, list, switch, rename and delete branches
- Follow the feature-branch workflow used in most teams
- Read the output of `git log --oneline --graph --all`
- Tell a fast-forward merge from a three-way merge, and know what a merge commit is
- Use `--no-ff` when you want a merge commit every time
- Resolve a merge conflict, or cancel the merge safely with `git merge --abort`

We continue with the TE Kart shop from [Day 1](../day1-fundamentals/notes.md): `app.py` (home page), `cart.py` (cart), `login.py` (login page).

How to read the examples: in a `console` block, a line starting with `$ ` is what you type (do not type the `$`). The other lines are what Git prints. All output here is from a real run with Git 2.53. Your commit IDs will be different.

---

## 1. What is a Branch?

### Analogy: trying out a new chapter

You have written a book. That is your `main` branch: the stable version people read. You want to try rewriting Chapter 5, but you do not want to scribble over the good copy in case the new idea fails.

So you work on Chapter 5 separately. If the new version is good, you bring it into the book. If it is bad, you throw it away, and the book was never touched.

That separate line of work is a branch.

### What a branch really is in Git

Here is the surprising part. A branch is not a copy of your files. A branch is only a name that points to one commit. Think of a sticky note with "main" written on it, stuck on a commit.

Let us prove it. For today's examples, TE Kart starts with two commits on `main`: "Add home page and cart" and "Add login page". Create a branch:

```console
$ git branch
* main
$ git branch feature-cart-total
$ git branch
  feature-cart-total
* main
$ git log --oneline --decorate
18e427b (HEAD -> main, feature-cart-total) Add login page
bf921d1 Add home page and cart
```

Both names sit on the same commit, `18e427b`. Nothing was copied. Now look inside `.git`:

```console
$ cat .git/refs/heads/main
18e427b9999112e4dbad6dd7d1883fea0a5b3740
$ cat .git/refs/heads/feature-cart-total
18e427b9999112e4dbad6dd7d1883fea0a5b3740
```

Each branch is a tiny file that holds one commit ID. That is all. This is why creating a branch is instant and free, even in a huge project.

```mermaid
flowchart RL
    C2["18e427b<br/>Add login page"] --> C1["bf921d1<br/>Add home page and cart"]
    MAIN["main"] -.-> C2
    FEAT["feature-cart-total"] -.-> C2
    style MAIN fill:#1f6feb,color:#fff
    style FEAT fill:#a371f7,color:#fff
```

What makes it "movable"? When you commit on a branch, Git moves that branch's label forward to the new commit. The other labels stay where they are.

Think of your phone contacts. Saving "Mom" in your contacts does not create a second mother. It is a name pointing to a number. A branch is a name pointing to a commit.

---

## 2. HEAD and Branches

On [Day 1](../day1-fundamentals/notes.md) we met `HEAD`, the "You are here" marker. Now we can say it exactly:

- A branch points to a commit.
- `HEAD` points to the branch you are on.

```console
$ cat .git/HEAD
ref: refs/heads/main
$ git switch feature-cart-total
Switched to branch 'feature-cart-total'
$ cat .git/HEAD
ref: refs/heads/feature-cart-total
$ git branch
* feature-cart-total
  main
```

Switching branches just changes which branch `HEAD` points to, and updates the files in your folder to match. The `*` in `git branch` marks the branch HEAD is on.

Now make a commit on the feature branch. We add a cart total function to `cart.py`:

```console
$ printf '\ndef cart_total(prices):\n    return sum(prices)\n' >> cart.py
$ git commit -am "Add cart total"
[feature-cart-total 5da0b0e] Add cart total
 1 file changed, 3 insertions(+)
$ git log --oneline --all --graph
* 5da0b0e (HEAD -> feature-cart-total) Add cart total
* 18e427b (main) Add login page
* bf921d1 Add home page and cart
```

(`-am` is explained in section 5.)

`feature-cart-total` moved forward to `5da0b0e`. `main` stayed at `18e427b`. HEAD came along with the branch it is attached to.

```mermaid
flowchart RL
    C3["5da0b0e<br/>Add cart total"] --> C2["18e427b<br/>Add login page"] --> C1["bf921d1"]
    MAIN["main"] -.-> C2
    FEAT["feature-cart-total"] -.-> C3
    HEAD["HEAD"] -.-> FEAT
    style MAIN fill:#1f6feb,color:#fff
    style FEAT fill:#a371f7,color:#fff
    style HEAD fill:#d29922,color:#000
```

Switch back to `main` and look at `cart.py`:

```console
$ git switch main
Switched to branch 'main'
$ cat cart.py
def add_to_cart(item):
    print("Added", item)
```

The cart total function is not there. It lives only on the feature branch for now. It is not lost. Switch back and it appears again.

> Do it live: in the [branching animation](../animations/git-branching.html), create a branch, commit on it, and switch back to main. Watch which label moves.

---

## 3. Why Branches?

Imagine the TE Kart team before a big sale day. One person is building a coupon feature. Another is fixing a bug in the cart. A third is changing the home page banner. If all three commit half-finished work straight onto `main`, then `main` is broken most of the time, and nobody can release the bug fix without also releasing half a coupon feature.

| Without branches | With branches |
|---|---|
| Everyone commits to `main` | Each feature or fix gets its own branch |
| One person's half-done work breaks everyone | `main` stays stable and ready to release |
| You cannot release a fix without the unfinished work | Each piece is merged only when it is ready |
| Experiments are risky | Experiment freely, delete the branch if it fails |

The default branch is usually called `main`. By agreement in the team, it holds stable code that is ready to release. Older repositories call it `master`. It is only a name; they work the same way.

---

## 4. Creating and Managing Branches

### List branches

For example, while on `feature-cart-total`:

```console
$ git branch -v
* feature-cart-total 5da0b0e Add cart total
  main               18e427b Add login page
```

`git branch` lists local branches. The `*` marks the current one. `-v` also shows the latest commit on each.

### Create a branch

```bash
git branch feature-reviews         # create only; you stay where you are
```

A new branch starts at the commit you are on now.

### Switch to a branch

```bash
git switch feature-reviews
git switch main
```

### Create and switch in one step (the usual way)

```console
$ git switch -c feature-search
Switched to a new branch 'feature-search'
```

`-c` means "create". You will also see the older command in tutorials and on Stack Overflow. It does the same job:

```console
$ git checkout -b feature-wishlist
Switched to a new branch 'feature-wishlist'
```

Why two commands? `git checkout` does many different jobs (switching branches, restoring files, visiting old commits), which confused people. So Git added `git switch` for branches and `git restore` for files. Use `switch`. Recognise `checkout`.

### Rename a branch

```console
$ git branch -m feature-search feature-product-search
$ git branch
  feature-cart-total
  feature-product-search
  feature-wishlist
* main
```

To rename the branch you are on right now, give only the new name: `git branch -m new-name`.

### Delete a branch

After a branch is merged, delete it. Its commits are safe inside `main`; you are only removing the label. For example, once `feature-cart-total` is merged (we do that in section 8):

```console
$ git branch -d feature-cart-total
Deleted branch feature-cart-total (was 5da0b0e).
```

`-d` is the safe delete. Git refuses if the branch has commits that are not merged anywhere. Say `feature-wishlist` has one commit, "Start wishlist", that was never merged:

```console
$ git branch -d feature-wishlist
error: the branch 'feature-wishlist' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D feature-wishlist'
hint: Disable this message with "git config set advice.forceDeleteBranch false"
```

This is Git protecting you. If you really want to throw that work away, use capital `-D`:

```console
$ git branch -D feature-wishlist
Deleted branch feature-wishlist (was 6f81f42).
```

You also cannot delete the branch you are standing on. Switch away first:

```console
$ git branch -d main
error: cannot delete branch 'main' used by worktree at '.../te-kart'
```

("Worktree" here just means your project folder.)

### Which branches are already merged?

For example, on `main` right after the merge in section 8:

```console
$ git branch --merged
  feature-cart-total
  feature-product-search
  feature-wishlist
* main
```

This lists branches whose commits are all inside the current branch. They are safe to delete with `-d`.

### Switching with unsaved changes

Git will not let you switch if it would overwrite changes you have not committed. Here you are on `feature-cart-total`, you edited `cart.py` and did not commit, and you try to go to `main`:

```console
$ git switch main
error: Your local changes to the following files would be overwritten by checkout:
	cart.py
Please commit your changes or stash them before you switch branches.
Aborting
```

`cart.py` is different on `main`. Switching would wipe your edit, so Git stops. Your choices:

- Commit the change on the current branch first.
- Throw it away with `git restore cart.py` (Day 1), if you do not need it.
- Put it aside for a while with `git stash` ([Day 4](../day4-advanced-git/notes.md)).

If your edit is in a file that is the same on both branches, Git lets you switch and carries the edit along. It prints a line like `M	coupon.py` to remind you. The change is still uncommitted, now on the other branch. Many beginners are surprised by this. Always run `git status` after switching.

| Task | Command |
|---|---|
| List branches | `git branch` (add `-v` for the last commit) |
| Create a branch | `git branch <name>` |
| Switch | `git switch <name>` |
| Create and switch | `git switch -c <name>` (old: `git checkout -b <name>`) |
| Rename | `git branch -m <old> <new>` |
| Delete (safe) | `git branch -d <name>` |
| Delete (force, loses unmerged work) | `git branch -D <name>` |
| List merged branches | `git branch --merged` |

---

## 5. A Shortcut: `git commit -am`

You will see `git commit -am "message"` a lot. It is two flags together:

- `-a` (all): before committing, stage every tracked file that you changed or deleted.
- `-m` (message): the commit message.

The catch: `-a` only picks up files Git already tracks. New files are left out.

```console
$ git status -s
 M login.py
?? orders.py
$ git commit -am "Update login and add orders"
[main c8d1ea3] Update login and add orders
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git status -s
?? orders.py
```

The message says "add orders", but `orders.py` was not committed. It is still untracked (`??`). For a new file, run `git add <file>` first.

Use `-am` when you only edited existing files and you have checked `git status`.

---

## 6. The Feature-Branch Workflow

This is the everyday pattern in most teams: one branch per feature or fix.

```mermaid
flowchart LR
    A["1. Start from main<br/>git switch main"] --> B["2. Create a branch<br/>git switch -c feature-coupon"]
    B --> C["3. Work and commit<br/>on the branch"]
    C --> D["4. Merge into main<br/>git switch main<br/>git merge feature-coupon"]
    D --> E["5. Delete the branch<br/>git branch -d feature-coupon"]
    style B fill:#a371f7,color:#fff
    style D fill:#238636,color:#fff
```

Why teams like it:

- `main` always works. Anyone can release from it at any time.
- Each branch is small and about one thing, so it is easy to review.
- A bad idea is easy to drop: delete the branch.
- Many people can work at once without stepping on each other.

Two developers working in parallel:

```mermaid
gitGraph
    commit id: "home page"
    commit id: "login page"
    branch feature-coupon
    checkout feature-coupon
    commit id: "coupon-1"
    checkout main
    branch bugfix-cart
    checkout bugfix-cart
    commit id: "fix-1"
    checkout main
    merge bugfix-cart
    checkout feature-coupon
    commit id: "coupon-2"
    checkout main
    merge feature-coupon
```

Developer A builds the coupon feature. Developer B fixes a cart bug. The bug fix is ready first, so it goes into `main` first. The coupon feature joins later when it is done. `main` is never half-finished.

On a real team, step 4 happens through a pull request on GitHub, where others review the code first. That is [Day 4](../day4-advanced-git/notes.md). Today we merge on our own machine so you understand what a merge does.

---

## 7. Reading `git log --oneline --graph --all`

This is the command you will use to understand any history. Let us read a real one from TE Kart:

```
*   5523d16 (HEAD -> main) Merge branch 'feature-coupon'
|\  
| * 65e5e25 (feature-coupon) Add coupon support
* | 3ea7faf Add logout
|/  
* 5da0b0e Add cart total
* 18e427b Add login page
* bf921d1 Add home page and cart
```

How to read it:

- Read from the bottom up for the story in time order. The newest commit is at the top.
- Each `*` is one commit, followed by its short ID and message.
- Names in brackets are labels: branches and HEAD. `(HEAD -> main)` means you are on `main` and it points here. `(feature-coupon)` is another branch.
- The lines `|`, `/` and `\` show how commits connect. Two columns of `*` mean two lines of work happened side by side.
- `|/` is where a branch started (split off).
- `|\` above a commit, plus a `*` with two lines coming into it, is a merge: two lines joining.

So this graph says: after "Add cart total", the work split. `main` got "Add logout". `feature-coupon` got "Add coupon support". Then the two were joined by the merge commit `5523d16`.

What each flag does:

| Flag | Meaning |
|---|---|
| `--oneline` | One short line per commit |
| `--graph` | Draw the lines on the left |
| `--all` | Show every branch, not only the one you are on |

Without `--all`, you only see the history of your current branch. Commits on other branches are hidden, which confuses people. When in doubt, add `--all`.

---

## 8. Merging: Two Kinds

Merging means bringing the commits from one branch into another. The rule to remember:

1. Switch to the branch you want to merge into (usually `main`).
2. Run `git merge <the other branch>`.

```bash
git switch main               # go to the branch that receives the work
git merge feature-cart-total  # bring the feature's commits in
```

What Git does next depends on one question: has `main` moved since the feature branch was created?

### Fast-forward merge (main has not moved)

When we created `feature-cart-total`, `main` was at `18e427b`. Since then, only the feature branch got a new commit. `main` has nothing new. So there is nothing to combine. Git just slides the `main` label forward to the feature's latest commit.

```console
$ git switch main
Switched to branch 'main'
$ git merge feature-cart-total
Updating 18e427b..5da0b0e
Fast-forward
 cart.py | 3 +++
 1 file changed, 3 insertions(+)
$ git log --oneline --graph --all
* 5da0b0e (HEAD -> main, feature-cart-total) Add cart total
* 18e427b (feature-wishlist, feature-product-search) Add login page
* bf921d1 Add home page and cart
```

- `Updating 18e427b..5da0b0e` means `main` moved from `18e427b` to `5da0b0e`.
- `Fast-forward` tells you no new commit was made.
- The history is still one straight line. `main` and `feature-cart-total` now point at the same commit.
- The labels on `18e427b` are the other branches we created in section 4.

```mermaid
flowchart LR
    subgraph Before
        direction RL
        B3["5da0b0e"] --> B2["18e427b"] --> B1["bf921d1"]
        BM["main"] -.-> B2
        BF["feature-cart-total"] -.-> B3
    end
    subgraph After["After git merge (fast-forward)"]
        direction RL
        A3["5da0b0e"] --> A2["18e427b"] --> A1["bf921d1"]
        AM["main"] -.-> A3
        AF["feature-cart-total"] -.-> A3
    end
    Before --> After
```

Analogy: you are in a queue and the people in front of you leave. You just walk forward. Nobody had to be moved around.

### Three-way merge (both branches moved)

Now a different case. Developer A creates `feature-coupon` and adds a coupon file. Meanwhile someone adds a logout function directly on `main`.

```console
$ git log --oneline --graph --all
* 65e5e25 (feature-coupon) Add coupon support
| * 3ea7faf (HEAD -> main) Add logout
|/  
* 5da0b0e Add cart total
* 18e427b Add login page
* bf921d1 Add home page and cart
```

The two branches have diverged: each has a commit the other does not. `main` cannot simply slide forward, because then "Add logout" would be lost. Git must combine both. It does this by making a new commit, called a merge commit.

```console
$ git merge feature-coupon
Merge made by the 'ort' strategy.
 coupon.py | 4 ++++
 1 file changed, 4 insertions(+)
 create mode 100644 coupon.py
$ git log --oneline --graph --all
*   5523d16 (HEAD -> main) Merge branch 'feature-coupon'
|\  
| * 65e5e25 (feature-coupon) Add coupon support
* | 3ea7faf Add logout
|/  
* 5da0b0e Add cart total
* 18e427b Add login page
* bf921d1 Add home page and cart
```

- `Merge made by the 'ort' strategy.` means Git created a merge commit. "ort" is the name of Git's default merge method. You do not need to choose it or change it.
- When you run this in a terminal, Git first opens your editor (Day 1, `core.editor`) with the message `Merge branch 'feature-coupon'` already written. Save and close the editor to finish. If you do not want to see the editor, add `--no-edit`.

```mermaid
gitGraph
    commit id: "bf921d1"
    commit id: "18e427b"
    commit id: "5da0b0e"
    branch feature-coupon
    checkout feature-coupon
    commit id: "65e5e25 coupon"
    checkout main
    commit id: "3ea7faf logout"
    merge feature-coupon id: "5523d16 merge"
```

### Why "three-way"?

To combine the two branches, Git looks at three commits:

1. The common ancestor: the last commit both branches share. Here `5da0b0e`.
2. The tip of `main`: `3ea7faf`.
3. The tip of `feature-coupon`: `65e5e25`.

Git asks, for every file: "What did `main` change since the ancestor? What did the feature change since the ancestor?" If they changed different files or different parts of a file, Git takes both changes. That is why most merges finish on their own.

### What a merge commit really is

A merge commit is a normal commit with one difference: it has two parents.

```console
$ git show HEAD
commit 5523d16c67bed8b51fbf24c1c4260f0189b9fe72 (HEAD -> main)
Merge: 3ea7faf 65e5e25
Author: Developer A <you@example.com>
Date:   Sat Dec 26 21:16:26 2026 +0530

    Merge branch 'feature-coupon'

```

The `Merge: 3ea7faf 65e5e25` line lists the two parents: the tip of `main` and the tip of the feature branch. You can also see it in the raw commit:

```console
$ git cat-file -p HEAD
tree 207237a8f2a3895575c0d8d6d78209d66858b0a9
parent 3ea7fafd69d06368bc741531f7714f90ec42c3d0
parent 65e5e25a7fcf2385d4e7f122f5aa66fa0ae512bb
author Developer A <you@example.com> 1798299986 +0530
committer Developer A <you@example.com> 1798299986 +0530

Merge branch 'feature-coupon'
```

Two `parent` lines. A normal commit has one. The very first commit has none.

A merge commit does not copy the feature's code a second time. Its snapshot is simply the combined result, and its two parent links record that two lines of work joined here.

### Fast-forward vs three-way, side by side

| | Fast-forward | Three-way |
|---|---|---|
| When | The receiving branch has no new commits | Both branches have new commits |
| New commit created? | No | Yes, a merge commit |
| Parents of the new commit | - | Two |
| Git prints | `Fast-forward` | `Merge made by the 'ort' strategy.` |
| Graph | Straight line | Lines split and join |

---

## 9. Forcing a Merge Commit: `--no-ff`

Sometimes a team wants a merge commit every time, even when a fast-forward was possible. Why? A merge commit records "this group of commits came in together, from this branch". It makes it easy to see each feature in the history, and to undo a whole feature in one step later.

`--no-ff` means "no fast-forward". Here is a small fix that could have been fast-forwarded:

```console
$ git switch -c fix-welcome-text
Switched to a new branch 'fix-welcome-text'
$ git commit -am "Fix welcome text"
[fix-welcome-text 1ba190d] Fix welcome text
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git switch main
Switched to branch 'main'
$ git merge --no-ff fix-welcome-text
Merge made by the 'ort' strategy.
 app.py | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git log --oneline --graph
*   a6af5ed (HEAD -> main) Merge branch 'fix-welcome-text'
|\  
| * 1ba190d (fix-welcome-text) Fix welcome text
|/  
*   5523d16 Merge branch 'feature-coupon'
...
```

`main` had not moved, so a plain `git merge` would have said `Fast-forward`. With `--no-ff`, Git made merge commit `a6af5ed`, and the graph shows a small loop for the fix.

```mermaid
gitGraph
    commit id: "5523d16"
    branch fix-welcome-text
    checkout fix-welcome-text
    commit id: "1ba190d fix"
    checkout main
    merge fix-welcome-text id: "a6af5ed merge"
```

Which is better? Neither is wrong. A straight history is easy to read. Merge commits keep a record of each branch. Teams pick one style. How teams decide, and the third option (rebase), are [Day 4](../day4-advanced-git/notes.md) and [Day 5](../day5-branching-strategies/notes.md) topics.

---

## 10. Merge Conflicts

### Analogy

You and your friend both edit the same line in a shared shopping list. You write "1 kg sugar". Your friend writes "2 kg sugar". Which is right? Only a person can decide. That is a merge conflict: Git found two different edits to the same lines, and it will not guess. It stops and asks you.

A conflict is normal. It does not mean you broke anything. Nothing is lost.

### When does a conflict happen?

| Situation | Conflict? |
|---|---|
| Branches changed different files | No, Git merges on its own |
| Branches changed different parts of the same file | Usually no |
| Branches changed the same lines of the same file differently | Yes |
| One branch deleted a file that the other branch changed | Yes (Git cannot keep and delete at the same time) |

### Making a real conflict

The TE Kart team is preparing the Diwali sale banner. On a feature branch, Developer A sets the discount to 30%. On `main`, Developer B sets it to 20%. Same line, two different values.

```console
$ git switch -c feature-sale-price
Switched to a new branch 'feature-sale-price'
$ git commit -am "Sale banner: 30% off"
[feature-sale-price 0477557] Sale banner: 30% off
 1 file changed, 1 insertion(+)
$ git switch main
Switched to branch 'main'
$ git commit -am "Sale banner: 20% off"
[main a96fc8a] Sale banner: 20% off
 1 file changed, 1 insertion(+)
$ git log --oneline --graph --all
* 0477557 (feature-sale-price) Sale banner: 30% off
| * a96fc8a (HEAD -> main) Sale banner: 20% off
|/  
*   a6af5ed Merge branch 'fix-welcome-text'
...
```

Now merge:

```console
$ git merge feature-sale-price
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Automatic merge failed; fix conflicts and then commit the result.
```

Git stopped halfway. The merge is not finished, and no merge commit exists yet.

### Step 1: notice where you are

If your shell shows Git information in the prompt, it now says `MERGING`:

```
(main|MERGING)
```

Git Bash on Windows shows this by default. On Ubuntu or WSL, you can turn it on by adding two lines to the end of your `~/.bashrc` file, then opening a new terminal:

```bash
source /usr/lib/git-core/git-sh-prompt
PS1='\w$(__git_ps1 " (%s)")\$ '
```

With that, the prompt looks like this during a merge, and goes back to `(main)` when the merge is done:

```
.../te-kart (main|MERGING)$
```

(The first part is your folder path.)

No prompt? `git status` always tells you:

```console
$ git status
On branch main
You have unmerged paths.
  (fix conflicts and run "git commit")
  (use "git merge --abort" to abort the merge)

Unmerged paths:
  (use "git add <file>..." to mark resolution)
	both modified:   app.py

no changes added to commit (use "git add" and/or "git commit -a")
```

"Unmerged paths" lists the files with conflicts. "both modified" means both branches changed this file. Notice the two ways out Git offers: fix and commit, or abort.

### Step 2: read the conflict markers

Git wrote both versions into the file, with markers around them:

```console
$ cat app.py
print("Welcome to TE Kart!")
<<<<<<< HEAD
print("Diwali sale: 20% off")
=======
print("Diwali sale: 30% off")
>>>>>>> feature-sale-price
```

| Marker | Meaning |
|---|---|
| `<<<<<<< HEAD` | Start of the conflict. Below it is your version: the branch you are on (`main`), where HEAD is. |
| `=======` | The divider between the two versions |
| `>>>>>>> feature-sale-price` | End of the conflict. Above it is the incoming version from the branch you are merging in. |

The line `print("Welcome to TE Kart!")` is outside the markers. Both branches agree on it, so Git kept it as it is.

You will also hear the words "ours" (the current branch, HEAD) and "theirs" (the branch coming in).

### Step 3: decide and edit the file

Open `app.py` in your editor. You have three choices:

- Keep your version (20%).
- Keep the incoming version (30%).
- Write something new that combines them. Maybe the team agreed on 25%.

Whatever you choose, delete all three marker lines. The file must look like normal code again. The team agreed on 25%, so the file becomes:

```python
print("Welcome to TE Kart!")
print("Diwali sale: 25% off")
```

In VS Code you get clickable buttons above a conflict: "Accept Current Change", "Accept Incoming Change", "Accept Both Changes". They do the same editing for you. Always read the result before moving on.

Can you commit before fixing? No. Git blocks it:

```console
$ git commit -m "try"
error: Committing is not possible because you have unmerged files.
hint: Fix them up in the work tree, and then use 'git add/rm <file>'
hint: as appropriate to mark resolution and make a commit.
fatal: Exiting because of an unresolved conflict.
U	app.py
```

### Step 4: mark it resolved with `git add`

`git add` here means "I have fixed this file":

```console
$ git add app.py
$ git status
On branch main
All conflicts fixed but you are still merging.
  (use "git commit" to conclude merge)

Changes to be committed:
	modified:   app.py

```

The prompt still shows `(main|MERGING)`. One step left.

### Step 5: finish with `git commit`

```console
$ git commit
[main 8eb035e] Merge branch 'feature-sale-price'
$ git log --oneline --graph -n 4
*   8eb035e (HEAD -> main) Merge branch 'feature-sale-price'
|\  
| * 0477557 (feature-sale-price) Sale banner: 30% off
* | a96fc8a Sale banner: 20% off
|/  
...
```

Run `git commit` without `-m`. Git opens your editor with the message `Merge branch 'feature-sale-price'` already filled in. Save and close (Day 1 has the Vim and nano keys). The merge commit is made and the prompt goes back to `(main)`.

```mermaid
flowchart TD
    A["git merge feature-x"] --> B{"Conflict?"}
    B -->|No| C["Merge done"]
    B -->|Yes| D["git status: see which files"]
    D --> E["Open each file, choose the right content,<br/>delete the markers"]
    E --> F["git add file"]
    F --> G{"All files fixed?"}
    G -->|No| E
    G -->|Yes| H["git commit"]
    H --> C
    D -.->|Not now| I["git merge --abort<br/>back to before the merge"]
```

### Changed your mind? `git merge --abort`

Maybe the conflict is bigger than you expected, or you need to ask the person who wrote the other change. You can cancel the merge and go back exactly to how things were before you typed `git merge`:

```console
$ git merge feature-banner-colour
Auto-merging app.py
CONFLICT (content): Merge conflict in app.py
Automatic merge failed; fix conflicts and then commit the result.
$ git merge --abort
$ git status
On branch main
nothing to commit, working tree clean
$ cat app.py
print("Welcome to TE Kart!")
print("Diwali sale: 25% off - ends Sunday")
```

No markers, no half-merge. You can try again later.

Tip: start a merge with a clean working directory (`git status` says "working tree clean"). Then `--abort` can always take you back cleanly.

### How to get fewer conflicts

- Keep branches short. A branch that lives for two days has fewer clashes than one that lives for a month.
- Merge `main` into your feature branch now and then (`git switch feature-x`, then `git merge main`), so you deal with small conflicts early, on your branch, instead of one big one at the end.
- Talk to your team. If two people need to change the same file, agree who goes first.
- Keep commits focused. Do not reformat a whole file in the same commit as a feature change.

---

## 11. Rebase: a Short Preview

There is another way to bring a feature branch up to date: rebase. A merge joins two lines of work with a merge commit. A rebase replays your branch's commits on top of the latest `main`, as if you had started your branch later. The result is a straight history with no merge commit.

```mermaid
flowchart LR
    subgraph Merge["Merge: lines join"]
        direction LR
        M1["C1"] --> M2["C2 main"] --> M4["Merge commit"]
        M1 --> M3["F1 feature"] --> M4
    end
    subgraph Rebase["Rebase: one straight line"]
        direction LR
        R1["C1"] --> R2["C2 main"] --> R3["F1' feature, replayed"]
    end
```

Rebase rewrites commits (the replayed commit gets a new ID), so it has an important safety rule. It is covered properly in [Day 4: merge vs rebase](../day4-advanced-git/notes.md). For now, use merge.

---

## 12. Branch Best Practices

Use names that say what the branch is for:

```
feature-login      bugfix-payment-timeout      hotfix-checkout-crash
feature/login      bugfix/payment-timeout      (slashes are also common)
```

Avoid names that say nothing: `test1`, `newbranch`, `abc`, `my-branch`. Follow whatever pattern your team uses.

Habits:

- One branch, one purpose. A coupon feature and a cart bug fix go on separate branches.
- Keep `main` stable. Do not commit experiments directly to it.
- Keep branches short-lived. Merge small pieces often.
- Look before you commit: `git status` (or your prompt) shows the branch you are on.
- Bring in the latest `main` regularly, so conflicts stay small.
- Delete branches after they are merged: `git branch -d <name>`. Check with `git branch --merged`.
- When in doubt, look at the picture: `git log --oneline --graph --all`.

How teams organise many branches (GitHub Flow, GitFlow and others) is [Day 5](../day5-branching-strategies/notes.md).

---

## Common Beginner Mistakes

1. Committing on the wrong branch. You meant to work on `feature-coupon` but you were on `main`. Check `git branch` or your prompt before you commit. (Moving a commit to another branch is shown on Day 4 with cherry-pick.)
2. Merging in the wrong direction. To bring a feature into `main`, first `git switch main`, then `git merge feature-x`. Running `git merge main` while on the feature does the opposite.
3. Thinking a branch is a copy of the folder, and making copies of the project folder "for safety". Branches are labels. One folder is enough.
4. Expecting `git commit -am` to include new files. It does not. `git add` new files first.
5. Leaving conflict markers in the file and committing. Search the file for `<<<<<<<` before `git add`.
6. Panicking during a conflict. Run `git status`. Either fix and commit, or `git merge --abort`.
7. Using `git branch -D` without thinking. Capital D deletes even unmerged work.
8. Letting a branch live for weeks. The merge at the end becomes painful. Merge small, merge often.
9. Forgetting `--all` and thinking commits on other branches have vanished.

---

## Quick Self-Check

1. Is a branch a copy of your project? What is it really?
2. Why is creating a branch instant, even in a big project?
3. What does `HEAD` point to normally? What changes when you run `git switch feature-x`?
4. You run `git commit -am "Add orders"` but `orders.py` is a new file. Is it committed? Why?
5. When does Git do a fast-forward merge? When does it make a merge commit?
6. How many parents does a merge commit have? Where can you see them?
7. What does `--no-ff` do, and why might a team want it?
8. In `git log --oneline --graph --all`, what does `|/` mean?
9. What causes a merge conflict? Who resolves it?
10. Inside the conflict markers, which part is from your current branch and which is from the branch being merged?
11. You are in the middle of a conflict and want to stop and go back. Which command?
12. `git branch -d feature-x` fails with "not fully merged". What is Git telling you?

<details>
<summary>Answers</summary>

1. No. It is a name (a label) that points to one commit. Git stores it as a tiny file holding a commit ID.
2. Git only writes a new small file with a commit ID. No files are copied.
3. Normally HEAD points to the current branch. After `git switch feature-x`, HEAD points to `feature-x` and your files change to match it.
4. No. `-a` only stages files Git already tracks. Run `git add orders.py` first.
5. Fast-forward when the receiving branch has no new commits since the other branch started. A merge commit when both branches have new commits.
6. Two. In `git show` (the `Merge:` line) and in `git cat-file -p` (two `parent` lines).
7. It forces a merge commit even when a fast-forward was possible. It keeps a visible record of each branch in the history.
8. The point where a branch split off from the line next to it.
9. Two branches changed the same lines of the same file differently (or one deleted a file the other changed). You, the person merging, decide the final content.
10. Between `<<<<<<< HEAD` and `=======` is your current branch. Between `=======` and `>>>>>>> branch-name` is the incoming branch.
11. `git merge --abort`.
12. The branch has commits that are not in any other branch. Deleting it would lose them. Merge it first, or use `-D` only if you really want to throw that work away.

</details>

---

## Hands-On Lab: Branch, Merge, Conflict

Use your `te-kart` repo from Day 1 (or any repo with a few commits). Run `git log --oneline --graph --all` after every step and say out loud what changed.

```bash
# Part 1: a fast-forward merge
git switch main
git switch -c feature-cart-total
printf '\ndef cart_total(prices):\n    return sum(prices)\n' >> cart.py
git commit -am "Add cart total"
git switch main
cat cart.py                         # no cart_total here. Why?
git merge feature-cart-total        # expect: Fast-forward
git branch -d feature-cart-total

# Part 2: a three-way merge
git switch -c feature-coupon
printf 'def apply_coupon(total, code):\n    return total\n' > coupon.py
git add coupon.py
git commit -m "Add coupon support"
git switch main
printf '\ndef remove_from_cart(item):\n    print("Removed", item)\n' >> cart.py
git commit -am "Add remove from cart"
git log --oneline --graph --all     # two lines of work
git merge feature-coupon            # editor opens: save and close
git show HEAD                       # find the Merge: line with two parents
git branch -d feature-coupon

# Part 3: a conflict, resolved
git switch -c feature-sale-price
echo 'print("Diwali sale: 30% off")' >> app.py
git commit -am "Sale banner: 30% off"
git switch main
echo 'print("Diwali sale: 20% off")' >> app.py
git commit -am "Sale banner: 20% off"
git merge feature-sale-price        # CONFLICT
git status
# open app.py, choose 25%, delete the three marker lines
git add app.py
git commit                          # editor opens: save and close
git log --oneline --graph --all

# Part 4: a conflict, aborted
git switch -c feature-banner-text
# change the sale line in app.py to end with "- today only", then:
git commit -am "Banner: today only"
git switch main
# change the same line in app.py to end with "- ends Sunday", then:
git commit -am "Banner: ends Sunday"
git merge feature-banner-text       # CONFLICT
git merge --abort
git status                          # clean, as if nothing happened
```

Check yourself:

- After Part 1, the graph is a straight line.
- After Part 2, you see a merge commit with `|\` and `|/` around it.
- After Part 3, `app.py` has no `<<<<<<<`, `=======` or `>>>>>>>` lines.
- After Part 4, `git status` says "working tree clean".

Stretch task: repeat Part 1 with `git merge --no-ff` and compare the graph.

---

## End of Day 2 Summary

| Idea | Remember |
|---|---|
| Branch | A movable label on a commit, not a copy |
| HEAD | Points to the branch you are on. The branch points to a commit. |
| Create and switch | `git switch -c <name>` (old: `git checkout -b`) |
| Rename, delete | `git branch -m`, `git branch -d` (safe), `git branch -D` (force) |
| `git commit -am` | Stages changed tracked files only. New files need `git add`. |
| Merge direction | Switch to the receiving branch, then `git merge <other>` |
| Fast-forward | Receiving branch had no new commits. The label slides forward. |
| Three-way merge | Both branches moved. Git makes a merge commit with two parents. |
| `--no-ff` | Always make a merge commit |
| Conflict | Same lines changed differently. Edit, delete markers, `git add`, `git commit`. |
| Escape hatch | `git merge --abort` |
| See it all | `git log --oneline --graph --all` |

Next up: [Day 3: Remote Repositories and GitHub](../day3-remote-github/notes.md)
