# Day 5 - Team Workflows, Releases and Versioning

> **Goal of today:** till Day 4 you learned how one change moves from your laptop to `main` through a pull request. Today we zoom out. How does a whole team agree on which branches exist, how a release goes out, how an urgent fix reaches customers, and how everyone knows which version is running?

---

## Objective of Day 5

By the end of today you will be able to:
- Explain three team workflows: **GitHub Flow**, **trunk-based development** and **GitFlow**, and say when each one fits
- Run a **release** and a **hotfix** without losing the fix in the next release
- Create, push, list and delete **tags**, and know lightweight vs annotated
- Read and choose version numbers with **semantic versioning**
- Explain how a push or a pull request starts a **CI/CD pipeline**, and what a **required status check** is
- Write commit messages your team will thank you for
- Keep a repository clean: merged branches deleted, no secrets, small PRs

### What you should already know
| You need | Where we learned it |
|---|---|
| `commit`, `log`, `.gitignore` | [Day 1](../day1-fundamentals/notes.md) |
| Branches, fast-forward vs three-way merge, conflicts | [Day 2](../day2-branching-merging/notes.md) |
| `push`, `fetch`, `pull`, remote branches like `origin/main` | [Day 3](../day3-remote-github/notes.md) |
| Pull requests, review, protecting `main` with rulesets, `revert`, `cherry-pick` | [Day 4](../day4-advanced-git/notes.md) |

If any of these feel shaky, revisit that day first. Today builds on all of them.

---

## 1. Why a team needs agreed rules

### Analogy: a kitchen on a sale day
Think of a busy restaurant kitchen on a festival day. Ten cooks, one serving counter. If every cook puts plates on the counter whenever they like, wrong orders go out. So the kitchen agrees on rules: who cooks what, who checks the plate, and only checked plates reach the counter.

A Git team is the same. The "serving counter" is the branch that goes to customers. A **workflow** (also called a **branching strategy**) is the set of rules the team agrees on:
- Which branches exist, and how long each one lives
- Where new work starts, and where it ends
- How code reaches customers, and how an urgent fix reaches them

Git does not force any workflow. It gives you branches, merges and tags. The team decides how to use them.

### A few words we will use all day
| Word | Plain meaning |
|---|---|
| **Long-lived branch** | A branch that stays forever, like `main` |
| **Short-lived branch** | A branch for one piece of work, deleted after merge. Also called a feature branch |
| **Integrate** | Bring your work together with everyone else's work, usually by merging |
| **Deploy** | Put a version of the app on a server so it runs |
| **Release** | Make a version available to users. For a website, deploy and release are often the same moment. For a mobile app, release means "published in the app store" |
| **Production** (prod) | The live system real customers use |
| **Hotfix** | An urgent fix for a bug that is already in production |
| **Trunk** | Another name for the main shared branch. In most repos today, that is `main` |

> Quick question: when you update WhatsApp from the Play Store, is that a deploy or a release for you? For you it is a release. The WhatsApp team deployed it to the store earlier.

---

## 2. GitHub Flow (one main branch, short side trips)

### Analogy
A single main road with short side trips. You leave the road, do one job, and come straight back. The road itself is always open for traffic.

### The rules
1. `main` is the only long-lived branch, and it is always deployable.
2. Every change starts as a new branch from `main`, with a short descriptive name like `feature/coupon-code`.
3. Push the branch and open a pull request.
4. Reviewers comment, you push more commits, the PR updates by itself.
5. After approval and passing checks, merge into `main`.
6. Deploy `main`, and delete the branch.

These steps match GitHub's own description of GitHub Flow in its docs ([GitHub flow](https://docs.github.com/en/get-started/using-github/github-flow)), which also says: "After you merge your pull request, delete your branch."

```mermaid
flowchart LR
    A["1 Branch from main"] --> B["2 Commit and push"]
    B --> C["3 Open pull request"]
    C --> D["4 Review and checks"]
    D --> E["5 Merge to main"]
    E --> F["6 Deploy and delete branch"]
    D -->|changes requested| B
    style E fill:#238636,color:#fff
```

### What it looks like in Git
Here is one change for the TE Kart shop: a coupon code box on the cart page. On GitHub the merge happens when you press the merge button on the PR (Day 4). To see the same result on your laptop, we merge locally with `--no-ff`, which forces a merge commit even when a fast-forward was possible, just like GitHub's "Create a merge commit" button.

```bash
git switch -c feature/coupon-code
# ...edit files...
git commit -m "Add coupon code box on cart page"
git push -u origin feature/coupon-code
```
```
[feature/coupon-code c1eb871] Add coupon code box on cart page
 1 file changed, 1 insertion(+)
 create mode 100644 coupon.txt
To ../origin.git
 * [new branch]      feature/coupon-code -> feature/coupon-code
branch 'feature/coupon-code' set up to track 'origin/feature/coupon-code'.
```

