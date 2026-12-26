# Day 1 - Git Fundamentals and Your First Local Repository

> Goal of today: understand why Git exists, set it up on your machine, and save your first versions of a project. We start with everyday examples. No coding background needed.

> Open while you read: [Git's Three Trees simulator](../animations/git-three-trees.html). Click through each idea on this page and watch the files move.

---

## Objective of Day 1

By the end of this session, you will be able to:

- Explain what version control is, in plain words, to anyone
- Tell the difference between Git and GitHub
- Install Git on Windows, macOS or Linux and do the one-time setup
- Explain the three areas of Git: working directory, staging area, repository
- Create a repository and save changes with `git add` and `git commit`
- See what changed with `git diff`, `git log` and `git show`
- Keep secrets and junk files out of Git with `.gitignore`
- Undo changes that you have not committed yet
- Look at an old version of your project and come back safely

Our running example for the course is TE Kart, a small online shop. Its code has a few files: `app.py` (the home page), `cart.py` (the shopping cart) and `login.py` (the login page). You do not need to know Python. We only create and edit these files to see how Git tracks them.

How to read the examples: in a `console` block, a line starting with `$ ` is what you type (do not type the `$`). The other lines are what Git prints. All output on this page is from a real run with Git 2.53. Your commit IDs, dates and paths will be different.

---

## 1. What is Version Control?

### Analogy: Google Docs "Version history"

Open any Google Doc and go to File > Version history. You can see every edit: who changed what, and when. You can also go back to an older version with one click.

Now imagine the same thing for any folder on your computer: code, config files, notes, designs. That is version control.

Version control is a time machine for your project files. When you reach a good point, you save a snapshot. In Git this snapshot is called a commit. Later you can:

- look back at every snapshot,
- see exactly what changed between two snapshots,
- go back to an older snapshot if something breaks.

A Version Control System (VCS) is the tool that does this. It records what changed (files added, edited, deleted), who changed it, when, and why (the message they wrote). It keeps every version.

### The problem without version control

Most people "version" files by making copies:

```
te-kart_final.zip
te-kart_final_v2.zip
te-kart_final_latest.zip
te-kart_final_latest_USE_THIS.zip
```

Have you done this with a resume or a college project? The trouble starts quickly:

- A copy gets overwritten by mistake.
- You cannot tell what changed between `v2` and `latest`.
- Going back means guessing which zip was the good one.
- When two people edit, they email files back and forth and someone's work gets lost.

```mermaid
flowchart LR
    A["Folder full of copies<br/>final_v2_USE_THIS.zip"] -->|Git fixes this| B["One folder<br/>Clean, labelled save points<br/>See every change, go back any time"]
    style A fill:#3a1c1c,stroke:#f85149,color:#fff
    style B fill:#13351f,stroke:#3fb950,color:#fff
```

### What a VCS gives you

| Benefit | What it means for TE Kart |
|---|---|
| Full history | You can see how `cart.py` looked last week |
| Easy rollback | A bad change to the login page can be undone |
| Accountability | You know who changed the price logic and why |
| Safe teamwork | Two people can change different files at the same time |
| Backup | Once you push to GitHub (Day 3), a copy lives outside your laptop |

---

## 2. Git vs GitHub

People mix these two up all the time. They are not the same thing.

### Analogy

- Git is like the Camera app on your phone. It runs on your device and does the real work: it takes the snapshots.
- GitHub is like Google Photos. It is a website where you upload those snapshots so they are backed up and others can see them.

You can use Git with no internet at all. GitHub is one popular place to keep a copy of your Git project online. Others are GitLab and Bitbucket.

| | Git | GitHub |
|---|---|---|
| What is it? | A tool (software) | A website (a platform) |
| Where does it run? | On your computer | In the cloud |
| Works offline? | Yes | No, needs internet |
| Main job | Track versions of your files | Store, share and review Git projects |
| Extra features | - | Pull requests, code review, issues, Actions (automation) |

> One-liner: Git is the engine. GitHub is one of many garages where you can park it.

> Do this now (30 seconds): open [github.com](https://github.com) in a browser and look around. That is where your work will live from Day 3. Do not create anything yet. Days 1 and 2 are about the engine (Git on your own computer). On Day 3 we drive it to the garage.

---

## 3. Distributed Version Control: why Git is different

Some older version control tools kept the history only on one central server. You needed that server for almost everything. If it was down, you could not even look at old versions.

### Analogy

Think of a single library with one copy of a book. Everyone has to go there to read it. If the library is closed, nobody can read.

Git is distributed. Every person on the project has a complete copy of the project and its full history on their own machine. It is like every student owning a full photocopy of the library.

```mermaid
flowchart TB
    Remote["Remote repository (GitHub)<br/>shared copy"]
    Dev1["Developer A<br/>full copy + full history"]
    Dev2["Developer B<br/>full copy + full history"]
    Dev1 -- push --> Remote
    Remote -- pull --> Dev1
    Dev2 -- push --> Remote
    Remote -- pull --> Dev2
```

Why this helps:

- Fast: most commands (commit, log, diff) work on your own disk, no network needed.
- Offline work: you can commit on a train with no signal and share later.
- No single point of failure: every copy is a full backup.

Push and pull are Day 3 topics. For now, remember: your laptop holds the full history.

---

## 4. Installing Git

What is a terminal? It is a window where you type commands instead of clicking buttons. On Windows we use Git Bash or WSL. On macOS it is the Terminal app. On Linux it is your usual terminal.

First check if Git is already there:

```console
$ git --version
git version 2.53.0
```

If you see a version line, Git is installed and you can go to section 5. Your number may be different. Any recent version works for this course.

### Windows

Option 1: Git for Windows (simplest)

1. Download Git for Windows from [git-scm.com](https://git-scm.com) and run the installer. Or, in PowerShell:
   ```powershell
   winget install --id Git.Git -e --source winget
   ```
2. The default installer options are fine for this course.
3. This also installs Git Bash: a terminal that understands Linux-style commands like `ls`, `cat` and `mkdir`. Every command in these notes works in Git Bash.
4. Open Git Bash from the Start menu and run `git --version`.

Option 2: WSL with Ubuntu (a real Linux inside Windows)

WSL means Windows Subsystem for Linux. It runs a real Ubuntu on your Windows laptop. Most DevOps work happens on Linux servers, so this is good practice.

1. Open PowerShell as Administrator and run `wsl --install`.
2. Restart when asked. Open "Ubuntu" from the Start menu and create a Linux username and password.
3. Inside Ubuntu run `sudo apt update` and then `sudo apt install git`.

One thing to know with Git for Windows: it converts line endings in text files to suit Windows. When you `git add` a file you may see this (real output from Git for Windows 2.52):

```
warning: in the working copy of 'app.py', LF will be replaced by CRLF the next time Git touches it
```

This is a warning, not an error. Your file is fine.

### macOS

Open the Terminal app and type `git --version`. If Git is missing, macOS offers to install the "command line developer tools". Click Install. You can also start it yourself with `xcode-select --install`. If you use Homebrew, `brew install git` works too.

### Linux

```bash
sudo apt update && sudo apt install git     # Ubuntu, Debian
sudo dnf install git                        # Fedora
```

---

## 5. First-Time Setup (`git config`)

Every commit is stamped with a name and an email. So before your first commit, tell Git who you are. You do this once per computer.

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

- `git config` reads and writes Git settings.
- `--global` means "use this for every project on this computer, for my user". Without `--global`, a setting applies only to the current project.

Use the same email you will use for GitHub on Day 3. GitHub uses it to link your commits to your account.

### Set the default branch name to `main`

```bash
git config --global init.defaultBranch main
```

What is a branch? Day 2 covers it properly. For now: when you create a project, Git starts one line of history and gives it a name. GitHub and most teams call it `main`. Older Git setups call it `master`.

If you skip this setting, `git init` prints a long hint (shortened here):

```
hint: Using 'master' as the name for the initial branch. This default branch name
hint: will change to "main" in Git 3.0. To configure the initial branch name
hint: to use in all of your new repositories, which will suppress this warning,
hint: call:
hint:
hint: 	git config --global init.defaultBranch <name>
...
```

Set it once and every new project starts on `main`.

### Choose your editor (`core.editor`)

Sometimes Git needs you to type a longer piece of text. The most common case: you run `git commit` without `-m "message"`. Git then opens a text editor for the commit message. When you save and close the editor, Git finishes the commit. On Day 2 the same thing happens for merge commits.

Which editor opens? The one set in `core.editor`. If you never set it, Git picks a default. On Ubuntu that is usually nano. On Git for Windows it is often Vim, which confuses many beginners. Pick one you are comfortable with:

```bash
git config --global core.editor "nano"          # simple editor inside the terminal
git config --global core.editor "code --wait"   # VS Code, if installed
git config --global core.editor "vim"           # Vim
```

Why `--wait` for VS Code? It makes Git wait until you close the file tab. Without it, Git thinks you finished at once and gets an empty message.

> The editor opened, now what?
>
> Vim (you see `~` symbols down the left side):
> 1. Press `i` to start typing (insert mode).
> 2. Type your message on the first line.
> 3. Press `Esc` to stop typing.
> 4. Type `:wq` and press Enter to save and quit.
> 5. To quit without saving: press `Esc`, type `:q!`, press Enter.
>
> Nano (you see shortcuts like `^O Write Out` at the bottom; `^` means Ctrl):
> 1. Type your message on the first line.
> 2. Press `Ctrl+O`, then Enter, to save.
> 3. Press `Ctrl+X` to exit.
>
> Lines starting with `#` are hints from Git, not part of your message. If you save an empty message, Git cancels the commit and prints `Aborting commit due to empty commit message.` Nothing is lost. Your changes are still staged. Run the commit again.

### Check your settings

```console
$ git config --global --list
user.name=Developer A
user.email=you@example.com
init.defaultbranch=main
core.editor=nano
$ git config user.name
Developer A
```

Want to see which file each setting came from? Run `git config --list --show-origin`.

---

## 6. The Three Areas of Git (the most important idea today)

If you understand this section, every Git command later in the course makes more sense.

Git keeps your work in three places. They are often called the "three trees".

### Analogy: packing a parcel

1. Working directory = your desk. You pack and rearrange things here. It is messy and always changing.
2. Staging area = the box by the door. You put in only what you have decided to send this time.
3. Repository = the parcel handed over at the post office. Sealed, dated, and written in the register for good.

You can have ten things on your desk but put only two in the box. That is the point of the staging area: you choose what goes into the next snapshot.

```mermaid
flowchart LR
    WD["Working directory<br/>(your files, being edited)"] -->|git add| SA["Staging area<br/>(chosen for the next commit)"]
    SA -->|git commit| REPO["Repository<br/>(permanent history in .git)"]
    REPO -.git restore / git switch.-> WD
    style WD fill:#3a1c1c,stroke:#f85149,color:#fff
    style SA fill:#3a2f10,stroke:#d29922,color:#fff
    style REPO fill:#13351f,stroke:#3fb950,color:#fff
```

| Area | What it is | How things get in |
|---|---|---|
| Working directory | Your project folder: the files you see and edit | You edit files |
| Staging area (also called the index) | The changes you picked for the next commit | `git add` |
| Repository (the `.git` folder) | All commits: the full history | `git commit` |

A TE Kart example. You fixed a bug in `cart.py` and you are halfway through a new feature in `login.py`. You want to save the bug fix now and keep working on login. So you stage only `cart.py` and commit it. `login.py` stays on your desk for later.

### Why have a middle step at all?

Git could simply save every changed file when you commit. Instead it asks you to choose first. *Why?*

Think of a UPI payment. You type the amount, check the name, and only then press Pay. The staging area is that check screen. It gives you a moment to look at exactly what is going into the commit before it becomes history.

It lets you:
- split your work into small commits that each do one thing ("Show quantity in cart", then later "Add login page"), even if you changed both files on the same afternoon
- leave half-finished work, debug prints and experiments out of a commit
- check the exact content of the next commit with `git diff --staged` before you commit

### Where each area lives

| Area | Where it is on your laptop | Command to look at it |
|---|---|---|
| Working directory | The normal files in your project folder | `ls`, your editor |
| Staging area | One file: `.git/index` | `git status`, `git diff --staged` |
| Repository | The rest of the `.git` folder | `git log`, `git show` |

### Where you will use the staging area today

| Section | What you learn |
|---|---|
| 8. `git status` | How to see which files are staged and which are not |
| 9. `git add` and `git commit` | How to stage and commit, and the staging area up close |
| 10. `git diff` | How to compare your files with the staging area, and the staging area with the last commit |
| 14. `.gitignore` | How to keep files out of the staging area for good |
| 15. Undoing changes | How to take a file out of the staging area (`git restore --staged`) |

> Do it live: in the [Three Trees simulator](../animations/git-three-trees.html), click Edit, then add, then commit, and watch a file travel across all three areas.

---

## 7. Creating a Repository (`git init`)

A repository (repo) is a project folder that Git is tracking. Let us create TE Kart:

```console
$ mkdir te-kart
$ cd te-kart
$ git init
Initialized empty Git repository in .../te-kart/.git/
$ ls -a
.
..
.git
```

`git init` creates a hidden folder called `.git` inside your project. That folder is the repository. It holds every commit, every branch and the project's settings. Your own files sit next to it, in the working directory. (`ls -a` shows hidden files. On Linux and macOS, names starting with a dot are hidden.)

> Do not edit or delete anything inside `.git` by hand. If you delete `.git`, your files stay, but all history is gone.

Run `git init` once per project, in the top folder of that project. Never run it in your home folder or Desktop, or Git will try to track everything there.

---

## 8. Checking What Is Going On (`git status`) and the Four File States

`git status` is the command you will type most. It answers: "What is the situation right now?" Run it before and after other commands until it becomes a habit.

```console
$ git status
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Now create two files:

```console
$ echo 'print("Welcome to TE Kart")' > app.py
$ printf 'def add_to_cart(item):\n    print("Added", item)\n' > cart.py
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	app.py
	cart.py

nothing added to commit but untracked files present (use "git add" to track)
```

Read Git's output slowly. It tells you the next command in brackets.

### The four file states

Every file in your project is in one of these four states.

| State | Plain meaning | Example |
|---|---|---|
| Untracked | A new file Git has never saved. Git can see it but is not tracking it. | You just created `app.py` |
| Unmodified | Saved in the last commit and not changed since. `git status` does not mention it. | `cart.py` right after you commit it |
| Modified | Tracked, and you changed it after the last commit. The change is not staged yet. | You edit `cart.py` again |
| Staged | You ran `git add`. This version goes into the next commit. | You ran `git add cart.py` |

```mermaid
stateDiagram-v2
    [*] --> Untracked: create a new file
    Untracked --> Staged: git add
    Unmodified --> Modified: edit the file
    Modified --> Staged: git add
    Staged --> Unmodified: git commit
    Modified --> Unmodified: git restore (throw the edit away)
    Staged --> Modified: git restore --staged (unstage)
```

### Short status

Once you are comfortable, try `git status -s` (short):

| Code | Meaning |
|---|---|
| `??` | Untracked |
| `A ` | New file, staged (Added) |
| `M ` (M in the left column) | Modified and staged |
| ` M` (M in the right column) | Modified, not staged |

The left column is the staging area. The right column is the working directory. You will see it in use below.

---

## 9. Saving a Snapshot: `git add` and `git commit`

### Step 1: stage

```console
$ git add app.py
$ git status
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   app.py

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	cart.py
```

`app.py` is now in the box by the door. `cart.py` is still on the desk.

```console
$ git add cart.py
$ git status -s
A  app.py
A  cart.py
```

Other ways to stage:

```bash
git add cart.py login.py   # a few files by name
git add .                  # everything changed in this folder and below
```

`git add .` is handy, but it stages everything, including files you did not mean to save. Always check `git status` before committing. Section 14 (`.gitignore`) shows how to keep junk files out.

### Step 2: commit

```console
$ git commit -m "Add home page and cart"
[main (root-commit) 4616e92] Add home page and cart
 2 files changed, 3 insertions(+)
 create mode 100644 app.py
 create mode 100644 cart.py
$ git status
On branch main
nothing to commit, working tree clean
```

Reading the commit output:

- `main` is the branch you committed on.
- `root-commit` means this is the very first commit. It has no parent.
- `4616e92` is the short ID of the new commit. Yours will be different.
- `2 files changed, 3 insertions(+)` summarises what went in.

`-m` means "message". It lets you write the commit message on the same line. Leave out `-m` and Git opens your editor (section 5).

"Working tree clean" means your desk matches the last snapshot. Nothing is waiting.

Add the login page the same way:

```console
$ printf 'def login(user):\n    print("Logged in", user)\n' > login.py
$ git add login.py
$ git commit -m "Add login page"
[main a7cf73f] Add login page
 1 file changed, 2 insertions(+)
 create mode 100644 login.py
```

No `root-commit` this time. This commit has a parent: `4616e92`.

### What happens if you forget `git add`?

Change `app.py`, then try to commit straight away:

```console
$ git commit -m "try"
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   app.py

no changes added to commit (use "git add" and/or "git commit -a")
```

Nothing was committed. The box by the door was empty. Stage first, then commit.

### The staging area, up close

This part shows four things about the staging area that people often get wrong. Type along. Before you start, put `app.py` back the way it was with `git restore app.py` (section 15 explains it), so `git status` shows only what we change here.

#### 1. Two changes, two commits

You change two files: a small fix in `cart.py` (show the quantity) and the start of a password check in `login.py`, which is not finished.

```console
$ git status -s
 M cart.py
 M login.py
```

Both are modified, neither is staged (the M is in the right column). The cart fix is ready, the login work is not. So stage only the cart:

```console
$ git add cart.py
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   cart.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   login.py

$ git status -s
M  cart.py
 M login.py
```

`git status` shows two lists. "Changes to be committed" is the staging area. "Changes not staged for commit" is still only on your desk. In the short form, the M for `cart.py` moved to the left column.

```console
$ git commit -m "Show quantity in cart"
[main b7176f4] Show quantity in cart
 1 file changed, 2 insertions(+), 2 deletions(-)
$ git status -s
 M login.py
```

One file changed in that commit: only `cart.py`. Your login work is still there, safe and uncommitted, for when it is ready.

#### 2. `git add` stages the file as it is right now

This one surprises many beginners. `git add` does not mean "include this file in the next commit, whatever it looks like then". It copies the file as it is at that moment into the staging area. Edit the file again afterwards, and the new edit is not staged.

Try it in three steps:

1. Add the line `print("Cart updated")` to `cart.py` and save.
2. Run `git add cart.py`.
3. Add one more line, `print("DEBUG")`, and save. Don't run `git add` this time: it is a debug line you don't want to commit.

```console
$ git status -s
MM cart.py
 M login.py
```

`MM` means: modified and staged (left M), and modified again since (right M). The same file is in both lists:

```console
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   cart.py

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   cart.py
	modified:   login.py
```

Which version goes into the commit? Ask Git:

```console
$ git diff --staged
diff --git a/cart.py b/cart.py
index e5be9e3..44cb329 100644
--- a/cart.py
+++ b/cart.py
@@ -1,2 +1,3 @@
 def add_to_cart(item, qty=1):
     print("Added", qty, "x", item)
+    print("Cart updated")
$ git diff
diff --git a/cart.py b/cart.py
index 44cb329..bf2de26 100644
--- a/cart.py
+++ b/cart.py
@@ -1,3 +1,4 @@
 def add_to_cart(item, qty=1):
     print("Added", qty, "x", item)
     print("Cart updated")
+    print("DEBUG")
...
```

`git diff --staged` shows what the commit will contain: "Cart updated". `git diff` shows what is only on your desk: the DEBUG line (and the login change). Commit:

```console
$ git commit -m "Confirm cart update"
[main ff91609] Confirm cart update
 1 file changed, 1 insertion(+)
$ git status -s
 M cart.py
 M login.py
```

The commit took the staged version, one line. The DEBUG line is still in your file, not committed. If you want the latest version of a file in the commit, run `git add` again after your last edit. That is why the habit is: `git status`, `git diff --staged`, then `git commit`.

#### 3. What the staging area really holds

People often picture the staging area as a list of changes. It is more than that: it holds a full copy of every tracked file, exactly as it will be in the next commit. Most files are simply the same as in the last commit, so `git status` doesn't mention them. You can see the whole list:

```console
$ git ls-files --stage
100644 4f9469235ed070659d41f9aa71f3be2451e899f8 0	app.py
100644 44cb329f5ed9d60ad5c6a475f6444171c03e41d5 0	cart.py
100644 b08fdde6dd3813a2619605f93900cddd2be8c8af 0	login.py
```

Every tracked file is there, not only the ones you changed. The long number is the ID of that file's content inside `.git`. Look at `cart.py`: `44cb329`, the same ID as the right side of `index e5be9e3..44cb329` in `git diff --staged` above. That is the "Cart updated" version, the one you staged. All of this is stored in one file, `.git/index`. That is why the staging area is also called the index.

So a commit is not "the files I added". A commit is a snapshot of the whole staging area at that moment. `git add` changes the staging area, and `git commit` saves it.

#### 4. The different ways to run `git add`

Say you changed `app.py`, deleted `login.py`, and created `wishlist.py` and `pages/offers.py`:

```console
$ git status -s
 M app.py
 D login.py
?? pages/
?? wishlist.py
```

Here is what each form stages (each result below is from a fresh start):

```console
$ git add -u                  # only files Git already tracks: changes and deletions
$ git status -s
M  app.py
D  login.py
?? pages/
?? wishlist.py
```

```console
$ cd pages
$ git add .                   # "." means this folder and below, so only pages/
$ git status -s
 M ../app.py
 D ../login.py
A  offers.py
?? ../wishlist.py
```

```console
$ git add .                   # from the top folder: everything in the project
$ git status -s
M  app.py
D  login.py
A  pages/offers.py
A  wishlist.py
```

| Command | What it stages |
|---|---|
| `git add cart.py` | That one file |
| `git add cart.py login.py` | Those files |
| `git add pages/` | Everything changed inside that folder |
| `git add .` | Everything changed in the current folder and below: new files, changes and deletions |
| `git add -A` | Everything changed in the whole project, from whichever folder you run it in |
| `git add -u` | Only files Git already tracks (changes and deletions). New files are left out |
| `git add -p` | Pieces of a file, one at a time. See [Day 6](../day6-power-tools/notes.md) |

Run from the top folder of the project, `git add .` and `git add -A` do the same thing. Most people use `git add .` there, then check `git status` before committing.

#### Where is my change right now?

| You see it in... | It is... | To look at it | To take it back |
|---|---|---|---|
| "Changes not staged for commit" (right column) | Only in your working directory | `git diff` | `git restore <file>` throws it away |
| "Changes to be committed" (left column) | In the staging area | `git diff --staged` | `git restore --staged <file>` unstages it, the edit stays in your file |
| `git log` | In a commit, in the repository | `git show <id>` | Day 4: [Undo](../day4-advanced-git/revert.md) |
| "Untracked files" | Nowhere in Git yet | open the file | delete it, or `.gitignore` it (section 14) |

### What a commit really is

A commit is a snapshot of your whole project at one moment, plus some labels:

| Part | What it is |
|---|---|
| ID (hash) | A long unique code of letters and numbers, like `df4100d6a82e056621a49bd17756fb67a8a458a4`. Git calculates it from the commit's content. We usually use the first 7 characters: `df4100d`. |
| Snapshot | The state of every tracked file at that moment |
| Author | Name and email from `git config` |
| Date | When the commit was made |
| Message | Your note: what changed and why |
| Parent | The ID of the commit just before it. The first commit has none. |

Think of a UPI payment. Each payment has a transaction ID, an amount, a sender, a time and a note, and you can look up any old payment by its ID. A commit is similar, and the parent link chains all commits together in order.

You can see these parts yourself. Just look at the output; this command is not for daily use. It is from TE Kart after its third commit, which we make in sections 10 and 11:

```console
$ git cat-file -p HEAD
tree 5823dc267264b29215e9c5d1bf732868b5c880d5
parent a7cf73fa52d55a9e9a34cf81879479a9ba4243a7
author Developer A <you@example.com> 1798299964 +0530
committer Developer A <you@example.com> 1798299964 +0530

Show sale banner on home page
```

`tree` points to the snapshot of the files, `parent` to the previous commit, and the last line is the message. The big number is the time, in Git's internal format (seconds).

```mermaid
flowchart RL
    C3["df4100d<br/>Show sale banner"] -->|parent| C2["a7cf73f<br/>Add login page"]
    C2 -->|parent| C1["4616e92<br/>Add home page and cart<br/>(no parent)"]
```

The arrows point backwards on purpose. Each commit knows its parent. A parent does not know its children.

Because the ID is calculated from the content, nobody can quietly change an old commit: its ID would change. That is one reason Git history can be trusted.

### Writing good commit messages

A good message tells your teammates, and you six months later, what changed and why.

| Good | Bad |
|---|---|
| `Add user login validation` | `stuff` |
| `Fix crash when cart is empty` | `fixed` |
| `Show sale banner on home page` | `asdf` |
| `Update README with setup steps` | `changes` |

Rule of thumb: the message should complete the sentence "If applied, this commit will ___." For example: "If applied, this commit will Fix crash when cart is empty."

- Start with a verb: Add, Fix, Update, Remove.
- Keep the first line short, about 50 characters.
- One commit, one logical change. Do not mix a cart bug fix and a new login page in one commit.

Need a longer explanation? Run `git commit` without `-m`. In the editor, write a short first line, leave one blank line, then write the details.

---

## 10. Seeing What Changed: `git diff`

Before you commit, look at exactly what you are about to save. That is `git diff`.

We add a sale banner to the home page:

```console
$ echo 'print("Diwali sale is live")' >> app.py
$ git diff
diff --git a/app.py b/app.py
index 4f94692..1961a03 100644
--- a/app.py
+++ b/app.py
@@ -1 +1,2 @@
 print("Welcome to TE Kart")
+print("Diwali sale is live")
```

How to read it:

- `--- a/app.py` is the old version, `+++ b/app.py` the new one.
- `@@ -1 +1,2 @@` says where the change is: line 1 in the old file, lines 1-2 in the new.
- A line starting with `+` was added. A line starting with `-` was removed. A line starting with a space is unchanged; it is shown for context.

Now stage the file and run `git diff` again:

```console
$ git add app.py
$ git diff
$ git diff --staged
diff --git a/app.py b/app.py
index 4f94692..1961a03 100644
--- a/app.py
+++ b/app.py
@@ -1 +1,2 @@
 print("Welcome to TE Kart")
+print("Diwali sale is live")
```

Plain `git diff` printed nothing. Why? It compares the working directory with the staging area, and after `git add` they are the same. `git diff --staged` compares the staging area with the last commit, so it shows the change.

```mermaid
flowchart LR
    WD["Working directory"] ---|"git diff"| SA["Staging area"]
    SA ---|"git diff --staged"| REPO["Last commit"]
```

| Command | Compares | Answers |
|---|---|---|
| `git diff` | Working directory vs staging area | "What have I changed but not staged?" |
| `git diff --staged` | Staging area vs last commit | "What will go into my next commit?" |

`--cached` is the older name for `--staged`. Both do the same.

A good habit before every commit: `git status`, then `git diff --staged`, then `git commit`.

---

## 11. Viewing History: `git log` and `git show`

Commit the banner so we have three commits:

```console
$ git commit -m "Show sale banner on home page"
[main df4100d] Show sale banner on home page
 1 file changed, 1 insertion(+)
```

### `git log`

```console
$ git log
commit df4100d6a82e056621a49bd17756fb67a8a458a4 (HEAD -> main)
Author: Developer A <you@example.com>
Date:   Sat Dec 26 21:16:04 2026 +0530

    Show sale banner on home page

commit a7cf73fa52d55a9e9a34cf81879479a9ba4243a7
...
```

`(HEAD -> main)` is a label. It tells you that `HEAD` and the branch `main` are on this commit. Section 12 explains it.

Newest commit first. If the list is longer than your screen, Git shows it page by page: Space for the next page, `q` to quit. Beginners often think the terminal froze here. Press `q`.

| Command | What you get |
|---|---|
| `git log --oneline` | One short line per commit |
| `git log -n 2` | Only the last 2 commits (any number works) |
| `git log -p` | Each commit with its full diff (p for patch) |
| `git log --graph` | A drawing of the history on the left |
| `git log --all` | Commits from all branches, not only the current one |
| `git log --oneline --graph --all` | The everyday "show me everything" view |

```console
$ git log --oneline
df4100d (HEAD -> main) Show sale banner on home page
a7cf73f Add login page
4616e92 Add home page and cart
$ git log --oneline -n 2
df4100d (HEAD -> main) Show sale banner on home page
a7cf73f Add login page
$ git log --oneline --graph --all
* df4100d (HEAD -> main) Show sale banner on home page
* a7cf73f Add login page
* 4616e92 Add home page and cart
```

Today the graph is one straight line. With branches on Day 2 it gets interesting.

`git log -p -n 1` shows the newest commit with its diff. Try it: the diff part is the same one you saw with `git diff --staged` before committing.

### `git show`

`git show` displays one commit: its details and its changes. With no ID it shows the latest commit.

```console
$ git show a7cf73f
commit a7cf73fa52d55a9e9a34cf81879479a9ba4243a7
Author: Developer A <you@example.com>
Date:   Sat Dec 26 21:16:04 2026 +0530

    Add login page

diff --git a/login.py b/login.py
new file mode 100644
index 0000000..b08fdde
--- /dev/null
+++ b/login.py
@@ -0,0 +1,2 @@
+def login(user):
+    print("Logged in", user)
```

`--- /dev/null` means "this file did not exist before": it is a new file.

Only want the list of files, not every line? Add `--stat`:

```console
$ git show --stat HEAD
commit df4100d6a82e056621a49bd17756fb67a8a458a4 (HEAD -> main)
Author: Developer A <you@example.com>
Date:   Sat Dec 26 21:16:04 2026 +0530

    Show sale banner on home page

 app.py | 1 +
 1 file changed, 1 insertion(+)
```

`git log` is your bank statement: a list of payments. `git show` is opening one payment to see all its details.

---

## 12. HEAD: "You Are Here"

### Analogy

A shopping mall map has a red dot: "You are here". `HEAD` is that dot for Git. It marks the commit you are on right now.

Normally `HEAD` does not point to a commit directly. It points to your branch name, and the branch points to the latest commit. You can see this in a small file inside `.git`:

```console
$ cat .git/HEAD
ref: refs/heads/main
```

That says "HEAD is on the branch `main`". When you make a new commit, `main` moves forward to it, and HEAD moves along because it is attached to `main`.

```mermaid
flowchart RL
    C3["df4100d<br/>latest"] --> C2["a7cf73f"] --> C1["4616e92<br/>first commit"]
    MAIN["main"] -.points to.-> C3
    HEAD["HEAD"] -.points to.-> MAIN
    style HEAD fill:#1f6feb,color:#fff
    style MAIN fill:#238636,color:#fff
```

### Naming commits relative to HEAD

Typing IDs is slow. You can count backwards from HEAD:

| Reference | Meaning | In our TE Kart repo |
|---|---|---|
| `HEAD` | The current commit | `df4100d` Show sale banner |
| `HEAD~1` | One commit back (the parent) | `a7cf73f` Add login page |
| `HEAD~2` | Two commits back | `4616e92` Add home page and cart |

```console
$ git rev-parse --short HEAD~2
4616e92
```

These work with most commands: `git show HEAD~1`, `git diff HEAD~2 HEAD`, and so on.

---

## 13. Looking at an Old Version (detached HEAD)

Sometimes you want to see how the project looked earlier. "Did the first version have a login page?" You can move HEAD to an old commit and look around.

```console
$ git switch --detach 4616e92
HEAD is now at 4616e92 Add home page and cart
$ git status
HEAD detached at 4616e92
nothing to commit, working tree clean
$ ls
app.py
cart.py
```

`login.py` has gone from the folder, because it did not exist in the first commit. Do not worry: it is safe in the repository. Your working directory now shows the old snapshot.

The older command `git checkout <id>` does the same thing and prints a longer explanation:

```console
$ git checkout 4616e92
Note: switching to '4616e92'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
...
HEAD is now at 4616e92 Add home page and cart
```

### What does "detached" mean?

Normally HEAD is attached to a branch: HEAD -> main -> commit. Now HEAD points straight at a commit, with no branch in between. That is "detached HEAD". It is not an error. It means "you are looking at an old snapshot, not working on a branch".

```mermaid
flowchart RL
    C3["df4100d"] --> C2["a7cf73f"] --> C1["4616e92"]
    MAIN["main"] -.-> C3
    HEAD["HEAD (detached)"] -.-> C1
    style HEAD fill:#d29922,color:#000
    style MAIN fill:#238636,color:#fff
```

### How to get back

```console
$ git switch main
Previous HEAD position was 4616e92 Add home page and cart
Switched to branch 'main'
```

`git switch -` also works. It means "go back to where I was".

### The one trap

If you make a commit while detached, that commit belongs to no branch. When you switch away, Git warns you:

```
Warning: you are leaving 1 commit behind, not connected to
any of your branches:

  62ce042 Experiment in detached HEAD

If you want to keep it by creating a new branch, this may be a good time
to do so with:

 git branch <new-branch-name> 62ce042

Switched to branch 'main'
```

Simple rule: in detached HEAD, look but do not commit. If you want to build on an old commit, create a branch there first with `git switch -c <name>` (Day 2). If you already left a commit behind, `git reflog` can find it ([Day 6](../day6-power-tools/notes.md)).

---

## 14. Keeping Files Out of Git: `.gitignore`

### Why do we need it?

Not every file in your project folder belongs in Git.

| File | Why it must not be committed |
|---|---|
| `.env` | Holds secrets: API keys, database passwords, payment gateway keys |
| `__pycache__/` | Files Python creates by itself when it runs your code. Rebuilt every time. |
| `*.log` | Log files the app writes while running. They grow large and change all the time. |
| `node_modules/` | Packages downloaded for JavaScript projects. Often very large, and anyone can download them again. |

Think of backing up your phone. You back up your contacts and photos, not the cache files apps create on their own. Same idea here: save what people wrote, skip what the computer can generate again, and never save secrets.

### See the problem

In TE Kart, create a secret file and a log file, and run Python once so it creates its cache folder:

```console
$ echo 'API_KEY=test-key-123' > .env
$ echo 'server started' > debug.log
$ python3 -c "import cart"
$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.env
	__pycache__/
	debug.log

nothing added to commit but untracked files present (use "git add" to track)
```

(No Python on your machine? Make the folder by hand: `mkdir __pycache__ && touch __pycache__/cart.pyc`.)

One careless `git add .` now and your API key is in the history.

### The fix: a `.gitignore` file

Create a file named exactly `.gitignore` (starting with a dot, no other extension) in the top folder of the project. Open it in your editor (`nano .gitignore`) and type:

```gitignore
# secrets - never commit these
.env

# Python cache folder
__pycache__/

# log files
*.log
!keep.log
```

Also create `keep.log`. Pretend it is a sample log the team wants to keep in Git:

```console
$ echo 'kept' > keep.log
$ git status
On branch main
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore
	keep.log

nothing added to commit but untracked files present (use "git add" to track)
```

`.env`, `__pycache__/` and `debug.log` have disappeared from the list. Git now ignores them. `keep.log` still shows because of the `!` rule.

### Pattern rules

| Pattern | What it matches | Example |
|---|---|---|
| `# text` | A comment. Git skips the line. | `# secrets` |
| `name` | Any file or folder with this name, in any folder | `.env` |
| `name/` | Only a folder with this name, and everything inside it | `__pycache__/`, `node_modules/` |
| `*.ext` | Every file ending in `.ext`. `*` means "anything". | `*.log` |
| `!pattern` | Exception: do not ignore this, even if an earlier rule matched | `!keep.log` |
| `/name` | Only in the top folder of the project, not in sub-folders | `/build` |

Rules are read from top to bottom, and a later rule wins over an earlier one. That is why `!keep.log` comes after `*.log`.

Not sure why a file is ignored? Ask Git:

```console
$ git check-ignore -v .env debug.log __pycache__/
.gitignore:2:.env	.env
.gitignore:8:*.log	debug.log
.gitignore:5:__pycache__/	__pycache__/
```

Each line says: the file `.gitignore`, the line number, the rule that matched, and the path it matched.

### Commit the `.gitignore` itself

`.gitignore` is a normal file. Commit it so everyone in the team gets the same rules:

```console
$ git add .gitignore keep.log
$ git commit -m "Add .gitignore"
[main e8be1b3] Add .gitignore
 2 files changed, 10 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 keep.log
```

### Ready-made templates

You do not have to write these lists from scratch. When you create a new repository on GitHub, there is an "Add .gitignore" option with templates for Python, Node, Java and many more. GitHub keeps these templates in its public `github/gitignore` repository. Start from a template and add your own lines.

### The trap: `.gitignore` does not affect files Git already tracks

`.gitignore` only stops untracked files from being added. If a file was committed before the rule existed, Git keeps tracking it.

Example. Developer A ran `git add .` before creating `.gitignore`, so the first commit included `.env`:

```
[main (root-commit) 3fd666e] First version
 2 files changed, 2 insertions(+)
 create mode 100644 .env
 create mode 100644 app.py
```

Later they add `.env` to a new `.gitignore` and change the key inside `.env`. Git still reports it:

```console
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   .env

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore

no changes added to commit (use "git add" and/or "git commit -a")
```

The fix: tell Git to stop tracking the file, but leave it on disk.

```console
$ git rm --cached .env
rm '.env'
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	deleted:    .env

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.gitignore

$ ls -a
.
..
.env
.git
.gitignore
app.py
```

`--cached` is the important part. It removes the file from Git's tracking only. Git says "deleted", but `.env` is still in the folder. Without `--cached`, `git rm` would delete the file from your disk too.

Commit both changes together:

```console
$ git add .gitignore
$ git commit -m "Stop tracking .env"
[main 4d1ff89] Stop tracking .env
 2 files changed, 1 insertion(+), 1 deletion(-)
 delete mode 100644 .env
 create mode 100644 .gitignore
```

Now look at the history of that file:

```console
$ git log --oneline -- .env
4d1ff89 (HEAD -> main) Stop tracking .env
3fd666e First version
```

The old key is still inside commit `3fd666e`. Anyone with a copy of the repo can run `git show 3fd666e` and read it.

> [!WARNING]
> If a secret was ever committed and pushed to GitHub, treat it as leaked. A new commit does not remove it from history, and others may already have a copy. Change the key, password or token at the service that issued it (this is called rotating the key). Then clean up the repo.

Best habit: make `.gitignore` the very first file in every new project, before your first `git add .`.

---

## 15. Undoing Changes Before You Commit

Everything in this section is about changes you have not committed yet.

### Throw away an edit: `git restore <file>`

You broke `cart.py` with a typo and want the last committed version back.

```console
$ git status -s
 M cart.py
$ git restore cart.py
$ git status -s
$ cat cart.py
def add_to_cart(item):
    print("Added", item)
```

The second `git status -s` prints nothing: the file is back to the last commit.

> [!WARNING]
> `git restore <file>` throws away your uncommitted edits to that file. They were never committed, so Git cannot bring them back. Check with `git diff` first.

### Unstage but keep the edit: `git restore --staged <file>`

You staged `cart.py` but decided it should not go into this commit.

```console
$ git add cart.py
$ git status
On branch main
Changes to be committed:
  (use "git restore --staged <file>..." to unstage)
	modified:   cart.py

$ git restore --staged cart.py
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   cart.py

no changes added to commit (use "git add" and/or "git commit -a")
```

The change moved from the box back to the desk. Your edit is still in the file.

| You want to | Command | Your edits |
|---|---|---|
| Throw away edits in a file | `git restore <file>` | Lost |
| Take a file out of the staging area | `git restore --staged <file>` | Kept in the file |
| Unstage a new file before its first commit | `git rm --cached <file>` (Git suggests this in section 9) | Kept in the file |

Older tutorials use `git checkout -- <file>` and `git reset HEAD <file>` for these jobs. They still work. `git restore` is the newer, clearer command.

---

## 16. Undoing Commits (a short map)

Undoing a commit you already made is a bigger topic. Here is the map; the details come later.

| Situation | Command | Where it is taught |
|---|---|---|
| A bad commit is already shared with the team | `git revert <id>`: makes a new commit that reverses it. History stays honest. | [Day 4: revert](../day4-advanced-git/revert.md) |
| Your last commit is not shared yet and you want to redo it, keeping the changes | `git reset --soft HEAD~1` | [Day 4: revert vs reset](../day4-advanced-git/revert.md) |
| Throw away commits and changes completely | `git reset --hard <id>` (dangerous) | [Day 4: revert vs reset](../day4-advanced-git/revert.md) |
| You lost a commit after a reset or a detached HEAD | `git reflog` | [Day 6](../day6-power-tools/notes.md) |

> [!WARNING]
> `git reset --hard` deletes uncommitted changes for good. Do not use it until you have studied Day 4.

---

## Common Beginner Mistakes

1. Running `git commit` without `git add`. Nothing gets saved. Run `git status` and look for "Changes to be committed".
2. Running `git init` in the wrong folder, like your home folder. Git then sees every file there. Fix: delete that `.git` folder and run `git init` inside the project folder.
3. Committing secrets or junk with `git add .`. Create `.gitignore` first. If a secret was pushed, change the key.
4. Adding a file to `.gitignore` after it was committed and expecting Git to forget it. Use `git rm --cached <file>` and commit.
5. Getting stuck in Vim after `git commit`. Press `Esc`, type `:q!`, press Enter. Then set a friendlier `core.editor`, or use `-m`.
6. Thinking the terminal froze during `git log`. Press `q`.
7. Vague messages like "update" or "changes". Say what and why.
8. Committing in detached HEAD and then switching away. Switch back to a branch before you start work.
9. Editing files inside `.git`. Never.

---

## Quick Self-Check

1. In one sentence, what is version control? Give an everyday example.
2. What is the difference between Git and GitHub?
3. Name the three areas of Git and the command that moves a change into each.
4. What are the four file states? Which one does `git status` never list?
5. You ran `git add app.py`. Now `git diff` prints nothing. Why? Which command shows the staged change?
6. Name five things a commit stores.
7. What does `HEAD~2` mean?
8. You see "HEAD detached at 4616e92". What happened, and how do you get back?
9. You added `.env` to `.gitignore`, but `git status` still shows `.env` as modified. Why, and what is the fix?
10. Your API key was pushed to GitHub yesterday. Today you removed it in a new commit. Are you safe? What must you do?
11. `git status -s` shows `MM cart.py`. What does each M mean, and which version of `cart.py` goes into the next commit?
12. You changed `cart.py` and `login.py`, but only the cart change is finished. How do you commit only the cart change?

<details>
<summary>Answers</summary>

1. A system that records every version of your files so you can see changes and go back. Example: Google Docs version history.
2. Git is software on your computer that tracks versions. GitHub is a website that stores Git projects online and adds teamwork features.
3. Working directory (you edit files), staging area (`git add`), repository (`git commit`).
4. Untracked, unmodified, modified, staged. Unmodified files are never listed: there is nothing to report about them.
5. Plain `git diff` compares the working directory with the staging area, and they are now the same. Use `git diff --staged`.
6. Any five of: ID (hash), snapshot of the files, author, date, message, parent.
7. The commit two steps before the current one.
8. HEAD points directly at an old commit, not at a branch. Run `git switch main` (or `git switch -`).
9. `.gitignore` does not apply to files that are already tracked. Run `git rm --cached .env`, then commit.
10. No. The key is still in history and may already be copied. Change (rotate) the key at the service that issued it.
11. Left M: a change is staged. Right M: the file was changed again after `git add`. The staged version goes in; run `git add cart.py` again if you want the latest edit too. `git diff --staged` shows exactly what will be committed.
12. `git add cart.py`, then `git commit -m "..."`. `login.py` stays modified in your working directory, not committed.

</details>

---

## Hands-On Lab: Start TE Kart

Do this in a practice folder, not inside the course repo.

```bash
# 1. One-time setup (skip if done)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"

# 2. Create the project
mkdir te-kart && cd te-kart
git init
git status

# 3. .gitignore first
printf '.env\n__pycache__/\n*.log\n' > .gitignore
git add .gitignore
git commit -m "Add .gitignore"

# 4. First real files
echo 'print("Welcome to TE Kart")' > app.py
printf 'def add_to_cart(item):\n    print("Added", item)\n' > cart.py
git status                    # both untracked
git add app.py
git status                    # app.py staged, cart.py untracked
git add cart.py
git commit -m "Add home page and cart"

# 5. A secret that must not be saved
echo 'API_KEY=test-key-123' > .env
git status                    # .env does not appear. Why?

# 6. Change a file and look at the diff
echo 'print("Diwali sale is live")' >> app.py
git diff
git add app.py
git diff                      # empty. Why?
git diff --staged
git commit                    # editor opens: write a message, save, close

# 7. History
git log --oneline
git show HEAD
git log -p -n 1

# 8. Undo before commit
echo 'oops' >> cart.py
git diff
git restore cart.py
git status                    # clean again

# 9. Visit the first commit and come back
git log --oneline             # copy the ID of "Add home page and cart"
git switch --detach <that-id>
cat app.py                    # where did the sale banner line go? why?
git switch main
```

Check yourself: at the end, `git log --oneline` shows three commits and `git status` says "nothing to commit, working tree clean".

Stretch task: commit a file by mistake, then add it to `.gitignore` and use `git rm --cached` to stop tracking it. Run `git log --oneline -- <file>` and see that the history still has it.

---

## End of Day 1 Summary

| Idea | Remember |
|---|---|
| Version control | A history of every snapshot of your project |
| Git vs GitHub | Git is the tool on your machine. GitHub hosts copies online. |
| Setup | `user.name`, `user.email`, `init.defaultBranch main`, `core.editor` |
| Three areas | Working directory -> `git add` -> staging area -> `git commit` -> repository |
| Four states | Untracked, unmodified, modified, staged |
| Commit | Snapshot + ID + author + date + message + parent |
| See changes | `git diff` (not staged), `git diff --staged` (staged) |
| See history | `git log --oneline --graph --all`, `git show <id>` |
| HEAD | "You are here". Usually points to a branch. |
| Detached HEAD | Looking at an old commit. `git switch main` to return. |
| `.gitignore` | Keep secrets and junk out. Already tracked? `git rm --cached`. |
| Undo before commit | `git restore <file>`, `git restore --staged <file>` |

Next up: [Day 2: Branching and Merging](../day2-branching-merging/notes.md)
