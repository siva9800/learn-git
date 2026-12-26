# Day 4 - Pull Requests, Code Review & Advanced Git

> Goal of today: work the way real teams work. Nobody pushes straight to `main`. You open a pull request, a teammate reviews it, GitHub merges it, and rules on GitHub make sure nobody skips those steps. Then we go deeper into rebase, safe force pushing and the other tools you will use every week.

> Open while you read: [Branching: Merge vs Rebase](../animations/git-branching.html). Section 5 makes much more sense once you have played with it.

Day 3 gave you remotes, push, fetch and pull. Today builds directly on that.

---

## Objective of Day 4

By the end of today you will be able to:
- Open a pull request, write a good description, use draft PRs, and update a PR by pushing again
- Review a pull request: comment on a line, approve, request changes
- Explain the three merge buttons on GitHub and what each does to history
- Protect `main` with a ruleset so that every change needs a pull request and an approval
- Fix a commit you made on `main` by mistake
- Keep a feature branch up to date with `main`, by merge or by rebase
- Solve a conflict in the middle of a rebase, and explain why the markers look "reversed"
- Follow the golden rule of rebase and force push safely with `--force-with-lease`
- Use cherry-pick, squash and interactive rebase

---

## Words we will use today

| Word | Plain meaning |
|---|---|
| Pull request (PR) | A request on GitHub to merge one branch into another, with a page for review and discussion |
| Base branch | The branch the changes will go into (usually `main`) |
| Compare branch | The branch that has your changes (for example `feature/coupon`). Also called the head branch |
| Review | A teammate reads your changes and comments, approves or asks for changes |
| Ruleset | A set of rules on GitHub that protects branches, for example "no direct pushes to main" |
| Rebase | Replaying your commits on top of another commit, giving them new IDs |
| Force push | A push that overwrites the branch on GitHub, even if commits there would be lost |
| Fork | Your own copy of someone else's repository on GitHub |

---

## 1. Pull Requests

### Analogy
A pull request is like submitting an essay to your teacher before it goes in the school magazine. You say "here is my work, please check it". The teacher writes comments in the margin, you fix them, and only then is it printed.

Banks work the same way with "maker-checker": one person enters a payment (maker), a second person approves it (checker). Nobody approves their own entry. A pull request is maker-checker for code.

### What a pull request is

A **pull request** asks: "please merge my branch into this other branch". It gives the team one page where they can see the exact changes, discuss them, run automatic checks, and finally click a button to merge.

The name sounds odd. "Pull" comes from the idea that you are asking the project owner to pull your changes into their branch. GitLab calls the same thing a "merge request", which is easier to remember.

```mermaid
flowchart LR
    A["Create a branch<br/>feature/coupon"] --> B["Commit and push<br/>the branch"]
    B --> C["Open a pull request<br/>base: main, compare: feature/coupon"]
    C --> D["Review and<br/>automatic checks"]
    D -- "changes requested" --> E["Push more commits<br/>to the same branch"]
    E --> D
    D -- "approved" --> F["Merge on GitHub"]
    F --> G["Delete the branch,<br/>pull main locally"]
    style F fill:#238636,color:#fff
```

Why teams use pull requests:
- A second person reads every change before it reaches `main`, so mistakes are caught earlier.
- Everyone learns what is changing in the project.
- The PR page stays forever: years later you can see why a line was changed and who agreed to it.
- With rules (section 4), `main` can only change through a reviewed PR.

### Base and compare

Every pull request has two branches:

```text
base: main   <-   compare: feature/coupon
(where it goes)   (where it comes from)
```

The arrow points from compare to base. GitHub shows the difference between them: the commits that are on `feature/coupon` but not yet on `main` (the same idea as `git log main..feature/coupon` from Day 3).

The most common beginner mistake here is choosing them the wrong way round. Always read it as "merge compare INTO base".

### Opening a pull request, step by step

TE Kart wants a coupon box on the checkout page. Developer A does the work on a branch:

```bash
git switch main
git pull
git switch -c feature/coupon
# edit files...
git add .
git commit -m "Add coupon box to checkout"
git push -u origin feature/coupon
```

On GitHub:
1. Open the repository. A yellow banner shows the branch you just pushed with a **Compare & pull request** button. Click it. (No banner? Go to the **Pull requests** tab and click **New pull request**.)
2. Check the two dropdowns: **base** is `main`, **compare** is `feature/coupon`.
3. Write a title and a description (below).
4. On the right, pick **Reviewers** (who should review it).
5. Click **Create pull request**.

### A good title and description

The title is one line that says what the PR does, written like a commit message:

| Weak title | Good title |
|---|---|
| `changes` | `Add coupon box to checkout page` |
| `fix` | `Fix cart total when quantity is zero` |
| `Update index.html` | `Show free delivery note above Rs 499` |

The description tells the reviewer what they need to know. A simple template that works for most PRs:

```markdown
## What
Adds a coupon box on the checkout page. Valid code SALE10 gives 10% off.

## Why
Marketing wants a coupon for the sale day. Closes #12

## How to test
1. Add any item to the cart and open checkout.
2. Enter SALE10, click Apply. Total drops by 10%.
3. Enter WRONG, click Apply. An error message shows, total does not change.

## Screenshots
(before and after, for any screen change)
```

`Closes #12` is a GitHub keyword: when this PR is merged, issue number 12 is closed automatically.

### Draft pull requests

