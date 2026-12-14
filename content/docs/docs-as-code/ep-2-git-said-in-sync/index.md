---
title: "Docs-as-code with Hugo, episode 2: Git said \"in sync.\" Here's how to check"
linkTitle: "Git said in sync. Here's how to check"
description: "Sync with GitHub the right way before you edit, preview locally, learn what a page is made of, and lint like the pipeline does."
weight: 30
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

Before editing my Hugo site I sync with GitHub the right way (git fetch first, then git status), preview locally with make serve, look at what a page is made of, and run the same lint checks my GitHub pipeline runs.

## Watch the video

{{< youtube WACIKbrIDo8 >}}

[Watch Episode 2 on YouTube](https://www.youtube.com/watch?v=WACIKbrIDo8)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- Episode 2: Git said in sync. Here's how to check (this page)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=WACIKbrIDo8&t=0s) Intro
- [0:07](https://www.youtube.com/watch?v=WACIKbrIDo8&t=7s) The safe edit loop
- [0:17](https://www.youtube.com/watch?v=WACIKbrIDo8&t=17s) git fetch and git status -sb
- [0:49](https://www.youtube.com/watch?v=WACIKbrIDo8&t=49s) Last week, git status lied
- [1:00](https://www.youtube.com/watch?v=WACIKbrIDo8&t=60s) git log and git pull --ff-only
- [1:34](https://www.youtube.com/watch?v=WACIKbrIDo8&t=94s) Preview: make help and make serve
- [2:12](https://www.youtube.com/watch?v=WACIKbrIDo8&t=132s) Anatomy of a page
- [2:59](https://www.youtube.com/watch?v=WACIKbrIDo8&t=179s) A relative path mistake
- [3:20](https://www.youtube.com/watch?v=WACIKbrIDo8&t=200s) Front matter
- [3:37](https://www.youtube.com/watch?v=WACIKbrIDo8&t=217s) make lint
- [4:03](https://www.youtube.com/watch?v=WACIKbrIDo8&t=243s) Lint one folder
- [4:28](https://www.youtube.com/watch?v=WACIKbrIDo8&t=268s) Commit and push (nothing to commit)

## The idea

The edit loop on **Thrown Home Labbing** (`~/thrown-home-labbing`):

**sync → `make serve` → edit → `make lint` → commit → push → pipeline → live**

One working copy only: `~/thrown-home-labbing`. The old `~/Documents/ThrownHomeLabbing-GitHub` clone was deleted on 2026-11-28 after checking it had no stashes or commits that were not pushed yet.

## Sync before you edit

Two clones drifted apart once. Always check what GitHub has before you edit.

| Command | What it tells you |
| --- | --- |
| `git fetch` | Download what's new on GitHub (changes nothing in your files) |
| `git status -sb` | Branch, `[behind N]` / `[ahead N]`, and your uncommitted changes |
| `git log --oneline main..origin/main` | The commits you're missing |
| `git diff --stat main origin/main` | Which files those commits touch |
| `git pull --ff-only` | Bring them in, refusing to merge if histories split |

Gotcha: `git status` only knows what GitHub looked like at the last `fetch`. It said `main...origin/main` (in sync) while actually 4 commits behind.

### `git fetch`

Download what's new on GitHub, touch nothing locally.

```bash
git fetch
```

`ef7784e..94663cd` = GitHub's `main` moved forward. Your files are untouched until you pull.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git fetch
remote: Enumerating objects: 38, done.
remote: Counting objects: 100% (38/38), done.
remote: Compressing objects: 100% (11/11), done.
remote: Total 30 (delta 17), reused 28 (delta 15), pack-reused 0 (from 0)
Unpacking objects: 100% (30/30), 2.81 KiB | 480.00 KiB/s, done.
From https://github.com/ThrownWolfCon/thrown-home-labbing
   ef7784e..94663cd  main       -> origin/main
```

### `git status -sb`

Branch, ahead/behind, and uncommitted changes.

```bash
git status -sb
```

`[behind 4]` = 4 commits on GitHub you don't have. `M` = modified, not committed. `??` = untracked (git has never seen it). Untracked = not backed up anywhere.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git status -sb
## main...origin/main [behind 4]
 M .vale/styles/config/vocabularies/Thrown/accept.txt
?? content/docs/career/
```

### `git log main..origin/main`

The commits you're missing.

```bash
git log --oneline main..origin/main
```

`A..B` = commits in B that aren't in A. Flip it (`origin/main..main`) to see commits you haven't pushed.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git log --oneline main..origin/main
94663cd (origin/main, origin/HEAD) more playing again
d4fe18d more playing
17fd97e playing
954cbf8 playing
```

### `git diff --stat main origin/main`

Which files the missing commits touch.

```bash
git diff --stat main origin/main
```

None of these overlap your local changes (`accept.txt`, `career/`), so the pull is safe.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git diff --stat main origin/main
 content/docs/contribute/callout-test/_index.md         | 76 +++++++++++++++++++++++++++++++++++++++++++++++++++++
 content/docs/labs/linux/debug-failing-service/index.md |  2 +-
 2 files changed, 77 insertions(+), 1 deletion(-)
```

### `git pull --ff-only`

Bring GitHub's commits in, never create a merge.

```bash
git pull --ff-only
```

**Fast-forward** = your branch just slid forward to match GitHub. Uncommitted work stays put. If it refuses, histories have split: stop and look before merging.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git pull --ff-only
Updating ef7784e..94663cd
Fast-forward
 content/docs/contribute/callout-test/_index.md         | 76 +++++++++++++++++++++++++++++++++++++++++++++++++++++
 content/docs/labs/linux/debug-failing-service/index.md |  2 +-
 2 files changed, 77 insertions(+), 1 deletion(-)
 create mode 100644 content/docs/contribute/callout-test/_index.md
```

## Preview locally

The repo's `Makefile` wraps the long commands. `make help` lists them.

| Command | What it tells you |
| --- | --- |
| `make help` | List the shortcuts |
| `make serve` | `hugo server --buildDrafts`, live reload at <http://localhost:1313/thrown-home-labbing/> |
| `make build` | `hugo --gc --minify`, the same build the pipeline runs |

The `baseurl` has a path (`/thrown-home-labbing/`), so the local site lives there too, not at the root of :1313. Leave `make serve` running in one terminal and work in a second one.

### `make help`

List the Makefile shortcuts.

```bash
make help
```

Built from the `## comment` after each target in the Makefile. *Output reconstructed from the Makefile.*

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ make help
  help         List available tasks
  serve        Preview the site at http://localhost:1313 with live reload
  build        Build the site into public/
  vale-sync    Fetch the Grafana Writers' Toolkit Vale style and sync packages
  vale         Check prose with Vale
  markdownlint Check Markdown structure with markdownlint-cli2
  lint         Run all linters
```

### `make serve`

Live preview with drafts and live reload.

```bash
make serve
```

Save a file, the browser updates in about a second. Career pages: <http://localhost:1313/thrown-home-labbing/docs/career/> *Output trimmed.*

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ make serve
hugo server --buildDrafts
Watching for changes in /home/thrownwolf/thrown-home-labbing/{assets,content,layouts}
...
Web Server is available at http://localhost:1313/thrown-home-labbing/ (bind address 127.0.0.1)
Press Ctrl+C to stop
```

## Anatomy of a page

How a Hugo page is put together.

| File | What it is |
| --- | --- |
| `career/_index.md` | **Section page.** Underscore = the landing page for the `career/` folder, lists its children |
| `career/support-to-staff-writer/index.md` | **Page bundle.** No underscore = one page. Images can sit in the same folder |

**Front matter** is the block between the `---` lines at the top: settings, not content.

| Field | What it does |
| --- | --- |
| `title:` | The H1 and browser tab title |
| `linkTitle:` | Shorter name for the sidebar/menus (Hextra) |
| `description:` | Summary for search engines and link previews |
| `weight:` | Sidebar order, lower = higher up |
| `draft: true` | Hidden on the live site, shown by `make serve`. **No draft line = goes live on push** |
| `params:` | Your own custom values; only matter if a template in `layouts/` reads them |

**Shortcodes** are snippets the theme provides, used inside Markdown, for example `{{</* callout type="info" */>}} ... {{</* /callout */>}}`. Hugo runs them **even inside code blocks**. To show one as text, write it with the comment markers: `{{</* callout */>}}`.

### `ls -R content/docs/career`

The files in a section, recursively.

```bash
ls -R content/docs/career/
```

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ ls -R content/docs/career/
content/docs/career/:
_index.md  support-to-staff-writer

content/docs/career/support-to-staff-writer:
index.md
```

### `head (front matter)`

See a page's front matter.

```bash
head -15 content/docs/career/support-to-staff-writer/index.md
```

No `draft:` line, so this page publishes as soon as it's pushed. *Body trimmed.*

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ head -15 content/docs/career/support-to-staff-writer/index.md
---
title: "From support engineer to staff technical writer: a reality check"
linkTitle: "Support to staff writer"
description: "How support and technical writing roles differ, what each level expects, and the jobs that bridge the gap."
weight: 10
params:
  topic: concept
---

Technical support and technical writing overlap more than most people think. ...
```

## Lint like CI does

Run the same checks the pipeline runs, **on everything**, before you push.

| Command | What it tells you |
| --- | --- |
| `make lint` | Vale (prose) + markdownlint (structure) on all of `content/`, same as CI |
| `vale content/docs/career/` | Prose check on one folder |
| `npx --yes markdownlint-cli2 "content/docs/career/**/*.md"` | Structure check on one folder |

Lesson learned: linting only `career/` passed locally, but CI lints all of `content/` and failed on the `callout-test` page. Always finish with `make lint`.

### `make lint`

All linters on all content, like CI.

```bash
make lint
```

Warnings don't fail the build, errors do. This one wants present tense: "this will delete data" becomes "this deletes data". Words Vale wrongly flags go in `.vale/styles/config/vocabularies/Thrown/accept.txt`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ make lint
vale content/

 content/docs/contribute/callout-test/_index.md
 21:19  warning  Avoid using 'will'.  Use present tense for statements that describe general behavior that's not associated with a particular time.  Grafana.GoogleWill

✖ 0 errors, 1 warning and 0 suggestions in 49 files.
npx --yes markdownlint-cli2 "content/**/*.md"
markdownlint-cli2 v0.24.2 (markdownlint v0.42.2)
Finding: content/**/*.md !public/** !node_modules/**
Linting: 49 files
Summary: 0 issues in 0 files
```

### `lint one folder`

Both linters on one folder.

```bash
vale content/docs/career/ && npx --yes markdownlint-cli2 "content/docs/career/**/*.md"
```

Quick while writing. Not enough before a push, use make lint.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ vale content/docs/career/ && npx --yes markdownlint-cli2 "content/docs/career/**/*.md"
✔ 0 errors, 0 warnings and 0 suggestions in 2 files.
markdownlint-cli2 v0.24.2 (markdownlint v0.42.2)
Finding: content/docs/career/**/*.md !public/** !node_modules/**
Linting: 2 files
Summary: 0 issues in 0 files
```

## Commit and push

Stage only what you mean to ship, commit, push. The push starts the pipeline.

| Command | What it tells you |
| --- | --- |
| `git add <paths>` | Stage specific files/folders (safer than `git add .`) |
| `git status -sb` | Check only the right files are staged |
| `git commit -m "..."` | Save a snapshot with a message |
| `git push` | Send it to GitHub, which triggers Deploy and Lint |

### `git add, commit, push`

Stage, commit and push one change.

```bash
git add content/docs/contribute/callout-test/_index.md && git commit -m "Fix markdownlint errors in callout test page" && git push
```

`69218c6..7fa922c main -> main` = GitHub's main moved to your new commit. Next: `gh run list`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git add content/docs/contribute/callout-test/_index.md && git commit -m "Fix markdownlint errors in callout test page" && git push
[main 7fa922c] Fix markdownlint errors in callout test page
 1 file changed, 12 insertions(+), 8 deletions(-)
Enumerating objects: 13, done.
Counting objects: 100% (13/13), done.
Delta compression using up to 20 threads
Compressing objects: 100% (6/6), done.
Writing objects: 100% (7/7), 754 bytes | 754.00 KiB/s, done.
Total 7 (delta 4), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (4/4), completed with 4 local objects.
To https://github.com/ThrownWolfCon/thrown-home-labbing.git
   69218c6..7fa922c  main -> main
```

## Next steps

- Next: [episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
