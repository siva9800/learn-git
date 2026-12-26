# Bonus Day: Git Power Tools - Save Yourself in a Crisis

> You will not use these commands every day. But the day you delete a branch by mistake, or production breaks and nobody knows which of 200 commits did it, these are the commands that get you out. Each one is explained from zero, and every output on this page is from a real run.

---

## What you'll learn
| Tool | The problem it solves |
|---|---|
| `git reflog` | "I ran `reset --hard` / deleted a branch and my commits are gone" |
| `git bisect` | "It worked last week. Which commit broke it?" |
| Hooks | "Stop me before I commit a password" |
| `git stash` | "I am in the middle of work and must switch branches now" |
| `git add -p` | "This file has two unrelated changes. I want two commits" |
| `git restore -p` | "Throw away my debug line, keep the rest of my edits" |
| Aliases and config | "I type the same long commands all day" |
| `git blame`, `git log -S`, `git log --grep` | "Who changed this line, and why? When did this text appear?" |
| `git clean` | "Remove all the junk files that are not in Git" |
| `git worktree` | "I need two branches open at the same time" |

### Before you start
- You should be comfortable with Days 1 to 4, especially `reset` and `revert` from [Day 4: revert](../day4-advanced-git/revert.md).
- Practise in a throwaway folder, never in a real project. Several commands here delete things on purpose.
- The outputs below come from Git 2.53 on Ubuntu (WSL). Git Bash on Windows and macOS print the same messages. Commit hashes on your machine will be different, and the letters in some prompts can differ slightly between Git versions.
- Our practice repo is the TE Kart shop again, with commits like "Add login page", "Add cart page", "Add UPI payment".

---

## 1. `git reflog` - the undo button for your undo button

### Analogy: your phone's recent calls
You delete a contact by mistake. The contact list no longer shows the number. But open **Recent calls** and the number is still there, so you can save it again. `git log` is like the contact list: it shows commits reachable from your branch. `git reflog` is like recent calls: a private diary of every place `HEAD` (and each branch) has pointed to, including commits no branch points to any more.

### Words first
- **HEAD**: "where I am now", normally the tip of your current branch ([Day 1](../day1-fundamentals/notes.md)).
- **Reflog entry**: one line in that diary. Every commit, reset, switch, merge, rebase or pull that moves `HEAD` adds a line.
- **`HEAD@{2}`**: "where HEAD was two moves ago". `HEAD@{0}` is now.

### Rescue 1: after `git reset --hard`
You had four commits and wanted to drop only the last one, but typed `HEAD~2`:
```
$ git log --oneline
8ecc2f5 Add UPI payment
0a38d75 Add cart page
7b4822b Add login page
4a39ffd Initial commit

$ git reset --hard HEAD~2
HEAD is now at 7b4822b Add login page

$ git log --oneline
7b4822b Add login page
4a39ffd Initial commit
```
Cart and payment are gone from the log. Now look at the diary:
```
$ git reflog
7b4822b HEAD@{0}: reset: moving to HEAD~2
8ecc2f5 HEAD@{1}: commit: Add UPI payment
0a38d75 HEAD@{2}: commit: Add cart page
7b4822b HEAD@{3}: commit: Add login page
4a39ffd HEAD@{4}: commit (initial): Initial commit
```
Read it from the top: the latest move was the reset. Just before that (`HEAD@{1}`), we were at `8ecc2f5 Add UPI payment`. That is the state we want.

Safest first step: put a branch on it, so it cannot get lost again while you think.
```
$ git branch rescue HEAD@{1}
$ git log --oneline rescue
8ecc2f5 Add UPI payment
0a38d75 Add cart page
7b4822b Add login page
4a39ffd Initial commit
```
Then, if you want your current branch back where it was:
```
$ git reset --hard HEAD@{1}
HEAD is now at 8ecc2f5 Add UPI payment
```
(`git reset --hard 8ecc2f5` does the same, using the hash instead.)

```mermaid
flowchart LR
    Oops["git reset --hard<br/>commits look gone"] --> Reflog["git reflog<br/>find the old hash"]
    Reflog --> Branch["git branch rescue hash<br/>make it safe"]
    Branch --> Back["git reset --hard hash<br/>if you want main back"]
    style Oops fill:#3a1c1c,stroke:#f85149,color:#fff
    style Back fill:#13351f,stroke:#3fb950,color:#fff
```

### Rescue 2: after deleting a branch
```
$ git switch main
Switched to branch 'main'
$ git branch -D feature/wishlist
Deleted branch feature/wishlist (was 0b8c60d).
```
Two days of wishlist work, deleted with a capital `-D`. First, notice that Git printed the tip hash: `(was 0b8c60d)`. If that line is still on your screen, you already have what you need. If not, the reflog has it:
```
$ git reflog -5
8ecc2f5 HEAD@{0}: checkout: moving from feature/wishlist to main
0b8c60d HEAD@{1}: commit: Share wishlist on WhatsApp
ea7a0f5 HEAD@{2}: commit: Add wishlist page
8ecc2f5 HEAD@{3}: checkout: moving from main to feature/wishlist
8ecc2f5 HEAD@{4}: reset: moving to HEAD@{1}
```
The last commit made on that branch was `0b8c60d`. Create the branch again at that commit:
```
$ git branch feature/wishlist 0b8c60d
$ git log --oneline -2 feature/wishlist
0b8c60d Share wishlist on WhatsApp
ea7a0f5 Add wishlist page
```
Both commits are back.