Sometimes you want to show your work early ("am I going the right way?") but it is not ready to merge. Open it as a **draft**:

- On the create page, open the dropdown next to **Create pull request**, choose **Create draft pull request**, then click **Draft pull request**.
- A draft cannot be merged. Reviewers know it is still in progress.
- When it is ready, click **Ready for review** on the PR page.

### Updating a pull request: push to the same branch

A reviewer asks for a change. You do **not** open a new pull request. You commit on the same branch and push:

```bash
git switch feature/coupon
# make the fix
git add .
git commit -m "Show error for invalid coupon"
git push
```

```text
To https://github.com/your-username/te-kart-frontend.git
   a1b2c3d..e4f5a6b  feature/coupon -> feature/coupon
```

The pull request is linked to the branch, not to a fixed set of commits. The new commit appears in the PR automatically, and the review continues on the same page with all the earlier comments.

### Keep pull requests small

A 50-line PR gets a careful review. A 2000-line PR gets a quick "looks good". If a feature is big, split it into a few PRs that each make sense on their own.

---

## 2. Code Review

**Code review** means another developer reads your change before it is merged. It is not about finding someone to blame. It is a second pair of eyes, like a friend reading your CV before you send it.

### How to review on GitHub

1. Open the pull request and click the **Files changed** tab. You see every changed line: red for removed, green for added.
2. Comment on a line: hover over a line number and click the blue **+** that appears. Write your comment. You can select several lines by dragging.
3. When you have gone through all files, click **Review changes**. Choose one:

