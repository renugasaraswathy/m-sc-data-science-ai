---
title: "Lesson 1: Git and GitHub Basics"
---

[Data Stores & Pipelines](../../index.md) → <span class="week-crumb">Week 12: CI/CD for Data Pipelines</span> → Lesson 1: Git and GitHub Basics

---

# Git and GitHub Basics

*Version control is the safety net for a data pipeline: every change is tracked, reversible and easy to share. It is the foundation for CI/CD in the next lessons.*

## Key Concepts

### Version control
- A **version control system (VCS)** records changes to files over time. Added note: the transcript says "BCS"; the term is VCS.
- Why it matters when you work with other engineers, analysts and business users:

| Benefit | Meaning |
|---|---|
| **History** | See who changed what and when |
| **Collaboration** | Many people work on one code base without overwriting each other |
| **Branching and merging** | Parallel work, then combine |
| **Rollback** | If something breaks in production, return to a stable version |

- Without it you end up with files like `final_v2_new_latest.py` and no idea which is real. With Git every change is a **commit**: a timestamped snapshot with a note. Analogy: a contract edited by Bob, then Alice ("edited section 3"), then John; each edit has a version note and goes through **approval** (a pull request) before it becomes the main version.

```mermaid
gitGraph
    commit id: "main"
    branch feature-1
    commit id: "dev 1 work"
    checkout main
    branch feature-2
    commit id: "dev 2 work"
    checkout main
    merge feature-1
    checkout feature-2
    merge main
    checkout main
    merge feature-2
```

- Flow in the lesson: developer 1 finishes feature branch 1 and merges to main; developer 2 **pulls the latest main into feature 2**, merges, then raises a **pull request (PR)** to merge feature 2. Each merged PR gets a **unique ID** recording the changes, the author, the files and lines, and old vs new content, so a bad merge can be rolled back.

### Git and GitHub
| | Git | GitHub |
|---|---|---|
| What | A **distributed** version control system | A **cloud hosting platform** for Git repositories |
| Analogy | The engine | The garage where projects are stored |
| Gives you | Local full copy with history, fast local operations, works offline, no history lost if the server dies | Remote repos, **pull requests**, **code reviews**, issue tracking, **CI/CD integrations** |

- Distributed = every developer holds the **whole repository and its history**, not just the latest version. Alternatives to GitHub: GitLab, Bitbucket, Azure Repos.

### Core vocabulary
| Term | Meaning |
|---|---|
| Repository (repo) | Project folder tracked by Git |
| Commit | Snapshot of your changes |
| Staging area | Chooses exactly which changes go into the next commit |
| Branch | Independent line of work (a feature, a bug fix, data cleaning) |
| Merge | Combine one branch into another |
| Remote | The GitHub-hosted version of the repo |
| Clone | Copy a remote repo to your machine |
| Push / pull | Send changes to / fetch changes from the remote |

```bash
git init                      # start tracking a folder
git clone <url>               # copy a remote repo
git status                    # what changed?
git add <file>                # stage changes
git commit -m "message"       # save a snapshot
git push                      # send to GitHub
git pull                      # get the latest from GitHub
git branch / git checkout     # create or switch branches
git merge <branch>            # combine branches
```

### Collaboration workflow
```mermaid
flowchart LR
    A["Clone or fork<br/>(you are on main)"] --> B["Create a feature branch"] --> C["Edit, commit, push"] --> D["Open a pull request"] --> E["Code review<br/>suggest fixes, approve"] --> F["Merge into main"] --> G["Ready for deployment"]
```

- Never work on main directly. Reviewers check standards and logic.
- Added note: "fork" is a GitHub feature (copy someone's repo into your account); `git clone` is the Git command. The lesson says "git fork or git clone".
- **Data pipeline example:** the team needs a new Airflow DAG for a marketing pipeline. Create it in a feature branch, push, open a PR, a teammate reviews, it is merged and is ready for deployment.
- The lesson's demo: create a repo, make commits, push to GitHub, simulate a PR.

### Summary
Git tracks every change as a commit; branches isolate work; pull requests add review before merging; GitHub hosts it all and connects to CI/CD, covered next in [CI/CD in Data Engineering](lesson-02-cicd-in-data-engineering.md).
