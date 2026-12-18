---
day: 1
core: C16
title: Git Fundamentals & GitHub
module: Git & GitHub
summary: Turn your TE Kart scripts into a history you can trust. Learn the working tree, staging area, commits, branches and remotes, then push your own repository to GitHub over SSH and prove your copy matches GitHub's.
minutes: 45
free_questions: 3
---

# Notes

Today we understand Git and GitHub: what they are, why every software team uses them, how to set them up on your laptop, and the concepts you will use every single day from now on.

## Why do we need Git?

Imagine you are a developer at TE Kart, our online store. You wrote the code for a new feature, and by mistake you wrote something wrong. Now you want to go back to the version that was working yesterday.

If it is 2 lines, you can fix it yourself. What if the feature is 1,000 lines spread over ten files? Do you remember what every one of those lines looked like yesterday? Nobody does.

So you need a system that saves every version of your code, shows you exactly what changed between two versions, and lets you go back to any of them. That is called a **version control system**.

This is where Git comes into the picture. **Git** is a version control program. It runs on your own computer and works without the internet. It was created in 2005 to manage the source code of the Linux kernel, and today it is the version control system almost every company uses.

## Why do we need GitHub?

Git has solved the versioning problem. Now think about the next problem.

You are not building TE Kart alone. No application is built by a single person; there are multiple developers, plus testers and DevOps engineers. So how will you share your code with a teammate? Send it to them on Teams as a zip file? Then they change it and send it back, while you were changing the same file. Whose copy is the correct one? How do you collaborate like that?

One more question. Right now your code is stored only on your laptop. What if the laptop is lost or damaged in an accident? Is the entire code lost?

To avoid these problems we have **GitHub**. GitHub is a platform that stores your Git repositories on its servers and brings collaboration: the whole team works on the same code, sees each other's changes, reviews them before they go in, and controls who is allowed to change what. Even if your laptop is gone, the code is safe on GitHub. GitLab and Bitbucket do the same job; in this course we use GitHub.

## Git and GitHub, side by side

| | Git | GitHub |
|---|---|---|
| What it is | A program | A website and service |
| Where it runs | Your computer or a server | GitHub's servers |
| Needs the internet? | No | Yes |
| Main job | Record versions (history) | Store the history online and work as a team |

One more thing about Git: it is **distributed**. Every copy of a repository holds the complete history, not just the latest files. If GitHub were down for an hour, you could still save versions, read the history and compare changes on your laptop. You need GitHub only to share.

Why does a DevOps engineer care, if they are not writing the application? Because the things a DevOps engineer runs in production are also text files: shell scripts, systemd units, nginx configs, and later Terraform, Dockerfiles and Kubernetes YAML. In the Linux module you wrote two of them for TE Kart: a health check that runs every few minutes and a nightly database backup. Right now they live on one machine. If someone edits them at 2 a.m. and the backup stops working, nobody can say what changed, who changed it, or what the working version looked like.

From today that ends. Every script and every config file you write goes into Git, and from Git to GitHub.

## The plan for the next three days

| Day | What we cover |
|---|---|
| Day 1 (today) | Install and configure Git, connect your laptop to GitHub, then the fundamentals: the three areas, commits, history, diff, a first look at branches, `.gitignore`, and remotes (clone, fetch, pull, push) |
| Day 2 | Branches in practice, pull requests and code review, merge vs rebase, resolving conflicts, branch protection |
| Day 3 | Undoing mistakes (`restore`, `revert`, `reset`, `reflog`), `stash` and `cherry-pick`, team workflows, tags and releases |

By the end of today you will be able to:

- Explain what Git does and how it is different from GitHub.
- Install and configure Git, and connect it to GitHub with an SSH key.
- Describe the three places a change lives: the working tree, the staging area and the repository.
- Make commits, read the history and see exactly what changed.
- Say what a branch is, and create and switch branches (the full story is on Day 2).
- Clone, fetch, pull and push.
- Keep secrets and large files out of Git with `.gitignore`, and check what you are about to commit before you commit it.
- Prove that your local history and GitHub's history are the same.

## 1. Install and set up Git

Work in your **WSL Ubuntu terminal** (or your course Linux VM) for this whole day. Your C08 scripts are there, and this is where TE Kart runs.

> [!WARNING] Git for Windows and Git inside WSL are two separate installations. They have separate settings and separate SSH keys. Pick WSL and stay there, or you will configure one and use the other.

Check that Git is installed:

```bash
git --version
```

```text
git version 2.43.0
```

Any 2.x version from the last few years is fine. Ubuntu 24.04 ships 2.43.0. If you see `command not found`, install it with `sudo apt update && sudo apt install -y git`.

Tell Git who you are. Every commit is stamped with this name and email, so use the email of your GitHub account (or the private `noreply` address GitHub gives you under **Settings, Emails**).

```bash
git config --global user.name "Asha Rao"
git config --global user.email "asha@example.com"
git config --global init.defaultBranch main
```

- `git config` reads and writes Git settings.
- `--global` means "for every repository of this Linux user". The settings are saved in `~/.gitconfig`.
- `init.defaultBranch main` sets the name of the first branch in every new repository. More on that below.

These commands print nothing when they succeed. Check them:

```bash
git config --global --list
```

```text
user.name=Asha Rao
user.email=asha@example.com
init.defaultbranch=main
```

Why the third setting? Without it, Git on Ubuntu names the first branch `master` and prints a long hint every time you create a repository. It starts like this:

```text
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint:
hint: 	git config --global init.defaultBranch <name>
```

GitHub names the first branch of a new repository `main`. The official Git documentation says Git's own default is currently `master` and will change to `main` in Git 3.0. Setting `main` now means your local repositories and GitHub agree.

> [!NOTE] If Git ever opens a text editor on you (for example after `git commit` without `-m`), it is asking for a commit message. On Ubuntu this is often nano: type the message, press Ctrl+O, Enter, then Ctrl+X. To choose the editor yourself: `git config --global core.editor nano`.

## 2. Connect your laptop to GitHub: SSH keys

GitHub must know who you are before it lets you push, or clone a private repository. GitHub does **not** accept your account password for Git commands. You have two options:

- **SSH key** (used in this course): a key pair on your machine; GitHub holds the public half.
- **HTTPS with a token**: you type a personal access token where Git asks for a password, or a helper such as Git Credential Manager handles the login for you.

> [!NOTE] No GitHub account yet? Create a free one at github.com with an email you will keep after the course, then turn on two-factor authentication under **Settings, Password and authentication**. GitHub requires it for accounts that push code.

### What an SSH key pair is

You met SSH keys in C04 when you logged in to a server. The idea is the same.

- The **private key** (`~/.ssh/id_ed25519`) stays on your machine. Never share it, never copy it into a repository, never paste it into a chat.
- The **public key** (`~/.ssh/id_ed25519.pub`) is safe to share. You give it to GitHub.
- When you connect, GitHub sends a challenge that only the matching private key can answer. Your private key never leaves your machine.
- A **fingerprint** is a short summary of a key, used to compare keys by eye.

```mermaid
sequenceDiagram
    participant L as Your machine (private key)
    participant G as GitHub (your public key)
    L->>G: Connect as user git, offer my public key
    G->>L: Is that key on an account? Prove you hold it: sign this challenge
    L->>G: Signature made with the private key
    G->>G: Check the signature with the public key
    G-->>L: Accepted: you are YOUR-USERNAME
```

