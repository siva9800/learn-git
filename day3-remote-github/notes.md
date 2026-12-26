# Day 3 - Remote Repositories & GitHub

> Goal of today: take the Git work on your laptop online. You will put a project on GitHub, get your teammates' work down to your laptop, read what Git is telling you ("ahead", "behind", "diverged"), and fix the errors almost everyone hits in the first week.

Till Day 2, everything lived inside one folder on your laptop. Today we add a second copy that lives on a server, so that a whole team can work on the same project.

---

## Objective of Day 3

By the end of today you will be able to:
- Explain what a remote repository is and what `origin` means
- Create a repository on GitHub the right way (empty, or with a README) and invite teammates
- Connect a local project to GitHub with `git remote` and push it with `git push -u`
- Read `ahead`, `behind` and `diverged` in `git status`
- Clone a project, and explain exactly how fetch and pull differ
- Fix a rejected push and avoid the two common `git pull` traps
- Work with branches that live on GitHub
- Set up HTTPS or SSH login, check which account you are using, and fix "Repository not found" and 403 errors

---

## Words we will use today

Read this table once. Every word is explained again where it first appears.

| Word | Plain meaning |
|---|---|
| Remote | Another copy of your repository, usually on a server like GitHub |
| GitHub | A website that stores Git repositories online and adds team features (pull requests, reviews) |
| `origin` | The default nickname for your main remote |
| Push | Send your new commits from your laptop to the remote |
| Fetch | Download new commits from the remote, without touching your own branch |
| Pull | Fetch, and then combine the new commits into your current branch |
| Clone | Copy a whole remote repository (all files and all history) to your laptop |
| `origin/main` | Git's saved copy of where `main` was on GitHub the last time you talked to GitHub |
| Upstream (tracking) branch | The remote branch your local branch is paired with, for example `main` is paired with `origin/main` |
| Credentials | The proof of who you are when you push: a token, a browser login, or an SSH key |

One warning: the word "upstream" is used for two different things. In `git push -u` it means "the remote branch my branch is paired with". In open source it is also the name people give to the original project's remote. We will see both today.

---

## 1. What is a Remote Repository?

### Analogy
Think of your phone contacts. Your phone has a copy of your contacts. Google (or iCloud) also keeps a copy on its servers. When you buy a new phone, you sign in and all contacts come down. When you add a contact on one phone, it goes up to the server, and your other phone gets it from there.

In Git:
- the copy on your laptop is the **local repository**
- the copy on GitHub is the **remote repository**
- you decide when to send (push) and when to receive (fetch or pull). Unlike contacts, Git never syncs on its own.

That last line matters. Git does not sync in the background. If you do not run a command, nothing goes up and nothing comes down.

A **remote repository** is a Git repository hosted on a server. Common hosts are GitHub, GitLab and Bitbucket. In this course we use GitHub.

```mermaid
flowchart TB
    R["Remote on GitHub<br/>te-kart-frontend<br/>(the shared copy)"]
    L1["Developer A's laptop<br/>local repo"]
    L2["Developer B's laptop<br/>local repo"]
    L1 -- push --> R
    R -- fetch / pull --> L1
    L2 -- push --> R
    R -- fetch / pull --> L2
```

Notice there is no arrow between the two laptops. Developer A and Developer B never talk to each other directly. They both talk to GitHub.

---

## 2. Local vs Remote

| | Local repository | Remote repository |
|---|---|---|
| Where it lives | On your computer, in your project folder (the `.git` folder) | On a server, for example github.com |
| Needs internet? | No. Commit, branch, diff, log all work offline | Yes, only at the moment you push, fetch, pull or clone |
| Who uses it | Only you | The whole team |
| Purpose | Your daily work | Sharing, review, backup |

Question for you: you are on a train with no network. Can you commit? Yes. Commits are local. You only need the network later, to push.

---

## 3. Creating a Repository on GitHub

Throughout today we use the TE Kart shop as our example. TE Kart is an online shop, and its website code lives in a repository called `te-kart-frontend`.

To create a repository, sign in to github.com, click the **+** at the top right, then **New repository**. The form asks for:

| Field | What to put |
|---|---|
| Owner | Your account (or an organization, if you belong to one) |
| Repository name | `te-kart-frontend` |
| Description | Optional, one line about the project |
| Visibility | Public or Private (see below) |
| README, .gitignore, license | Optional starter files. Read the next part before you tick them |

Then click **Create repository**.

### Empty repository or with a README?

There are two situations. Pick the right one.

**Situation A: you are starting a brand new project, nothing on your laptop yet.**
Turn on the README option (and pick a `.gitignore` template if you like). GitHub creates the first commit for you. Then you clone it to your laptop (section 7). Done.

**Situation B: you already have a project on your laptop, with commits.**
Create the repository **empty**: no README, no .gitignore, no license. Then connect your laptop to it and push (sections 4 and 5).

Why must it be empty in Situation B? Because if you tick README, GitHub makes a commit called "Initial commit" on its side. Your laptop has its own first commit. Now there are two histories that started separately and know nothing about each other. Your first push gets rejected:

```text
$ git push -u origin main
To https://github.com/your-username/te-kart-frontend.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/your-username/te-kart-frontend.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

And if you try to merge GitHub's README commit in, Git refuses, because the two histories have no common starting point:

```text
$ git pull --no-rebase origin main
From https://github.com/your-username/te-kart-frontend
 * branch            main       -> FETCH_HEAD