### What reflog cannot do
- **It only knows commits.** `git reset --hard` also throws away changes you never committed. Those were never in any commit, so the reflog has nothing to give back. This is the strongest reason to commit often, even on a scrappy branch.
- **It is local.** It lives in your `.git` folder. It is not pushed, and a fresh clone starts with an empty reflog. It cannot rescue a teammate's commits on their laptop.
- **Entries expire.** By default, Git's cleanup removes reflog entries older than 90 days, and entries for commits that are no longer on any branch after 30 days (`gc.reflogExpire` and `gc.reflogExpireUnreachable` in the Git manual). So rescue soon, not next quarter.

---

## 2. `git bisect` - find the commit that broke it

### Analogy
A long bookshelf, and one book is upside down. You do not check every book. You check the middle one: is the problem on the left or the right? Then the middle of that half. With 200 books you need about 8 checks, because 2 × 2 × 2 × 2 × 2 × 2 × 2 × 2 = 256. This halving is called **binary search**, and `bisect` does it across your commits.

### The problem
TE Kart's discount calculator should give 900 for a 1000 rupee item with 10 percent off. Today it prints 0. Version `v1.0` was fine. Since then there are 12 commits, most of them "Update product notes". Which one broke it?

```
$ ./price.sh
0
$ git log --oneline
db25dcd Update product notes 12
4359f59 Update product notes 11
14501eb Update product notes 10
9b3410b Update product notes 9
67cb881 Update product notes 8
3dc2c77 Refactor discount maths
af8b2b5 Update product notes 6
...
c6ac3ae Add discount calculator
```
(Here you can guess from the message. In real life the bad change is usually hidden inside an innocent-looking commit.)

### Words first
- **Good commit**: a commit where the bug does not exist.
- **Bad commit**: a commit where the bug exists.
- **First bad commit**: the commit that introduced the bug. That is what bisect finds.

### Manual bisect
Tell Git one bad point and one good point:
```
$ git bisect start
status: waiting for both good and bad commits
$ git bisect bad
status: waiting for good commit(s), bad commit known
$ git bisect good v1.0
Bisecting: 5 revisions left to test after this (roughly 3 steps)
[af8b2b569303dc2de73f0498c012852fe155de22] Update product notes 6
```
Git has checked out a commit in the middle. Test it, and report:
```
$ ./price.sh
900
$ git bisect good
Bisecting: 2 revisions left to test after this (roughly 2 steps)
[9b3410b9d82757a7c9338db3207a1443bf981431] Update product notes 9
$ ./price.sh
0
$ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 1 step)
[67cb8811b7fd06d093a4ea6bfe09ee781dbfd549] Update product notes 8
$ ./price.sh
0
$ git bisect bad
Bisecting: 0 revisions left to test after this (roughly 0 steps)
[3dc2c77688987790fd91ff560ba14c16c263f4f5] Refactor discount maths
$ ./price.sh
0
$ git bisect bad
3dc2c77688987790fd91ff560ba14c16c263f4f5 is the first bad commit
commit 3dc2c77688987790fd91ff560ba14c16c263f4f5
Author: Developer A <you@example.com>
Date:   Sat Dec 26 10:15:00 2026 +0530

    Refactor discount maths

 notes.txt | 1 +
 price.sh  | 2 +-
 2 files changed, 2 insertions(+), 1 deletion(-)
```
Four tests instead of twelve. Now `git show 3dc2c77` shows exactly what changed.

**Always finish with reset.** Bisect leaves you on an old commit. Reset takes you back to your branch:
```
$ git bisect reset
Previous HEAD position was 3dc2c77 Refactor discount maths
Switched to branch 'main'
```

### Automatic bisect with `git bisect run`
Typing good and bad is fine for 4 steps. For 15 steps, let a script decide. The rule from the Git manual: the script must exit with **0 if the commit is good**, and with **1 to 127 (except 125) if it is bad**. Exit **125** means "cannot test this commit, skip it".

```sh
#!/bin/sh
# check-price.sh: exit 0 = good, exit 1 = bad
[ "$(./price.sh)" = "900" ]
```
```
$ git bisect start HEAD v1.0
Bisecting: 5 revisions left to test after this (roughly 3 steps)
[af8b2b569303dc2de73f0498c012852fe155de22] Update product notes 6
$ git bisect run ./check-price.sh
running './check-price.sh'
Bisecting: 2 revisions left to test after this (roughly 2 steps)
...
running './check-price.sh'
3dc2c77688987790fd91ff560ba14c16c263f4f5 is the first bad commit
...
bisect found first bad commit
$ git bisect reset
```
`git bisect start HEAD v1.0` is a short way to say "bad is HEAD, good is v1.0" in one line. In a real project the script is usually your test command, for example `npm test` or `pytest tests/test_cart.py`.

