---
title: "Docs-as-code with Hugo, episode 6: Stop pushing to main, branches and pull requests"
linkTitle: "Branches and pull requests"
description: "Put changes on a branch, open a pull request with the GitHub CLI, let the checks catch a real mistake, then squash and merge."
weight: 70
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

Everything I push to main goes live in about a minute. That's great until I push a mistake. In the series finale I put three draft pages on a branch, open a pull request with the GitHub CLI, and let the checks catch a real mistake: Vale flags a lowercase `lvm` in a page title. I fix it on the branch, watch the checks go green, then squash and merge, and main never sees the error.

## Watch the video

{{< youtube rqYibFiyNGo >}}

[Watch Episode 6 on YouTube](https://www.youtube.com/watch?v=rqYibFiyNGo)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- Episode 6: Branches and pull requests (this page)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=rqYibFiyNGo&t=0s) Cold open
- [0:12](https://www.youtube.com/watch?v=rqYibFiyNGo&t=12s) Intro
- [0:25](https://www.youtube.com/watch?v=rqYibFiyNGo&t=25s) The pull request loop
- [0:38](https://www.youtube.com/watch?v=rqYibFiyNGo&t=38s) Where we are
- [0:49](https://www.youtube.com/watch?v=rqYibFiyNGo&t=49s) Make a branch
- [1:24](https://www.youtube.com/watch?v=rqYibFiyNGo&t=84s) Commit on the branch
- [1:58](https://www.youtube.com/watch?v=rqYibFiyNGo&t=118s) Push the branch
- [2:42](https://www.youtube.com/watch?v=rqYibFiyNGo&t=162s) Open a pull request
- [3:13](https://www.youtube.com/watch?v=rqYibFiyNGo&t=193s) Watch the checks
- [3:24](https://www.youtube.com/watch?v=rqYibFiyNGo&t=204s) Red is good
- [3:49](https://www.youtube.com/watch?v=rqYibFiyNGo&t=229s) Read the error
- [4:04](https://www.youtube.com/watch?v=rqYibFiyNGo&t=244s) Fix it on the branch
- [4:59](https://www.youtube.com/watch?v=rqYibFiyNGo&t=299s) Checks pass
- [5:24](https://www.youtube.com/watch?v=rqYibFiyNGo&t=324s) The pull request on GitHub
- [6:11](https://www.youtube.com/watch?v=rqYibFiyNGo&t=371s) Squash and merge
- [6:36](https://www.youtube.com/watch?v=rqYibFiyNGo&t=396s) One commit on main
- [6:52](https://www.youtube.com/watch?v=rqYibFiyNGo&t=412s) Merged isn't published
- [7:20](https://www.youtube.com/watch?v=rqYibFiyNGo&t=440s) Recap
- [7:37](https://www.youtube.com/watch?v=rqYibFiyNGo&t=457s) That's the series

## The whole loop

Every command from the episode, in order:

```bash
git switch -c add-draft-labs
git add content/docs/tools/rsync content/docs/labs
git commit -m "Add draft pages: rsync, grow an LVM volume, rotate logs"
git push -u origin add-draft-labs
gh pr create --fill
gh pr checks --watch
gh run view <id> --log-failed | grep -i error
git commit -am "Capitalize LVM in title" && git push
gh pr view --web
gh pr merge --squash --delete-branch
git log --oneline -3
```

## The idea

Work on a **branch**, open a **pull request (PR)**, let Lint check it, then merge. `main` (and the live site) only change after the checks.

| Event | Lint | Deploy |
| --- | --- | --- |
| Push to a branch | No | No |
| Open / update a PR | ✓ (`on: pull_request`) | No |
| Merge into `main` | ✓ | ✓ **live** |

First done 2026-11-28: PR #2, "Use present tense in callout test error example" (fixed the Vale `will` warning).

**Lesson from PR #2:** the merge happened before the PR's Lint run finished. It passed anyway, but nothing forced the wait. See H6.5 Branch protection.

## Make a branch

Always branch from an up-to-date `main`.

| Command | What it tells you |
| --- | --- |
| `git switch main && git pull --ff-only` | Get on main and bring it up to date |
| `git switch -c <name>` | Create a new branch and switch to it |
| `git branch` | List local branches, `*` = the one you're on |
| `git switch <name>` | Move between existing branches |

Name branches for the change: `fix-callout-will`, `add-lvm-lab`. Older guides use `git checkout -b`, which does the same as `git switch -c`.

### `git switch -c`

Fresh main, then a new branch.

```bash
git switch main && git pull --ff-only && git switch -c fix-callout-will && git branch
```

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git switch main && git pull --ff-only && git switch -c fix-callout-will && git branch
Already on 'main'
Your branch is up to date with 'origin/main'.
Already up to date.
Switched to a new branch 'fix-callout-will'
* fix-callout-will
  main
```

## Change, lint, push the branch

Same edit loop as Section 2, just on the branch.

| Command | What it tells you |
| --- | --- |
| `git diff` | See exactly what changed before committing |
| `make lint` | Same checks the PR will run |
| `git commit -am "..."` | Commit all changes to tracked files (`-a`) with a message |
| `git push -u origin <branch>` | First push of a branch; `-u` links it so later it's just `git push` |

Pushing a branch triggers **nothing** in Actions: both workflows only listen to `main` pushes and PRs.

### `git diff (branch change)`

Make the change, review it, lint it.

```bash
sed -i 's/this will delete data/this deletes data/' content/docs/contribute/callout-test/_index.md && git diff && make lint
```

`-` lines removed, `+` lines added, the rest is context. The Vale warning from make lint is gone: 0 warnings.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ sed -i 's/this will delete data/this deletes data/' content/docs/contribute/callout-test/_index.md && git diff && make lint
diff --git a/content/docs/contribute/callout-test/_index.md b/content/docs/contribute/callout-test/_index.md
index 427facb..b6bbc81 100644
--- a/content/docs/contribute/callout-test/_index.md
+++ b/content/docs/contribute/callout-test/_index.md
@@ -18,7 +18,7 @@ weight: 99
 {{</* /callout */>}}

 {{</* callout type="error" */>}}
-  **Error:** this will delete data. There is no undo.
+  **Error:** this deletes data. There is no undo.
 {{</* /callout */>}}

 {{</* callout type="important" */>}}
vale content/
✔ 0 errors, 0 warnings and 0 suggestions in 49 files.
npx --yes markdownlint-cli2 "content/**/*.md"
markdownlint-cli2 v0.24.2 (markdownlint v0.42.2)
Finding: content/**/*.md !public/** !node_modules/**
Linting: 49 files
Summary: 0 issues in 0 files
```

### `git push -u origin`

Commit, then publish the branch to GitHub.

```bash
git commit -am "Use present tense in callout test error example" && git push -u origin fix-callout-will
```

`[new branch]` = it now exists on GitHub. GitHub even prints the link to open a PR in the browser.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git commit -am "Use present tense in callout test error example" && git push -u origin fix-callout-will
[fix-callout-will b359aff] Use present tense in callout test error example
 1 file changed, 1 insertion(+), 1 deletion(-)
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 20 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 577 bytes | 577.00 KiB/s, done.
Total 7 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
remote:
remote: Create a pull request for 'fix-callout-will' on GitHub by visiting:
remote:      https://github.com/ThrownWolfCon/thrown-home-labbing/pull/new/fix-callout-will
remote:
To https://github.com/ThrownWolfCon/thrown-home-labbing.git
 * [new branch]      fix-callout-will -> fix-callout-will
branch 'fix-callout-will' set up to track 'origin/fix-callout-will'.
```

## Open the PR and watch checks

Open the PR, then let the checks finish **before** merging.

| Command | What it tells you |
| --- | --- |
| `gh pr create --fill` | Open a PR; title/body from the commit message |
| `gh pr checks --watch` | Live status of the PR's checks |
| `gh pr view --web` | Open the PR in the browser |
| `gh pr list` | Open PRs on the repo |

Gotcha: run `gh pr checks` right after creating the PR and GitHub hasn't queued anything yet. Wait about 5 seconds, or run it again.

### `gh pr create --fill`

Open a pull request from the current branch.

```bash
gh pr create --fill
```

PR number is in the URL (#2). Every later push to the same branch updates the PR and re-runs Lint.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh pr create --fill
Creating pull request for fix-callout-will into main in ThrownWolfCon/thrown-home-labbing

https://github.com/ThrownWolfCon/thrown-home-labbing/pull/2
```

### `gh pr checks --watch`

Watch the PR's checks live.

```bash
gh pr checks --watch
```

This is the race: it ran a second after the PR opened, before Lint was queued. Lint *did* run (20s, passed: see `gh run list` after the merge), but this command missed it. Run it again after a few seconds and you get one line per job: Prose (Vale), Markdown (markdownlint), Hugo build.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh pr checks --watch
no checks reported on the 'fix-callout-will' branch
```

## Merge and clean up

Merge, delete the branch, confirm Deploy ran.

| Command | What it tells you |
| --- | --- |
| `gh pr merge --squash --delete-branch` | Squash the branch into one commit on main, delete the branch locally and on GitHub, switch to main and pull |
| `gh pr merge --merge` | Keep every branch commit plus a merge commit |
| `gh pr merge --rebase` | Replay branch commits onto main, no merge commit |
| `git log --oneline -3` | Last 3 commits on main |

Squash is the tidy choice for small docs changes: one commit on `main` per PR, with `(#N)` added.

### `gh pr merge --squash --delete-branch`

Merge the PR, clean up, show history.

```bash
gh pr merge --squash --delete-branch && git log --oneline -3
```

`gh` already switched to main and pulled, so a separate `git switch main && git pull` just says "Already up to date". `b8d6c8b ... (#2)` is the squashed commit.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh pr merge --squash --delete-branch && git log --oneline -3
✓ Squashed and merged pull request ThrownWolfCon/thrown-home-labbing#2 (Use present tense in callout test error example)
remote: Enumerating objects: 13, done.
remote: Counting objects: 100% (13/13), done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 7 (delta 4), reused 6 (delta 4), pack-reused 0 (from 0)
Unpacking objects: 100% (7/7), 1.19 KiB | 1.19 MiB/s, done.
From https://github.com/ThrownWolfCon/thrown-home-labbing
 * branch            main       -> FETCH_HEAD
   90899fe..b8d6c8b  main       -> origin/main
Updating 90899fe..b8d6c8b
Fast-forward
 content/docs/contribute/callout-test/_index.md | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)
✓ Deleted local branch fix-callout-will and switched to branch main
✓ Deleted remote branch fix-callout-will
b8d6c8b (HEAD -> main, origin/main, origin/HEAD) Use present tense in callout test error example (#2)
90899fe Add lab and default archetypes
7fa922c Fix markdownlint errors in callout test page
```

### `gh run list (after merge)`

The PR's Lint run, then main's Lint and Deploy.

```bash
gh run list --limit 3
```

Bottom: Lint on the PR (`pull_request`, branch `fix-callout-will`), passed. Top two: the merge changed `main`, so Lint and Deploy run again (`push`). Rerun until no `*`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh run list --limit 3
STATUS  TITLE                     WORKFLOW  BRANCH            EVENT         ID           ELAPSED  AGE
*       Use present tense in ...  Deploy    main              push          46229808471  0s       less than a mi...
*       Use present tense in ...  Lint      main              push          46229808466  0s       less than a mi...
✓       Use present tense in ...  Lint      fix-callout-will  pull_request  46229733438  20s      about 1 minute...
```

## Branch protection

Right now checks are **advisory**: you can merge a PR while Lint is still running, or even failing. PR #2 merged before its Lint run finished.

**Branch protection** (a "ruleset" on GitHub) makes `main` refuse merges until the required checks pass, and refuses direct pushes, so every change goes through a PR.

| Setting | Effect |
| --- | --- |
| Require a pull request before merging | No more `git push` straight to main |
| Require status checks to pass | Pick the Lint jobs: Prose (Vale), Markdown (markdownlint), Hugo build |
| Allow auto-merge (repo setting) | `gh pr merge --auto --squash` merges by itself once checks go green |

Where: repo **Settings → Rules → Rulesets → New branch ruleset**, target `main`.

*Not set up yet on Thrown Home Labbing.* Trade-off for a solo repo: safer, but quick fixes need a PR too. Repo admins can be allowed to bypass.

## Next steps

- That's the series. Start over from the [primer](../primer/), or put it to work on a lab: [layer-by-layer network troubleshooting](../../labs/networking/layered-troubleshooting/).