| Choice | Meaning (GitHub's docs) |
|---|---|
| **Comment** | "Leaves general feedback without explicitly approving or requesting changes." |
| **Approve** | "Signals that the changes are ready to merge." |
| **Request changes** | "Flags feedback that the author should address before merging." |

4. Click **Submit review**.

### You cannot approve your own pull request

GitHub's docs: "Pull request authors cannot approve their own pull requests." The Approve option is not available to the author. That is the maker-checker idea built into GitHub. It matters a lot when you protect `main` in section 4: if a rule needs one approval, somebody other than the author must give it.

### Reviewer habits

- Be specific. "This breaks when the cart is empty" helps. "This is wrong" does not.
- Ask questions instead of giving orders: "What happens if the coupon code has spaces?"
- Say which comments must be fixed and which are only suggestions.
- Approve when it is good enough and safe. It does not have to be how you would have written it.

### Author habits

- Reply to every comment, even with "Done".
- Do not take comments personally. The review is about the code.
- If you disagree, explain why. The reviewer may have missed something, or you may have.

---

## 3. The Three Merge Buttons on GitHub

When a pull request is approved, the merge button at the bottom of the PR has a dropdown with three choices. They all bring your changes into `main`, but they leave different history behind. The repository owner can switch each one on or off in the repository settings.

Our example: `feature/coupon` has two commits, "Add cash on delivery" and "Add COD limit", made on top of `main`.

```mermaid
gitGraph
    commit id: "Set price 599"
    branch feature-cod
    commit id: "Add cash on delivery"
    commit id: "Add COD limit"
```

### Button 1: Create a merge commit

All your commits are added to `main`, plus one extra **merge commit** that joins the branch in. GitHub's docs say this uses the `--no-ff` option, so a merge commit is made even when a fast-forward (Day 2) would have been possible.

```mermaid
gitGraph
    commit id: "Set price 599"
    branch feature-cod
    commit id: "Add cash on delivery"
    commit id: "Add COD limit"
    checkout main
    merge feature-cod id: "Merge commit"
```

The same thing locally (verified with Git):
```text
$ git merge --no-ff feature/cod -m "Merge pull request #12"
Merge made by the 'ort' strategy.
 cod.txt | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 cod.txt
$ git log --oneline --graph -4
*   a7a69f4 Merge pull request #12
|\
| * 4f51c0f Add COD limit
| * 55522a0 Add cash on delivery
|/
* db8ba13 Set price 599
```

Good: full history, you can see exactly which commits came in together. The original commit IDs stay the same.
Less good: with many PRs, the history becomes a lot of lines and merge commits.

### Button 2: Squash and merge

All the commits of the PR are squashed (combined) into **one** new commit on `main`. No merge commit.

```mermaid
gitGraph
    commit id: "Set price 599"
    commit id: "Add cash on delivery (PR 12)"
```

The same thing locally:
```text
$ git merge --squash feature/cod
Updating db8ba13..4f51c0f
Fast-forward
Squash commit -- not updating HEAD
 cod.txt | 2 ++
 1 file changed, 2 insertions(+)
 create mode 100644 cod.txt
$ git commit -q -m "Add cash on delivery (#12)"
$ git log --oneline --graph -3
* 7e2371a Add cash on delivery (#12)
* db8ba13 Set price 599
* 6d932b0 Raise price to 549
```

Good: `main` gets one clean commit per PR. The "wip", "fix typo", "oops" commits disappear from `main`'s history.
Less good: the small steps are lost from `main` (they stay visible on the PR page). And because the squashed commit is new, Git does not see your branch as merged: `git branch -d` refuses with "not fully merged", and you delete it with `git branch -D` once you know the PR is merged.

### Button 3: Rebase and merge

Your commits are added to `main` one by one, on top of the latest `main`, with **no merge commit**. GitHub's docs say this "always updates the committer information and creates new commit SHAs". So even if nothing changed on `main`, the commits on `main` get new IDs, different from the ones on your branch.

```mermaid
gitGraph
    commit id: "Set price 599"
    commit id: "Add cash on delivery (new ID)"
    commit id: "Add COD limit (new ID)"
```

The same idea locally:
```text
$ git log --oneline -3 main
db61d5d Add COD limit
127e4bb Add cash on delivery
db8ba13 Set price 599
$ git log --oneline -2 feature/cod
4f51c0f Add COD limit
55522a0 Add cash on delivery
```

Same messages, different IDs. They are copies.

Good: a straight-line history, every commit kept.
Less good: every commit lands on `main` separately, so each one should be clean and working. "wip" commits land on `main` too.

### Which one to choose?

| | Create a merge commit | Squash and merge | Rebase and merge |
|---|---|---|---|
| Commits added to `main` | All, plus a merge commit | One new commit | All, copied with new IDs |
| Merge commit | Yes | No | No |
| History shape | Branches and joins | Straight line | Straight line |
| Branch commit IDs kept on `main` | Yes | No | No |
| Good when | You want an exact record of each PR | PRs have messy commits; you want one commit per PR | Commits are already clean and meaningful |

Many teams pick one and turn the others off, so the history stays consistent. For this course, use **Squash and merge**.

---

## 4. Protecting `main` with Rulesets

### Why

So far, nothing stops someone from typing `git push origin main` and skipping the pull request completely. Or from merging their own PR without anyone reading it. Or from force pushing and deleting history.

A **ruleset** tells GitHub to refuse those things. Think of the security guard at an apartment gate: residents follow the rule because the gate enforces it, not because everyone remembers it.

### Before you start: check your plan and visibility

Check this first. On **GitHub Free**, rulesets and branch protection are enforced only on **public** repositories. On a private repository with a Free account, GitHub answers with this message:

```text
Upgrade to GitHub Pro or make this repository public to enable this feature.
```

Your options:
- Make the repository public (fine for course work and portfolio projects).
- Use GitHub Pro. It is free for verified students through GitHub Education.
- For a company, use an organization on a paid plan.

If you set up a ruleset on a private Free repository and wonder why people can still push straight to `main`, check this first.

### Create a branch ruleset for `main`

1. Open the repository and click **Settings**.
2. In the left sidebar, under "Code, planning, and automation", click **Rules**, then **Rulesets**.
3. Click **New ruleset**, then **New branch ruleset**.
4. Ruleset name: `protect-main`.
5. Enforcement status: change it to **Active**. It starts as **Disabled**, and a disabled ruleset does nothing.
6. Bypass list: leave it empty for now (explained below).
7. Target branches: add a target and choose to include the default branch. This makes the rules apply to `main` (and they keep applying if the default branch is renamed later).
8. Under the rules, tick:

| Rule | What it stops |
|---|---|
| **Restrict deletions** | Nobody can delete `main` |
| **Block force pushes** | Nobody can force push to `main` and rewrite its history |
| **Require a pull request before merging** | No direct pushes. Every change must come through a PR. Inside it, set **Required approvals** to `1` |
| **Require status checks to pass** | The PR cannot merge until automatic checks (tests, lint) pass. Turn this on once you have CI pipelines, later in the course |

9. Save the ruleset with the button at the bottom of the page.

Inside "Require a pull request before merging" you will also see options such as "Dismiss stale pull request approvals when new commits are pushed". With it on, if someone pushes new commits after approval, the approval is removed and the reviewer must look again. That closes the trick of "get approval, then push something else".

### The bypass list

The **bypass list** names people, teams or apps that are allowed to break the rules. GitHub's docs list who can be added, such as repository admins, and a bypass entry can be set to "Always allow" or "For pull requests only". Anyone on the list can still merge a PR that has no approval.

Keep it empty unless you have a clear reason. If you put yourself (or the admin role) on it, the rules do not apply to you, and that is a common reason for "I added the rule but I can still merge directly".

### What a blocked push looks like

With the ruleset active, a direct push to `main` is refused by GitHub:

```text
$ git push origin main
remote: error: GH013: Repository rule violations found for refs/heads/main.
remote: Review all repository rules at https://github.com/your-username/te-kart-frontend/rules?ref=refs%2Fheads%2Fmain
remote:
remote: - Changes must be made through a pull request.
remote:
To https://github.com/your-username/te-kart-frontend.git
 ! [remote rejected] main -> main (push declined due to repository rule violations)
```

Read it: `GH013` is GitHub's code for "a rule blocked this". The line starting with `-` tells you which rule. `[remote rejected]` means GitHub (the remote) refused it, not your Git.

And on a pull request with no approval yet, the merge box at the bottom of the PR stays on the page, but it shows what is still missing (an approving review) and does not let you merge until that is done.

```mermaid
flowchart TD
    P["git push origin main"] --> R{"Ruleset active<br/>on main?"}
    R -- no --> OK["Push accepted"]
    R -- yes --> BY{"Are you on the<br/>bypass list?"}
    BY -- yes --> OK
    BY -- no --> X["Rejected: GH013<br/>Changes must be made through a pull request"]
    style X fill:#8b1a1a,color:#fff
    style OK fill:#238636,color:#fff
```

### "I added a rule, but people can still merge without approval"

Go through this list in order:

1. Is the repository private on GitHub Free? Then the rules are not enforced. Make it public or upgrade.
2. Is the Enforcement status "Active"? New rulesets start as Disabled.
3. Does the ruleset target `main`? A ruleset with no target branch protects nothing.
4. Is "Require a pull request before merging" ticked, with Required approvals at 1 or more? With 0 approvals, a PR is required but anybody with write access can merge it straight away.
5. Is the person on the bypass list, directly or through a role like admin? Then the rules do not stop them.

### A note for solo projects

If you work alone and require 1 approval, you cannot merge your own PR, because you cannot approve it. Either add a classmate as a collaborator (Day 3) to review, or keep "Require a pull request before merging" with Required approvals at 0. You still get the PR habit and the block on direct pushes.

### Fixing a commit you made on `main` by mistake

It happens to everyone. You forgot to create a branch, committed "Add UPI option" on `main`, and the push is rejected with GH013. Do not panic. The commit is fine; it is only on the wrong branch.

Check where you are:
```text
$ git status -sb
## main...origin/main [ahead 1]
```

Step 1: create a branch right here. The new branch includes your commit.
```text
$ git switch -c feature/upi
Switched to a new branch 'feature/upi'
```

Step 2: push the branch and open a pull request for it.
```text
$ git push -u origin feature/upi
branch 'feature/upi' set up to track 'origin/feature/upi'.
To https://github.com/your-username/te-kart-frontend.git
 * [new branch]      feature/upi -> feature/upi
```

Step 3: go back to `main` and move it back to match GitHub.
```text
$ git switch main
Switched to branch 'main'
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)
$ git reset --hard origin/main
HEAD is now at db8ba13 Set price 599
$ git status -sb
## main...origin/main
```

Your commit is safe on `feature/upi` (check with `git log --oneline -1 feature/upi`). Your `main` is clean again. `reset --hard` throws away uncommitted changes, so make sure everything is committed before step 3. More on reset in [revert.md](revert.md).

```mermaid
flowchart LR
    A["Commit made on main<br/>(push rejected)"] --> B["git switch -c feature/upi<br/>(branch keeps the commit)"]
    B --> C["git push -u origin feature/upi<br/>open a PR"]
    C --> D["git switch main<br/>git reset --hard origin/main"]
    D --> E["main matches GitHub again"]
```

---

## 5. Forks (contributing where you cannot push)

A **fork** is your own copy of someone else's repository, on your GitHub account. You fork when you do not have push access, which is the normal case in open source.

```mermaid
flowchart LR
    Orig["Original repo<br/>(you cannot push here)"] -->|"1. Fork"| Mine["Your fork<br/>(you can push here)"]
    Mine -->|"2. Clone"| Local["Your laptop"]
    Local -->|"3. Branch + commit"| Local
    Local -->|"4. Push"| Mine
    Mine -->|"5. Pull request"| Orig
```

The pull request from a fork works like any other PR. The only difference is that base and compare are in two different repositories:
- base repository: the original project, branch `main`
- head repository: your fork, branch `fix/readme-typo`

The remotes (`origin` for your fork, `upstream` for the original) are explained in [Day 3](../day3-remote-github/notes.md). The full open-source flow is in the [Open Source Contribution Guide](../open-source-contribution-guide.md).

---

## 6. Keeping Your Feature Branch Up to Date

While you work on `feature/coupon`, teammates merge other PRs into `main`. Your branch falls behind:

```text
$ git log --oneline --graph --all
* 576a74c Add reviews                    <- main (Developer B's work, merged)
| * 16b0e6d Add minimum order to coupon  <- feature/coupon (your work)
| * 54eca43 Add coupon box
|/
* 31f2b19 Add product page
```

Why update? So that you test your work together with the latest `main`, and solve any conflicts on your branch before the PR, instead of at merge time. You have two ways. In both, start with `git fetch` so that `origin/main` is fresh.

### Option 1: merge `main` into your branch

```text
$ git merge origin/main          # after: git switch feature/coupon, git fetch
Merge made by the 'ort' strategy.
 reviews.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 reviews.txt
$ git log --oneline --graph -5
*   75c1c0d Merge remote-tracking branch 'origin/main' into feature/coupon
|\
| * 576a74c Add reviews
* | 16b0e6d Add minimum order to coupon
* | 54eca43 Add coupon box
|/
* 31f2b19 Add product page
```

- Safe: your commits keep their IDs. A normal `git push` works.
- One extra merge commit each time you update.

### Option 2: rebase your branch on `main`

```text
$ git rebase origin/main         # after: git switch feature/coupon, git fetch
Successfully rebased and updated refs/heads/feature/coupon.
$ git log --oneline --graph -5
* 5f15833 Add minimum order to coupon
* 0bec218 Add coupon box
* 576a74c Add reviews
* 31f2b19 Add product page
```

- Straight line, as if you started your work after "Add reviews".
- Your commits got new IDs (`54eca43` became `0bec218`). If the branch was already pushed, a normal push is now rejected, and you need `--force-with-lease` (section 8).

```text
main:      A --- B --- C --- D              (C, D merged by others)
                 \
feature:          E --- F                    (your work, behind)

after merge:      E --- F --- M              (M joins in C and D)
after rebase:                  D --- E' --- F'   (E and F copied on top of D)
```

Which one? If you are the only person working on the branch, rebase is fine and gives a cleaner PR. If other people also push to the branch, merge.

---

## 7. Merge vs Rebase - in Depth

### Analogy
- **Merge** is stapling two notebooks together with a note "joined here". What really happened is preserved, including when work went on in parallel.
- **Rebase** is rewriting your pages neatly at the end of the main notebook, so it reads as one straight story. The story is cleaner, but these are new pages, not the originals.

| | Merge | Rebase |
|---|---|---|
| What it does | Makes a new commit with two parents that joins two lines of work | Copies your commits one by one on top of another commit |
| History shape | Branches and joins | Straight line |
| Extra commit | A merge commit | None |
| Commit IDs | Unchanged | Your commits get new IDs |
| Conflicts | Solved once, for everything together | Solved per commit, possibly several stops |
| Safe on a branch others use? | Yes | No (section 8) |

```mermaid
flowchart TB
    subgraph M["Merge - keeps what really happened"]
        direction LR
        m1[A]-->m2[B]-->m3[C]-->m4[D]-->mm[M]
        m2-->me[E]-->mf[F]-->mm
    end
    subgraph R["Rebase - copies E and F to the end"]
        direction LR
        r1[A]-->r2[B]-->r3[C]-->r4[D]-->re["E'"]-->rf["F'"]
    end
```

### How rebase works, step by step

`git rebase main` while on `feature/price`:
1. Git finds the commits that are on `feature/price` but not on `main` (here: "Show sale price", "Show stock count").
2. Git puts them aside and moves to the tip of `main`.
3. It replays (re-applies) each of your commits on top, one at a time, oldest first. Each replay makes a new commit.
4. At the end, `feature/price` points to the last new commit.

Because it is one commit at a time, a rebase can stop for a conflict **up to once per commit** being replayed. A merge stops at most once.

### A rebase conflict, start to finish

TE Kart example. On `main`, Developer B raised the price line to 549. On your branch `feature/price`, you changed the same line to show a sale price, then added a stock line in a second commit.

```text
$ git rebase main
Auto-merging product.txt
CONFLICT (content): Merge conflict in product.txt
error: could not apply 7b5c567... Show sale price
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config set advice.mergeConflict false"
Could not apply 7b5c567... # Show sale price
```

Git stopped while replaying your first commit, "Show sale price". Look at the file:

```text
$ cat product.txt
<<<<<<< HEAD
Price: 549
=======
Price: 449 (sale)
>>>>>>> 7b5c567 (Show sale price)
Delivery: 3 days
```

### Why the markers look reversed

On Day 2 you learned: in a merge, `HEAD` (the top part) is **your** branch, and the bottom part is the branch coming in. Compare the same conflict as a merge:

```text
$ git merge main            # while on the feature branch
<<<<<<< HEAD
Price: 449 (sale)            <- yours (the branch you are on)
=======
Price: 549                   <- main, coming in
>>>>>>> main
```

In a rebase it is the other way round:

```text
<<<<<<< HEAD
Price: 549                   <- main: the branch you are replaying ONTO
=======
Price: 449 (sale)            <- YOUR commit being replayed
>>>>>>> 7b5c567 (Show sale price)
```

Why? During a rebase, Git first moves to the tip of `main` and then applies your commits there. So at the moment of the conflict, `HEAD` is `main` plus whatever has been replayed so far. Your commit is the thing "coming in". The bottom label shows your commit's ID and message, which is the easiest way to recognise your side.

| | Top part (`<<<<<<< HEAD`) | Bottom part (`>>>>>>>`) |
|---|---|---|
| Merge | Your current branch | The branch you are merging in |
| Rebase | The branch you are replaying onto (for example `main`) | Your commit being replayed |

### `git status` tells you where you are

```text
$ git status
interactive rebase in progress; onto 6d932b0
Last command done (1 command done):
   pick 7b5c567 # Show sale price
Next command to do (1 remaining command):
   pick 4911778 # Show stock count
  (use "git rebase --edit-todo" to view and edit)
You are currently rebasing branch 'feature/price' on '6d932b0'.
  (fix conflicts and then run "git rebase --continue")
  (use "git rebase --skip" to skip this patch)
  (use "git rebase --abort" to check out the original branch)

Unmerged paths:
  (use "git restore --staged <file>..." to unstage)
  (use "git add <file>..." to mark resolution)
	both modified:   product.txt
```

It says: 1 commit done (the one in conflict), 1 still to go. So there may be one more stop after this.

### Your three choices

**1. Fix it and continue** (the usual choice). Edit the file to the final version you want and remove the markers:

```text
Price: 549 (sale 449)
Delivery: 3 days
```

Then mark it solved and continue. Note: `git rebase --continue`, not `git commit`.

```text
$ git add product.txt
$ git rebase --continue
[detached HEAD 103ac3f] Show sale price
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/feature/price.
$ git log --oneline --graph -4
* 354244c Show stock count
* 103ac3f Show sale price
* 6d932b0 Raise price to 549
* 576a74c Add reviews
```

(`detached HEAD` in the middle of a rebase is normal: Git is building the new commits and moves your branch to them only at the end.)

**2. Abort**: "I am confused, take me back to before I started."

```text
$ git rebase --abort
$ git log --oneline -3
4911778 Show stock count
7b5c567 Show sale price
576a74c Add reviews
```

Everything is exactly as it was before `git rebase`. Nothing is lost. This is your safety exit; use it freely while learning.

**3. Skip**: "drop this one commit, keep going with the rest." Use it only when you decide your commit is no longer needed. Say the team decided 549 is the right price and the sale price is cancelled. Your "Show sale price" commit is not wanted any more:

```text
$ git rebase --skip
Successfully rebased and updated refs/heads/feature/price.
$ git log --oneline
6d603f6 Show stock count
e84d78b Raise price to 549
fdf22e0 Add product page
$ cat product.txt
Price: 549
Delivery: 3 days
Stock: 12 left
```

"Show sale price" is gone from the branch; "Show stock count" was replayed normally. Be sure that is what you want before you skip.

(Git sometimes skips a commit by itself, when `main` already contains exactly the same change. It prints `warning: skipped previously applied commit ...`. That is normal.)

```mermaid
flowchart TD
    S["git rebase main"] --> Q{"Conflict?"}
    Q -- no --> DONE["Successfully rebased"]
    Q -- yes --> C{"What do you want?"}
    C -- "fix it" --> F["edit file, git add file<br/>git rebase --continue"]
    C -- "drop my commit" --> K["git rebase --skip"]
    C -- "go back" --> A["git rebase --abort<br/>(as if nothing happened)"]
    F --> Q
    K --> Q
```

---

## 8. The Golden Rule and Safe Force Pushing

### The golden rule of rebase

> Never rebase commits that other people already have.

Rebase makes new commits and throws away the old ones. If Developer B already pulled your old commits and built on them, their history and yours no longer agree. They get confusing duplicate commits and conflicts.

In practice:
- Rebasing your own feature branch, that only you work on: fine, even if you pushed it for a PR.
- Rebasing `main`, or a branch your teammates also push to: never.

### Why a push fails after a rebase

You rebased `feature/coupon` that you had already pushed. Status shows the branch has split from GitHub's copy:

```text
$ git status -sb
## feature/coupon...origin/feature/coupon [ahead 3, behind 2]
$ git push
To https://github.com/your-username/te-kart-frontend.git
 ! [rejected]        feature/coupon -> feature/coupon (non-fast-forward)
error: failed to push some refs to 'https://github.com/your-username/te-kart-frontend.git'
hint: Updates were rejected because the tip of your current branch is behind
hint: its remote counterpart. If you want to integrate the remote changes,
hint: use 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

"Behind 2" is the two old commits (before rebase) that are still on GitHub. Do **not** follow the hint and `git pull` here: that would merge your old commits back in and you would have every commit twice. You meant to replace them, so you need a force push.

### `--force-with-lease`, not `--force`

```text
$ git push --force-with-lease
To https://github.com/your-username/te-kart-frontend.git
 + 16b0e6d...5f15833 feature/coupon -> feature/coupon (forced update)
```

The `+` and `(forced update)` show the branch on GitHub was replaced.

The difference between the two:
- `git push --force`: "make GitHub's branch exactly mine, whatever is there". If a teammate pushed a commit you have never seen, it is deleted.
- `git push --force-with-lease`: "replace GitHub's branch, but only if it is still where I last saw it (my `origin/feature/coupon`)". If someone pushed in between, it refuses.

Here Developer B pushed "Fix banner colour" to `feature/banner` while you were amending your commit. You did not fetch:

```text
$ git push --force-with-lease
To https://github.com/your-username/te-kart-frontend.git
 ! [rejected]        feature/banner -> feature/banner (stale info)
error: failed to push some refs to 'https://github.com/your-username/te-kart-frontend.git'
```

`stale info` means "your idea of this branch is out of date; someone pushed". That refusal just saved Developer B's commit. Plain `--force` would have pushed anyway and Developer B's commit would have disappeared from GitHub.

When you get `stale info`: `git fetch`, look at what arrived (`git log feature/banner..origin/feature/banner`), bring it into your branch (for example `git rebase origin/feature/banner`), and then push with `--force-with-lease` again.

One warning: the lease compares with your `origin/...` copy. If you run `git fetch` and then immediately `--force-with-lease` without looking, the lease now includes your teammate's commit and the push goes through, deleting it. So after a fetch, always check what came in before you force push.

Rules for force pushing:
- Only on your own feature branch.
- Always `--force-with-lease`.
- Never on `main`. With the ruleset from section 4 ("Block force pushes"), GitHub will refuse it anyway.

---

## 9. Other Everyday Tools

### Stash: put work aside for a moment

You are in the middle of a change and need a clean folder right now (an urgent fix, or a pull). `git stash` puts your uncommitted changes aside; `git stash pop` brings them back.

```text
$ git stash
Saved working directory and index state WIP on main: db8ba13 Set price 599
$ git stash pop                  # prints git status, with your changes back
```

Full details, including `stash list` and stashing new files, are in [Day 6: Power Tools](../day6-power-tools/notes.md).

### Cherry-pick: copy one commit to another branch

Picking one cherry off a tree instead of taking the whole branch. You copy a single commit from another branch onto the branch you are on.

Example: the UPI fix was committed on `feature/upi`, but the release branch needs just that one fix today.

```text
$ git cherry-pick feature/upi    # while on release/1.0
[release/1.0 6a741ac] Add UPI option
 Date: Sat Dec 26 21:09:42 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 upi.txt
```

You can give a branch name (its latest commit) or a commit ID. The copy is a new commit with a new ID (`6a741ac`), the same change and message. If it conflicts, solve it like a merge conflict, then `git cherry-pick --continue` (or `--abort`).

### Amend: fix the last commit

You just committed and spotted a typo in the message, or you forgot one file. `git commit --amend` replaces the last commit with a corrected one.

```text
$ git log --oneline -1
15b96df Add oders page
$ git commit --amend -m "Add orders page"
[main ce983ae] Add orders page
 Date: Sat Dec 26 21:30:57 2026 +0530
 1 file changed, 1 insertion(+)
 create mode 100644 orders.py
$ git add config.py
$ git commit --amend --no-edit
[main 46c02e2] Add orders page
 Date: Sat Dec 26 21:30:57 2026 +0530
 2 files changed, 2 insertions(+)
 create mode 100644 config.py
 create mode 100644 orders.py
```

`-m` gives a new message. `--no-edit` keeps the message and adds whatever you staged. Look at the IDs: `15b96df` became `ce983ae`, then `46c02e2`. Amend does not edit a commit, it makes a new one in its place, just like rebase. So the same rule applies: amend only commits you have not pushed. If you already pushed, make a new commit instead (or, on your own feature branch only, amend and push with `--force-with-lease`, section 8).

### Squash: many small commits into one

While working you made commits like "Add order tracking page", "wip", "fix typo". Before review it is kinder to combine them into one clean commit. Two ways:
- On GitHub, merge the PR with **Squash and merge** (section 3). Nothing to do locally.
- Locally, with interactive rebase (next). Useful when you want clean commits on the branch itself.

### Interactive rebase: tidy your own commits

`git rebase -i` lets you edit, reorder, combine or drop your recent commits before others see them.

```bash
git rebase -i HEAD~3        # work on the last 3 commits
```

Git opens your editor with a list, oldest at the top:

```text
pick 56cea15 # Add order tracking page
pick 4654348 # wip
pick 219abee # fix typo

# Rebase db8ba13..219abee onto db8ba13 (3 commands)
#
# Commands:
# p, pick <commit> = use commit
# r, reword <commit> = use commit, but edit the commit message
# e, edit <commit> = use commit, but stop for amending
# s, squash <commit> = use commit, but meld into previous commit
# f, fixup [-C | -c] <commit> = like "squash" but keep only the previous
#                    commit's log message, unless -C is used, in which case
#                    keep only this commit's message; -c is same as -C but
#                    opens the editor
...
# d, drop <commit> = remove commit
```

(Recent Git versions write `#` before each message in this list, as above. Older versions show `pick 56cea15 Add order tracking page`. Both work the same.)

Change the word at the start of each line, then save and close:

```text
pick  56cea15 # Add order tracking page
fixup 4654348 # wip
fixup 219abee # fix typo
```

```text
$ git log --oneline -2
af4e4b6 Add order tracking page
db8ba13 Set price 599
```

Three commits became one. The most used words:

| Word | Effect |
|---|---|
| `pick` | Keep the commit as it is |
| `reword` | Keep it, but change its message |
| `squash` | Combine with the commit above, and let me edit the combined message |
| `fixup` | Combine with the commit above, keep only the message of the one above |
| `drop` | Remove the commit |

If something goes wrong in the middle, `git rebase --abort` takes you back. The golden rule applies: only on commits nobody else has.

### Revert: undo a commit safely

`git revert <commit>` makes a new commit that undoes an old one, without rewriting history. That makes it the right undo for anything already pushed to `main`. It has its own page: [revert.md](revert.md), with `reset --soft / --mixed / --hard` and reverting a merge.

---

## Common Mistakes

1. Base and compare the wrong way round when opening a PR. Read it as "merge compare into base".
2. Opening a new PR for every fix during review. Push to the same branch; the PR updates.
3. Huge PRs. Nobody can review 2000 lines properly. Split them.
4. A ruleset on a private repository on GitHub Free, and expecting it to work. It is not enforced there.
5. Ruleset left as "Disabled", or with no target branch. It protects nothing.
6. Putting yourself on the bypass list and then wondering why you can still merge without approval.
7. `git commit` during a rebase conflict. Use `git add` and then `git rebase --continue`.
8. Reading rebase conflict markers like merge markers. In a rebase, `HEAD` (the top) is the branch you are replaying onto; your commit is the bottom part.
9. `git pull` after rebasing a pushed branch. It brings the old commits back. Use `git push --force-with-lease` instead.
10. `git push --force` instead of `--force-with-lease`, or force pushing `main`.
11. Rebasing a branch that others also use. Breaks the golden rule.
12. Leaving conflict markers (`<<<<<<<`) in a file. Search for them before you continue.

---

## Quick Self-Check

1. In a pull request, which is the base branch and which is the compare branch?
2. A reviewer asks for a change. Do you open a new pull request? What do you do?
3. Can you approve your own pull request?
4. Your PR has 5 commits. What ends up on `main` with each of the three merge buttons?
5. After "Rebase and merge", are the commit IDs on `main` the same as on your branch?
6. You created a ruleset for `main` on a private repository with a free account, but people can still push directly. Why?
7. Name four rules you would turn on for `main`.
8. What does `GH013` in a push error mean?
9. You committed on `main` by mistake and the push was rejected. What are the steps to fix it?
10. During a rebase, the conflict shows `<<<<<<< HEAD`. Is the top part your work or `main`'s?
11. What is the difference between `git rebase --continue`, `--abort` and `--skip`?
12. State the golden rule of rebase.
13. Why is `--force-with-lease` safer than `--force`? What does `(stale info)` mean?
14. When would you use cherry-pick?

<details>
<summary>Answers</summary>

1. Base is where the changes go (usually `main`). Compare is the branch with your changes.
2. No. Commit the fix on the same branch and push. The PR updates itself.
3. No. GitHub does not allow the author to approve their own PR.
4. Merge commit: all 5 commits plus a merge commit. Squash and merge: one new commit. Rebase and merge: all 5, copied on top of `main` with new IDs, no merge commit.
5. No. GitHub always creates new commit IDs for rebase and merge.
6. On GitHub Free, rulesets are enforced only on public repositories. (Also check: Active, targets main, nobody on the bypass list.)
7. Restrict deletions, Block force pushes, Require a pull request before merging (with required approvals), Require status checks to pass.
8. A repository rule on GitHub blocked the push. The lines after it say which rule.
9. `git switch -c fix-branch`, `git push -u origin fix-branch`, open a PR, then `git switch main` and `git reset --hard origin/main`.
10. `main`'s (the branch you are replaying onto). Your commit is the bottom part.
11. Continue: I fixed the conflict, go on. Abort: stop and go back to before the rebase. Skip: drop this one commit and go on with the rest.
12. Never rebase commits that other people already have.
13. `--force-with-lease` refuses if the branch on GitHub moved since you last fetched, so you cannot delete a teammate's new commit by accident. `stale info` means someone pushed in between.
14. When you need one specific commit from another branch, for example one fix on a release branch, without merging the whole branch.

</details>

---

## Hands-On Lab

### Part 1: rebase conflict and force-with-lease, offline

Use a bare repository as a practice "GitHub" (Day 3 lab).

```bash
mkdir ~/rebase-lab && cd ~/rebase-lab
git init --bare -b main github.git
git clone github.git dev-a
git clone github.git dev-b

cd dev-a
printf 'Price: 499\nDelivery: 3 days\n' > product.txt
git add . && git commit -m "Add product page"
git push -u origin main

# your feature branch, two commits
git switch -c feature/price
sed -i 's/Price: 499/Price: 449 (sale)/' product.txt
git commit -am "Show sale price"
echo "Stock: 12 left" >> product.txt
git commit -am "Show stock count"
git push -u origin feature/price

# Developer B changes the same line on main
cd ../dev-b
git pull
sed -i 's/Price: 499/Price: 549/' product.txt
git commit -am "Raise price to 549"
git push
```

Now in `dev-a`:
1. `git fetch`, then `git rebase origin/main`. Read the conflict. Which part is yours?
2. `git rebase --abort`. Check `git log --oneline` is unchanged.
3. Rebase again, fix the file, `git add product.txt`, `git rebase --continue`.
4. `git push`. Why is it rejected? Now `git push --force-with-lease`.
5. In `dev-b`: `git fetch`, `git switch feature/price`, add a commit and push it.
6. In `dev-a` (without fetching): `git commit --amend -m "Show sale price clearly"` and `git push --force-with-lease`. You should see `(stale info)`. Fetch, look at what arrived, and fix it properly.

### Part 2: pull requests and a ruleset on GitHub

Use your public `te-kart-frontend` repository from Day 3, with a classmate as collaborator.

1. Create the `protect-main` ruleset from section 4: Active, target the default branch, Restrict deletions, Block force pushes, Require a pull request before merging with 1 required approval.
2. On `main`, make a commit and `git push`. Read the GH013 message. Then fix it with the steps from "Fixing a commit you made on main by mistake".
3. Open a pull request with a proper title and description. Ask your classmate to review.
4. Classmate: comment on one line and choose **Request changes**.
5. Push a fix to the same branch. Watch the PR update. Classmate approves.
6. Merge with **Squash and merge**. Delete the branch.
7. Locally: `git switch main`, `git pull`, `git fetch --prune`, `git branch -d <branch>`. After a squash merge, `-d` refuses with `error: the branch '<branch>' is not fully merged`, because the squashed commit on `main` is a new commit, not your branch's commits. Check on GitHub that the PR is merged, then use `git branch -D <branch>`.

### Part 3: tidy commits

```bash
git switch -c feature/tracking
echo a > track.txt && git add . && git commit -m "Add order tracking page"
echo b >> track.txt && git commit -am "wip"
echo c >> track.txt && git commit -am "fix typo"
git rebase -i HEAD~3       # change the 2nd and 3rd "pick" to "fixup"
git log --oneline -3
```

---

## End of Day 4 Summary

- A pull request merges a compare branch into a base branch, with review in between. Update it by pushing to the same branch. Use drafts for early work.
- Reviewers comment on lines and submit Comment, Approve or Request changes. Authors cannot approve their own PR.
- Three merge buttons: merge commit (all commits plus a merge commit), squash (one commit), rebase (commits copied with new IDs, no merge commit).
- Rulesets protect `main`: require a PR with approvals, block force pushes, restrict deletions, require status checks. On GitHub Free they are enforced only on public repositories. A direct push is rejected with GH013. Keep the bypass list empty.
- A commit made on `main` by mistake: branch from it, push the branch, reset `main` to `origin/main`.
- Keep a feature branch up to date by merging `main` into it or rebasing it on `main`.
- A rebase replays commits one by one and can stop once per commit. In rebase conflict markers, `HEAD` is the branch you replay onto. Use `--continue`, `--abort` or `--skip`.
- Never rebase shared commits. After rebasing your own pushed branch, use `git push --force-with-lease`.

Next up: [Day 5: Branching Strategies & Best Practices](../day5-branching-strategies/notes.md)

Undo in depth: [revert.md](revert.md)
