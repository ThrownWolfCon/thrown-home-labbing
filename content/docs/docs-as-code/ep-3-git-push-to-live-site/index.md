---
title: "Docs-as-code with Hugo, episode 3: From git push to live site in a minute"
linkTitle: "From git push to live site"
description: "One small change, previewed, linted, committed, and pushed, then two GitHub Actions workflows lint it and deploy it to GitHub Pages."
weight: 40
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

I make one small change to my Hugo site, preview it, let Vale catch an exclamation point, commit and push, and watch two GitHub Actions workflows lint it and deploy it to GitHub Pages. Keyboard to live site in about a minute.

## Watch the video

{{< youtube ak9ttTB5DB8 >}}

[Watch Episode 3 on YouTube](https://www.youtube.com/watch?v=ak9ttTB5DB8)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- Episode 3: From git push to live site (this page)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=0s) Cold open
- [0:10](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=10s) Intro
- [0:16](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=16s) Today's trip: laptop to live site
- [0:25](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=25s) Sync first
- [0:42](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=42s) Preview with make serve
- [0:56](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=56s) Make one change
- [1:48](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=108s) make lint and a Vale warning
- [2:36](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=156s) git diff
- [2:55](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=175s) Commit and push
- [3:25](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=205s) One push, two workflows
- [3:41](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=221s) What happens after git push
- [3:55](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=235s) Watching it on GitHub
- [4:28](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=268s) It's live
- [5:10](https://www.youtube.com/watch?v=ak9ttTB5DB8&t=310s) The whole loop

## The idea

**Thrown Home Labbing** already has two workflows in `.github/workflows/`. Every push to `main` runs both, separately:

- `deploy.yml`: build with Hugo, publish to GitHub Pages
- `lint.yml`: Vale + markdownlint + a strict Hugo build. Reports problems, **does not block** Deploy

Live site: <https://thrownwolfcon.github.io/thrown-home-labbing/> · Runs: <https://github.com/ThrownWolfCon/thrown-home-labbing/actions>

## Watch a run

Check the pipeline from the terminal with the `gh` CLI.

| Command | What it tells you |
| --- | --- |
| `gh run list --limit 2` | The latest runs: ✓ success, X failed, * still running |
| `gh run watch` | Pick a running run and stream its steps live |

### `gh run list`

Status of the latest runs.

```bash
gh run list --limit 2
```

One push = two runs (Deploy and Lint). The **ID** is what `gh run view --log-failed` needs. Just rerun the command until nothing shows `*`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh run list --limit 2
STATUS  TITLE                                    WORKFLOW  BRANCH  EVENT  ID           ELAPSED  AGE
✓       Fix markdownlint errors in callout t...  Lint      main    push   46206006659  15s      about 2 minutes ago
✓       Fix markdownlint errors in callout t...  Deploy    main    push   46206006647  39s      about 2 minutes ago
```

### `gh run watch`

Stream a running workflow's steps live.

```bash
gh run watch
```

Two jobs: **build** (makes `public/` on a throwaway Ubuntu machine) then **deploy** (publishes it). Each step name matches a `name:` in cat deploy.yml.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh run watch
? Select a workflow run * Add career section: support to staff writer, Deploy (main) 8s ago
✓ main Deploy · 46205342827
Triggered via push about 1 minute ago

JOBS
✓ build in 18s (ID 141166630640)
  ✓ Set up job
  ✓ Check out
  ✓ Set up Go (for Hugo modules)
  ✓ Install Hugo
  ✓ Configure Pages
  ✓ Build
  ✓ Upload site
  ✓ Post Set up Go (for Hugo modules)
  ✓ Post Check out
  ✓ Complete job
✓ deploy in 10s (ID 141166710710)
  ✓ Set up job
  ✓ Deploy to GitHub Pages
  ✓ Complete job

✓ Run Deploy (46205342827) completed with 'success'
```

## Read deploy.yml

What each part of `deploy.yml` does.

| Part | What it does |
| --- | --- |
| `on: push: branches: [main]` | Runs on every push to main |
| `workflow_dispatch:` | Adds a "Run workflow" button / `gh workflow run Deploy` |
| `permissions:` | Minimum rights: read the repo, write Pages, prove identity (`id-token`) |
| `concurrency: group: pages` | Never two deploys at once; queued extras get skipped |
| `env: HUGO_VERSION: 0.170.1` | **Pinned** Hugo version, matches local. Upgrade = change this line |
| `fetch-depth: 0` | Full git history, so "last updated" dates are right |
| Set up Go | Hugo modules (the Hextra theme, via `go.mod`) need Go |
| Install Hugo | Downloads **hugo_extended**. Local is the standard build: matters only if the site uses SCSS |
| `hugo --gc --minify --baseURL ...` | Build. baseURL comes from Configure Pages (`steps.pages.outputs.base_url`) |
| `HUGO_ENVIRONMENT: production` | Lets templates act differently live |
| Upload site | Packs `./public` as an artifact |
| `deploy: needs: build` | Waits for build, then publishes. Kept separate so only this small job can write to Pages |

### `cat deploy.yml`

The deploy pipeline.

```bash
cat .github/workflows/deploy.yml
```

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ cat .github/workflows/deploy.yml
# Builds the Hugo site and deploys it to GitHub Pages on every push to main.
# Based on Hugo's official GitHub Pages workflow.
name: Deploy

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

# Let a running deployment finish, but skip any queued between it and the latest.
concurrency:
  group: pages
  cancel-in-progress: false

defaults:
  run:
    shell: bash

env:
  HUGO_VERSION: 0.170.1
  GO_VERSION: "1.24"

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Check out
        uses: actions/checkout@v7
        with:
          fetch-depth: 0   # full history, so "last updated" dates are correct

      - name: Set up Go (for Hugo modules)
        uses: actions/setup-go@v7
        with:
          go-version: ${{ env.GO_VERSION }}
          cache: false

      - name: Install Hugo
        run: |
          curl -sSL -o ${{ runner.temp }}/hugo.deb \
            https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb
          sudo dpkg -i ${{ runner.temp }}/hugo.deb
          hugo version

      - name: Configure Pages
        id: pages
        uses: actions/configure-pages@v6

      - name: Build
        env:
          HUGO_ENVIRONMENT: production
        run: |
          hugo --gc --minify --baseURL "${{ steps.pages.outputs.base_url }}/"

      - name: Upload site
        uses: actions/upload-pages-artifact@v5
        with:
          path: ./public

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

## When a run fails

A red X: read the failed log, reproduce locally, fix, push again.

| Command | What it tells you |
| --- | --- |
| `gh run view <ID> --log-failed` | Only the log lines from the steps that failed |
| `gh run view <ID> --log-failed > fail.log` | Save it to a file to read or share |
| `make lint` | Reproduce the lint failure locally |

The 2026-11-28 failure: 9 markdownlint errors, all in `content/docs/contribute/callout-test/_index.md`:

| Rule | Meaning | Fix |
| --- | --- | --- |
| MD040 | Code block with no language | Add one: ````text` |
| MD031 | No blank line around a code block | Add blank lines |
| MD007 | List indented | Start the list at column 0 |
| MD028 | Blank line between stacked blockquotes (GitHub alerts) | `<!-- markdownlint-disable MD028 -->` around them |
| MD047 | No newline at end of file | End with one newline |

Each error line includes a link to the rule's docs. The bad page arrived with someone else's commits; Lint caught it after it was on main. `lint.yml` also runs on **pull requests**, which catches it **before** main.

### `gh run view --log-failed`

Just the failed steps' log.

```bash
gh run view 46205342794 --log-failed
```

Format: `file:line[:column] RULE/name description`. *Job/timestamp prefixes and doc links trimmed.* Get the ID from `gh run list`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh run view 46205342794 --log-failed
markdownlint-cli2 v0.24.2 (markdownlint v0.42.2)
Finding: content/**/*.md !public/** !node_modules/**
Linting: 49 files
Summary: 9 issues in 1 file
##[error]content/docs/contribute/callout-test/_index.md:27 MD040/fenced-code-language Fenced code blocks should have a language specified [Context: "```"]
##[error]content/docs/contribute/callout-test/_index.md:31 MD031/blanks-around-fences Fenced code blocks should be surrounded by blank lines [Context: "```"]
##[error]content/docs/contribute/callout-test/_index.md:53:1 MD007/ul-indent Unordered list indentation [Expected: 0; Actual: 2]
##[error]content/docs/contribute/callout-test/_index.md:54:1 MD007/ul-indent Unordered list indentation [Expected: 0; Actual: 2]
##[error]content/docs/contribute/callout-test/_index.md:61 MD028/no-blanks-blockquote Blank line inside blockquote
##[error]content/docs/contribute/callout-test/_index.md:64 MD028/no-blanks-blockquote Blank line inside blockquote
##[error]content/docs/contribute/callout-test/_index.md:67 MD028/no-blanks-blockquote Blank line inside blockquote
##[error]content/docs/contribute/callout-test/_index.md:70 MD028/no-blanks-blockquote Blank line inside blockquote
##[error]content/docs/contribute/callout-test/_index.md:76:40 MD047/single-trailing-newline Files should end with a single newline character
##[error]Failed with exit code: 1
```

### `cat lint.yml`

The lint pipeline.

```bash
cat .github/workflows/lint.yml
```

Three parallel jobs: **Prose (Vale)**, **Markdown (markdownlint)**, **Hugo build** with `--panicOnWarning` (fails on warnings like broken internal links). Runs on push to main **and** on pull requests.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ cat .github/workflows/lint.yml
# Checks prose (Vale) and Markdown structure (markdownlint) on pull requests,
# and confirms the site still builds.
name: Lint

on:
  pull_request:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

env:
  HUGO_VERSION: 0.170.1
  VALE_VERSION: 3.28.1

jobs:
  vale:
    name: Prose (Vale)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7

      - name: Install Vale
        run: |
          curl -sSL https://github.com/errata-ai/vale/releases/download/v${VALE_VERSION}/vale_${VALE_VERSION}_Linux_64-bit.tar.gz \
            | sudo tar xz -C /usr/local/bin vale
          vale --version

      - name: Fetch the Grafana style and sync packages
        run: make vale-sync

      - name: Run Vale
        run: vale content/

  markdownlint:
    name: Markdown (markdownlint)
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: DavidAnson/markdownlint-cli2-action@v25
        with:
          globs: "content/**/*.md"

  build:
    name: Hugo build
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-go@v7
        with:
          go-version: "1.24"
          cache: false
      - name: Install Hugo
        run: |
          curl -sSL -o ${{ runner.temp }}/hugo.deb \
            https://github.com/gohugoio/hugo/releases/download/v${HUGO_VERSION}/hugo_extended_${HUGO_VERSION}_linux-amd64.deb
          sudo dpkg -i ${{ runner.temp }}/hugo.deb
      - name: Build (fails on broken internal links)
        run: hugo --gc --panicOnWarning
```

## Run it by hand

Re-deploy without a commit, thanks to `workflow_dispatch:` in the workflow.

| Command | What it tells you |
| --- | --- |
| `gh workflow run Deploy` | Start the Deploy workflow on main |
| `gh run rerun <ID>` | Re-run a specific past run (for example, after a flaky failure) |
| `gh run rerun <ID> --failed` | Re-run only the failed jobs |

### `gh workflow run Deploy`

Start Deploy by hand, no commit needed.

```bash
gh workflow run Deploy
```

Works because `deploy.yml` has `workflow_dispatch:`. Same as the **Run workflow** button on the Actions tab. Follow it with `gh run watch`.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ gh workflow run Deploy
✓ Created workflow_dispatch event for deploy.yml at main

To see runs for this workflow, try: gh run list --workflow=deploy.yml
```

## Next steps

- Next: [episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