fatal: refusing to merge unrelated histories
```

GitHub's own docs say the same thing: "If you're importing an existing repository to GitHub, don't choose any of these options."

If you already made this mistake, you have two ways out:
1. Easiest: delete the GitHub repository (Settings, at the bottom) and create it again, empty.
2. Or join the two histories on purpose:
   ```bash
   git pull --no-rebase --allow-unrelated-histories origin main
   git push -u origin main
   ```
   This makes one merge commit that joins "Initial commit" (the README) with your work. After this the push goes through.

### Public or private?

| | Public | Private |
|---|---|---|
| Who can see the code | Anyone on the internet | Only you and people you invite |
| Who can push | Only you and people you invite | Only you and people you invite |
| Good for | Open-source work, portfolio projects, these course labs | Company code, anything with business data |

Public does not mean "anyone can change it". Anyone can read and copy a public repository, but only invited people can push to it.

Never push passwords, API keys or `.env` files to any repository, public or private. Use `.gitignore` (Day 1). Deleting the file later does not help, because the old commit still has it.

One more difference that you will meet on Day 4: on the free GitHub plan, the rules that protect `main` (rulesets and branch protection) are enforced only on public repositories. More on that in [Day 4](../day4-advanced-git/notes.md).

### Inviting collaborators

On a personal repository, only you can push until you invite people. To add Developer B to TE Kart:

1. Open the repository on GitHub and click **Settings**.
2. In the sidebar, under **Access**, click **Collaborators**.
3. Click **Add people**, search for Developer B's GitHub username, and send the invite.
4. Developer B gets an email and must **accept** the invitation.

Until Developer B accepts, a push from their laptop to a private repository fails with "Repository not found" (section 13 explains why GitHub says "not found" instead of "no permission").

---

## 4. Connecting a Local Repository to GitHub (`git remote`)

You are in Situation B: the TE Kart project is on your laptop with some commits, and you created an empty `te-kart-frontend` repository on GitHub. GitHub shows you its URL. It looks like:

```text
https://github.com/your-username/te-kart-frontend.git
```

### Add the remote

```bash
git remote add origin https://github.com/your-username/te-kart-frontend.git
```

Read it as: "Create a remote called `origin` that points to this URL." Nothing is uploaded yet. Git only saves the name and the URL in `.git/config`.

### What is `origin`?

`origin` is just a nickname for a URL, like saving a phone number as "Amma" in your contacts. You type the short name instead of the long number.

```mermaid
flowchart LR
    origin["origin"] -.is a nickname for.-> URL["https://github.com/your-username/te-kart-frontend.git"]
    style origin fill:#1f6feb,color:#fff
```

There is nothing special about the word `origin`. It is only the name Git chooses by default when you clone, and everybody follows it. A repository can have many remotes, each with its own name (open-source projects often have `origin` and `upstream`, section 14).

### See your remotes

```text
$ git remote -v
origin	https://github.com/your-username/te-kart-frontend.git (fetch)
origin	https://github.com/your-username/te-kart-frontend.git (push)
```

`-v` means verbose: show the URLs too. You see two lines because Git keeps a URL for fetching and a URL for pushing. Normally both are the same.

If `git remote -v` prints nothing, this repository has no remote yet.

### Change the URL (`set-url`)

You renamed the repository on GitHub, or you want to move from HTTPS to SSH (section 12). You do not need to remove and add again:

```text
$ git remote set-url origin https://github.com/your-username/te-kart-frontend.git
$ git remote -v
origin	https://github.com/your-username/te-kart-frontend.git (fetch)
origin	https://github.com/your-username/te-kart-frontend.git (push)
```

`set-url` prints nothing when it works. Always check with `git remote -v`.

Other remote commands you will use rarely:
```bash
git remote rename origin github     # change the nickname
git remote remove origin            # forget this remote (nothing is deleted on GitHub)
git remote show origin              # detailed report: URLs, branches, tracking
```

---

## 5. Pushing and Upstream Tracking (`git push -u`)

**Push** means: send my new commits to the remote, and move the remote's branch forward to my latest commit.

The first push of a branch:

```text
$ git push -u origin main
branch 'main' set up to track 'origin/main'.
To https://github.com/your-username/te-kart-frontend.git
 * [new branch]      main -> main
```

Read the command word by word:
- `origin`: which remote to send to
- `main`: which branch to send
- `-u` (long form `--set-upstream`): remember this pairing, so my local `main` "tracks" `origin/main`

Read the output line by line:
- `branch 'main' set up to track 'origin/main'.` This is the `-u` working. From now on, local `main` is paired with `origin/main`.
- `* [new branch]      main -> main` The branch did not exist on GitHub. Now it does.

On real GitHub you may also see a few lines starting with `remote:`. Those are messages from GitHub's side, for example a link to open a pull request when you push a new branch. They are information, not errors.

### Why `-u` matters

Because of the pairing, next time you only type:

```text
$ git push
To https://github.com/your-username/te-kart-frontend.git
   298c654..3f864af  main -> main
```

`298c654..3f864af` means "the branch on GitHub moved from commit 298c654 to commit 3f864af". (Your commit IDs will be different.)

What if you forget `-u` on a new branch and then type a plain `git push`? Git tells you exactly what to do:

```text
$ git push
fatal: The current branch feature/search has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin feature/search

To have this happen automatically for branches without a tracking
upstream, see 'push.autoSetupRemote' in 'git help config'.
```

Copy the suggested command and run it. `--set-upstream` is the same as `-u`.

### See the pairing

```text
$ git branch -vv
* main 298c654 [origin/main] Add home page
```

The part in square brackets is the upstream. If a branch has no brackets, it is not tracking anything yet.

```mermaid
flowchart LR
    Local["main on your laptop<br/>(your new commits)"] -- "git push" --> Remote["main on GitHub<br/>(now has your commits)"]
    Remote -. "Git also moves origin/main<br/>on your laptop to match" .-> Local
    style Remote fill:#13351f,stroke:#3fb950,color:#fff
```

---

## 6. Reading the Status Line: In Sync, Ahead, Behind, Diverged

Once `main` tracks `origin/main`, `git status` compares the two for you. There are only four possible answers.

### In sync
```text
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

### Ahead: you have commits that GitHub does not have
```text
$ git status
On branch main
Your branch is ahead of 'origin/main' by 1 commit.
  (use "git push" to publish your local commits)

nothing to commit, working tree clean
```
Fix: `git push`.

### Behind: GitHub has commits that you do not have
```text
$ git status
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)

nothing to commit, working tree clean
```
Fix: `git pull`.