After the PR is merged, clean up the branch locally and on the remote:
```bash
git switch main
git pull                                   # get the merged main
git branch -d feature/coupon-code          # delete local branch
git push origin --delete feature/coupon-code   # delete remote branch (if GitHub did not already)
```
```
Deleted branch feature/coupon-code (was c1eb871).
To ../origin.git
 - [deleted]         feature/coupon-code
```

The history now shows one side trip that came back:
```
$ git log --oneline --graph
*   f8214f3 Merge pull request #12 from feature/coupon-code
|\
| * c1eb871 Add coupon code box on cart page
|/
* 4a39ffd Initial commit
```

> In these notes, `origin` points to a practice remote on the same laptop (`../origin.git`), so the output says `To ../origin.git`. With GitHub you will see your GitHub URL there. The lab at the end shows how to make such a practice remote.

### Good fit
- Web apps and APIs that deploy often, even many times a day
- Small and medium teams
- Teams that want one simple rule: "main is always ready"

### Watch out for
- It only works if `main` really stays healthy. That needs PR review and automatic tests on every PR (section 10).
- If a feature takes three weeks, the branch drifts far from `main` and the merge gets painful. Break big work into small PRs.

---

## 3. Trunk-based development (everyone integrates daily)

### Analogy
Think of a family WhatsApp group planning a wedding. If each person writes their plan in a private notebook for a month and shares it on the last day, the plans clash. If everyone posts small updates every day, clashes show up early and are small. Trunk-based development is the "post small updates every day" habit.

