# Branching Strategies - Side-by-Side Reference

> A companion to [Day 5](notes.md). Day 5 teaches each workflow step by step. This page is the reference you come back to: the rules of each workflow on one page, a decision guide, and the GitFlow branch rules in detail.

---

## The three workflows at a glance

| | GitHub Flow | Trunk-based development | GitFlow |
|---|---|---|---|
| One-line idea | Branch from `main`, PR, merge, deploy | Everyone merges small changes into `main` at least daily | Separate branches for development, releases and hotfixes |
| Long-lived branches | `main` | `main` (the "trunk") | `main` and `develop` |
| Short-lived branches | `feature/*`, `fix/*` | Very short PR branches, or none in tiny teams | `feature/*`, `release/*`, `hotfix/*` |
| Where new work starts | `main` | `main` | `develop` |
| How unfinished work is hidden | Kept on its branch until done | Feature flags | Kept on its branch until done |
| How a release happens | Deploy `main` after a merge; tag it | Deploy trunk often; optional short release branch | `release/*` from `develop` → `main` + tag → back to `develop` |
| Where a hotfix starts | `main` | `main` | `main` |
| Where a hotfix ends | `main` | `main` (cherry-pick to a release branch if one exists) | `main` + `develop` (and any open `release/*`) |
| Needs strong automatic tests | Yes | Yes, the most | Helps; the release branch adds a manual check stage |
| Typical fit | Web apps, APIs, small and medium teams | Teams that deploy many times a day | Mobile, desktop or installed software with numbered versions |
| Main risk | `main` breaks if review and tests are weak | Many broken builds if tests are weak; old flags pile up | Forgotten merge-backs; `develop` drifts far from `main` |

---

## Each workflow as a picture

### GitHub Flow
```mermaid
gitGraph
    commit id: "A"
    branch feature/coupon-code
    commit id: "coupon box"
    commit id: "review fixes"
    checkout main
    merge feature/coupon-code tag: "v1.1.0"
    branch fix/cart-total
    commit id: "fix total"
    checkout main
    merge fix/cart-total tag: "v1.1.1"
```
One road. Every side trip comes back through a PR. Tag `main` when you release.

### Trunk-based development
```mermaid
gitGraph
    commit id: "A"
    branch small-1
    commit id: "API part (flag off)"
    checkout main
    merge small-1
    branch small-2
    commit id: "UI part (flag off)"
    checkout main
    merge small-2
    commit id: "turn flag on" tag: "v1.2.0"
```
Many tiny merges. The feature is in `main` early but switched off until it is ready.

### GitFlow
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
    branch release/1.0.0
    checkout release/1.0.0
    commit id: "polish"
    checkout main
    merge release/1.0.0 tag: "v1.0.0"
    checkout develop
    merge release/1.0.0
    checkout main
    branch hotfix/1.0.1
    checkout hotfix/1.0.1
    commit id: "urgent fix"
    checkout main
    merge hotfix/1.0.1 tag: "v1.0.1"
    checkout develop
    merge hotfix/1.0.1
```

---

## Decision guide

Answer the questions from the top.

```mermaid
flowchart TB
    Q1{"Do you ship numbered versions<br/>that users install<br/>(app store, desktop, on-premise)?"}
    Q1 -->|Yes| Q2{"Must you support more than<br/>one released version at a time?"}
    Q1 -->|No, we deploy a website or API| Q3{"Do automatic tests run on<br/>every PR, and do you trust them?"}
    Q2 -->|Yes| GF["GitFlow<br/>(or GitHub Flow + release branches)"]
    Q2 -->|No| GHF1["GitHub Flow + tags"]
    Q3 -->|Not yet| GHF2["GitHub Flow<br/>and improve the tests"]
    Q3 -->|Yes, and we deploy daily| TBD["Trunk-based<br/>with feature flags"]
    style GF fill:#a371f7,color:#fff
    style GHF1 fill:#238636,color:#fff
    style GHF2 fill:#238636,color:#fff
    style TBD fill:#1f6feb,color:#fff
