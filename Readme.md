# Git & GitHub Mastery: From Zero to Hero

Welcome! This is a hands-on, beginner-friendly course that takes you from *"I've never used Git"* to *"I use Git every day on a real team without fear."* Every concept starts with a real-world analogy, so it makes sense even if you have never written code. Version control comes first because every later module (Terraform, Docker, Kubernetes, CI/CD) keeps its work in Git.

**Before you start:** you need Git installed, a terminal (Git Bash on Windows, or WSL Ubuntu; Terminal on macOS or Linux) and a free [GitHub](https://github.com) account. Day 1 walks you through installing and checking Git.

---

## First, the big picture: what problem does Git solve?

Imagine you're writing an important essay. To stay safe, you start saving copies:

> `essay.docx` → `essay_v2.docx` → `essay_final.docx` → `essay_final_REALLY.docx` → `essay_final_USE_THIS_ONE.docx`

This is chaos. You can't tell what changed, you can't safely undo, and if two friends edit it, merging their work is a nightmare.

**Git is a time machine for your files.** It saves clean, labelled "snapshots" of your project, lets you jump back to any point, try risky ideas safely on a "branch," and merge many people's work together - all in one folder, no messy copies.

```mermaid
flowchart LR
    A["Without Git<br/>50 copies of the same file<br/>No idea what changed"] --> B["With Git<br/>One folder<br/>Full labelled history<br/>Safe undo + teamwork"]
    style A fill:#3a1c1c,stroke:#f85149,color:#fff
    style B fill:#13351f,stroke:#3fb950,color:#fff
```

And where does GitHub fit? **Git** is the tool on your laptop that keeps the history. **GitHub** is a website that stores a copy of your repository online, so your team can share it, review each other's changes and run automatic checks. Days 1 and 2 are pure Git. From Day 3 onwards, GitHub joins in.

---

## Interactive Animations (open in any browser - no install)

These make the trickiest ideas click. Open them and play:

| Animation | What it teaches |
|---|---|
| [**Git's Three Trees**](https://siva9800.github.io/devops-animations/git/git-three-trees.html) | The single most important Git concept - how files move from *Working Directory → Staging → Repository*. A clickable simulator. |
| [**Branching: Merge vs Rebase**](https://siva9800.github.io/devops-animations/git/git-branching.html) | Build a commit history visually, then *see* exactly how merge and rebase differ. |

> Tip for class: project the Three-Trees simulator on screen and let students predict what each button does before you click.

---

## Course Structure

```mermaid
flowchart LR
    D1["Day 1<br/>Fundamentals"] --> D2["Day 2<br/>Branching & Merging"]
    D2 --> D3["Day 3<br/>Remote & GitHub"]
    D3 --> D4["Day 4<br/>Pull Requests &<br/>Advanced Git"]
    D4 --> D5["Day 5<br/>Team Workflows &<br/>Releases"]
    D5 --> D6["Bonus<br/>Power Tools"]
    style D1 fill:#1f6feb,color:#fff
    style D6 fill:#bb8009,color:#fff
```

Each day builds on the one before. Every lesson follows the same shape: objective → analogy → concept → diagram → hands-on commands → common mistakes → self-check → lab → summary.

### [Day 1: Git Fundamentals](day1-fundamentals/notes.md) - *your first repository*
- What version control is, and Git vs GitHub
- Installing Git and the one-time setup (`user.name`, `user.email`)
- The **three trees**: working directory → staging area → repository
- `git init`, `status`, `add`, `commit`, `diff`, `log`
- Ignoring files with `.gitignore`
- Undoing local changes safely with `git restore`

### [Day 2: Branching & Merging](day2-branching-merging/notes.md) - *parallel work*
- What a branch really is (a movable label on a commit, not a copy of your files)
- Creating and switching branches with `git switch`
- **Fast-forward** vs **three-way** merge, and when each happens
- Merge conflicts: why they happen and how to resolve them calmly

### [Day 3: Remote Repositories & GitHub](day3-remote-github/notes.md) - *working with others*
- Local vs remote, `origin`, and remote-tracking branches like `origin/main`
- `git clone`, `git push`
- **`fetch` vs `pull`**, and `git pull --rebase`
- Authentication to GitHub (HTTPS with a token, or SSH keys) and fixing common errors

### [Day 4: Pull Requests & Advanced Git](day4-advanced-git/notes.md) - *how teams change code*
- Pull requests, code review, and GitHub's three merge buttons
- Protecting `main` with rulesets
- Forks and contributing to someone else's project
- **Merge vs rebase**, and solving rebase conflicts
- `cherry-pick`, squashing, interactive rebase, and safe `--force-with-lease`
- Undo guide: [revert and reset (soft, mixed, hard)](day4-advanced-git/revert.md)

### [Day 5: Team Workflows, Releases & Versioning](day5-branching-strategies/notes.md) - *how a whole team ships*
- **GitHub Flow**, **trunk-based development** (with feature flags) and **GitFlow**, and when each fits
- Release and hotfix flow, roll back vs fix forward
- **Tags** (lightweight vs annotated), pushing and deleting tags, `git describe`, GitHub Releases
- **Semantic versioning** (`MAJOR.MINOR.PATCH`)
- How a push or PR triggers CI, and required status checks
- Commit message conventions (and Conventional Commits)
- Repository hygiene: deleting merged branches, small PRs, no secrets, CODEOWNERS
- Side-by-side reference and decision guide: [branching-strategy.md](day5-branching-strategies/branching-strategy.md)

### [Bonus: Git Power Tools](day6-power-tools/notes.md) - *save yourself in a crisis*
- `git reflog` - get back commits after `reset --hard` or a deleted branch
- `git bisect` (and `git bisect run`) - find the exact commit that broke things
- Hooks - automatic checks before each commit, and how to share them
- `git stash`, `git add -p`, `git restore -p` - work hunk by hunk
- Aliases and useful config, `git blame`, `git log -S`, `git clean`, `git worktree`
- The **"Help, I..."** cheat sheet, with a link to the day that explains each fix

---

## Standalone Guides

| Guide | What it covers |
|---|---|
| [**Open Source Contribution Guide**](./open-source-contribution-guide.md) | Everything from "I want to contribute" to "trusted contributor." Finding projects, anatomy of a healthy repo, one-time setup, the full mechanical flow, writing PRs that get merged, handling review feedback, after-merge habits, failure recovery, and a 30-day starter plan. |
| [**Interview Question Bank**](./interview-questions.md) | 120 Git/GitHub interview questions across 10 sections with concise study-friendly answers, tagged by difficulty (beginner → advanced). |

---

## Learning Outcomes

By the end you will be able to:
- Explain version control and the three trees to a non-technical person
- Use Git every day: commit, branch, merge, push and pull with confidence
- Work through a pull request: open it, review it, fix review comments, merge it
- Resolve merge and rebase conflicts without panic
- Pick a team workflow, run a release and a hotfix, and tag versions with SemVer
- Recover from "I think I broke everything" moments with `revert`, `reset` and `reflog`
- Find the commit that introduced a bug with `bisect`

---

## The 10 commands you will use most

| Command | Plain-English meaning | Day |
|---|---|---|
| `git clone <url>` | Download a copy of a repository from GitHub | 3 |
| `git status` | What has changed right now? | 1 |
| `git add <file>` | Put this change in the "to be saved" box (staging area) | 1 |
| `git commit -m "msg"` | Save a labelled snapshot | 1 |
| `git log --oneline --graph` | Show the history of snapshots, one per line, with branches | 1 |
| `git switch -c <branch>` | Create a new branch and move to it | 2 |
| `git merge <branch>` | Combine another branch into this one | 2 |
| `git pull` | Download others' work and combine it with yours | 3 |
| `git push` | Upload your commits to GitHub | 3 |
| `git restore <file>` | Throw away my unsaved edits to this file | 1 |

And when something goes wrong, open the **["Help, I..." cheat sheet](day6-power-tools/notes.md#cheat-sheet---help-i)** in the Bonus day.

---

## How to use this module
1. **Do, don't just read.** Type every command yourself - muscle memory matters.
2. **Open the animations** when a concept feels abstract.
3. **Break things on purpose** in a throwaway folder, then recover them. That's where confidence comes from.
4. **Answer the self-check** at the end of each day before moving on. If you cannot answer one, reread that section.
5. **Practise offline when you like.** Day 5 shows how to make a practice "GitHub" on your own laptop with `git init --bare`, so you can try push, tags and branch clean-up without touching a real repo.

---

Ready? Start with → [**Day 1: Git Fundamentals**](day1-fundamentals/notes.md)
Next module → [**learn-terraform**](https://github.com/siva9800/learn-terraform)