Two more bisect commands:
- `git bisect skip`: this commit cannot be tested (for example it does not build). Git picks a nearby one.
- `git bisect log`: shows every answer you gave, useful if you think you typed a wrong good/bad.

```mermaid
flowchart LR
    S["start<br/>bad = today<br/>good = v1.0"] --> M["Git checks out<br/>the middle commit"]
    M --> T{"You (or a script)<br/>test it"}
    T -->|good| R["bug is newer:<br/>search right half"]
    T -->|bad| L["bug is older:<br/>search left half"]
    R --> M
    L --> M
    M -->|one commit left| F["first bad commit found<br/>then: git bisect reset"]
```

---

## 3. Hooks - checks that run by themselves

### Analogy
The security check at a mall entrance. Before you go in, someone checks your bag automatically. You do not ask for it, it just happens at the door. A Git **hook** is a script Git runs automatically at a certain moment, for example just before a commit is created.

### Where hooks live
Every repo has a `.git/hooks/` folder with examples:
```
$ ls .git/hooks
applypatch-msg.sample
commit-msg.sample
...
pre-commit.sample
pre-merge-commit.sample
pre-push.sample
...
update.sample
```
The `.sample` files do nothing. A hook runs only when a file with the exact hook name (no extension) exists, for example `.git/hooks/pre-commit`.

| Hook | When it runs | Typical use |
|---|---|---|
| `pre-commit` | Before the commit is created | Block secrets, run a formatter or linter |
| `commit-msg` | After you write the message | Check the message format (for example Conventional Commits, Day 5) |
| `pre-push` | Before `git push` sends anything | Run quick tests |
| `post-merge` | After a successful merge, including the merge a `git pull` does | Reinstall dependencies if a lock file changed |

The rule that makes hooks useful: **if a "pre" hook exits with a non-zero code, Git stops the action.**

### Example: block passwords and AWS keys
Create `.git/hooks/pre-commit`:
```sh
#!/bin/sh
# Block commits that add a line containing a password or an AWS access key.
if git diff --cached -U0 | grep -E '^\+' | grep -iqE 'password *=|AKIA[0-9A-Z]{16}'; then
  echo "pre-commit: this commit looks like it contains a secret. Remove it and try again."
  exit 1
fi
exit 0
```
Line by line:
- `git diff --cached -U0` shows what is staged, without context lines.
- `grep -E '^\+'` keeps only added lines.
- The last `grep` looks for `password =` or something shaped like an AWS access key ID. `-q` means quiet, just say yes or no.
- `exit 1` cancels the commit.

On Linux and macOS, make it executable:
```bash
chmod +x .git/hooks/pre-commit
```
The Git manual says: "Hooks that don't have the executable bit set are ignored." Forget the `chmod` and Git tells you, then commits anyway:
```
hint: The '.git/hooks/pre-commit' hook was ignored because it's not set as executable.
```
On Windows with Git Bash the script runs without `chmod`.

Now try to commit a config file with a password:
```
$ git commit -m "Add database config"
pre-commit: this commit looks like it contains a secret. Remove it and try again.
$ git status --short
A  config.ini
```
No commit was made. The file is still staged so you can fix it. Remove the password (read it from an environment variable instead), stage again, commit:
```
$ git commit -m "Add database config"
[main a966686] Add database config
 1 file changed, 2 insertions(+)
 create mode 100644 config.ini
```

### Two honest limits
1. **Anyone can skip a hook.** `--no-verify` skips the pre-commit hook:
   ```
   $ git commit --no-verify -m "Add test login"
   [main f607fec] Add test login
    1 file changed, 1 insertion(+)
    create mode 100644 leak.txt
   ```
   So a hook is a helpful reminder on your laptop, not a guarantee. The real gate is on the server: required status checks that run in CI ([Day 5](../day5-branching-strategies/notes.md)).
2. **Hooks are not shared through the repo.** `.git/` is never pushed or cloned. Your teammates do not get your `.git/hooks/pre-commit`.

### Sharing hooks with the team
Option A, built into Git: keep hooks in a normal tracked folder, and point Git at it.
```bash
mkdir .githooks
# put your pre-commit script in .githooks/pre-commit and commit the folder
git config core.hooksPath .githooks
```
After that one `git config` line, Git runs hooks from `.githooks/` instead of `.git/hooks/`:
```
$ git config core.hooksPath .githooks
$ git commit -m "oops"
pre-commit: this commit looks like it contains a secret. Remove it and try again.
```
The folder is shared through the repo, but each person still has to run that `git config` command once. Put it in your README.