### The idea
The site [trunkbaseddevelopment.com](https://trunkbaseddevelopment.com/) defines it as a model "where developers collaborate on code in a single branch called 'trunk'" and "resist any pressure to create other long-lived development branches." The trunk is your `main`.

In practice:
- Everyone merges small changes into `main` often. The same site says the CI requirement is that every team member commits to trunk at least once every 24 hours.
- Branches still exist, but they are short-lived: a branch for a PR and a review, merged quickly, then deleted.
- Very small teams may even commit straight to trunk. Most teams on GitHub still go through a short PR.

```mermaid
gitGraph
    commit id: "A"
    branch fix-cart-total
    commit id: "small fix"
    checkout main
    merge fix-cart-total
    branch coupon-api
    commit id: "coupon API (flag off)"
    checkout main
    merge coupon-api
    commit id: "B"
    branch coupon-ui
    commit id: "coupon UI (flag off)"
    checkout main
    merge coupon-ui
```

### Feature flags: merge unfinished work safely
Here is the obvious question. If I merge into `main` every day, what about a feature that needs two weeks? Half a coupon feature cannot go to customers.

The answer is a **feature flag** (also called a feature toggle): an on/off switch in the code or in config. The code is merged and even deployed, but the switch stays off, so customers do not see it.

```js
// TE Kart cart page (example)
if (flags.couponBox) {
  showCouponBox();   // new code, merged early, hidden until the flag is on
}
```

```mermaid
flowchart LR
    M["Code merged to main<br/>flag OFF"] --> D["Deployed to production<br/>customers see nothing new"]
    D --> T["Team turns flag ON<br/>for staff only"]
    T --> ON["Flag ON for everyone<br/>on sale day"]
    ON --> CL["Later: remove the flag<br/>and the old code path"]
```

Think of how apps roll out a new feature to some users first while others still see the old screen. A switch decides who sees what. trunkbaseddevelopment.com recommends feature flags in day-to-day development for exactly this reason: they separate "merged" from "released".

Two more things from the same site: teams may cut a release branch from trunk "just in time" and delete it after the release, or skip release branches and "fix forward" on trunk.

### Good fit
- Teams with strong automatic tests that run on every change
- Teams that deploy often and want merge pain to stay small

### Watch out for
- Without good tests, merging daily means breaking `main` daily.
- Old flags pile up. Remove a flag once the feature is fully on.

---

## 4. GitFlow (separate lines for develop, release and hotfix)

### Analogy
A factory with separate assembly lines: one line where new parts are fitted every day, one line where a finished batch is checked and packed, and one emergency line for urgent repairs.

### Where it came from
GitFlow was described in a 2010 blog post, ["A successful Git branching model"](https://nvie.com/posts/a-successful-git-branching-model/). In March 2020 the author added a note at the top. For teams doing continuous delivery of software it says: "I would suggest to adopt a much simpler workflow (like GitHub flow) instead of trying to shoehorn git-flow into your team." So GitFlow is still useful, but for a specific kind of product.

### The branches
| Branch | Lives | Starts from | Merges into | Purpose |
|---|---|---|---|---|
| `main` | forever | - | - | Only released code. Every merge here is a release and gets a tag |
| `develop` | forever | `main` | - | Where finished features come together for the next release |
| `feature/*` | temporary | `develop` | `develop` | One feature |
| `release/*` | temporary | `develop` | `main` and `develop` | Freeze a version, fix small bugs, bump the version number |
| `hotfix/*` | temporary | `main` | `main` and `develop` | Urgent production fix |

```mermaid
gitGraph
    commit id: "init"
    branch develop
    checkout develop
    commit id: "dev work"
    branch feature/wishlist
    checkout feature/wishlist
    commit id: "wishlist"
    checkout develop
    merge feature/wishlist
    branch release/1.0.0
    checkout release/1.0.0
    commit id: "bump version"
    checkout main
    merge release/1.0.0 tag: "v1.0.0"
    checkout develop
    merge release/1.0.0
    checkout main
    branch hotfix/1.0.1
    checkout hotfix/1.0.1
    commit id: "UPI fix"
    checkout main
    merge hotfix/1.0.1 tag: "v1.0.1"
    checkout develop
    merge hotfix/1.0.1
```

### A feature in GitFlow
```bash
git switch -c develop            # one time: create develop from main
git push -u origin develop

git switch -c feature/wishlist develop
# ...commit the wishlist page...
git switch develop
git merge --no-ff feature/wishlist -m "Merge feature/wishlist into develop"
git branch -d feature/wishlist
```
```
Merge made by the 'ort' strategy.
 wishlist.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 wishlist.txt
Deleted branch feature/wishlist (was 6b211ee).
```

In a real team the merge into `develop` also happens through a PR, with `develop` as the PR's base branch. The release and hotfix steps are in section 6. The branch-by-branch rules are on the reference page: [branching-strategy.md](branching-strategy.md).

### Good fit
- Products with planned, numbered releases: mobile apps, desktop software, software that customers install themselves
- Teams that must support more than one released version

### Watch out for
- More branches means more merges and more places to forget a merge.
- For a website that deploys daily, `develop` becomes a waiting room that slows everything down.

---

## 5. Which workflow should you pick?

| Question | GitHub Flow | Trunk-based | GitFlow |
|---|---|---|---|
| Long-lived branches | `main` | `main` (trunk) | `main` + `develop` |
| How long feature branches live | Short (days) | Very short (merge at least daily) | Until the feature is done |
| How releases happen | Deploy `main` after each merge | Deploy trunk often; flags hide unfinished work | Through a `release/*` branch |
| Needs strong automatic tests? | Yes | Yes, the most | Helps, but release branch adds a manual check stage |
| Typical product | Web app, API | Web app with frequent deploys | Mobile or installed software with versions |

Simple advice for a new team: start with GitHub Flow. Move towards trunk-based habits (smaller PRs, feature flags) as your tests get better. Pick GitFlow only when you really ship numbered versions and support older ones.

The full side-by-side comparison and a decision guide are on [branching-strategy.md](branching-strategy.md).

---

## 6. Releases and hotfixes

### Release: getting a version ready
A **release** is a version you hand to users. How it looks depends on the workflow:

| Workflow | How a release is made |
|---|---|
| GitHub Flow | Merge to `main`, deploy, and usually put a tag on that commit (section 7) |
| Trunk-based | Deploy trunk often. Some teams cut a short `release/*` branch from trunk just before a release |
| GitFlow | Create `release/x.y.z` from `develop`, allow only fixes and version bumps there, then merge to `main`, tag, and merge back to `develop` |

### GitFlow release, step by step (TE Kart 1.0.0)
```bash
git switch -c release/1.0.0 develop
# only small fixes and the version bump here, no new features
git commit -m "Bump version to 1.0.0"

git switch main
git merge --no-ff release/1.0.0 -m "Release 1.0.0"
git tag -a v1.0.0 -m "TE Kart 1.0.0: wishlist and coupon code"

git switch develop
git merge --no-ff release/1.0.0 -m "Merge release/1.0.0 back into develop"
git branch -d release/1.0.0
```

Why merge back into `develop`? Any fix made on the release branch (even the version bump) must also reach the next release. If you skip it, `develop` never gets those fixes.

### Hotfix: production is broken now
It is sale day. Customers say UPI payments time out at checkout. You cannot wait for the next planned release.

```mermaid
sequenceDiagram
    participant P as main (production)
    participant H as hotfix/1.0.1
    participant D as develop
    P->>H: branch from the released code
    H->>H: fix UPI timeout, bump version
    H->>P: merge + tag v1.0.1, deploy
    H->>D: merge back so the fix is not lost
```

```bash
git switch -c hotfix/1.0.1 main        # start from what production runs
git commit -m "Fix UPI payment timeout on checkout"
git switch main
git merge --no-ff hotfix/1.0.1 -m "Hotfix 1.0.1"
git tag -a v1.0.1 -m "TE Kart 1.0.1: UPI timeout fix"
git switch develop
git merge --no-ff hotfix/1.0.1 -m "Merge hotfix/1.0.1 back into develop"
git branch -d hotfix/1.0.1
```
The commit and merge output from our run:
```
[hotfix/1.0.1 0da7564] Fix UPI payment timeout on checkout
 2 files changed, 2 insertions(+), 1 deletion(-)
 create mode 100644 payment.txt
...
Merge made by the 'ort' strategy.
 VERSION     | 2 +-
 payment.txt | 1 +
 2 files changed, 2 insertions(+), 1 deletion(-)
...
Deleted branch hotfix/1.0.1 (was 0da7564).
```

The most common hotfix mistake: merging into `main` only. The fix works in production today, and the bug comes back with the next release because `develop` never got the fix.

### Hotfix in GitHub Flow or trunk-based
There is no `develop`, so it is simpler: branch from `main`, fix, PR, merge, deploy. If you keep release branches, the fix lands on `main` first and is copied to the release branch with `git cherry-pick` ([Day 4](../day4-advanced-git/notes.md)).

### Roll back or fix forward?
When a release goes bad you have two choices:
- **Roll back:** go back to the last good version. In Git terms, `git revert` the bad change, or redeploy the previous tag. See [Day 4: revert](../day4-advanced-git/revert.md).
- **Fix forward:** make a quick new fix and release it.

Rolling back is usually faster when you do not yet know the cause. Fixing forward makes sense when the fix is small and clear.

---

## 7. Tags: naming a commit forever

### Analogy
A branch is like a bookmark that moves as you keep reading. A **tag** is like writing "Diwali sale version" on one page with a pen. It stays on that exact page. Tags mark points you want to find again, usually releases.

### Lightweight vs annotated
| | Lightweight tag | Annotated tag |
|---|---|---|
| Create | `git tag qa-passed` | `git tag -a v1.0.1 -m "message"` |
| What Git stores | Just a name pointing at a commit | A separate tag object: tagger name, email, date, message |
| Meant for | Private or temporary labels | Releases |
| Seen by `git describe` by default | No | Yes |

The Git manual puts it plainly: "Annotated tags are meant for release while lightweight tags are meant for private or temporary object labels." Use annotated tags for every release.

### Creating and looking at tags
```bash
git tag                      # list tags
git tag qa-passed            # lightweight tag on the current commit
git tag -l "v1.0.*"          # list tags that match a pattern
git cat-file -t v1.0.1       # what kind of object is this tag?
git cat-file -t qa-passed
```
```
$ git tag
v1.0.0
v1.0.1
$ git tag -l "v1.0.*"
v1.0.0
v1.0.1
$ git cat-file -t v1.0.1
tag
$ git cat-file -t qa-passed
commit
```
`tag` means a real tag object (annotated). `commit` means the lightweight tag is only a name pointing at a commit.

`git show` makes the difference clear. The annotated tag shows who tagged it, when, and why, before the commit:
```
$ git show v1.0.1 --stat
tag v1.0.1
Tagger: Developer A <you@example.com>
Date:   Sat Dec 26 10:12:00 2026 +0530

TE Kart 1.0.1: UPI timeout fix

commit 9fe912403827b418c54b77b9c3201a1f63647f94
Merge: 16056f8 0da7564
Author: Developer A <you@example.com>
Date:   Sat Dec 26 10:11:00 2026 +0530

    Hotfix 1.0.1
...
```
`git show qa-passed --stat` starts straight from `commit 9fe9124...`. No tagger, no message.

To see each tag with its message:
```
$ git tag -n
v1.0.0          TE Kart 1.0.0: wishlist and coupon code
v1.0.1          TE Kart 1.0.1: UPI timeout fix
```

Forgot to tag a release last week? You can tag an older commit by giving its hash at the end:
```bash
git tag -a v0.9.0 -m "Beta for staff" 4a39ffd
```

### Tag names are unique
```
$ git tag -a v1.0.0 -m "dup"
fatal: tag 'v1.0.0' already exists
```
Good. Once a version number is used, it should mean the same code for everyone, forever. If a release was wrong, make a new version (`v1.0.2`). Do not move an old tag that others may already have.

### Pushing tags
`git push` alone does not send tags. You push them on purpose:
```bash
git push origin v1.0.0       # push one tag
git push origin --tags       # push all your tags
```
```
$ git push origin v1.0.0
To ../origin.git
 * [new tag]         v1.0.0 -> v1.0.0
$ git push origin --tags
To ../origin.git
 * [new tag]         qa-passed -> qa-passed
 * [new tag]         v1.0.1 -> v1.0.1
```
Notice that `--tags` also pushed `qa-passed`, a private label we never meant to share. A safer habit:
```bash
git push --follow-tags origin main
```
This pushes the branch plus the annotated tags on the commits being pushed. Lightweight tags stay on your laptop. In our test, `--follow-tags` sent the annotated `v2.0.0` and left the lightweight tag behind:
```
To ../origin.git
   56c8884..74081e3  main -> main
 * [new tag]         v2.0.0 -> v2.0.0
```

To see which tags the remote has:
```
$ git ls-remote --tags origin
9fe912403827b418c54b77b9c3201a1f63647f94	refs/tags/qa-passed
cd58773125e22a7a0ae57721580af09272b1f2cb	refs/tags/v1.0.0
16056f8b30ed900ed252479bef633d77c42cd8f0	refs/tags/v1.0.0^{}
...
```
The `^{}` lines show the commit an annotated tag points to.

### Deleting a tag
Delete it locally and on the remote separately:
```bash
git tag -d qa-passed                   # local
git push origin --delete qa-passed     # remote
```
```
Deleted tag 'qa-passed' (was 9fe9124)
To ../origin.git
 - [deleted]         qa-passed
```

### Where am I? `git describe`
`git describe` names the current commit using the nearest annotated tag:
```
$ git describe
v1.0.1
```
Two commits later (search bar and price filter added):
```
$ git describe
v1.0.1-2-gfe3f842
```
Read it as: "2 commits after `v1.0.1`, at commit `fe3f842`". The `g` stands for Git. Build tools often print this string so you know exactly which code is running. Add `--tags` if you also want lightweight tags considered.

### Looking at old code from a tag
```
$ git switch --detach v1.0.0
HEAD is now at 16056f8 Release 1.0.0
$ git switch -
Previous HEAD position was 16056f8 Release 1.0.0
Switched to branch 'main'
```
`--detach` is needed because a tag is not a branch. You are looking at a fixed point, not working on a line of commits. `git switch -` takes you back to the branch you were on.

---

## 8. GitHub Releases

A tag lives in Git. A **GitHub Release** is a page on GitHub built on top of a tag. From [GitHub's docs on releases](https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases):
- "Releases are based on Git tags, which mark a specific point in your repository's history."
- A release can have release notes, written by you or generated automatically.
- You can attach files (for example a built app). Each file must be under 2 GiB.
- GitHub adds a ZIP and a tarball of the source code at that tag.
- Only people with write permission can manage releases. Anyone with read access can view them.

You create one from the repo page: **Releases** → **Draft a new release** → choose a tag (existing, or type a new one) → write notes → **Publish release**.

```mermaid
flowchart LR
    C["Commit on main"] --> T["Tag v1.0.1<br/>(Git)"]
    T --> R["GitHub Release v1.0.1<br/>notes + files + source zip"]
    style T fill:#1f6feb,color:#fff
    style R fill:#238636,color:#fff
```

---

## 9. Semantic versioning (SemVer)

### Analogy
A version number is a promise to the people who use your software. Think of the UPI app on your phone. A small update that fixes a crash should not suddenly change how payments work. A big change that breaks old behaviour deserves a clear warning. SemVer turns that promise into three numbers.

### The rules
The format is `MAJOR.MINOR.PATCH`, for example `2.1.3`. From [semver.org](https://semver.org/) (version 2.0.0 of the spec), increment the:
- **MAJOR** version when you make incompatible API changes
- **MINOR** version when you add functionality in a backward compatible manner
- **PATCH** version when you make backward compatible bug fixes

"Backward compatible" means: things that worked before still work after the update.

```mermaid
flowchart LR
    M["MAJOR 2<br/>breaking change"] --- N["MINOR 1<br/>new feature,<br/>nothing breaks"] --- P["PATCH 3<br/>bug fix only"]
    style M fill:#f85149,color:#fff
    style N fill:#d29922,color:#fff
    style P fill:#3fb950,color:#fff
```

When you bump a number, the numbers to its right go back to zero:

| Current | What changed in TE Kart | Next version |
|---|---|---|
| `1.0.0` | Fixed UPI timeout | `1.0.1` |
| `1.0.1` | Added wishlist sharing (old features unchanged) | `1.1.0` |
| `1.1.0` | Order API now needs a login token; old mobile apps stop working | `2.0.0` |

### A few more rules from semver.org
- **`0.y.z` is for early development.** "Anything MAY change at any time." The spec suggests starting at `0.1.0`.
- **Pre-releases** add a hyphen: `1.0.0-alpha`, `1.0.0-alpha.1`. A pre-release comes before the normal version, so `1.0.0-alpha` is older than `1.0.0`.
- **The `v` prefix.** The SemVer FAQ says "v1.2.3" is not itself a semantic version, but prefixing with `v` is common. The tag name is `v1.2.3`, the version is `1.2.3`. This is why tags look like `v1.0.1`.

---

## 10. Git in CI/CD

### Analogy
A motion-sensor light. You walk in, the light comes on. Nobody presses a switch. In a team repo, you push code or open a PR, and checks start running on their own.

### Two words first
- **CI (continuous integration):** every change is built and tested automatically, so problems show up within minutes.
- **CD (continuous delivery or deployment):** after the tests pass, the same pipeline can package the app and deploy it.

A **pipeline** is the list of automatic steps. GitHub Actions is GitHub's own tool for running them. The CI/CD module teaches it properly. Today we only need the link with Git.

### What starts a pipeline
Git events. The two most common:
- A **push** to a branch, for example to `main`
- A **pull request** being opened or updated

```mermaid
sequenceDiagram
    participant Dev as You
    participant GH as GitHub
    participant CI as Pipeline
    Dev->>GH: git push / open PR
    GH->>CI: event: push or pull_request
    CI->>CI: install, build, test
    CI-->>GH: status check: pass or fail
    GH-->>Dev: green tick or red cross on the PR
```

In GitHub Actions, the trigger is written at the top of a workflow file. Just so you recognise it when you see it (this example comes from GitHub's docs on [events that trigger workflows](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows)):
```yaml
on:
  push:
    branches:
      - main
  pull_request:
```
By default, `pull_request` runs when a PR is opened, reopened, or when its branch gets new commits.

### Status checks and required status checks
Each automatic check reports back to the PR as a **status check**. From [GitHub's docs](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/about-status-checks): "Status checks show whether commits meet the conditions set for a repository." You see them at the bottom of the PR and in its **Checks** tab.

A **required status check** is one that must pass before the PR can be merged. You turn it on in the same place you protect `main` (a ruleset or branch protection, [Day 4](../day4-advanced-git/notes.md)). Once it is on, a red cross means the merge button stays blocked, even for someone in a hurry on sale day (unless an admin has set the rule to allow them to bypass it).

There is one more option worth knowing: requiring the branch to be **up to date** with `main` before merging. It means the tests ran against the latest `main`, not an old copy. The cost is more pipeline runs, because every PR must be updated whenever `main` moves.

> Next stop for this topic: the [CI/CD module](https://github.com/siva9800/learn-cicd), where you write these pipelines yourself.

---

## 11. Commit message conventions

On Day 1 you wrote short messages. In a team, the history is read by others: reviewers, the person debugging a bug at night, and you after six months. Good messages save their time.

### The shape of a good message
```
Reject expired coupon codes at checkout          <- subject line

Customers could apply a Diwali coupon after      <- body: what and why
the sale ended. The cart now checks the expiry
date before applying the discount.
```

The Git manual suggests a subject of "no more than 50 characters", then a blank line, then a fuller description. The first line is used everywhere: `git log --oneline`, PR titles, GitHub's commit list.

Rules most teams follow:
1. **Subject:** short, says what the commit does. Write it like a command: "Add", "Fix", "Remove" (think "this commit will... add coupon box").
2. **No full stop** at the end of the subject.
3. **Blank line** between subject and body.
4. **Body:** explain why the change was needed. The diff already shows how.

`-m` twice gives you a subject and a body without opening an editor:
```bash
git commit -m "Reject expired coupon codes at checkout" \
  -m "Customers could apply a Diwali coupon after the sale ended. The cart now checks the expiry date before applying the discount."
```
```
$ git log -1
commit 24026a3fc1c30be2af3286c09eb5e5946e963912
Author: Developer A <you@example.com>
Date:   Sat Dec 26 10:17:00 2026 +0530

    Reject expired coupon codes at checkout

    Customers could apply a Diwali coupon after the sale ended. The cart now checks the expiry date before applying the discount.
```

| Weak message | Better message |
|---|---|
| `fixed stuff` | `Fix UPI timeout on slow networks` |
| `changes` | `Add wishlist share button` |
| `final final 2` | `Remove debug logs from checkout` |

### Conventional Commits (optional)
Some teams add a type in front of the subject. This format is called [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) (spec version 1.0.0):
```
<type>[optional scope]: <description>
```
```
$ git log --oneline -3
74bd1e0 feat(cart): show coupon savings in order summary
24026a3 Reject expired coupon codes at checkout
fe3f842 Add price filter
```
The spec links the types to SemVer:
- `fix:` is a bug fix, so a PATCH release
- `feat:` is a new feature, so a MINOR release
- A `BREAKING CHANGE:` footer, or a `!` after the type (`feat!:`), is a MAJOR release

Other common types are `docs`, `test`, `refactor`, `ci`, `chore`. Because the format is fixed, tools can read the history and suggest the next version number or write release notes. Use it if your team agrees to. Do not mix styles in one repo.

---

## 12. Repository hygiene

Clean habits keep a repo easy to work in, like a shop where every shelf is labelled.

### Delete branches after merge
Which of my branches are already merged into the branch I am on?
```
$ git branch --merged
  feature/old-banner
* main
$ git branch --no-merged
  develop
  experiment/dark-mode
```
Branches in the `--merged` list are safe to delete:
```
$ git branch -d feature/old-banner
Deleted branch feature/old-banner (was f85a130).
```
Git protects unmerged work. `-d` refuses:
```
$ git branch -d experiment/dark-mode
error: the branch 'experiment/dark-mode' is not fully merged
hint: If you are sure you want to delete it, run 'git branch -D experiment/dark-mode'
```
Use `-D` only when you really want to throw that work away. (If you do it by mistake, Day 6 shows how `reflog` gets it back.)

On GitHub, a repo admin can tick **Automatically delete head branches** under **Settings → General → Pull Requests**. Then the PR's branch is deleted on GitHub as soon as the PR is merged ([GitHub docs](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-the-automatic-deletion-of-branches)).

### Clean up remote-tracking branches
When a teammate deletes a branch on GitHub, your laptop still shows `origin/that-branch` until you prune:
```
$ git fetch origin
$ git branch -r
  origin/HEAD -> origin/main
  origin/develop
  origin/feature/search-ui
  origin/main
$ git fetch --prune
From ../origin
 - [deleted]         (none)     -> origin/feature/search-ui
```
A plain `git fetch` did not remove it. `--prune` did. To prune on every fetch:
```bash
git config --global fetch.prune true
```

### Keep PRs small
Ask yourself: would you rather review 40 changed lines or 4,000? A reviewer can read a small PR line by line. A huge one usually gets a quick scroll and an approval. Small PRs also stay open for less time, so they meet fewer conflicts. One PR, one purpose.

### `.gitignore` from the first commit
Build output, `node_modules/`, log files, `.env` files: list them in `.gitignore` ([Day 1](../day1-fundamentals/notes.md)) before your first commit.

### Never commit secrets
Passwords, API keys, tokens and private keys do not belong in Git. Deleting the file in a later commit does not help: the secret is still in history, and anyone with the repo can read old commits. If a secret was pushed, treat it as leaked: revoke or change it first, then clean up. Day 6 shows a hook that stops such commits on your laptop.

### CODEOWNERS (short mention)
A `CODEOWNERS` file lists who owns which part of the code. From [GitHub's docs](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners):
- It can live in `.github/`, the repo root, or `docs/`. GitHub uses the first one it finds in that order.
- "Code owners are automatically requested for review when someone opens a pull request that modifies code that they own."
- With "Require review from Code Owners" turned on, an owner's approval is needed to merge.

```text
# .github/CODEOWNERS
# The last matching line wins.
*              @your-org/core-team
/payments/     @your-org/payments-team
```

---

## Common Mistakes
1. **Picking GitFlow for a small web team.** You get `develop`, release branches and double merges with nothing to gain. Start with GitHub Flow.
2. **Merging a hotfix into `main` only.** The bug comes back in the next release. Always merge back into `develop` (or cherry-pick into open release branches).
3. **Long-lived feature branches.** Three weeks away from `main` means a painful merge. Merge small pieces behind a feature flag.
4. **Thinking `git push` sends tags.** It does not. Use `git push origin <tag>` or `--follow-tags`.
5. **Moving or reusing a published tag.** Everyone who fetched it now has a different `v1.0.0` from you. Make a new version instead.
6. **Lightweight tags for releases.** No date, no author, no message, and `git describe` ignores them. Use `-a`.
7. **Bumping MINOR for a breaking change.** Users upgrade expecting nothing to break. Breaking change means MAJOR.
8. **Merging with a red status check** "because it is only one test". Make checks required so this cannot happen.
9. **Removing a leaked secret with a new commit and calling it done.** It is still in history. Revoke the secret.

---

## Quick Self-Check
1. How many long-lived branches does GitHub Flow have? GitFlow?
2. In trunk-based development, how do you merge a feature that is only half ready?
3. A hotfix branch starts from which branch? Where must it be merged in GitFlow?
4. What is the difference between `git tag v1.0` and `git tag -a v1.0 -m "..."`?
5. You ran `git push`. Is your new tag on GitHub?
6. `git describe` prints `v2.3.0-4-g1a2b3c4`. What does it mean?
7. TE Kart is at `1.4.2`. You add a new "Buy again" button and nothing old changes. Next version?
8. What starts a CI pipeline in GitHub?
9. What is a required status check?
10. Why is "delete the secret in the next commit" not enough?

<details>
<summary>Answers</summary>

1. GitHub Flow: one (`main`). GitFlow: two (`main` and `develop`).
2. Merge it behind a feature flag that is turned off.
3. From `main`. It merges into `main` (with a new tag) and back into `develop`.
4. The first is lightweight (just a name). The second is annotated (a tag object with tagger, date and message). Use annotated for releases.
5. No. Push it with `git push origin v1.0` or `git push --follow-tags origin main`.
6. Four commits after the tag `v2.3.0`, at commit `1a2b3c4`.
7. `1.5.0` (MINOR, and PATCH resets to 0).
8. A Git event such as a push to a branch or a pull request being opened or updated.
9. A check that must pass before the PR can be merged, set in a ruleset or branch protection.
10. The secret is still in the old commits. Anyone with the repo can read them. Revoke or rotate the secret.

</details>

---

## Hands-On Lab

You can do the whole lab on your laptop. We create a bare repository to act as "GitHub". A **bare** repository is a repo with only the `.git` data and no working files. It is what a server stores.

### Part A: practice remote and GitHub Flow
```bash
mkdir day5-lab && cd day5-lab
git init --bare origin.git          # pretend GitHub
git init te-kart && cd te-kart
git remote add origin ../origin.git
echo "TE Kart shop" > README.md
git add . && git commit -m "Initial commit"
git push -u origin main

git switch -c feature/coupon-code
echo "coupon box" > coupon.txt
git add . && git commit -m "Add coupon code box on cart page"
git push -u origin feature/coupon-code
# pretend the PR was approved:
git switch main
git merge --no-ff feature/coupon-code -m "Merge pull request #1 from feature/coupon-code"
git push origin main
git branch -d feature/coupon-code
git push origin --delete feature/coupon-code
git log --oneline --graph
```
If `git init` made a branch called `master`, run `git config --global init.defaultBranch main` and start again.

### Part B: release and tag
```bash
git tag -a v1.0.0 -m "TE Kart 1.0.0: coupon code"
git show v1.0.0 --stat
git push --follow-tags origin main
git ls-remote --tags origin
```

### Part C: hotfix with GitFlow
```bash
git switch -c develop && git push -u origin develop
git switch -c hotfix/1.0.1 main
echo "fix: UPI timeout" > payment.txt
git add . && git commit -m "Fix UPI payment timeout on checkout"
git switch main && git merge --no-ff hotfix/1.0.1 -m "Hotfix 1.0.1"
git tag -a v1.0.1 -m "TE Kart 1.0.1: UPI timeout fix"
git switch develop && git merge --no-ff hotfix/1.0.1 -m "Merge hotfix/1.0.1 back into develop"
git branch -d hotfix/1.0.1
git log --oneline --graph --all
```
Check: does `develop` contain `payment.txt`? It should.

### Part D: describe and clean up
```bash
git switch main
echo "search" > search.txt && git add . && git commit -m "Add search bar"
git describe                 # expect v1.0.1-1-g<hash>
git tag lab-temp             # a private lightweight tag
git tag -d lab-temp
git branch --merged
git fetch --prune
```

### Part E (optional, on GitHub)
1. In one of your own repos, create a release from the `v1.0.0` tag with short notes.
2. Add `.github/CODEOWNERS` with `* @your-username` and open a PR. Notice who is asked to review.

---

## End of Day 5 Summary
- A workflow is a team agreement about branches. **GitHub Flow**: one `main`, short branches, PRs. **Trunk-based**: merge small changes at least daily, hide unfinished work behind feature flags. **GitFlow**: `main` + `develop`, with release and hotfix branches, for numbered releases.
- A release gets an **annotated tag**. A hotfix starts from what production runs and must reach every branch that will be released next.
- `git push` does not push tags. `git describe` tells you where you are relative to the last tag.
- A **GitHub Release** is built on a tag and adds notes and files.
- **SemVer**: breaking change → MAJOR, new feature → MINOR, bug fix → PATCH.
- A push or PR triggers **CI**. **Required status checks** stop red builds from being merged.
- Good commit subject lines, small PRs, deleted branches, no secrets.

Reference page for picking a workflow: [branching-strategy.md](branching-strategy.md)

Next → [**Bonus: Git Power Tools**](../day6-power-tools/notes.md) (reflog, bisect, hooks, stash and the "Help, I..." cheat sheet)