### Step 1: check for an existing key

```bash
ls -al ~/.ssh
```

If you see `id_ed25519` and `id_ed25519.pub`, you already have a key (perhaps the one you made in C04). You can reuse it and skip to step 3.

> [!WARNING] If `ssh-keygen` asks `Overwrite (y/n)?`, answer **n**. Overwriting replaces your old key, and every server that trusted the old key will stop letting you in.

### Step 2: create a key

GitHub recommends the **Ed25519** key type:

```bash
ssh-keygen -t ed25519 -C "asha@example.com"
```

- `-t ed25519` chooses the key type.
- `-C` adds a comment (a label) to the key so you can recognise it later. The email is only a label.

It asks three questions:

```text
Generating public/private ed25519 key pair.
Enter file in which to save the key (/home/asha/.ssh/id_ed25519):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Your identification has been saved in /home/asha/.ssh/id_ed25519
Your public key has been saved in /home/asha/.ssh/id_ed25519.pub
The key fingerprint is:
SHA256:kGTy3hFQHgSdUC+zJcAhNCNKD8k3q/2jKPOYjlUfKZY asha@example.com
```

A small square picture called the randomart image follows; you can ignore it. Press Enter to accept the default file. A **passphrase** encrypts the private key file, so a stolen copy is useless without it. GitHub recommends one. If you set one, load the key into the **ssh-agent** (a background program that remembers the unlocked key for your session) so you type the passphrase once, not on every push:

```bash
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

```text
Agent pid 434
Identity added: /home/asha/.ssh/id_ed25519 (asha@example.com)
```

### Step 3: add the public key to GitHub

Print the **public** key (the `.pub` file):

```bash
cat ~/.ssh/id_ed25519.pub
```

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIJqK/ukaCvHqyHe2CwE5hkjXlxp2R07l42f29/6OxRRH asha@example.com
```

Copy that one line. On GitHub: click your profile picture, then **Settings**, then **SSH and GPG keys**, then **New SSH key**. Give it a title that names the machine (for example "WSL laptop"), keep the key type **Authentication Key**, paste the line into **Key**, and click **Add SSH key**.

### Step 4: test the connection

```bash
ssh -T git@github.com
```

The first time, SSH does not know GitHub's server yet and asks you to confirm it:

```text
The authenticity of host 'github.com (IP ADDRESS)' can't be established.
ED25519 key fingerprint is SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU.
This key is not known by any other names.
Are you sure you want to continue connecting (yes/no/[fingerprint])?
```

This protects you from connecting to a fake server. Compare the fingerprint with the one GitHub publishes on its "GitHub's SSH key fingerprints" documentation page. The Ed25519 one is `SHA256:+DiY3wvvV6TuJJhbpZisF/zLDA0zPMSvHdkr4UvCOqU`. Type `yes` only if they match. SSH saves it in `~/.ssh/known_hosts` and does not ask again.

Success looks like this:

```text
Hi YOUR-USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

The second half is normal: GitHub lets you run Git over SSH, not log in to a shell. Because no shell was opened, `ssh -T` exits with status 1 even when it worked, so judge it by the message, not the exit code.

If the key is not on your account, you get:

```text
git@github.com: Permission denied (publickey).
```

### SSH and HTTPS addresses

Every GitHub repository has two addresses. Use the SSH one:

| Type | Address | Logs in with |
|---|---|---|
| SSH | `git@github.com:YOUR-USERNAME/tekart-ops.git` | Your SSH key |
| HTTPS | `https://github.com/YOUR-USERNAME/tekart-ops.git` | A token or a credential helper |

If you already cloned with HTTPS and Git keeps asking for a username and password, switch the remote to SSH (remotes are explained in section 9):

```bash
git remote set-url origin git@github.com:YOUR-USERNAME/tekart-ops.git
```

> [!NOTE] HTTPS is a valid alternative, for example on a network that blocks SSH (port 22). GitHub recommends **fine-grained** personal access tokens with an expiry date, created under **Settings, Developer settings, Personal access tokens**, with the **Contents** permission set to read and write to push. Treat a token exactly like a password.

## 3. The three areas: working tree, staging area, repository

This is the most important idea of the day. Every change you make travels through three areas, and most Git confusion comes from not knowing which area a change is in.

### Start with an analogy: the TE Kart packing desk

Picture the packing area of TE Kart's warehouse.

- **Your workbench.** You lay items out here, swap them, change your mind. Nothing on the bench is recorded yet.
- **The open box.** When you are happy with some items, you put exactly those items into a box. Other items can stay on the bench for later.
- **Sealing the box.** You tape the box shut and stick a label on it: what is inside, who packed it, and when. The box gets a unique tracking number. It goes on a shelf in order, after the box before it. Sealed boxes are never opened and changed.
- **The central warehouse.** Every packing desk sends its sealed boxes to one central warehouse, so every other desk can get copies.

Git works the same way:

| Warehouse | Git | What it really is |
|---|---|---|
| Workbench | **Working tree** | The files in your project folder, as you see and edit them |
| Open box | **Staging area** | The list of changes you have chosen for your next commit |
| Sealed, labelled box | **Commit** | A saved snapshot of the project, with author, date and message |
| Tracking number | **Commit hash** | The unique ID of a commit, such as `7e29751` |
| Shelf of boxes | **Repository** | All the commits, stored in the hidden `.git` folder |
| Central warehouse | **Remote** (GitHub) | Another copy of the repository, on a server everyone can reach |

Where the analogy breaks: a commit is not only "the items that changed". Each commit records the whole project as it was at that moment. Git does this cheaply because it stores an unchanged file only once and reuses it.