### Diverged: both sides have new commits
```text
$ git status
On branch main
Your branch and 'origin/main' have diverged,
and have 1 and 1 different commits each, respectively.
  (use "git pull" if you want to integrate the remote branch with yours)

nothing to commit, working tree clean
```
"1 and 1" means: you have 1 commit GitHub does not have, and GitHub has 1 commit you do not have. Fix: pull (with merge or rebase, section 8), then push.

### The short version: `git status -sb`

`-s` is short format, `-b` shows the branch line. The first line tells you everything:

| What you see | Meaning |
|---|---|
| `## main...origin/main` | In sync |
| `## main...origin/main [ahead 1]` | You have 1 commit to push |
| `## main...origin/main [behind 1]` | GitHub has 1 commit you have not pulled |
| `## main...origin/main [ahead 1, behind 1]` | Diverged |
| `## feature/search` | This branch has no upstream yet |

`main...origin/main` simply means "local branch `main`, compared with its upstream `origin/main`".

### Prompt marks (if your terminal uses Git's prompt)

Git ships a prompt script that shows the branch name in your terminal prompt, like `(main)`. Git Bash on Windows uses it. If you add this line to your `~/.bashrc`, the prompt also shows the ahead/behind state:

```bash
export GIT_PS1_SHOWUPSTREAM=auto
```

| Prompt | Meaning |
|---|---|
| `(main =)` | In sync with `origin/main` |
| `(main >)` | Ahead: you have commits to push |
| `(main <)` | Behind: GitHub has commits you do not have |
| `(main <>)` | Diverged: both sides have new commits |

Think of `>` as "I am further along" and `<` as "I am behind".

### The trap: "up to date" can be a lie

Here is something that confuses almost everyone. Developer B pushed a new commit to GitHub one minute ago. On Developer A's laptop:

```text
$ git status
On branch main
Your branch is up to date with 'origin/main'.
```

"Up to date"? But GitHub has a new commit!

The reason: `git status` does not go to the internet. It compares your `main` with `origin/main`, and `origin/main` is only Git's saved copy from the last time you talked to GitHub. Section 8 explains this properly. For now, remember: **status is only as fresh as your last fetch.** Run `git fetch` first if you want the real picture.

The same is true for the prompt marks and for `git status -sb`.

---

## 7. Cloning a Repository (`git clone`)

**Clone** means: copy the whole remote repository to your laptop. All files, all commits, all branches.

Developer B joins the TE Kart team. They do not create anything. They clone:

```text
$ git clone https://github.com/your-username/te-kart-frontend.git
Cloning into 'te-kart-frontend'...
done.
```

(On a real network you will also see lines that count objects and show download progress.)

Clone does several things in one command:
1. Creates a folder `te-kart-frontend`
2. Downloads every commit
3. Adds a remote called `origin` pointing to the URL you cloned from
4. Creates a local `main` that already tracks `origin/main`
5. Checks out the files so you can start working

```text
$ cd te-kart-frontend
$ git remote -v
origin	https://github.com/your-username/te-kart-frontend.git (fetch)
origin	https://github.com/your-username/te-kart-frontend.git (push)
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/main
```

`remotes/origin/HEAD -> origin/main` just records that `main` is the default branch on GitHub.

Want a different folder name? Add it at the end:
```bash
git clone https://github.com/your-username/te-kart-frontend.git shop-ui
```

Clone vs pull: clone is once, at the start, when you do not have the project at all. After that you never clone the same project again; you fetch or pull.

---

## 8. Fetch vs Pull - in Depth

This is the most important section of today. Take it slowly.

### Analogy: the postman
- `git fetch` = the postman drops letters in your letterbox. They have arrived, but nobody has opened them. Your desk is untouched. Always safe.
- `git pull` = the postman drops the letters, then opens them and files them into your folders straight away. Convenient. But if you were in the middle of writing on the same page, there is a clash (a conflict).

### What `origin/main` really is

Your repository has two kinds of branch for `main`:

```text
  Your repository (.git)
  +---------------------------------------------------------+
  |                                                         |
  |  main          <- YOUR branch. Moves when YOU commit,   |
  |                   merge or pull.                         |
  |                                                         |
  |  origin/main   <- Git's NOTE of where main was on       |
  |                   GitHub the last time you fetched,     |
  |                   pulled or pushed. You never commit     |
  |                   on it.                                 |
  |                                                         |
  +---------------------------------------------------------+
```

`origin/main` is called a **remote-tracking branch**. It is like the "last seen" time in WhatsApp: it tells you what was true when you last checked, not what is true right now. It only moves when you talk to GitHub (`fetch`, `pull`, `push`).

Now the two commands in one line each:
- `git fetch` downloads new commits and moves `origin/main` (and every other `origin/...`). Your `main` and your files do not change.
- `git pull` does `git fetch`, and then combines `origin/main` into your current branch.

### Walk-through: Developer B pushes, Developer A fetches

Both start at commit "Add sale banner". Developer B adds a stylesheet and pushes. On Developer A's laptop nothing has happened yet:

```text
On GitHub:            Add home page -- Add sale banner -- Add stylesheet   <- main
Developer A's laptop: Add home page -- Add sale banner   <- main, origin/main
```

Developer A runs fetch:

```text
$ git fetch
From https://github.com/your-username/te-kart-frontend
   3f864af..a345e31  main       -> origin/main
```

Read it: "On GitHub, `main` is now at a345e31. I moved your `origin/main` there." Your own `main` has not moved:

```text
Developer A's laptop: Add home page -- Add sale banner -- Add stylesheet
                                          ^                    ^
                                          main                 origin/main
```

Now status knows the truth:
```text
$ git status
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
```

### Look before you take it

This is the big benefit of fetch. You can see what arrived before it touches your work.

Which commits are new?
```text
$ git log --oneline main..origin/main
a345e31 Add stylesheet
```

How to read `main..origin/main`: "commits that are in `origin/main` but not in `main`". In other words, what you are about to receive. The reverse, `origin/main..main`, lists what you are about to push.

Which files changed?
```text
$ git diff --stat main origin/main
 style.css | 1 +
 1 file changed, 1 insertion(+)
```

The full change of the newest commit: `git show origin/main`.

