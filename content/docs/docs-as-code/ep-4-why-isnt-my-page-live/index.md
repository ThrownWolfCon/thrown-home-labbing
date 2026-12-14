---
title: "Docs-as-code with Hugo, episode 4: Why isn't my page on the live site?"
linkTitle: "Why isn't my page on the live site?"
description: "Hugo quietly skips drafts, future-dated pages, and expired pages. Three test pages prove it, plus the public/ leftovers trap."
weight: 50
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

Hugo quietly skips drafts, future-dated pages, and expired pages. I build three test pages to prove it, hit the public/ leftovers trap along the way, then push a draft to GitHub and watch it stay a 404 on the live site.

## Watch the video

{{< youtube jscY7HAazw8 >}}

[Watch Episode 4 on YouTube](https://www.youtube.com/watch?v=jscY7HAazw8)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- Episode 4: Why isn't my page on the live site? (this page)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=jscY7HAazw8&t=0s) Cold open
- [0:07](https://www.youtube.com/watch?v=jscY7HAazw8&t=7s) Intro
- [0:16](https://www.youtube.com/watch?v=jscY7HAazw8&t=16s) The three rules
- [0:46](https://www.youtube.com/watch?v=jscY7HAazw8&t=46s) make serve vs. the live site
- [1:04](https://www.youtube.com/watch?v=jscY7HAazw8&t=64s) Three test pages
- [1:38](https://www.youtube.com/watch?v=jscY7HAazw8&t=98s) `hugo list drafts`, `future`, `expired`
- [2:31](https://www.youtube.com/watch?v=jscY7HAazw8&t=151s) Build like the pipeline
- [2:43](https://www.youtube.com/watch?v=jscY7HAazw8&t=163s) The public/ trap
- [3:03](https://www.youtube.com/watch?v=jscY7HAazw8&t=183s) --cleanDestinationDir
- [3:18](https://www.youtube.com/watch?v=jscY7HAazw8&t=198s) Build everything with -D -F -E
- [3:34](https://www.youtube.com/watch?v=jscY7HAazw8&t=214s) In the browser
- [3:58](https://www.youtube.com/watch?v=jscY7HAazw8&t=238s) Push a draft for real
- [4:28](https://www.youtube.com/watch?v=jscY7HAazw8&t=268s) Still 404 on the live site
- [5:01](https://www.youtube.com/watch?v=jscY7HAazw8&t=301s) Checklist: page not live?

## The idea

Why a page shows up locally but not on the live site. Hugo **skips** three kinds of pages unless told otherwise.

| Page has... | Skipped unless | Short |
| --- | --- | --- |
| `draft: true` | `--buildDrafts` | `-D` |
| `date:` / `publishDate:` in the future | `--buildFuture` | `-F` |
| `expiryDate:` in the past | `--buildExpired` | `-E` |

- `make serve` passes `--buildDrafts` = **drafts show locally**.
- The pipeline runs plain `hugo --gc --minify` = **drafts, future and expired pages never go live**.
- Gotcha: "today at 9 PM" is still the future if the build machine's clock (UTC on GitHub) hasn't got there.
- Thrown Home Labbing today: every page dated `0001-01-01`, nothing marked draft, so none of this is hiding anything.

## The three rules

Ask Hugo which pages it would skip, before you wonder why they're missing.

| Command | What it tells you |
| --- | --- |
| `hugo list drafts` | Pages with `draft: true` |
| `hugo list future` | Pages whose publish date hasn't arrived |
| `hugo list expired` | Pages past their `expiryDate` |

All three print CSV like `hugo list all`. Header only, no rows = nothing skipped. Output below is from three throwaway test pages in `content/docs/contribute/flags-test/` (see H4.2 Prove it: build with and without flags).

### `hugo list drafts`

Pages hidden because draft: true.

```bash
hugo list drafts
```

`draft` column = `true`. Fix: delete the `draft:` line or set `draft: false`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo list drafts
path,slug,title,date,expiryDate,publishDate,draft,permalink,kind,section
content/docs/contribute/flags-test/draft.md,,Draft page,0001-01-01T00:00:00Z,0001-01-01T00:00:00Z,0001-01-01T00:00:00Z,true,https://thrownwolfcon.github.io/thrown-home-labbing/docs/contribute/flags-test/draft/,page,docs
```

### `hugo list future`

Pages hidden because their date is in the future.

```bash
hugo list future
```

Only `date: 2030-01-01` was set, yet **publishDate** is also 2030: with no `publishDate`, Hugo uses `date`. Fix: correct the date, or use `publishDate:` on purpose to schedule a page (it appears on the first build after that date).

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo list future
path,slug,title,date,expiryDate,publishDate,draft,permalink,kind,section
content/docs/contribute/flags-test/future.md,,Future page,2030-01-01T00:00:00Z,0001-01-01T00:00:00Z,2030-01-01T00:00:00Z,false,https://thrownwolfcon.github.io/thrown-home-labbing/docs/contribute/flags-test/future/,page,docs
```

### `hugo list expired`

Pages hidden because `expiryDate` has passed.

```bash
hugo list expired
```

`expiryDate` 2020 < today. Useful for time-limited pages (an event, an offer). Fix: remove or push out `expiryDate:`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo list expired
path,slug,title,date,expiryDate,publishDate,draft,permalink,kind,section
content/docs/contribute/flags-test/expired.md,,Expired page,0001-01-01T00:00:00Z,2020-01-01T00:00:00Z,0001-01-01T00:00:00Z,false,https://thrownwolfcon.github.io/thrown-home-labbing/docs/contribute/flags-test/expired/,page,docs
```

## Prove it: build with and without flags

A two-minute lab: one draft, one future, one expired page, then build them both ways.

| Command | What it tells you |
| --- | --- |
| `hugo --quiet` | Default build, same as the pipeline: skips all three |
| `hugo --quiet -D -F -E` | Build everything |
| `make serve` | Only `-D`: the draft shows in the browser, the other two don't |

The test pages live in `content/docs/contribute/flags-test/`. **Delete them afterwards, never commit them.**

### `make the flags test pages`

Create one draft, one future and one expired test page.

```bash
mkdir -p content/docs/contribute/flags-test && printf -- '---\ntitle: "Draft page"\ndraft: true\n---\nI am a draft.\n' > content/docs/contribute/flags-test/draft.md && printf -- '---\ntitle: "Future page"\ndate: 2030-01-01\n---\nI am from the future.\n' > content/docs/contribute/flags-test/future.md && printf -- '---\ntitle: "Expired page"\nexpiryDate: 2020-01-01\n---\nI expired.\n' > content/docs/contribute/flags-test/expired.md
```

Run from `~/thrown-home-labbing`. No output means it worked. `printf --` stops `printf` reading the leading `---` as an option. Check with `head content/docs/contribute/flags-test/*.md`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ mkdir -p content/docs/contribute/flags-test && printf -- '---\ntitle: "Draft page"\ndraft: true\n---\nI am a draft.\n' > content/docs/contribute/flags-test/draft.md && printf -- '---\ntitle: "Future page"\ndate: 2030-01-01\n---\nI am from the future.\n' > content/docs/contribute/flags-test/future.md && printf -- '---\ntitle: "Expired page"\nexpiryDate: 2020-01-01\n---\nI expired.\n' > content/docs/contribute/flags-test/expired.md

```

### `hugo (default build, flags test)`

Default build: none of the three test pages.

```bash
hugo --quiet && ls public/docs/contribute/flags-test/ 2>/dev/null || echo "(nothing built)"
```

This is what the live site gets. `--quiet` hides the build summary. `public/` is in `.gitignore`, so building locally changes nothing on GitHub.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo --quiet && ls public/docs/contribute/flags-test/ 2>/dev/null || echo "(nothing built)"
(nothing built)
```

### `hugo -D -F -E`

Build drafts, future and expired pages too.

```bash
hugo --quiet -D -F -E && ls public/docs/contribute/flags-test/
```

All three built. Long form: `--buildDrafts --buildFuture --buildExpired`. Never put these in the deploy workflow unless you want hidden pages published.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo --quiet -D -F -E && ls public/docs/contribute/flags-test/
draft  expired  future
```

### `clean up the flags test`

Remove the test pages.

```bash
rm -rf content/docs/contribute/flags-test && git status -sb
```

Clean status = nothing left to commit. Run `hugo --quiet` once more so `public/` doesn't keep the test pages from the last build.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ rm -rf content/docs/contribute/flags-test && git status -sb
## main...origin/main
```

## The gen stuff

Two different "gen" things.

| Command | What it tells you |
| --- | --- |
| `resources/_gen/` | Hugo's cache of processed files (resized images, compiled CSS). Listed in `.gitignore`, safe to delete, rebuilt automatically |
| `hugo --gc` | Garbage collect: clear cache entries nothing uses anymore. Your pipeline's build uses it |
| `hugo gen chromastyles --style=monokai` | Generate CSS for code highlighting colors |
| `hugo gen man` | Generate Hugo's man pages |

You'll rarely need `hugo gen`. The cache folder only appears once the site processes images or assets; Thrown Home Labbing doesn't have one yet.

### `hugo gen chromastyles`

CSS for syntax-highlighting colors.

```bash
hugo gen chromastyles --style=monokai | head -8
```

Only matters if `hugo.toml` sets `markup.highlight.noClasses = false`. Hextra handles highlighting itself. List styles: <https://xyproto.github.io/splash/docs/>

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo gen chromastyles --style=monokai | head -8
/* Generated using: hugo gen chromastyles --style=monokai */

/* Background */ .bg { color:#f8f8f2;background-color:#272822; }
/* PreWrapper */ .chroma { color:#f8f8f2;background-color:#272822; }
/* Error */ .chroma .err { color:#960050;background-color:#1e0010 }
/* LineLink */ .chroma .lnlinks { outline:none;text-decoration:none;color:inherit }
/* LineTableTD */ .chroma .lntd { vertical-align:top;padding:0;margin:0;border:0; }
/* LineTable */ .chroma .lntable { border-spacing:0;padding:0;margin:0;border:0;width:100%;overflow:auto;display:block; }
```

## Next steps

- Next: [episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