> [!TIP] Open the [Git three trees simulator](https://siva9800.github.io/devops-animations/git/git-three-trees.html) in another tab. You can click through add and commit while you read.

Now the same three areas in Git's own words:

- **Working tree:** the normal files in your project folder. You edit them with any editor. Git notices changes here but does not save them.
- **Staging area** (also called the **index**): a holding area for the exact changes you want in your next commit. `git add` puts changes here.
- **Repository:** the `.git` folder inside your project. It holds every commit, every branch and the settings of this repository. `git commit` takes what is in the staging area and saves it here as a new commit.

Then there is a fourth place, on another computer:

- **Remote repository:** a copy of the repository somewhere else, usually GitHub. `git push` sends your commits there. `git fetch` and `git pull` bring other people's commits back.

```mermaid
flowchart LR
    subgraph PC["Your computer"]
        WT["Working tree<br/>the files you edit"]
        ST["Staging area<br/>changes chosen for the next commit"]
        LR["Local repository (.git)<br/>commits, branches, origin/main"]
    end
    subgraph GH["GitHub"]
        RR["Remote repository<br/>called origin"]
    end
    WT -- "git add" --> ST
    ST -- "git commit" --> LR
    LR -- "git push" --> RR
    RR -- "git fetch" --> LR
    RR -- "git pull = fetch, then update your branch and files" --> WT
    RR -. "git clone (first time only)" .-> LR
```

Read the arrows as the only roads a change can take. A change in the working tree cannot reach GitHub without first being added, then committed, then pushed. If GitHub does not show your change, ask: which road did it not take?

Why have a staging area at all? Because real work is messy. You may fix a bug in the health check and, at the same time, add a debug line you do not want to keep. Staging lets you put only the fix in the commit and leave the debug line on the bench.

## 4. Your first repository: init, status, add, commit, log

You will build `tekart-ops`, a home for TE Kart's operations scripts. Follow along in a practice folder, `~/practice/tekart-ops`. In the lab you build the real `~/tekart-ops` the same way and push it to GitHub.

### Create the repository

```bash
mkdir -p ~/practice/tekart-ops
cd ~/practice/tekart-ops
git init
```

```text
Initialized empty Git repository in /home/asha/practice/tekart-ops/.git/
```

`git init` turns the current folder into a Git repository by creating the hidden `.git` folder. That folder **is** the repository. Never edit it by hand, and never delete it unless you want to throw away all history.

### Ask Git what is going on

`git status` is the command you will run most. It tells you which branch you are on and what is in each area.

```bash
git status
```

```text
On branch main

No commits yet

nothing to commit (create/copy files and use "git add" to track)
```

Now bring in your health-check script from C08. In these notes it looks like this (yours may be longer, which is fine):

```bash
#!/bin/bash
set -euo pipefail

url="${TEKART_URL:-http://localhost/ready}"

if curl -fsS --max-time 5 "$url" > /dev/null; then
  echo "$(date -Is) OK $url"
else
  echo "$(date -Is) FAIL $url" >&2
  exit 1
fi
```

It asks TE Kart's `/ready` endpoint for an answer within 5 seconds. `curl -f` treats an HTTP error status as a failure, so the script prints `FAIL` and exits with 1 when the store is not ready, which is what lets the timer and your monitoring notice.

If you installed it as `/usr/local/bin/healthcheck.sh`, copy it into a `scripts` folder:

```bash
mkdir scripts
cp /usr/local/bin/healthcheck.sh scripts/
git status
```

```text
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	scripts/

nothing added to commit but untracked files present (use "git add" to track)
```

**Untracked** means "this file is in the working tree, but Git has never saved it". Git shows the folder `scripts/` because everything inside it is new.

> [!TIP] Read the lines in brackets. `git status` almost always tells you the next command to run.

### Stage the file

```bash
git add scripts/healthcheck.sh
git status
```

```text
On branch main

No commits yet

Changes to be committed:
  (use "git rm --cached <file>..." to unstage)
	new file:   scripts/healthcheck.sh
```

"Changes to be committed" is the staging area. The file is in the open box, not sealed yet.

### Commit

```bash
git commit -m "Add TE Kart health-check script"
```

```text
[main (root-commit) 7e29751] Add TE Kart health-check script
 1 file changed, 11 insertions(+)
 create mode 100755 scripts/healthcheck.sh
```

Line by line:

- `main` is the branch the commit was added to.
- `root-commit` means this is the first commit, with no parent.
- `7e29751` is the start of the commit's hash. Yours will be different.
- `create mode 100755` means Git saved the file as **executable**. Git records the execute bit, so when the script is cloned onto a server it can still run.

`-m` gives the commit message on the command line. A good message says what the commit does, so that a list of messages reads like a change log. A useful test: the message should complete the sentence "If applied, this commit will...". "Add TE Kart health-check script" passes. "update" and "fix stuff" do not.

### Read the history

```bash
git log
```

```text
commit 7e2975162257ee7b705f77182944e0910e8ef995
Author: Asha Rao <asha@example.com>
Date:   Tue Dec 8 06:42:27 2026 +0000

    Add TE Kart health-check script
```

The full hash is 40 characters. Git calculates it from the commit's contents (the files, the author, the date, the message and the parent commit), so a commit can never be changed without getting a new ID. That is why you can trust history.

The short form shows one commit per line:

```bash
git log --oneline
```

```text
7e29751 Add TE Kart health-check script
```

## 5. See exactly what changed: diff

Say the health check gives up too quickly when the server is busy. You change `--max-time 5` to `--max-time 10` in the script.

```bash
git status
```

```text
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   scripts/healthcheck.sh

no changes added to commit (use "git add" and/or "git commit -a")
```

**Modified** means Git already tracks this file, and the working tree copy is different from the last commit. To see the difference:

```bash
git diff
```

```text
diff --git a/scripts/healthcheck.sh b/scripts/healthcheck.sh
index 68431dc..1df3dbb 100755
--- a/scripts/healthcheck.sh
+++ b/scripts/healthcheck.sh
@@ -3,7 +3,7 @@ set -euo pipefail
 
 url="${TEKART_URL:-http://localhost/ready}"
 
-if curl -fsS --max-time 5 "$url" > /dev/null; then
+if curl -fsS --max-time 10 "$url" > /dev/null; then
   echo "$(date -Is) OK $url"
 else
   echo "$(date -Is) FAIL $url" >&2
```

Lines starting with `-` were removed, lines starting with `+` were added, and the other lines are context around the change. `@@ -3,7 +3,7 @@` means "7 lines starting at line 3, before and after".

Now stage it and run `git diff` again:

```bash
git add scripts/healthcheck.sh
git diff
```

`git diff` now prints **nothing**. This surprises everyone once. Plain `git diff` compares the working tree with the staging area, and they are now the same. To see what is staged, that is, what the next commit will contain:

```bash
git diff --staged
```

It prints the same diff as before. Remember the pair:

| Command | Compares | Answers |
|---|---|---|
| `git diff` | working tree vs staging area | "What have I changed but not staged?" |
| `git diff --staged` | staging area vs last commit | "What will my next commit contain?" |

Commit it:

```bash
git commit -m "Give the health check 10 seconds before it fails"
git log --oneline
```

```text
0656095 Give the health check 10 seconds before it fails
7e29751 Add TE Kart health-check script
```

The newest commit is at the top.

## 6. Commits, history and HEAD

Each commit points back to the commit before it, its **parent**. That chain of commits is the **history**.

A **branch** is a name that points at one commit: the latest commit of that line of work. `main` is just a branch.

**HEAD** is Git's "you are here" marker. It normally points at the branch you are on.

```mermaid
flowchart RL
    C2["0656095<br/>Give the health check 10 seconds"] --> C1["7e29751<br/>Add TE Kart health-check script"]
    MAIN(["main"]) -.-> C2
    HEAD(["HEAD"]) -.-> MAIN
```

The arrows point backwards, from each commit to its parent, because that is how Git stores them: a commit knows its parent, never its children. When you commit, Git creates the new commit with the current commit as its parent, then moves the branch you are on (here `main`) forward to the new commit.

## 7. Branches: the basics

A branch lets you try something without disturbing `main`. Because a branch is only a name pointing at a commit, creating one is instant and costs almost nothing.

```bash
git branch
```

```text
* main
```

`git branch` lists your branches. The `*` marks the one you are on.

Create a branch and switch to it in one step:

```bash
git switch -c try-retries
```

```text
Switched to a new branch 'try-retries'
```

`-c` means "create". Check:

```bash
git branch
```

```text
  main
* try-retries
```

New commits you make now move `try-retries` forward and leave `main` where it was. Switch back and delete the experiment:

```bash
git switch main
git branch -d try-retries
```

```text
Switched to branch 'main'
Deleted branch try-retries (was 0656095).
```

> [!NOTE] Older tutorials use `git checkout -b name` and `git checkout name`. They still work. `git checkout` does several unrelated jobs, so Git added `git switch` (only for branches) and `git restore` (only for files). These notes use the newer commands.

That is all you need about branches today. Day C17 covers feature branches, pull requests, merging and conflicts.

## 8. The wrong way: "git add ." without looking

Now the backup script. Here is what many beginners do, and what really happens.

Asha copies her backup script into `scripts/`. Her script has the database password written inside it. Her folder also has a `.env` file with the database URL, password included, and a `logs/` folder where the health check writes its log, which has grown to 29 MB. She types the "add everything" command:

```bash
git add .
git status --short
```

```text
A  .env
A  logs/healthcheck.log
A  scripts/backup.sh
```

`.` means "this folder and everything in it". `--short` prints one line per file. `A` in the first column means "staged as a new file".

Three problems are now one `git commit` and one `git push` away from GitHub:

1. **A password in `scripts/backup.sh`.** Once pushed, assume the password is stolen. Deleting it in a later commit does not help, because the old commit still contains it, and so does every clone anyone has made.
2. **Another password in `.env`.** Same problem.
3. **A 29 MB log file.** Logs change every few minutes. Committing them makes every clone bigger forever, and the log says nothing useful about how the scripts work. GitHub warns about files over 50 MiB and **rejects** files over 100 MiB.

### Diagnose before you commit

How big is what you are about to commit?

```bash
git diff --staged --stat
```

```text
 .env                 |      1 +
 logs/healthcheck.log | 300000 ++++++++++++++++++++++++++++++++++++++++++++++++
 scripts/backup.sh    |      4 +
 3 files changed, 300005 insertions(+)
```

Over 300,000 new lines, when the change you meant to make was one 4-line script. That number alone should stop you.

Is there a password in what is staged?

```bash
git grep --cached -n -i password
```

```text
scripts/backup.sh:3:export PGPASSWORD='Sup3rSecret!'
```

`git grep` searches files Git knows about. `--cached` searches the staging area, so you see exactly what would be committed. `-n` prints line numbers and `-i` ignores upper and lower case. (It did not find `.env`, because the word "password" does not appear in it. A search is a helper, not a proof: you still read your diff.)

### Fix it before it is committed

Take the three files back out of the staging area. Nothing is deleted from disk:

```bash
git restore --staged .env logs/healthcheck.log scripts/backup.sh
git status --short
```

```text
?? .env
?? logs/
?? scripts/backup.sh
```

`??` means untracked. You are back to a safe state. (Undoing changes is a whole topic of its own in C18. Today you only need this one command, and `git status` prints it for you.)

Then fix the cause, not the symptom:

- Remove the password from `backup.sh`. PostgreSQL clients such as `pg_dump` can read the password from a `~/.pgpass` file (mode `600`) in the home directory of the user that runs the script. The password stays on the server and never enters Git.
- Tell Git to ignore `.env` and logs forever, with a `.gitignore` file.

### .gitignore

`.gitignore` is a plain text file in the top folder of the repository. Each line is a pattern for files Git should treat as if they did not exist. You commit `.gitignore` itself, so every clone gets the same rules.

```gitignore
.env
*.pem
*.key

logs/
*.log
*.sql.gz

.vscode/
.DS_Store
```

The file has three groups, separated by blank lines:

1. **Secrets:** `.env` files and private key files (`.pem`, `.key`).
2. **Output the scripts produce:** logs and database backups. They are results, not source.
3. **Editor and operating system clutter:** settings folders and hidden files your tools create.

How the patterns work:

- `.env` matches a file called `.env` in any folder.
- `*.log` matches any file ending in `.log`. `*` means "any characters except `/`".
- `logs/` (with the slash) matches a folder called `logs` and everything inside it.
- Blank lines are ignored, and a line that starts with `#` is a comment, so you can label the groups in your own file.

Check the result:

```bash
git status --short
```

```text
?? .gitignore
?? scripts/backup.sh
```

`.env` and `logs/` have disappeared from the list. To see **which rule** ignores a file:

```bash
git check-ignore -v .env logs/healthcheck.log
```

```text
.gitignore:1:.env	.env
.gitignore:5:logs/	logs/healthcheck.log
```

Each line says: which ignore file, the line number in it, the matching pattern, and then the path it matched. If a path is not ignored, `git check-ignore` prints nothing and exits with status 1. It also prints nothing for a file Git already tracks, because ignore rules never apply to tracked files (see the warning below).

One more check before you stage: `--dry-run` shows what `git add` **would** do, without doing it.

```bash
git add --dry-run .
```

```text
add '.gitignore'
add 'scripts/backup.sh'
```

Exactly the two files you want. Now stage them by name, search again, and commit:

```bash
git add .gitignore scripts/backup.sh
git grep --cached -n -i password
```

```text
scripts/backup.sh:3:# The password comes from ~/.pgpass (mode 600), never from this file.
```

The search still finds a line, and that is fine: it is a comment that explains where the password lives, not a password. This is why you read the results instead of only counting them.

```bash
git commit -m "Add nightly backup script and .gitignore"
git log --oneline
```

```text
1c58fac Add nightly backup script and .gitignore
0656095 Give the health check 10 seconds before it fails
7e29751 Add TE Kart health-check script
```

> [!WARNING] `.gitignore` only affects files Git is **not already tracking**. If a file was committed before you added its rule, Git keeps tracking it. Stop tracking it (the file stays on disk) with `git rm --cached <file>`, then commit. If that file held a secret, the secret is still in the old commits: change the password.

> [!NOTE] When you push to a **public** repository, GitHub's push protection blocks many well-known secret formats (for example cloud access keys) by default. For private repositories it is off unless the owner enables GitHub's separate Secret Protection product, and it cannot recognise a password you made up. Your own checks come first.

The habit to take away: **look before you commit.** `git status`, `git diff --staged --stat`, and a search for secrets. It takes ten seconds.

## 9. Remotes: origin, push, clone, fetch and pull

A **remote** is a named link to another copy of the repository. The usual name for the main one is **origin**. It is only a nickname for a URL, so you do not type the URL every time.

### Practise without GitHub first

You can create a practice "remote" on your own disk. A **bare** repository is a repository with no working tree, just the history, which is exactly what GitHub keeps on its servers.

```bash
git init --bare ~/practice/remote/tekart-ops.git
```

```text
Initialized empty Git repository in /home/asha/practice/remote/tekart-ops.git/
```

The outputs in this section come from this practice remote. With GitHub you also see a few progress lines first (such as `Enumerating objects` and `Writing objects`), and the `To` and `From` lines show the GitHub address. Everything else reads the same.

### Add a remote and push

```bash
cd ~/practice/tekart-ops
git remote add origin ~/practice/remote/tekart-ops.git
git remote -v
```

```text
origin	/home/asha/practice/remote/tekart-ops.git (fetch)
origin	/home/asha/practice/remote/tekart-ops.git (push)
```

`git remote -v` lists remotes with their URLs. There are two lines because Git allows a different address for fetching and pushing. Normally they are the same.

**Push** sends your commits to the remote:

```bash
git push -u origin main
```

```text
To /home/asha/practice/remote/tekart-ops.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
```

- `origin main` means "push my branch `main` to the remote `origin`".
- `-u` (short for `--set-upstream`) links your local `main` to `origin/main`. After this, plain `git push` and `git pull` know where to go. You only need `-u` the first time.
- `* [new branch]` means the branch did not exist on the remote before.

### origin/main: Git's memory of the remote

```bash
git branch -a
```

```text
* main
  remotes/origin/main
```

`origin/main` is a **remote-tracking branch**: your repository's memory of where `main` was on `origin` **the last time you talked to it**. You do not commit to it. `git fetch`, `git pull` and `git push` update it.

```bash
git status
```

```text
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean
```

Pay attention to what this sentence promises. It compares your `main` with your **memory** of the remote, not with the remote itself. The next example shows why that matters.

### Clone: a second computer

**Clone** copies a whole repository, with its full history, into a new folder, and sets up `origin` for you. Pretend this is a teammate's laptop:

```bash
mkdir ~/practice/laptop2 && cd ~/practice/laptop2
git clone ~/practice/remote/tekart-ops.git
cd tekart-ops
git log --oneline
```

```text
Cloning into 'tekart-ops'...
done.
1c58fac Add nightly backup script and .gitignore
0656095 Give the health check 10 seconds before it fails
7e29751 Add TE Kart health-check script
```

Same hashes, same history. The teammate adds a README, commits and pushes:

```bash
printf '# tekart-ops\n\nScripts and systemd units that keep TE Kart running.\n' > README.md
git add README.md
git commit -m "Add README"
git push
```

```text
[main 9923cb7] Add README
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
To /home/asha/practice/remote/tekart-ops.git
   1c58fac..9923cb7  main -> main
```

`1c58fac..9923cb7` means the remote's `main` moved from the old commit to the new one.

### Fetch: download, but do not touch my files

Back in the first copy:

```bash
cd ~/practice/tekart-ops
git status
```

```text
On branch main
Your branch is up to date with 'origin/main'.
```

"Up to date", even though the remote has a new commit. Git has not talked to the remote since your push, so its memory is old. **Fetch** updates that memory:

```bash
git fetch
git status
```

```text
From /home/asha/practice/remote/tekart-ops
   1c58fac..9923cb7  main       -> origin/main
On branch main
Your branch is behind 'origin/main' by 1 commit, and can be fast-forwarded.
  (use "git pull" to update your local branch)
```

`git fetch` downloaded the new commit and moved `origin/main`. Your `main` and your files did not change. Before taking the change, you can look at it:

```bash
git log --oneline main..origin/main
```

```text
9923cb7 Add README
```

`main..origin/main` means "commits on `origin/main` that are not on `main`": exactly what you are about to receive.

### Pull: fetch, then update my branch and files

```bash
git pull
```

```text
Updating 1c58fac..9923cb7
Fast-forward
 README.md | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 README.md
```

**Pull** is fetch followed by bringing the fetched commits into your current branch. **Fast-forward** means your branch had no new commits of its own, so Git simply moved `main` forward to `9923cb7`. Nothing had to be combined.

| | `git fetch` | `git pull` |
|---|---|---|
| Downloads new commits | Yes | Yes |
| Moves `origin/main` | Yes | Yes |
| Moves your `main` | No | Yes |
| Changes files in your working tree | No | Yes |
| Can stop and ask you to combine work | No | Yes, when both sides have new commits (C17) |

The daily habit: **pull before you start, push when you finish.**

### When push is rejected

If someone pushed while you were working, your push is refused:

```text
To github.com:YOUR-USERNAME/tekart-ops.git
 ! [rejected]        main -> main (fetch first)
error: failed to push some refs to 'github.com:YOUR-USERNAME/tekart-ops.git'
hint: Updates were rejected because the remote contains work that you do not
hint: have locally. This is usually caused by another repository pushing to
hint: the same ref. If you want to integrate the remote changes, use
hint: 'git pull' before pushing again.
hint: See the 'Note about fast-forwards' in 'git push --help' for details.
```

Git refuses because accepting your push would throw away the other person's commit. Run `git fetch` and `git status`.

- If status says you are **behind**, you have no new commits of your own: `git pull`, then `git push`.
- If status says your branch and `origin/main` **have diverged**, both sides have new commits. With no pull preference configured (as on a fresh Ubuntu install), `git pull` then stops with `fatal: Need to specify how to reconcile divergent branches.` Combining two lines of work is a merge or a rebase, which is the subject of C17. Nothing is lost while you wait: your commit is safe in your local repository.

> [!WARNING] Never use `git push --force` to make a rejection go away. It replaces the remote's history with yours and deletes your teammate's work from the shared branch.

## 10. From today, every script and config goes into Git

So far the "real" copy of your health check is the one in `/usr/local/bin`, and the timer is in `/etc/systemd/system`. That is backwards. From today:

- **The repository is the source of truth.** The copy on a server is a deployed copy.
- **You change the file in the repository**, commit, push, and then install it on the server.
- **You never edit only on the server.** A quick fix made directly in `/usr/local/bin` is invisible to everyone else and is overwritten by the next install.

```mermaid
flowchart LR
    E["Edit in ~/tekart-ops"] --> C["git add + git commit"]
    C --> P["git push"]
    P --> GH[("GitHub<br/>source of truth")]
    GH --> S["On the server:<br/>git pull, then install"]
    S --> R["/usr/local/bin/healthcheck.sh<br/>/etc/systemd/system/healthcheck.timer"]
```

Installing from the repository uses commands you already know from the Linux module:

```bash
sudo install -m 755 scripts/healthcheck.sh /usr/local/bin/healthcheck.sh
```

`install` copies the file and sets its mode in one step.

How do you **prove** that the server runs what is in Git? Compare the two copies:

```bash
diff ~/tekart-ops/scripts/healthcheck.sh /usr/local/bin/healthcheck.sh && echo "same as Git"
```

`diff` prints nothing and exits with 0 when the files are identical. Any output is **drift**: the server has quietly become different from the repository. Later in the course, CI/CD pipelines and GitOps do this install-and-compare work for you. The rule is the same.

## 11. Prove it: your history matches GitHub's

"I pushed it" is a claim. Here is the evidence. Your latest commit:

```bash
git rev-parse HEAD
```

```text
9923cb7e4c1ae512eab25f988698dd1f81bb9bdb
```

What the remote says its `main` is, asked live over the network:

```bash
git ls-remote origin refs/heads/main
```

```text
9923cb7e4c1ae512eab25f988698dd1f81bb9bdb	refs/heads/main
```

The same 40 characters. Because a commit hash covers its parent, and that parent covers its own parent, matching hashes at the top mean the **whole** history matches, all the way back. Then open the repository on GitHub, click the commits count, and compare the list with:

```bash
git log --oneline
```

```text
9923cb7 Add README
1c58fac Add nightly backup script and .gitignore
0656095 Give the health check 10 seconds before it fails
7e29751 Add TE Kart health-check script
```

Same messages, same short hashes, same order.

## Common mistakes and how to diagnose them

| You see | What it means | Check with | Fix |
|---|---|---|---|
| `fatal: not a git repository (or any of the parent directories): .git` | You are not inside a repository | `pwd`, `ls -a` (is there a `.git`?) | `cd` into the repository folder |
| `Author identity unknown` ... `Please tell me who you are.` | Name and email are not set | `git config --global --list` | Set `user.name` and `user.email` (section 1) |
| You committed, but GitHub does not show it | You did not push | `git status` says `Your branch is ahead of 'origin/main' by 1 commit.` | `git push` |
| A file in `.gitignore` still shows as modified | It was tracked before the rule existed | `git ls-files <file>` prints its name | `git rm --cached <file>`, then commit |
| `git diff` shows nothing, but you changed files | The changes are already staged | `git diff --staged` | Nothing is wrong |
| `git@github.com: Permission denied (publickey).` | GitHub did not accept any key you offered | `ls ~/.ssh`, `ssh-add -l`, then `ssh -vT git@github.com` and read which keys were offered | Add the right `.pub` file to your GitHub account |
| `ERROR: Repository not found.` | Wrong name, or your account has no access. For private repositories, GitHub answers "not found" rather than reveal that they exist | `git remote -v` for typos; which account `ssh -T git@github.com` greets | Fix the URL, or ask the owner for access |
| Git asks for a username and password | The remote uses HTTPS | `git remote -v` shows `https://` | `git remote set-url origin git@github.com:...` |
| `! [rejected] main -> main (fetch first)` | The remote has commits you do not have | `git fetch`, then `git status` | `git pull` if you are only behind; never `--force` |
| A cloned script will not run: `Permission denied` | It was committed without the execute bit | `git ls-files -s <file>` shows `100644` instead of `100755` | `chmod +x <file>`, commit, push |
| `cannot execute: required file not found` for a script that exists | The file has Windows line endings (CRLF) | `file <script>` says `with CRLF line terminators` | `sed -i 's/\r$//' <script>`, commit; edit inside WSL |

## Go deeper

These lessons on the `main` branch of this repository go further than this day:

- [Git fundamentals, in depth](https://github.com/siva9800/learn-git/blob/main/day1-fundamentals/notes.md): installation on every OS, the four file states, `HEAD~1` and friends.
- [Remote repositories and GitHub, in depth](https://github.com/siva9800/learn-git/blob/main/day3-remote-github/notes.md): fetch vs pull in detail, forks, `origin` vs `upstream`, contributing to open source.
- [Git and GitHub interview question bank](https://github.com/siva9800/learn-git/blob/main/interview-questions.md): 120 questions with short answers.
- [Git three trees simulator](https://siva9800.github.io/devops-animations/git/git-three-trees.html): click through add and commit.

Official references: [Pro Git book](https://git-scm.com/book/en/v2) (free), [GitHub: connecting with SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh), [GitHub: about large files](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github).

## Recap

- A change moves **working tree, then staging area (`git add`), then repository (`git commit`), then remote (`git push`)**. If it is missing somewhere, find the step it skipped.
- A **commit** is a snapshot of the whole project with a hash, an author, a date, a message and a parent. **History** is the chain of parents.
- A **branch** is a name pointing at a commit; **HEAD** marks where you are. `git switch -c` creates and switches.
- **origin** is a nickname for the remote's URL. **origin/main** is your memory of the remote, refreshed by `fetch`, `pull` and `push`.
- **Fetch** downloads and changes nothing of yours. **Pull** is fetch plus updating your branch and files.
- **Look before you commit:** `git status`, `git diff --staged --stat`, a search for secrets. Secrets and logs belong in `.gitignore`, never in history.
- **SSH key:** private key stays home, public key goes to GitHub, `ssh -T git@github.com` greets you by name.
- The repository is the **source of truth**; servers get installed copies, and `diff` proves they match.
- **Prove it:** `git rev-parse HEAD` equals `git ls-remote origin refs/heads/main`.

Next, in C17: feature branches, pull requests, code review, and what to do when two people change the same line.

# Members

## Interview questions with model answers

### 1. What is the difference between Git and GitHub?

Git is a distributed version control program that runs locally and records history in a `.git` folder; it works offline. GitHub is a hosting service for Git repositories that adds collaboration: access control, pull requests, reviews, issues and Actions. You can use Git with no GitHub at all (or with GitLab or Bitbucket instead), but GitHub needs Git.

### 2. Why does Git have a staging area?

It separates "what I changed" from "what I want to record". You can edit several things and commit them as separate, focused commits, or leave a debug line out of a commit. It is also the last checkpoint before history is written: `git diff --staged` shows exactly what the next commit contains.

### 3. Explain `git fetch` versus `git pull`.

Both download new commits and update remote-tracking branches such as `origin/main`. Fetch stops there: your branch and working files are untouched, so it is always safe and lets you inspect changes first (`git log main..origin/main`). Pull is fetch followed by integrating `origin/main` into your current branch, by merge or rebase depending on configuration, so it can change your files and can stop on conflicts.

### 4. `git status` says "up to date with origin/main", but a teammate pushed five minutes ago. Is Git wrong?

No. Status compares your branch with your local remote-tracking branch, which is only as fresh as your last fetch, pull or push. Run `git fetch` and status will report that you are behind. In scripts and CI that make decisions based on the remote, fetch first or ask the remote directly with `git ls-remote`.

### 5. What is a branch internally, and why is creating one so cheap?

A branch is a named reference that stores one commit hash: the tip of that line of work. Creating a branch writes one small reference; no files are copied. When you commit, Git moves the reference of the branch HEAD points to. That is why teams can create a branch for every small change.

### 6. A developer added `*.log` to `.gitignore`, but `app.log` still shows up as modified. Why?

`.gitignore` only applies to untracked files. `app.log` was committed before the rule existed, so Git keeps tracking it. The fix is `git rm --cached app.log` and a commit; the file stays on disk and is ignored from then on. The old commits still contain it, which matters if it held anything sensitive.

### 7. You get `Permission denied (publickey)` when pushing. Walk through your diagnosis.

First, `git remote -v` to confirm the remote is an SSH address and the right repository. Then `ssh -T git@github.com`: if it fails, the problem is the key, not Git. `ls ~/.ssh` to see which keys exist, `ssh-add -l` to see what the agent offers, and `ssh -vT git@github.com` to see each key offered and refused. Common causes: the public key was never added to GitHub, it was added to a different account, the key lives in Git for Windows' home instead of WSL's, or the private key file has loose permissions and SSH refuses to use it.

### 8. Why should operations scripts and configs live in Git, not only on servers?

Git gives history (what changed, who, when, why), review before a change reaches production, a known-good version to roll back to, and the ability to rebuild a server from code. Without it, every server slowly drifts into a unique state that nobody can reproduce. It is also the foundation for everything later in DevOps: CI/CD, infrastructure as code and GitOps all start from "the repository is the source of truth".

## Production scenarios

### Scenario 1: a database password was pushed to GitHub

A teammate pushed `backup.sh` with a hard-coded database password to a private repository an hour ago and has already pushed a second commit that deletes the line.

What to do, in order:

1. **Treat the password as leaked.** Rotate it in PostgreSQL now and update the place the scripts read it from (for example `~/.pgpass` on the server). This is the step that actually protects you, and it does not depend on Git.
2. **Assess exposure.** Who can read the repository? Has it been forked or cloned? Check the database logs for logins you cannot explain.
3. **Decide on history.** The secret is still in the older commit and in every clone. Removing it needs a history rewrite with a dedicated tool (GitHub's documentation recommends `git filter-repo`) and every collaborator to re-clone. Because the password is already rotated, the old value is now useless; many teams rotate and keep the history.
4. **Prevent the next one.** Read secrets from files outside the repository or from environment variables, add the patterns to `.gitignore`, and add a secret scanner as a pre-commit hook or CI check.

The key insight for an interview: deleting the line in a new commit protects nothing. Rotation does.

### Scenario 2: the health check on the server is not the one in Git

The timer fires every five minutes, but the alerts it produces do not match what the script in the repository should do.

Diagnose with evidence, not by reading the code and guessing:

```bash
systemctl cat healthcheck.service | grep ExecStart
diff ~/tekart-ops/scripts/healthcheck.sh /usr/local/bin/healthcheck.sh
```

The first command shows which file the service really runs. The second shows the drift. Someone edited the server copy directly. Bring the useful part of that edit into the repository as a commit, push it, reinstall from the repository, and run `diff` again to prove the drift is gone. The lasting fix is a rule (no direct edits) plus automation that installs from Git.

### Scenario 3: clones have become very slow

A repository takes minutes to clone. `git count-objects -vH` shows a large `size-pack`. Someone committed database dumps and logs months ago and deleted them later, but deletion does not shrink history: every clone still downloads them. Short term, add the patterns to `.gitignore` so it stops growing. Fixing it means rewriting history to remove the files, a coordinated change for the whole team. GitHub would also have rejected any single file over 100 MiB; files that large belong in object storage (later in the course, S3) or Git LFS.

### Scenario 4: Friday evening, push rejected

A teammate's change is blocking yours: `! [rejected] main -> main (fetch first)`. Someone suggests `git push --force` "just this once". The correct answer is no: force-pushing a shared branch deletes your teammate's commit from it. Fetch, look at what arrived (`git log main..origin/main`), integrate it (C17 covers merge and rebase), test, then push normally. In C17 you will also set branch protection so `main` cannot be force-pushed at all.

# Quiz

## You ran `git add scripts/backup.sh` but not `git commit`. Where is your change now?
- [ ] Only in the working tree
- [x] In the staging area, waiting for the next commit
- [ ] In the repository's history
- [ ] On GitHub
> `git add` copies the change into the staging area. It enters the history only when you commit, and reaches GitHub only when you push.

## What does `git fetch` do to the files in your working tree?
- [x] Nothing: it only downloads commits and updates remote-tracking branches such as `origin/main`
- [ ] It replaces them with the remote's versions
- [ ] It merges the remote's changes into them
- [ ] It deletes files that were deleted on the remote
> Fetch is always safe. `git pull` is fetch followed by integrating the changes into your branch and files.

## `git status` says "Your branch is up to date with 'origin/main'", but a teammate pushed a minute ago. Why?
- [ ] Your teammate's push failed
- [ ] `git status` checks GitHub only once a day
- [x] Status compares with your last known copy of the remote, which only a fetch, pull or push refreshes
- [ ] Your working tree has uncommitted changes
> `origin/main` is your repository's memory of the remote. Run `git fetch` and status will show that you are behind.

## You added `logs/` to `.gitignore`, but `logs/healthcheck.log` still appears as modified. What is the cause?
- [ ] The pattern must be `logs/*.log`
- [x] The file was already tracked before the rule was added
- [ ] `.gitignore` only works after a push
- [ ] Git ignores `.gitignore` files in WSL
> `.gitignore` only affects untracked files. Stop tracking it with `git rm --cached logs/healthcheck.log`, then commit.

## A password was pushed to GitHub. You delete it in a new commit and push. Is the password safe now?
- [ ] Yes, GitHub shows only the latest version
- [ ] Yes, if the repository is private
- [x] No: it is still in the earlier commit and in every clone, so it must be changed
- [ ] No, but deleting the GitHub repository and pushing again fixes it completely
> History keeps every version. Rotate the secret first; rewriting history is a separate and harder cleanup, and clones made before it still contain the secret.

## Which file do you paste into GitHub under "SSH and GPG keys"?
- [ ] `~/.ssh/id_ed25519`
- [x] `~/.ssh/id_ed25519.pub`
- [ ] `~/.ssh/known_hosts`
- [ ] `~/.gitconfig`
> The `.pub` file is the public key and is safe to share. The file without `.pub` is the private key and never leaves your machine.

## `ssh -T git@github.com` prints "Hi asha! You've successfully authenticated, but GitHub does not provide shell access." What does it mean?
- [ ] The key is wrong; you need a new one
- [x] Authentication works; GitHub simply does not offer a login shell
- [ ] Your account is blocked from shell access and cannot push
- [ ] You must switch to HTTPS
> This is the success message. You can now clone and push over SSH. The command exits with status 1 because no shell was opened, so judge it by the message.

## Your push fails with `! [rejected] main -> main (fetch first)`. What should you do first?
- [ ] `git push --force`
- [ ] Delete your local repository and clone again
- [x] `git fetch` and `git status` to see what the remote has that you do not
- [ ] Create a new repository on GitHub
> The remote has commits you do not have. Look first, then integrate them (`git pull`). Force-pushing would delete your teammate's work from the shared branch.

## In Git, what is a branch?
- [ ] A full copy of the project's files in another folder
- [ ] A separate repository on GitHub
- [ ] A backup of the staging area
- [x] A name that points at one commit and moves forward when you commit on it
> That is why branches are instant and cheap to create. C17 shows how to use them for every change.

## Which pair of commands proves that your local `main` matches `main` on GitHub?
- [ ] `git status` and `git log`
- [x] `git rev-parse HEAD` and `git ls-remote origin refs/heads/main`, showing the same hash
- [ ] `git remote -v` and `git branch -a`
- [ ] `git diff` and `git diff --staged`
> `ls-remote` asks the remote live. Equal hashes mean identical histories, because every commit's hash covers its parent.

# Lab: Put TE Kart's operations scripts under Git
time: 75 min
points: 40

You will set up Git and an SSH key, clone the three TE Kart repositories, create your own `tekart-ops` repository with your C08 scripts, push it to GitHub, and prove that GitHub has exactly your history.

Work in your WSL Ubuntu terminal (or the course Linux VM), on the machine where your C08 scripts are. Every `check:` command can be run from any folder.

You need: a GitHub account, and your two C08 scripts (the TE Kart health check and the nightly database backup) with their systemd `.service` and `.timer` files.

> [!NOTE] If you lost your C08 scripts, rebuild them from your C08 notes before you start. Do not copy someone else's: this repository is your work record for the rest of the course.

The practice folder from the notes (`~/practice`) is separate from this lab. Delete it with `rm -rf ~/practice` if you like; the lab starts fresh in `~/tekart-ops`.

## Configure Git
Set your name, your email (the one on your GitHub account, or your GitHub `noreply` address) and `main` as the default branch.
```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git config --global init.defaultBranch main
git config --global --list
```
check: test "$(git config --global init.defaultBranch)" = main && git config --global user.email | grep -q @ && test -n "$(git config --global user.name)"
hint: The three settings are saved in ~/.gitconfig. Run `git config --global --list` and look for user.name, user.email and init.defaultbranch.

## Create an SSH key and add it to GitHub
Check `ls -al ~/.ssh` first. If there is no `id_ed25519`, create one with `ssh-keygen -t ed25519 -C "you@example.com"` and set a passphrase. Add the contents of `~/.ssh/id_ed25519.pub` to GitHub (Settings, SSH and GPG keys, New SSH key). Then run `ssh -T git@github.com`, compare the fingerprint with GitHub's published one, and type `yes`.
check: ssh -T git@github.com 2>&1 | grep -q "successfully authenticated"
hint: "Permission denied (publickey)" means GitHub has not got this key. Check that you pasted the .pub file into the account you are logged in to, and that ssh-add -l lists the key if you set a passphrase. ssh -T exits with 1 even when it works, so the check reads the message instead of the exit code.

## Clone the TE Kart repositories
Clone the three repositories side by side, with these exact folder names. TE Kart's tools expect them next to each other.
```bash
mkdir -p ~/tekart && cd ~/tekart
git clone git@github.com:siva9800/tekart-frontend.git frontend
git clone git@github.com:siva9800/tekart-backend.git backend
git clone git@github.com:siva9800/tekart-infra.git infra
```
In each one, run `git log --oneline -5`, `git branch -a` and `git remote -v`, and note who owns which repository: the app team owns frontend and backend, the platform team owns infra.
check: git -C ~/tekart/frontend remote get-url origin | grep -q tekart-frontend && git -C ~/tekart/backend remote get-url origin | grep -q tekart-backend && git -C ~/tekart/infra remote get-url origin | grep -q tekart-infra
hint: "ERROR: Repository not found." means the name is wrong or your GitHub account has no access yet. Send your GitHub username to your instructor. The last word in each clone command is the folder name to create.

## Create your tekart-ops repository with the C08 files
Create `~/tekart-ops` with `git init`. Copy your scripts in as `scripts/healthcheck.sh` and `scripts/backup.sh`, and your unit files into `systemd/`. If you do not remember where they are, `systemctl cat healthcheck.service` shows the script path on the `ExecStart` line. Make sure both scripts are executable (`chmod +x`).
check: git -C ~/tekart-ops rev-parse --is-inside-work-tree >/dev/null && test -x ~/tekart-ops/scripts/healthcheck.sh && test -x ~/tekart-ops/scripts/backup.sh && ls ~/tekart-ops/systemd/*.timer >/dev/null
hint: `cp /usr/local/bin/healthcheck.sh ~/tekart-ops/scripts/` and `cp /etc/systemd/system/healthcheck.service /etc/systemd/system/healthcheck.timer ~/tekart-ops/systemd/`. If your files have different names, rename the copies in the repository to these names.

## Write .gitignore and prove it works
Create `.gitignore` so that `.env`, `*.pem`, `*.key`, `logs/`, `*.log` and `*.sql.gz` are ignored. Prove it: create a test `.env` and `logs/test.log`, run `git status --short` (they must not appear) and `git check-ignore -v .env logs/test.log` (each must name a rule). Then delete the test files.
check: git -C ~/tekart-ops check-ignore -q .env && git -C ~/tekart-ops check-ignore -q logs/today.log && git -C ~/tekart-ops check-ignore -q db-2026-01-01.sql.gz && ! git -C ~/tekart-ops check-ignore -q --no-index scripts/healthcheck.sh
hint: `logs/` with a trailing slash ignores the folder and everything in it. The last part of the check makes sure you did not ignore your own scripts by accident.

## Remove secrets, look, then commit
Open `scripts/backup.sh`. If a password is written in it (for example `PGPASSWORD=...` or a connection string with a password), remove it and read the password from `~/.pgpass` instead. Then stage the files by name and look before you commit: `git status --short`, `git diff --staged --stat` and `git grep --cached -n -i -E "password|secret|token"`. Read every match. Make at least two commits with clear messages: for example the scripts first, then the systemd units and `.gitignore`.
check: test "$(git -C ~/tekart-ops rev-list --count HEAD)" -ge 2 && test "$(git -C ~/tekart-ops ls-files -s scripts/healthcheck.sh scripts/backup.sh | grep -c '^100755')" -eq 2 && ! git -C ~/tekart-ops log -p --all | grep -qiE 'passw(or)?d=.?[A-Za-z0-9]|://[^:/ ]+:[^@ /$]+@'
hint: If the check fails on the password part, a commit already contains it. Since nothing is pushed yet, the simplest fix is to delete the `.git` folder, remove the password, and run `git init` and your commits again. If the mode part fails, run `chmod +x` on the script and commit again.

## Create the GitHub repository and push
On GitHub, create a new **private** repository called `tekart-ops`. Do **not** add a README, `.gitignore` or licence: it must be empty, because your history already exists locally. Then connect and push over SSH:
```bash
cd ~/tekart-ops
git remote add origin git@github.com:YOUR-USERNAME/tekart-ops.git
git push -u origin main
```
check: git -C ~/tekart-ops config --get remote.origin.url | grep -qE '^git@github\.com:[^/]+/tekart-ops\.git$' && git -C ~/tekart-ops ls-remote --exit-code origin refs/heads/main >/dev/null
hint: "remote origin already exists" means you added it before: fix it with `git remote set-url origin ...`. If the push is rejected with "fetch first", you probably ticked "Add a README" on GitHub; delete that GitHub repository and create it again empty.

## Pull a change made on GitHub
On GitHub, add a `README.md` to `tekart-ops` in the browser (Add file, Create new file) that says what each file in the repository does, and commit it there. Do not commit anything locally first. Then, locally: run `git status` (it still says up to date: why?), `git fetch`, `git status` again, `git log --oneline main..origin/main`, and finally `git pull`.
check: git -C ~/tekart-ops fetch -q && test -f ~/tekart-ops/README.md && git -C ~/tekart-ops log --format=%ce | grep -qx noreply@github.com
hint: Commits made in GitHub's web editor are recorded with GitHub as the committer, so the check looks for that. If `git pull` says the branches have diverged, you made a local commit before pulling; ask for help rather than forcing anything.

## Prove that your history matches GitHub's
Compare `git rev-parse HEAD` with `git ls-remote origin refs/heads/main`, and compare `git log --oneline` with the commit list on GitHub. Take a screenshot of both side by side for the assignment.
check: git -C ~/tekart-ops fetch -q && test "$(git -C ~/tekart-ops rev-parse HEAD)" = "$(git -C ~/tekart-ops ls-remote origin refs/heads/main | cut -f1)" && test -z "$(git -C ~/tekart-ops status --porcelain)"
hint: If the hashes differ, `git status` tells you whether you are ahead (push) or behind (pull). The check also requires a clean working tree, so commit or remove any leftover files.

# Assignment: Run TE Kart's scripts from Git
due: 2
rubric: Repository structure and README 15 | Commit history quality 15 | .gitignore and secret check evidence 20 | Change deployed from Git with drift check 25 | Two-clone sync evidence 15 | Reflection 10

Make your `tekart-ops` repository the source of truth for the scripts running on your machine, and prove it with real output.

1. **Make one real improvement in the repository**, not on the server. For example: make the health check's URL or timeout configurable, or make the backup script delete backups older than 7 days. Commit it with a clear message and push it.
2. **Deploy it from Git.** Install the changed file from the repository with `sudo install` (and `sudo systemctl daemon-reload` if you changed a unit file). Then prove there is no drift with `diff` between the repository copy and the installed copy, and show the timer still runs (`systemctl list-timers` and the latest lines of `journalctl` for the service).
3. **Sync two clones.** Clone `tekart-ops` from GitHub into a second folder (for example `~/second-clone/tekart-ops`), make a small commit there and push it. In your first copy, show `git status` before and after `git fetch`, then `git pull`.
4. **Prove it.** `git log --oneline`, `git rev-parse HEAD` and `git ls-remote origin refs/heads/main`, plus a screenshot of the commit list on GitHub.
5. **Reflect (5 to 8 sentences).** A teammate fixes a bug by editing `/usr/local/bin/healthcheck.sh` directly on the server at night. What goes wrong over the next month, and how would you detect it?

Submit one Markdown file (in your `tekart-ops` repository, for example `docs/c15-assignment.md`) with every command and its output pasted as text, plus the screenshot. Give your instructor read access to the repository and submit the link.