Happy with it? Take it:
```text
$ git merge origin/main
Updating 3f864af..a345e31
Fast-forward
 style.css | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 style.css
```

"Fast-forward" (Day 2): your `main` had no new commits of its own, so Git just slid the label forward. No merge commit.

`git fetch` followed by `git merge origin/main` is exactly what `git pull` does in one step.

### When both sides have new commits (diverged)

Now Developer B pushes "Add footer", and at the same time Developer A commits "Add delivery page" locally. After a fetch:

```text
$ git log --oneline --graph --all
* 53ff40e Add delivery page
| * 1babf51 Add footer
|/
* a345e31 Add stylesheet
* 3f864af Add sale banner
* 298c654 Add home page
```

```mermaid
gitGraph
    commit id: "Add home page"
    commit id: "Add sale banner"
    commit id: "Add stylesheet"
    branch origin-main
    commit id: "Add footer (Developer B)"
    checkout main
    commit id: "Add delivery page (you)"
```

(In the picture, `origin-main` stands for `origin/main`: GitHub's `main` as your laptop knows it after the fetch.)

The history has split in two. That is "diverged". There are two ways to join it again.

### `git pull` with merge, or with rebase

| Command | What it does | Result |
|---|---|---|
| `git pull --no-rebase` | fetch + merge | Your commit and Developer B's commit stay as they are, plus a new merge commit that joins them |
| `git pull --rebase` | fetch + rebase | Your commit is replayed on top of Developer B's commit. Straight line, no merge commit. Your commit gets a new ID |

With `--rebase`:
```text
$ git pull --rebase
Successfully rebased and updated refs/heads/main.
$ git log --oneline --graph
* c281541 Add delivery page
* 1babf51 Add footer
* a345e31 Add stylesheet
* 3f864af Add sale banner
* 298c654 Add home page
```

Look at the ID of "Add delivery page": it was `53ff40e`, now it is `c281541`. Rebase made a new copy of your commit on top of Developer B's. That is fine here, because the old one was never pushed. Day 4 covers rebase in full.

```mermaid
flowchart LR
    subgraph M["pull --no-rebase (merge)"]
        direction LR
        m1[Add stylesheet] --> m2[Add footer] --> mm((merge))
        m1 --> m3[Add delivery page] --> mm
    end
    subgraph R["pull --rebase"]
        direction LR
        r1[Add stylesheet] --> r2[Add footer] --> r3["Add delivery page<br/>(new ID)"]
    end
```

### Git will ask you to choose

If both sides have new commits and you have not told Git which way you prefer, a plain `git pull` stops and asks:

```text
$ git pull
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

This is not an error in your work. Nothing was changed. Git only wants a decision. Set it once for all your projects. For this course, use merge, so `git pull` always means fetch + merge and you can see what happened in `git log --graph`:

```bash
git config --global pull.rebase false
```

Many teams prefer rebase: your local commits sit on top of what the team already pushed, and the history stays a straight line without "Merge branch 'main' of ..." commits every time you pull. If the team you join works that way, use `git config --global pull.rebase true`. Either way you can override it for one pull with `--rebase` or `--no-rebase`.

### When to use which

| Situation | Command |
|---|---|
| "Has anything changed on GitHub?" | `git fetch`, then `git status` |
| "What exactly did my teammates push?" | `git fetch`, then `git log --oneline main..origin/main` |
| Start of the day, no local changes | `git pull` |
| I have local commits and the team has pushed too | `git pull --rebase` (or plain `git pull` if `pull.rebase` is `true`) |
| I suspect something odd on GitHub | `git fetch`, look, and only then decide |

### Two safety habits

1. Commit (or stash, Day 6) your changes before you pull. Pulling with half-done edits in the same files can stop with an error or leave you with conflicts on top of unfinished work.
2. Pull before you start work, push when you finish a piece of work. The less time your copy is out of date, the fewer conflicts you get.

### Fetch vs pull summary

| | `git fetch` | `git pull` |
|---|---|---|
| Downloads new commits | Yes | Yes |
| Moves `origin/main` | Yes | Yes |
| Moves your `main` | No | Yes |
| Changes files in your folder | No | Yes |
| Can cause a conflict | No | Yes |
| Safe to run any time | Yes | When your work is committed |

---

## 9. "Rejected (fetch first)": When Your Push Is Refused

The most common push error. Developer B pushed while you were working, and now you push:

```text
$ git push
To https://github.com/your-username/te-kart-frontend.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'https://github.com/your-username/te-kart-frontend.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

### Why GitHub refuses
A push is only allowed if it moves the branch forward, adding commits on top of what is already there. Your `main` does not contain Developer B's commit. If GitHub accepted your push, Developer B's commit would be thrown away. So GitHub says no. This protects your teammate's work.

Think of a shop's paper register that two people write in. Your colleague added a line this morning. If you copy out the page from your old photocopy and paste it over the register, their line is gone. The safe way is: read the latest page first, then add your line below theirs. That is pull, then push.

### The fix
```bash
git pull --rebase     # get Developer B's commit, put yours on top
git push              # now it is a simple "move forward", accepted
```

```mermaid
sequenceDiagram
    participant A as Developer A
    participant G as GitHub
    participant B as Developer B
    B->>G: git push (Add footer)
    A->>G: git push (Add delivery page)
    G-->>A: rejected (fetch first)
    A->>G: git pull --rebase
    G-->>A: Add footer arrives, your commit goes on top
    A->>G: git push
    G-->>A: accepted
```

One small variation: if you had already run `git fetch` before pushing, the same rejection says `(non-fast-forward)` instead of `(fetch first)`:

```text
 ! [rejected]        main -> main (non-fast-forward)
```

Same meaning, same fix. "Fetch first" means your laptop has never seen GitHub's new commit. "Non-fast-forward" means it has seen it (in `origin/main`), but your `main` does not include it yet.

If the pull stops with a conflict, solve it the way you learned on Day 2 (for a rebase the steps are almost the same; Day 4 shows them). Then push.

Do not "fix" this with `git push --force`. That deletes Developer B's commit from GitHub. Day 4 explains when a force push is acceptable (only on your own feature branch, and with `--force-with-lease`).

---

## 10. Two `git pull` Traps

### Trap 1: `git pull <branch-name>`

You want the latest of the `feature-x` branch, so you type:

```text
$ git pull feature-x
fatal: 'feature-x' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```

Why? The first word after `git pull` is a **remote** (where to pull from), not a branch. Git looked for a remote called `feature-x`, did not find one, and then tried to treat `feature-x` as a path to a repository on disk. That fails too.

The shape of the command is:

```text
git pull  <remote>  <branch>
git pull  origin    feature-x
```

Most of the time you want neither. Switch to the branch, then pull with no arguments; the upstream pairing does the rest:

```bash
git switch feature-x
git pull
```

### Trap 2: `git pull origin main` while you are on a feature branch

You are on `feature/wishlist` and you type `git pull origin main`, thinking "update my main". That is not what happens. `git pull` always works on the branch you are on. This command means: "fetch `main` from origin and combine it **into my current branch**", that is, into `feature/wishlist`.

```text
$ git branch --show-current
feature/wishlist
$ git pull --no-rebase origin main
From https://github.com/your-username/te-kart-frontend
 * branch            main       -> FETCH_HEAD
Merge made by the 'ort' strategy.
 offer2.html | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 offer2.html
$ git log --oneline --graph -5
*   70f0f60 Merge branch 'main' of https://github.com/your-username/te-kart-frontend into feature/wishlist
|\
| * 0f8b87f Add Diwali offer
* | d6f31b0 Add wishlist
|/
* 512b55f Add offer page
```

Your local `main` did not move at all. Your feature branch got a merge commit.

Sometimes that is exactly what you want: bringing the latest `main` into your feature branch is a normal way to keep it up to date (Day 4, "Keeping your feature branch up to date"). The trap is doing it without meaning to.

If you did it by mistake and have not pushed yet, undo it right away. Git saves the place your branch was before a merge as `ORIG_HEAD`:
```bash
git reset --hard ORIG_HEAD
```
(`reset --hard` throws away uncommitted changes. Make sure you have none. See [revert.md](../day4-advanced-git/revert.md) for the full undo page.)

To update your local `main`, switch to it first:
```bash
git switch main
git pull
```

---

## 11. Branches on the Remote

So far we pushed only `main`. In real teams, every piece of work happens on its own branch (Day 2), and those branches go to GitHub too, so that teammates can see them and review them in a pull request (Day 4).

### Push a feature branch

Developer A creates a branch for the cart badge feature and pushes it:

```text
$ git switch -c feature/cart-badge
Switched to a new branch 'feature/cart-badge'
$ git push -u origin feature/cart-badge
branch 'feature/cart-badge' set up to track 'origin/feature/cart-badge'.
To https://github.com/your-username/te-kart-frontend.git
 * [new branch]      feature/cart-badge -> feature/cart-badge
```

Same `-u` as before, so that later a plain `git push` and `git pull` work on this branch.

### Developer B wants to see it

Developer B lists remote-tracking branches with `git branch -r`:

```text
$ git branch -r
  origin/HEAD -> origin/main
  origin/main
```

The new branch is not there. Why? Because Developer B has not fetched since it was pushed. `origin/...` only updates on fetch. So:

```text
$ git fetch
From https://github.com/your-username/te-kart-frontend
   0213294..ea1afc2  main               -> origin/main
 * [new branch]      feature/cart-badge -> origin/feature/cart-badge
$ git branch -r
  origin/HEAD -> origin/main
  origin/feature/cart-badge
  origin/main
```

`git branch -a` shows all branches, local and remote:
```text
$ git branch -a
* main
  remotes/origin/HEAD -> origin/main
  remotes/origin/feature/cart-badge
  remotes/origin/main
```

### Work on a teammate's branch: just `git switch`

You cannot commit on `origin/feature/cart-badge`; it is only a note of where GitHub's branch is. You need a local branch. Git creates it for you:

```text
$ git switch feature/cart-badge
branch 'feature/cart-badge' set up to track 'origin/feature/cart-badge'.
Switched to a new branch 'feature/cart-badge'
```

There was no local branch with that name, but there was exactly one remote branch with that name, so Git created a local branch from it and set up tracking. Check:

```text
$ git branch -vv
* feature/cart-badge 3ff6c04 [origin/feature/cart-badge] Add cart badge
  main               0213294 [origin/main: behind 1] Add b
```

(Notice `behind 1` on `main`: Developer B's `main` is out of date. A `git switch main` and `git pull` would fix that.)

### Delete a branch on GitHub

The feature was merged and the branch is no longer needed:

```text
$ git push origin --delete feature/cart-badge
To https://github.com/your-username/te-kart-frontend.git
 - [deleted]         feature/cart-badge
```

You can also delete it with the button GitHub offers on a merged pull request.

### Clean up stale remote-tracking branches: `git fetch --prune`

The branch is gone from GitHub, but Developer B's laptop still remembers it:

```text
$ git branch -r
  origin/HEAD -> origin/main
  origin/feature/cart-badge
  origin/main
```

A normal fetch does not remove these old notes. `--prune` does:

```text
$ git fetch --prune
From https://github.com/your-username/te-kart-frontend
 - [deleted]         (none)     -> origin/feature/cart-badge
   ea1afc2..512b55f  main       -> origin/main
$ git branch -r
  origin/HEAD -> origin/main
  origin/main
```

If Developer B is still on the local `feature/cart-badge`, status now says:

```text
$ git status
On branch feature/cart-badge
Your branch is based on 'origin/feature/cart-badge', but the upstream is gone.
  (use "git branch --unset-upstream" to fixup)
```

That just means "the branch you were paired with was deleted on GitHub". If the work is merged, switch to `main` and delete the local branch with `git branch -d feature/cart-badge`.

To prune on every fetch automatically:
```bash
git config --global fetch.prune true
```

### Fetch someone's pull request to test it

Every pull request on GitHub has a hidden branch-like name: `pull/<number>/head`. You can fetch it into a local branch, even if the PR came from someone else's fork. GitHub's docs give this form: `git fetch origin pull/ID/head:BRANCH_NAME`. For PR number 7:

```text
$ git fetch origin pull/7/head:pr-7
From https://github.com/your-username/te-kart-frontend
 * [new ref]         refs/pull/7/head -> pr-7
$ git switch pr-7
Switched to branch 'pr-7'
```

Now you can run the code on your laptop before you approve the pull request.

```mermaid
flowchart LR
    G["GitHub<br/>main, feature/cart-badge,<br/>pull/7/head"] -- "git fetch" --> T["your laptop<br/>origin/main<br/>origin/feature/cart-badge"]
    T -- "git switch feature/cart-badge" --> LB["local branch<br/>feature/cart-badge<br/>(tracks origin/...)"]
    G -- "git fetch origin pull/7/head:pr-7" --> PR["local branch pr-7"]
```

---

## 12. Authentication: Proving Who You Are

Reading a public repository needs no login. Pushing always does, and so does reading a private repository. GitHub must know which account you are, and whether that account is allowed.

### First, clear one confusion

`git config user.name` and `user.email` (Day 1) are **not** your login. They are only the name written inside each commit, like the "From" name you type in a letter. Anyone can type any name there.

Your login is separate: a token, a browser sign-in, or an SSH key. That is what GitHub checks when you push.

```mermaid
flowchart LR
    C["git config user.name / user.email"] --> W["Written INSIDE each commit<br/>(author label)"]
    K["Token / browser login / SSH key"] --> P["Checked by GitHub<br/>when you push (who you are)"]
```

### Your GitHub password does not work for Git

When Git asks for a "password" over HTTPS, your GitHub account password will be refused. GitHub's docs: "Password-based authentication for Git has been removed in favor of more secure authentication methods." You have three options.

### Option 1: HTTPS with Git Credential Manager (easiest on Windows)

Git for Windows comes with Git Credential Manager (GCM). The first time you push to github.com over HTTPS, it opens a sign-in window (usually in your browser), you sign in to GitHub there, and GCM saves the login securely in Windows. You do nothing else. Later pushes use the saved login.

To see which GitHub accounts GCM has saved:
```bash
git credential-manager github list
```
To remove one (for example, to switch accounts):
```bash
git credential-manager github logout <account>
```

Check that GCM is your credential helper:
```bash
git config --get credential.helper      # prints: manager
```

### Option 2: HTTPS with a Personal Access Token (PAT)

A token is a long random password that GitHub creates for you, with limited powers. Treat it like your UPI PIN: never share it, never paste it into code or chats.

GitHub recommends fine-grained tokens. To create one:
1. Click your profile picture, then **Settings**.
2. In the sidebar, **Developer settings**.
3. Personal access tokens, then **Fine-grained tokens**, then **Generate new token**.
4. Give it a name and an expiry date. Under repository access, choose only the repositories it needs.
5. Under permissions, give **Contents** read and write access (that is what push needs).
6. Generate it, and copy it now; GitHub will not show it again.

When Git asks for your username, type your GitHub username. When it asks for the password, paste the token.

### Option 3: SSH keys

SSH uses a pair of keys:
- a **private key** that stays on your laptop and is never shared (like the key to your house)
- a **public key** that you give to GitHub (like giving the society guard your photo, so he can recognise you)

When you push, your laptop proves it has the private key that matches a public key on your account. No password typed at all.

Step 1: create the key pair (use your own email):
```text
$ ssh-keygen -t ed25519 -C "you@example.com"
Generating public/private ed25519 key pair.
```
Press Enter to accept the default file location. It then asks for a passphrase: a password that protects the private key file on your laptop. Use one if others can use your computer. At the end:

```text
Your identification has been saved in /c/Users/you/.ssh/id_ed25519
Your public key has been saved in /c/Users/you/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:pByJSTITyvQaNzVYMs8fmWOEgIuA/3vOIOHPOifW3tQ you@example.com
```

Two files now exist:
- `~/.ssh/id_ed25519` is the private key. Never share it, never upload it.
- `~/.ssh/id_ed25519.pub` is the public key. This one goes to GitHub.

`ed25519` is the type of key. It is short, fast and the type GitHub's docs use in their examples.

Step 2: copy the public key:
```bash
cat ~/.ssh/id_ed25519.pub
```
On GitHub: **Settings**, then **SSH and GPG keys**, then **New SSH key**. Paste it and save.

Step 3: test the connection:
```bash
ssh -T git@github.com
```
The first time, SSH asks whether you trust github.com:
```text
The authenticity of host 'github.com (IP ADDRESS)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
Are you sure you want to continue connecting (yes/no)?
```
Check that the fingerprint matches the one above (it is published in GitHub's docs), then type `yes`. On success:
```text
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```
The "no shell access" part is normal. GitHub lets you push and pull, not log in to its servers.

Step 4: use the SSH form of the URL. SSH URLs look different:

```text
HTTPS: https://github.com/your-username/te-kart-frontend.git
SSH:   git@github.com:your-username/te-kart-frontend.git
```

Switch an existing repository from HTTPS to SSH:
```bash
git remote set-url origin git@github.com:your-username/te-kart-frontend.git
git remote -v
```

### Which one should you use?

| | HTTPS + Credential Manager | HTTPS + token | SSH |
|---|---|---|---|
| Setup | Sign in once in the browser | Create a token, paste it once | Create a key, add it to GitHub |
| Daily use | Nothing to type | Nothing to type once saved | Nothing to type (or the key's passphrase) |
| Good for | Beginners on Windows | Scripts, machines without a browser | Linux servers, WSL, daily heavy use |

For this course: on Windows Git Bash, use HTTPS with Credential Manager. In WSL or on Linux servers, use SSH.

### Which account am I pushing as?

Many people have two GitHub accounts (personal and office). Pushing as the wrong one gives confusing errors. Check:

| You use | Command | What it tells you |
|---|---|---|
| SSH | `ssh -T git@github.com` | `Hi USERNAME! ...` shows the account the key belongs to |
| HTTPS + GCM | `git credential-manager github list` | The GitHub accounts saved on this computer |
| GitHub CLI (`gh`) | `gh auth status` | The account `gh` is logged in as |
| Anything | `git remote -v` | Whether this repo uses an `https://` or a `git@` URL, so you know which row above applies |

And remember: `git config user.name` does not answer this question.

---

## 13. Troubleshooting Push and Clone Errors

### "Repository not found"

The error message ends with "Repository not found" (the lines around it differ a little between HTTPS and SSH). GitHub's docs list these causes:
- a typo in the owner or repository name
- the repository is private and your account has no access (for example, you have not accepted the collaborator invite yet)
- you are logged in as a different account than the one that has access
- with SSH: your key is not added to your account
- the repository really does not exist

Why "not found" when the repository exists? GitHub does not tell outsiders that a private repository exists. To someone without access, a private repository looks exactly like a missing one. So "not found" often really means "not allowed".

Fix it in this order:
1. `git remote -v`: is the URL exactly right? Copy it again from the GitHub page.
2. Which account are you using (table in section 12)? Is it the one with access?
3. Has the owner invited you, and did you accept?
4. With SSH, run `ssh -T git@github.com`.

### 403: "Permission ... denied" / "The requested URL returned error: 403"

You reached GitHub and it knows who you are, but that account is not allowed to do this. GitHub's docs show these forms of the message:

```text
Permission to user/repo denied to other-user
The requested URL returned error: 403
```

`other-user` is the account Git actually used. If that is not the account you expected, you have found the problem.

Common causes:
- Git is using a saved login for a different account (`other-user` above). Remove it with `git credential-manager github logout <account>` and push again; sign in with the right account.
- Your account can read but not write (you are not a collaborator).
- Your token does not have write access to this repository (fine-grained token without Contents read and write, or the repository not selected), or it has expired. Create a new token.

### "Permission denied (publickey)"

The message contains `Permission denied (publickey)`, followed by Git's `fatal: Could not read from remote repository.` SSH could not prove who you are. Checks from GitHub's docs:
- Did you add the public key to GitHub (Settings, SSH and GPG keys)?
- Does `ssh -T git@github.com` work?
- Is the URL `git@github.com:...`? Putting your own username before `@github.com` will not work; it must be `git`.
- `ssh -vT git@github.com` shows which key files SSH tries.

### Quick table

| Message | Usually means | First thing to try |
|---|---|---|
| `! [rejected] ... (fetch first)` | GitHub has commits you do not have | `git pull --rebase`, then `git push` |
| `has no upstream branch` | New branch, never pushed with `-u` | `git push -u origin <branch>` |
| `refusing to merge unrelated histories` | GitHub repo was not empty when you connected your project | Section 3 |
| `'xyz' does not appear to be a git repository` | You gave a branch name where Git expected a remote | `git pull origin xyz`, or switch to the branch and `git pull` |
| `Repository not found` | Wrong URL, or no access from this account | Check URL, then account |
| `403` / `Permission to ... denied to ...` | Wrong account, or account without write access | Check account, then collaborator access |
| `Permission denied (publickey)` | SSH key missing or not on your GitHub account | `ssh -T git@github.com` |

---

## 14. Contributing to Open Source (short version)

You cannot push to repositories you do not own, so open-source work uses a **fork**: your own copy of the project on GitHub.

The flow is: fork on GitHub, clone your fork, add the original as a second remote, branch, commit, push to your fork, open a pull request.

```mermaid
flowchart LR
    UP["upstream<br/>original-owner/project"] -- "1. Fork (on GitHub)" --> ORIG["origin<br/>your-username/project"]
    ORIG -- "2. clone" --> LOCAL["your laptop"]
    UP -. "3. fetch updates" .-> LOCAL
    LOCAL -- "4. push your branch" --> ORIG
    ORIG -- "5. Pull Request" --> UP
    style UP fill:#1f6feb,color:#fff
    style ORIG fill:#13351f,stroke:#3fb950,color:#fff
```

Two remotes, two jobs:

| Remote | Points to | You use it to |
|---|---|---|
| `origin` | Your fork | push your branches |
| `upstream` | The original project | fetch the latest changes |

```bash
git clone https://github.com/your-username/project.git
cd project
git remote add upstream https://github.com/original-owner/project.git
git fetch upstream
git switch -c fix/readme-typo upstream/main
# edit, commit
git push -u origin fix/readme-typo
# then open the pull request on GitHub
```

A small safety trick: make it impossible to push to `upstream` by mistake:
```text
$ git remote set-url --push upstream DISABLE
$ git push upstream
fatal: 'DISABLE' does not appear to be a git repository
fatal: Could not read from remote repository.

Please make sure you have the correct access rights
and the repository exists.
```
Fetching from `upstream` still works; only pushing is blocked.

The full flow (finding a project, CONTRIBUTING.md, writing the pull request, handling review, cleaning up) is in the [Open Source Contribution Guide](../open-source-contribution-guide.md). Pull requests and forks are also covered in [Day 4](../day4-advanced-git/notes.md).

---

## Common Beginner Mistakes

1. Creating the GitHub repo with a README when the project already exists on the laptop. First push is rejected, then "unrelated histories". Create it empty (section 3).
2. Trusting "Your branch is up to date" without fetching. Status only knows what the last fetch told it.
3. Typing the GitHub password at the HTTPS prompt. It is refused. Use Credential Manager, a token, or SSH.
4. Thinking `git config user.name` decides which account pushes. It does not. Check the real account (section 12).
5. `git pull feature-x`. The first word is a remote. Use `git pull origin feature-x`, or better, switch to the branch and run `git pull`.
6. `git pull origin main` on a feature branch, expecting `main` to update. It merges `main` into the feature branch.
7. Answering a rejected push with `git push --force`. That deletes your teammate's commits on GitHub. Pull first.
8. Pushing secrets. Once a key is in a commit on GitHub, consider it leaked. Change (rotate) the key, then fix the history.
9. Working for days without pushing. If your laptop dies, the work is gone. Push your branch regularly; it is your backup.

---

## Quick Self-Check

1. In one sentence, what is a remote repository?
2. You have a project with 10 commits on your laptop. Should the new GitHub repository have a README? Why?
3. What does `-u` do in `git push -u origin main`?
4. `git status` says "Your branch is up to date with 'origin/main'", but your teammate pushed five minutes ago. How is that possible, and what do you run?
5. What does `git log --oneline main..origin/main` show?
6. What does `## main...origin/main [ahead 2, behind 1]` mean? What would the prompt show?
7. Your push is rejected with "(fetch first)". What happened, and what are the two commands to fix it?
8. Why does `git pull feature-x` fail?
9. You are on `feature/wishlist` and run `git pull origin main`. Which branch changes?
10. Developer B pushed a new branch, but `git branch -r` on your laptop does not show it. Why?
11. Does GitHub accept your account password for `git push` over HTTPS? What are your options?
12. GitHub says "Repository not found" for a repository you can see in your browser. Give two possible reasons.

<details>
<summary>Answers</summary>

1. A copy of your repository stored on a server (like GitHub) that the team pushes to and fetches from.
2. No. Create it empty. A README makes a separate first commit on GitHub, the push is rejected, and the histories are unrelated.
3. It pairs local `main` with `origin/main` (sets the upstream), so later `git push`, `git pull` and `git status` know which remote branch to use.
4. `git status` compares with `origin/main`, which is only updated when you talk to GitHub. Run `git fetch`, then `git status`.
5. Commits that are on `origin/main` but not on your `main`, that is, what you would receive.
6. You have 2 commits GitHub does not have, and GitHub has 1 you do not have: diverged. The prompt shows `(main <>)`.
7. Someone pushed commits you do not have, so your push would delete them. `git pull --rebase`, then `git push`.
8. The first argument of `git pull` is a remote name, and there is no remote called `feature-x`.
9. `feature/wishlist`. Main is merged into it. Your local `main` does not move.
10. You have not fetched since it was pushed. `origin/...` branches only update on fetch.
11. No. Use HTTPS with Git Credential Manager, HTTPS with a personal access token, or SSH keys.
12. Any two of: you are logged in as a different account in Git than in the browser; the repository is private and your Git login has no access; a typo in the URL; you have not accepted the collaborator invite (if the browser account is a different one).

</details>

---

## Hands-On Lab

### Part 1: practise offline with a fake "GitHub" (no account needed)

A bare repository is a repository with no working files, only the `.git` data. It is what GitHub keeps on its servers. You can make one in a folder and use it as your practice "GitHub". Two clones of it act as two developers.

```bash
mkdir ~/remote-lab && cd ~/remote-lab
git init --bare -b main github-te-kart.git  # the fake GitHub, default branch main

git clone github-te-kart.git dev-a          # Developer A
git clone github-te-kart.git dev-b          # Developer B
```
(You will see "warning: You appear to have cloned an empty repository." That is expected.)

Developer A makes the first commit and pushes:
```bash
cd dev-a
echo "<h1>TE Kart</h1>" > index.html
git add . && git commit -m "Add home page"
git push -u origin main
```

Developer B gets it and adds a commit:
```bash
cd ../dev-b
git pull
echo "body{color:green}" > style.css
git add . && git commit -m "Add stylesheet"
git push
```

Back to Developer A. Follow the exercise and write down what each command prints:
```bash
cd ../dev-a
git status                          # 1. what does it say? Is it true?
git fetch
git status                          # 2. and now?
git log --oneline main..origin/main # 3. what will you receive?
echo "<p>Free delivery</p>" > delivery.html
git add . && git commit -m "Add delivery page"
git status -sb                      # 4. ahead, behind, or both?
git push                            # 5. why is it rejected?
git pull --rebase
git log --oneline --graph --all     # 6. where did your commit go?
git push
```

Extra: in `dev-b`, create and push a branch `feature/cart-badge`. In `dev-a`, run `git branch -r`, then `git fetch`, then `git branch -r` again, then `git switch feature/cart-badge`. Delete the branch from `dev-b` with `git push origin --delete feature/cart-badge`, and clean it up in `dev-a` with `git fetch --prune`.

### Part 2: the real thing on GitHub

1. Set up login: HTTPS with Credential Manager (Windows), or SSH (WSL/Linux). If SSH, `ssh -T git@github.com` must greet you by username.
2. On GitHub, create an **empty public** repository `te-kart-frontend`.
3. On your laptop:
   ```bash
   mkdir te-kart-frontend && cd te-kart-frontend
   git init
   echo "# TE Kart frontend" > README.md
   git add . && git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/your-username/te-kart-frontend.git
   git remote -v
   git push -u origin main
   ```
4. Refresh the GitHub page. Your README is there.
5. On GitHub, edit `README.md` in the browser and commit the change. On your laptop: `git status` (still "up to date"?), then `git fetch`, then `git status`, then `git pull`.
6. Invite a classmate as a collaborator. They clone your repository, push a branch, and you fetch it and `git switch` to it.

---

## End of Day 3 Summary

- A remote is another copy of your repository on a server. `origin` is just the nickname for its URL.
- Create the GitHub repository empty when your project already exists on your laptop.
- `git push -u origin <branch>` sends the branch and pairs it with `origin/<branch>`. After that, `git push` and `git pull` need no arguments.
- `origin/main` is Git's saved note of GitHub's `main` as of your last fetch. `git status`, `-sb` and the prompt marks (`=`, `>`, `<`, `<>`) compare with that note.
- `git fetch` downloads and updates `origin/*` only. `git pull` = fetch + merge, or fetch + rebase with `--rebase` or `pull.rebase true`.
- A push rejected with "(fetch first)" means pull first, then push. Never force push over a teammate.
- `git pull` always changes the branch you are on. The first argument is a remote.
- Remote branches: push with `-u`, teammates `fetch` and `git switch <name>`, delete with `git push origin --delete`, clean up with `git fetch --prune`.
- Login is HTTPS (Credential Manager or token) or SSH. Your GitHub password does not work for Git. `user.name` is not your login.

Next up: [Day 4: Pull Requests, Code Review & Advanced Git](../day4-advanced-git/notes.md)