Option B: the [pre-commit framework](https://pre-commit.com/). It is a separate tool (installed with `pip install pre-commit`) that reads a `.pre-commit-config.yaml` file in your repo and sets up the hook when each developer runs `pre-commit install`. Its companion repo [pre-commit-hooks](https://github.com/pre-commit/pre-commit-hooks) has ready-made checks such as `trailing-whitespace`, `check-yaml`, `check-added-large-files`, `detect-private-key` and `detect-aws-credentials`, so you do not have to write them yourself. It is an option, not a requirement. Option A is enough to start.

---

## 4. `git stash` - put work aside for a moment

### Analogy
You are cooking, vegetables half chopped, and someone needs the counter urgently. You move your work onto a tray, set it aside, let them use the counter, then put the tray back. `stash` is that tray.

### The everyday flow
You are halfway through the coupon box. The cart file is changed and a new `coupon.txt` exists. A UPI bug report comes in.
```
$ git status --short
 M cart.txt
?? coupon.txt
$ git stash push -m "coupon work, half done"
Saved working directory and index state On main: coupon work, half done
$ git status --short
?? coupon.txt
```
Look carefully: `coupon.txt` is still there. **A plain stash only takes tracked files.** A new file Git has never seen (`??`) stays behind. Bring the stash back and do it properly with `-u` (include untracked):
```
$ git stash pop
...
Dropped refs/stash@{0} (ba9a6e35e39d2e15c7de1a71a4bd6af57cb726b1)
$ git stash push -u -m "coupon work, half done"
Saved working directory and index state On main: coupon work, half done
$ git status --short
$
```
Clean. Now see what is on the tray:
```
$ git stash list
stash@{0}: On main: coupon work, half done
$ git stash show --include-untracked stash@{0}
 cart.txt   | 1 +
 coupon.txt | 1 +
 2 files changed, 2 insertions(+)
```
Fix the bug and commit it. Then get your work back.

### `pop` vs `apply`
| Command | Puts changes back? | Keeps the stash in the list? |
|---|---|---|
| `git stash pop` | Yes | No, removes it (if there was no conflict) |
| `git stash apply` | Yes | Yes |

```
$ git stash apply
On branch main
Changes not staged for commit:
	modified:   cart.txt
Untracked files:
	coupon.txt
...
$ git stash list
stash@{0}: On main: coupon work, half done
```
After `apply` the stash is still listed. That is useful when you want the same changes on two branches. When you are done with it, drop it:
```
$ git stash drop stash@{0}
Dropped stash@{0} (290d662384d81418fe2d9b5627fa1c2ff9d646dd)
$ git stash list
$
```

### When `pop` hits a conflict
If the stashed lines were also changed by a new commit, `pop` stops with a conflict, exactly like a merge conflict ([Day 2](../day2-branching-merging/notes.md)):
```
$ git stash pop
Auto-merging conflict.txt
CONFLICT (content): Merge conflict in conflict.txt
...
The stash entry is kept in case you need it again.
$ git stash list
stash@{0}: WIP on main: 6e43ffa Add delivery note
```
Git keeps the stash so nothing is lost. Resolve the conflict, `git add` the file, then `git stash drop` yourself.

Notice the name: `WIP on main: 6e43ffa Add delivery note`. That is what you get when you stash without `-m`. With five such entries you will not know which is which. Always use `-m`.

### Stash only part of your work
Stash one file, by naming it after `--` or at the end:
```
$ git stash push -m "only the cart change" cart.txt
Saved working directory and index state On main: only the cart change
$ git status --short
?? coupon.txt
```
Or choose hunks with `-p` (patch mode, explained in the next section). Here two changes sit close together, so Git first shows them as one hunk. Type `s` to split, then `y` for the first and `n` for the second:
```
$ git stash push -p -m "map pin experiment"
...
(1/1) Stash this hunk [y,n,q,a,d,s,e,p,P,?]? Split into 2 hunks.
@@ -1,8 +1,8 @@
 Checkout
 Items in cart: 3
-Delivery address: from profile
+Delivery address: from profile or map pin
...
(1/2) Stash this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? 
...
-Invoice: sent by email
+Invoice: sent by email and WhatsApp
...
(2/2) Stash this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]? 
Saved working directory and index state On main: map pin experiment
```
Only the map pin line went to the stash. The WhatsApp invoice line is still in your working folder.

### Stash command list
| Command | What it does |
|---|---|
| `git stash push -m "msg"` | Stash tracked changes with a name |
| `git stash push -u -m "msg"` | Also stash untracked (new) files |
| `git stash push -m "msg" <file>` | Stash only that file |
| `git stash push -p` | Pick hunks to stash |
| `git stash list` | Show all stashes |
| `git stash show -p stash@{1}` | Show the full diff of one stash |
| `git stash pop` | Restore the latest stash and remove it |
| `git stash apply stash@{1}` | Restore a stash and keep it |
| `git stash drop stash@{1}` | Delete one stash |

> Older tutorials use `git stash save "msg"`. The Git manual marks `save` as deprecated in favour of `git stash push`. Use `push`.

Stash is a short-term tray, not storage. If the work will sit for more than a day, commit it on a branch instead. A commit on a branch is easier to find and shows up in the reflog.

---

## 5. `git add -p` - stage part of a file

### Analogy
Your bill at a shop has groceries and a phone recharge, and you want two separate receipts. `add -p` lets you split one file's changes into separate commits.

### Words first
A **hunk** is one block of changed lines in a diff, starting with a line like `@@ -1,4 +1,4 @@`. `-p` stands for patch.

### Example
In `checkout.txt` you fixed a typo in the heading and also added a gift wrap line. Those are two different changes:
```
$ git diff
diff --git a/checkout.txt b/checkout.txt
index 37c3d6b..d93dcbe 100644
--- a/checkout.txt
+++ b/checkout.txt
@@ -1,4 +1,4 @@
-Chekout
+Checkout
 Items in cart: 3
 Delivery address: from profile
 Payment: UPI, card, cash on delivery
@@ -8,3 +8,4 @@ Returns: 7 days
 Support: chat with us
 Invoice: sent by email
 Thank you for shopping at TE Kart
+Gift wrap: Rs 30 per item
```
```
$ git add -p
...
-Chekout
+Checkout
...
(1/2) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? y
...
+Gift wrap: Rs 30 per item
(2/2) Stage this hunk [y,n,q,a,d,K,J,g,/,e,p,P,?]? n
```
The keys you need most:

| Key | Meaning |
|---|---|
| `y` | Yes, stage this hunk |
| `n` | No, skip it |
| `s` | Split this hunk into smaller ones (when two changes sit close together) |
| `e` | Edit the hunk by hand |
| `q` | Quit, stage nothing more |
| `a` / `d` | Stage / skip this hunk and all later ones in this file |
| `?` | Show help |

Now the same file is both staged and modified:
```
$ git status --short
MM checkout.txt
```
`MM`: the first `M` means staged changes, the second means unstaged changes. Commit the staged part:
```
$ git commit -m "Fix typo in checkout heading"
[main 3efaf81] Fix typo in checkout heading
 1 file changed, 1 insertion(+), 1 deletion(-)
$ git diff
...
+Gift wrap: Rs 30 per item
```
The gift wrap line is still waiting. Commit it separately with its own message. Two clean commits from one file.

`add -p` is also the best way to review your own work before committing. You read every hunk, and debug lines you forgot about suddenly show up.

---

## 6. `git restore -p` - throw away part of your changes

The opposite of `add -p`. It asks hunk by hunk which changes to **discard** from your working folder. Useful when you added a debug line in one place and real work in another.

```
$ git diff
@@ -1,5 +1,5 @@
 Checkout
-Items in cart: 3
+Items in cart: 3  DEBUG cart_id=991
...
@@ -8,4 +8,4 @@ Returns: 7 days
...
-Gift wrap: Rs 30 per item
+Gift wrap: Rs 30 per item, free above Rs 499
```
```
$ git restore -p
...
(1/2) Discard this hunk from worktree [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]? y
...
(2/2) Discard this hunk from worktree [y,n,q,a,d,K,J,g,/,e,p,P,?]? n
$ git diff
...
-Gift wrap: Rs 30 per item
+Gift wrap: Rs 30 per item, free above Rs 499
```
The debug line is gone, the real change stays.

Careful: a hunk you discard was never committed, so there is no reflog for it. `y` here is final. Read the hunk before you answer.

`git restore -p --staged` does the same for the staging area: it unstages hunks but keeps them in your files.

---

## 7. Aliases and useful config

### Aliases: your own short commands
```bash
git config --global alias.st "status --short"
git config --global alias.lg "log --oneline --graph --all"
git config --global alias.last "log -1 --stat"
```
Now `git lg` draws every branch as a graph:
```
$ git lg
* c7475e4 Add gift wrap option at checkout
* 3efaf81 Fix typo in checkout heading
* def041a Add checkout page
...
* a966686 Add database config
| * 0b8c60d Share wishlist on WhatsApp
| * ea7a0f5 Add wishlist page
|/
* 8ecc2f5 Add UPI payment
* 0a38d75 Add cart page
* 7b4822b Add login page
* 4a39ffd Initial commit
```
Can you spot the wishlist branch we rescued with reflog in section 1?

List your aliases:
```
$ git config --global --get-regexp alias
alias.st status --short
alias.lg log --oneline --graph --all
alias.last log -1 --stat
```

### Settings worth knowing
| Setting | What it does | Learned in |
|---|---|---|
| `git config --global init.defaultBranch main` | New repos start on `main` | [Day 1](../day1-fundamentals/notes.md) |
| `git config --global pull.rebase false` | `git pull` = fetch + merge (the setting this course uses). Set it to `true` if your team wants `git pull` to rebase instead | [Day 3](../day3-remote-github/notes.md) |
| `git config --global fetch.prune true` | Every fetch removes `origin/...` branches deleted on the server | [Day 5](../day5-branching-strategies/notes.md) |
| `git config --global core.editor "code --wait"` | Use VS Code for commit messages and interactive rebase | [Day 1](../day1-fundamentals/notes.md) |
| `git config --global rerere.enabled true` | Turns on **rerere**, "reuse recorded resolution": Git remembers how you solved a conflict and solves the same conflict the same way next time. Handy when you rebase a long branch again and again | - |

See everything you have set:
```
$ git config --global --list
user.name=Developer A
user.email=you@example.com
init.defaultbranch=main
...
alias.lg=log --oneline --graph --all
pull.rebase=false
rerere.enabled=true
```
These settings live in a file called `.gitconfig` in your home folder. You can open it in an editor too.

---

## 8. Finding who, when and why

### `git blame` - who last changed each line
The name sounds harsh, but it is for context, not for blaming people. When a line looks strange, find the commit and read its message:
```
$ git blame checkout.txt
3efaf811 (Developer A 2026-12-26 10:30:00 +0530  1) Checkout
def041a2 (Developer A 2026-12-26 10:29:00 +0530  2) Items in cart: 3
...
def041a2 (Developer A 2026-12-26 10:29:00 +0530 10) Thank you for shopping at TE Kart
c7475e45 (Developer A 2026-12-26 10:31:00 +0530 11) Gift wrap: Rs 30 per item
```
Each line shows: commit, author, date, line number, the line. Only some lines? Use `-L`:
```
$ git blame -L 10,11 checkout.txt
def041a2 (Developer A 2026-12-26 10:29:00 +0530 10) Thank you for shopping at TE Kart
c7475e45 (Developer A 2026-12-26 10:31:00 +0530 11) Gift wrap: Rs 30 per item
```
Then `git show c7475e45` explains why that line exists. On GitHub, open a file and click **Blame** for the same view.

### `git log -S` - when did this text appear or disappear?
Searches the **content** of every change:
```
$ git log -S "Gift wrap" --oneline
c7475e4 Add gift wrap option at checkout
$ git log -S "UPI timeout" --oneline
17fb5fc Fix UPI timeout on checkout
```
Very useful for "who removed this function?" questions, because blame only shows lines that still exist.

### `git log --grep` - search commit messages
```
$ git log --grep "UPI" --oneline
17fb5fc Fix UPI timeout on checkout
8ecc2f5 Add UPI payment
$ git log --grep "fix" -i --oneline
3efaf81 Fix typo in checkout heading
17fb5fc Fix UPI timeout on checkout
```
`-i` ignores upper and lower case. This is where good commit messages (Day 5) pay off.

| Question | Command |
|---|---|
| Who last changed line 42? | `git blame -L 42,42 file` |
| Which commit added or removed this text? | `git log -S "text"` |
| Which commits mention "UPI" in the message? | `git log --grep "UPI"` |

---

## 9. `git clean` - remove untracked files (careful)

### What it does
`git clean` deletes **untracked** files: files in your folder that Git is not tracking. Build output, test junk, a file you created by mistake. These files are not in any commit, so once deleted they are gone. No reflog, no recycle bin.

That is why Git refuses to clean unless you add `-f` (force). Always do a dry run first with `-n`:
```
$ git status --short
?? build/
?? notes-draft.txt
$ git clean -n
Would remove notes-draft.txt
$ git clean -nd
Would remove build/
Would remove notes-draft.txt
```
Plain `-n` did not list `build/`. Folders need `-d`. Happy with the list? Run it for real:
```
$ git clean -fd
Removing build/
Removing notes-draft.txt
```
Files listed in `.gitignore` are kept unless you add `-x`:
```
$ git status --short --ignored
!! debug.log
$ git clean -n -x
Would remove debug.log
```
Be very careful with `-x`: it also deletes ignored files like `.env`, which may hold your local settings.

| Flag | Meaning |
|---|---|
| `-n` | Dry run, only show what would be deleted |
| `-f` | Force, actually delete |
| `-d` | Include untracked folders |
| `-x` | Also delete ignored files |
| `-i` | Interactive, ask for each file |

Habit: `git clean -nd` first, read the list, then `git clean -fd`.

---

## 10. `git worktree` - two branches open at once (short)

You are deep in a feature, the build is running, files are open in your editor. An urgent hotfix comes in. Stash and switch is one way. Another way: open the hotfix branch in a **second folder** that shares the same repo.

```
$ git worktree add ../te-kart-hotfix -b hotfix/upi-retry main
Preparing worktree (new branch 'hotfix/upi-retry')
HEAD is now at 3a1d5d8 Ignore log files
$ git worktree list
.../te-kart        3a1d5d8 [main]
.../te-kart-hotfix 3a1d5d8 [hotfix/upi-retry]
```
`../te-kart-hotfix` is a normal folder with the hotfix branch checked out. Work there, commit, push. Your first folder is untouched.
```
$ cd ../te-kart-hotfix
$ git branch --show-current
hotfix/upi-retry
$ git commit -m "Retry UPI payment once"
[hotfix/upi-retry d3c6f88] Retry UPI payment once
 1 file changed, 1 insertion(+)
```
When done, remove the extra folder from the main one. The branch and its commits stay:
```
$ cd ../te-kart
$ git worktree remove ../te-kart-hotfix
$ git branch
  feature/wishlist
  hotfix/upi-retry
* main
```
One rule: the same branch cannot be checked out in two worktrees at once.

---

## Cheat Sheet - "Help, I..."

| Situation | What to run | Explained in |
|---|---|---|
| ...made a typo in my last commit message (not pushed) | `git commit --amend -m "New message"` | [Day 4](../day4-advanced-git/notes.md) |
| ...forgot a file in my last commit (not pushed) | `git add file` then `git commit --amend --no-edit` | [Day 4](../day4-advanced-git/notes.md) |
| ...edited a file and want the last committed version back | `git restore file` | [Day 1](../day1-fundamentals/notes.md) |
| ...staged a file by mistake | `git restore --staged file` | [Day 1](../day1-fundamentals/notes.md) |
| ...want to throw away only part of my edits | `git restore -p` | Section 6 |
| ...have two unrelated changes in one file | `git add -p` | Section 5 |
| ...committed to `main` instead of a branch (not pushed) | `git branch new-branch`, then `git reset --hard HEAD~1` on main, then `git switch new-branch` | [Day 4: revert](../day4-advanced-git/revert.md) |
| ...want to undo my last local commit but keep the changes | `git reset --soft HEAD~1` | [Day 4: revert](../day4-advanced-git/revert.md) |
| ...need to undo a commit that is already pushed | `git revert <hash>` | [Day 4: revert](../day4-advanced-git/revert.md) |
| ...lost commits after `reset --hard` or a bad rebase | `git reflog`, then `git branch rescue <hash>` | Section 1 |
| ...deleted a branch with `-D` | Use the `(was <hash>)` from the delete message or `git reflog`, then `git branch <name> <hash>` | Section 1 |
| ...ran `reset --hard` with uncommitted changes | Sorry, Git never saved them. Commit early next time | Section 1 |
| ...need to switch branches but I am mid-work | `git stash push -u -m "msg"`, later `git stash pop` | Section 4 |
| ...got a conflict on `git stash pop` | Resolve, `git add`, then `git stash drop` | Section 4 |
| ...have a merge conflict | Edit the file, `git add`, `git commit` (or `git merge --abort`) | [Day 2](../day2-branching-merging/notes.md) |
| ...am stuck in a rebase conflict | Fix, `git add`, `git rebase --continue` (or `git rebase --abort`) | [Day 4](../day4-advanced-git/notes.md) |
| ...need one commit from another branch | `git cherry-pick <hash>` | [Day 4](../day4-advanced-git/notes.md) |
| ...was rejected on push because the remote has new commits | `git pull --rebase`, then `git push` | [Day 3](../day3-remote-github/notes.md) |
| ...rewrote my own branch and must push it | `git push --force-with-lease` (never on a shared branch) | [Day 4](../day4-advanced-git/notes.md) |
| ...want to know which commit broke something | `git bisect start`, `bad`, `good <tag>`, or `git bisect run <script>` | Section 2 |
| ...want to know who changed a line and why | `git blame -L n,n file`, then `git show <hash>` | Section 8 |
| ...want to find when some text was added or removed | `git log -S "text"` | Section 8 |
| ...have junk files Git is not tracking | `git clean -nd`, read, then `git clean -fd` | Section 9 |
| ...committed a password and pushed it | Revoke or change the secret first. Deleting it later does not remove it from history | [Day 5](../day5-branching-strategies/notes.md) |
| ...want to stop myself from committing secrets | A `pre-commit` hook (and a required check in CI) | Section 3 |
| ...need a hotfix while my feature folder is busy | `git worktree add ../hotfix -b hotfix/x main` | Section 10 |
| ...pushed a tag by mistake | `git tag -d name` and `git push origin --delete name` | [Day 5](../day5-branching-strategies/notes.md) |
| ...type the same long command all day | An alias: `git config --global alias.lg "log --oneline --graph --all"` | Section 7 |

---

## Common Mistakes
1. **Running `reset --hard` with uncommitted work** and expecting reflog to save it. Reflog only has commits.
2. **Forgetting `git bisect reset`.** You stay on an old commit and wonder why your latest code is missing.
3. **A wrong `good`/`bad` answer during bisect.** Everything after it points at the wrong commit. Check `git bisect log`, or start again.
4. **Expecting teammates to get your hooks** from `.git/hooks`. They do not. Use `core.hooksPath` or the pre-commit framework.
5. **Treating a hook as security.** `--no-verify` skips it. Put the real check in CI.
6. **Stashing without `-u`** and leaving new files behind, or without `-m` and ending up with five entries called "WIP on main".
7. **Using stash as long-term storage.** Commit on a branch instead.
8. **`git clean -fdx` without a dry run.** It can delete your `.env` and other ignored files for good.
9. **Answering `y` too fast in `restore -p`.** Discarded hunks cannot be recovered.

---

## Quick Self-Check
1. A teammate says "I did `reset --hard` and lost a day of commits." What is your first command?
2. Can reflog bring back changes that were never committed?
3. Roughly how many bisect steps do you need for 100 commits?
4. In `git bisect run`, what exit code means "good"? What does 125 mean?
5. What happens when a `pre-commit` hook exits with 1?
6. Why do your teammates not get the hook you wrote in `.git/hooks/`?
7. You stashed, but `git status` still shows `?? coupon.txt`. Why, and what should you have run?
8. Difference between `git stash pop` and `git stash apply`?
9. `git status --short` shows `MM checkout.txt`. What does that mean?
10. Which command finds the commit that removed the text "free delivery"?
11. What should you always run before `git clean -fd`?

<details>
<summary>Answers</summary>

1. `git reflog`, find the commit before the reset, then `git branch rescue <hash>`.
2. No. Reflog records commits only. Uncommitted changes lost by `reset --hard` are gone.
3. About 7, because 2 to the power 7 is 128.
4. 0 means good. 125 means "cannot test, skip this commit". 1 to 127 (other than 125) means bad.
5. Git cancels the commit. Your staged changes stay staged.
6. `.git/` is not pushed or cloned. Share hooks with a tracked folder plus `core.hooksPath`, or with the pre-commit framework.
7. A plain stash does not take untracked files. Use `git stash push -u -m "..."`.
8. Both restore the changes. `pop` also removes the stash from the list; `apply` keeps it.
9. Some changes in the file are staged and some are not (typical after `git add -p`).
10. `git log -S "free delivery"`.
11. `git clean -nd` (a dry run), and read the list.

</details>

---

## Hands-On Lab (all local, safe to break)

```bash
mkdir day6-lab && cd day6-lab
git init te-kart && cd te-kart
for page in login cart payment wishlist; do
  echo "$page page" > $page.txt
  git add . && git commit -m "Add $page page"
done
git log --oneline
```

**Task 1: reflog rescue**
1. `git reset --hard HEAD~3`. Check `git log --oneline`: three commits gone.
2. `git reflog`, find "Add wishlist page", and run `git branch rescue <hash>`.
3. `git reset --hard rescue` and confirm all four commits are back. Delete `rescue` with `git branch -d rescue`.

**Task 2: deleted branch**
1. `git switch -c feature/offers`, make two commits, `git switch main`, `git branch -D feature/offers`.
2. Bring it back using the `(was ...)` hash or `git reflog`.

**Task 3: bisect run**
```bash
printf '#!/bin/sh\necho 900\n' > price.sh && chmod +x price.sh
git add . && git commit -m "Add price script" && git tag v1.0
for i in 1 2 3 4 5 6 7 8; do
  echo "note $i" >> notes.txt
  [ $i -eq 5 ] && printf '#!/bin/sh\necho 0\n' > price.sh
  git add . && git commit -m "Update notes $i"
done
printf '#!/bin/sh\n[ "$(./price.sh)" = "900" ]\n' > check.sh && chmod +x check.sh
git bisect start HEAD v1.0
git bisect run ./check.sh
git bisect reset
rm check.sh
```
Which commit does Git report? It should be "Update notes 5".

**Task 4: hook**
Write the secret-blocking `pre-commit` hook from section 3. Try to commit a file with `password = test`. Then move the hook to `.githooks/` and use `core.hooksPath`.

**Task 5: stash and patch mode**
1. Change two lines far apart in `cart.txt` (add a few lines first if needed) and create a new file `coupon.txt`.
2. `git stash push -m "test"`: is `coupon.txt` still there? Pop, then try again with `-u`.
3. Pop again, then use `git add -p` to commit only one of the two `cart.txt` changes.

**Task 6: clean**
Create `tmp1.txt` and a folder `build/` with a file in it. Run `git clean -n`, then `git clean -nd`, then `git clean -fd`.

---

## Summary
- `reflog` is Git's private diary of where `HEAD` and your branches have been. It rescues commits after `reset --hard`, a bad rebase or a deleted branch, but never uncommitted work, and only on your own machine.
- `bisect` finds the first bad commit by halving the range; `bisect run` does it with a script. Finish with `git bisect reset`.
- Hooks run scripts at moments like "before commit". They are local and skippable, so share them with `core.hooksPath` or the pre-commit framework, and enforce real rules in CI.
- `stash` is a short-term tray: `push -u -m`, `list`, `pop` or `apply`, `drop`.
- `add -p`, `restore -p` and `stash push -p` work hunk by hunk.
- Aliases and a few settings (`pull.rebase`, `fetch.prune`, `rerere.enabled`) save time every day.
- `blame`, `log -S` and `log --grep` answer "who, when and why". `clean` deletes untracked files, so dry run first. `worktree` gives you a second folder for a second branch.

**You now have a working Git toolkit for real teams.**

Back to → [Git module home](../Readme.md) • Next module → [**learn-terraform**](https://github.com/siva9800/learn-terraform)