```

Some plain guidance:
- **Not sure? Start with GitHub Flow.** It has the fewest rules and works for most new projects.
- **Trunk-based is GitHub Flow with stricter habits:** smaller PRs, merged faster, feature flags for anything that takes more than a day or two.
- **GitFlow is for release management**, not for "big teams". A big web team that deploys daily is still better off with GitHub Flow or trunk-based. The GitFlow author's own 2020 note on the [original post](https://nvie.com/posts/a-successful-git-branching-model/) says teams doing continuous delivery should adopt "a much simpler workflow (like GitHub flow)".

---

## GitFlow rules in detail

### Permanent branches
| Branch | Contains | Rule |
|---|---|---|
| `main` | Released code only | Every merge into `main` is a release. Tag it |
| `develop` | Finished features waiting for the next release | Features merge here first |

> **Naming note:** older repos call the main branch `master`. It is the same idea, only the name differs. New repositories on GitHub get `main` by default, and you can change that default in your settings ([GitHub docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/managing-repository-settings/managing-the-default-branch-name-for-your-repositories)). If an old repo uses `master`, read every `main` on this page as `master`.

### Temporary branches
| Type | Branch from | Merge into | Allowed changes | Deleted after |
|---|---|---|---|---|
| `feature/<name>` | `develop` | `develop` | The feature | Merge into `develop` |
| `release/<version>` | `develop` | `main` and `develop` | Bug fixes, version bump, docs. No new features | Release is tagged and merged back |
| `hotfix/<version>` | `main` | `main` and `develop` (and an open `release/*` if there is one) | Only the urgent fix and version bump | Hotfix is tagged and merged back |

### Commands per branch type
These are the exact commands run and checked in [Day 5](notes.md). `--no-ff` keeps a merge commit so the history shows where each branch came in.

**Feature**
```bash
git switch -c feature/wishlist develop
# ...commits...
git switch develop
git merge --no-ff feature/wishlist -m "Merge feature/wishlist into develop"
git branch -d feature/wishlist
```

**Release**
```bash
git switch -c release/1.0.0 develop
# ...only fixes and the version bump...
git switch main
git merge --no-ff release/1.0.0 -m "Release 1.0.0"
git tag -a v1.0.0 -m "TE Kart 1.0.0"
git switch develop
git merge --no-ff release/1.0.0 -m "Merge release/1.0.0 back into develop"
git branch -d release/1.0.0
```

**Hotfix**
```bash
git switch -c hotfix/1.0.1 main
# ...the urgent fix...
git switch main
git merge --no-ff hotfix/1.0.1 -m "Hotfix 1.0.1"
git tag -a v1.0.1 -m "TE Kart 1.0.1: UPI timeout fix"
git switch develop
git merge --no-ff hotfix/1.0.1 -m "Merge hotfix/1.0.1 back into develop"
git branch -d hotfix/1.0.1
```

In a team, each of these merges is a pull request on GitHub with the right base branch (`develop` for features, `main` for releases and hotfixes), not a local merge.

### The four GitFlow rules to remember
1. `main` holds only released code, and every release on it has a tag.
2. Features start from `develop`, never from `main`.
3. Hotfixes start from `main`, because that is what production runs.
4. Release and hotfix branches merge into **both** `main` and `develop`. Skip the second merge and the fix is lost in the next release.

```mermaid
flowchart TB
    develop -->|branch| feature
    feature -->|merge| develop
    develop -->|branch| release
    release -->|merge + tag| main
    release -->|merge back| develop
    main -->|branch| hotfix
    hotfix -->|merge + tag| main
    hotfix -->|merge back| develop
    style main fill:#1f6feb,color:#fff
    style develop fill:#a371f7,color:#fff
```

---

## Releases and hotfixes per workflow

| Task | GitHub Flow | Trunk-based | GitFlow |
|---|---|---|---|
| Make release 1.2.0 | Merge the last PR, tag `v1.2.0` on `main`, deploy | Tag trunk (or cut `release/1.2.0` just before), deploy | `release/1.2.0` from `develop`, fix, merge to `main`, tag, merge back |
| Urgent fix to 1.2.0 | `fix/...` from `main`, PR, merge, tag `v1.2.1` | Fix on trunk; cherry-pick to the release branch if you keep one | `hotfix/1.2.1` from `main`, merge to `main` + tag, merge to `develop` |
| Bad release, cause unknown | Revert the PR or redeploy the previous tag | Turn the flag off, or revert | Revert on `main`, or redeploy the previous tag |

Revert and reset are explained in [Day 4: revert](../day4-advanced-git/revert.md). Cherry-pick is in [Day 4](../day4-advanced-git/notes.md).

---

## Which branches to protect

Protect every long-lived branch with a ruleset (how to set one up is in [Day 4](../day4-advanced-git/notes.md)).

| Workflow | Protect | Typical rules |
|---|---|---|
| GitHub Flow | `main` | Require a PR, at least one approval, required status checks |
| Trunk-based | `main` | Same, plus fast checks so small PRs merge quickly |
| GitFlow | `main` and `develop` (optionally `release/*`) | Require a PR and checks on all of them; only release and hotfix PRs into `main` |

---

## Branch naming

Short, lowercase, words joined with hyphens, and a prefix that says what kind of work it is:

| Prefix | Use for | Example |
|---|---|---|
| `feature/` | New feature | `feature/coupon-code` |
| `fix/` | Normal bug fix | `fix/cart-total-rounding` |
| `hotfix/` | Urgent production fix | `hotfix/1.0.1` or `hotfix/upi-timeout` |
| `release/` | Release preparation (GitFlow) | `release/1.2.0` |
| `docs/`, `chore/` | Documentation, tooling | `docs/setup-guide` |

Some teams add a ticket number: `feature/TK-142-coupon-code`. Whatever you pick, write it down in the repo's README or CONTRIBUTING file so everyone follows the same pattern.

---

## Moving from GitFlow to GitHub Flow

A common change when a product moves from scheduled releases to frequent deploys:
1. Finish or close any open `release/*` and `hotfix/*` branches.
2. Merge `develop` into `main` one last time (through a PR) and tag it.
3. Point every open feature PR at `main` instead of `develop`.
4. Protect `main`, then delete `develop` on GitHub.
5. Update the README so new joiners do not recreate `develop`.

---

## Quick Self-Check
1. Which workflow has two long-lived branches? Name them.
2. In trunk-based development, what keeps half-built features away from customers?
3. A feature branch in GitFlow starts from which branch? A hotfix branch?
4. Why must release and hotfix branches merge into two branches in GitFlow?
5. Your team deploys a website five times a day and has good tests. Which workflow does the decision guide suggest?
6. Which branches would you protect in GitFlow?

<details>
<summary>Answers</summary>

1. GitFlow: `main` and `develop`.
2. Feature flags that stay off until the feature is ready.
3. Feature: `develop`. Hotfix: `main`.
4. `main` gets the release, and `develop` must also get the fixes, or they disappear in the next release.
5. Trunk-based with feature flags (GitHub Flow also works).
6. `main` and `develop`, and optionally `release/*`.

</details>

---

Back to → [Day 5 notes](notes.md) • Next → [Git Power Tools](../day6-power-tools/notes.md)
