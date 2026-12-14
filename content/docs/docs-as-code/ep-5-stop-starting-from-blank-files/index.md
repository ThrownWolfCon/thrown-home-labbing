---
title: "Docs-as-code with Hugo, episode 5: Stop starting pages from blank files"
linkTitle: "Stop starting pages from blank files"
description: "Use Hugo archetypes so every new page starts from a skeleton, including a custom lab archetype that fills in its own front matter."
weight: 60
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

Every new docs page used to mean a blank file, copying front matter from another page, and forgetting something. In this episode I use Hugo archetypes so every page starts from a skeleton, including a custom lab archetype that fills in title, area, tags, and the next weight by itself. Every new page starts as a draft, so nothing goes live until you delete that line.

## Watch the video

{{< youtube P53a8VIVz1w >}}

[Watch Episode 5 on YouTube](https://www.youtube.com/watch?v=P53a8VIVz1w)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- Episode 5: Stop starting pages from blank files (this page)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=P53a8VIVz1w&t=0s) Why blank files hurt
- [0:24](https://www.youtube.com/watch?v=P53a8VIVz1w&t=24s) What an archetype is
- [0:43](https://www.youtube.com/watch?v=P53a8VIVz1w&t=43s) The default archetype
- [0:59](https://www.youtube.com/watch?v=P53a8VIVz1w&t=59s) New page: rsync
- [1:23](https://www.youtube.com/watch?v=P53a8VIVz1w&t=83s) My lab archetype
- [1:42](https://www.youtube.com/watch?v=P53a8VIVz1w&t=102s) New lab: grow an LVM volume
- [2:34](https://www.youtube.com/watch?v=P53a8VIVz1w&t=154s) The full lab skeleton
- [2:44](https://www.youtube.com/watch?v=P53a8VIVz1w&t=164s) Second lab: rotate logs
- [3:14](https://www.youtube.com/watch?v=P53a8VIVz1w&t=194s) Why --kind lab
- [3:39](https://www.youtube.com/watch?v=P53a8VIVz1w&t=219s) How Hugo picks an archetype
- [3:52](https://www.youtube.com/watch?v=P53a8VIVz1w&t=232s) Open it with xdg-open
- [4:09](https://www.youtube.com/watch?v=P53a8VIVz1w&t=249s) The drafts in the browser
- [4:33](https://www.youtube.com/watch?v=P53a8VIVz1w&t=273s) `hugo list drafts`
- [5:03](https://www.youtube.com/watch?v=P53a8VIVz1w&t=303s) Recap
- [5:34](https://www.youtube.com/watch?v=P53a8VIVz1w&t=334s) Next: branches and PRs

## The idea

Don't start pages from a blank file. `hugo new content` creates the file with front matter already filled in, from a template called an **archetype**.

Thrown Home Labbing has two archetypes (added 2026-11-28, commit `90899fe`):

| File | Used when | Gives you |
| --- | --- | --- |
| `archetypes/lab.md` | `hugo new content --kind lab ...` | The full lab skeleton, area/tags/next weight filled in from the folder |
| `archetypes/default.md` | any other `hugo new content` | Basic front matter, `topic: concept` |

**Both set `draft: true`.** New pages show in `make serve` but never go live until you delete that line (see Hugo Section 4: What Gets Built).

## `hugo new content`

Create a page from an archetype. The path is relative to `content/`.

| Command | What it tells you |
| --- | --- |
| `hugo new content docs/tools/rsync/index.md` | Page bundle (folder + index.md), uses `default.md` |
| `hugo new content docs/tools/rsync.md` | Single file instead of a bundle |
| `hugo new content --kind lab docs/labs/<area>/<name>/index.md` | Pick an archetype by name (see H5.2 Archetypes) |
| `hugo list drafts` | Confirm what's still a draft |

Prefer bundles (`name/index.md`): screenshots and files for that page sit in the same folder. Folder name = URL: `docs/tools/rsync/` becomes `/docs/tools/rsync/`.

### `hugo new content (default)`

New page from the default archetype.

```bash
hugo new content docs/tools/rsync/index.md && cat content/docs/tools/rsync/index.md
```

No `--kind`, and there's no `archetypes/docs.md`, so Hugo fell back to `archetypes/default.md`. The title comes from the folder name.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo new content docs/tools/rsync/index.md && cat content/docs/tools/rsync/index.md
Content "/home/thrownwolf/thrown-home-labbing/content/docs/tools/rsync/index.md" created
---
title: "Rsync"
description: "TODO: one sentence for search results and link previews."
weight: 100
draft: true  # delete this line when the page is ready to publish
params:
  topic: concept
---

TODO: write the page.
```

### `hugo list drafts (new pages)`

Just path, title and draft columns.

```bash
hugo list drafts | cut -d, -f1,3,7
```

`cut -d, -f1,3,7` keeps CSV columns 1, 3 and 7. Both new pages are drafts: visible in `make serve`, skipped by the live build.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo list drafts | cut -d, -f1,3,7
path,title,draft
content/docs/labs/storage/grow-an-lvm-volume/index.md,Grow an lvm volume,true
content/docs/tools/rsync/index.md,Rsync,true
```

## Archetypes

Archetypes are templates for new content, in `archetypes/`.

How Hugo picks one, first match wins:

| Order | Looks for | On this site |
| --- | --- | --- |
| 1 | `--kind X` → `archetypes/X.md` | `--kind lab` → `lab.md` |
| 2 | First folder under `content/` → `archetypes/docs.md` | none, so... |
| 3 | `archetypes/default.md` | `default.md` |
| 4 | Hugo's built-in default (title, date, draft) | not reached |

Why `--kind lab` is needed: every lab lives under `content/docs/labs/...`, so the first folder is **docs** and Hugo's automatic match is `docs`, not `labs`.

Template tricks used in `lab.md`:

- `.File.ContentBaseName`: the folder name (`grow-an-lvm-volume`). `replace "-" " " | humanize` turns it into `Grow an lvm volume`. Fix acronyms by hand.
- `.File.Dir` split on `/`: the third part is the area folder (`storage`), looked up in a `dict` to get `area` and `tags`.
- `site.GetPage "/docs/labs/storage"` then range its pages: next weight = highest + 10.
- Shortcodes in an archetype must be wrapped as a string, `{{ "{{</* lab-meta */>}}" }}`, or Hugo tries to run them while creating the file.
- `{{- ... }}` with a dash trims whitespace, so the template lines don't leave blank lines above the front matter.

### `ls archetypes`

Which archetypes the site has.

```bash
ls archetypes
```

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ ls archetypes
default.md  lab.md
```

### `hugo new content --kind lab`

New lab with area, tags and weight filled in.

```bash
hugo new content --kind lab docs/labs/storage/grow-an-lvm-volume/index.md && head -14 content/docs/labs/storage/grow-an-lvm-volume/index.md
```

`area`, `tags` and `weight: 30` were worked out from `storage/` (existing labs there are weight 10 and 20). Areas: `linux networking storage containers git security observability`. Body below the front matter is the lab skeleton with TODO markers. To publish: fill it in, fix the title ("LVM"), delete `draft: true`, make lint, commit, push.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo new content --kind lab docs/labs/storage/grow-an-lvm-volume/index.md && head -14 content/docs/labs/storage/grow-an-lvm-volume/index.md
Content "/home/thrownwolf/thrown-home-labbing/content/docs/labs/storage/grow-an-lvm-volume/index.md" created
---
title: `Grow an lvm volume`
# linkTitle: "Short sidebar title"
description: "TODO: one sentence, the skill this keeps sharp."
weight: 30
draft: true  # delete this line when the lab is ready to publish
params:
  topic: tutorial
  area: "Storage"
  time: "about 20 minutes"
  difficulty: "Beginner"
tags: ["Storage"]
---
```

### `cat archetypes/lab.md`

The lab archetype itself.

```bash
cat archetypes/lab.md
```

Edit this file to change what every future lab starts with. Existing pages aren't affected.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ cat archetypes/lab.md
```

## `hugo new site`

For starting a whole new site (or a theme). Not needed day to day on Thrown Home Labbing.

| Command | What it tells you |
| --- | --- |
| `hugo new site <path>` | Empty site skeleton with every standard folder |
| `hugo new theme <name>` | Starter theme in `themes/<name>` |
| `hugo mod init github.com/<user>/<repo>` | Make the site a Hugo module so it can import a theme like Hextra |

A new site has no theme, so `hugo server` shows a blank page until you add one. Thrown Home Labbing imports Hextra as a module (`module.imports` in `hugo.toml`) instead of using `themes/`.

### `hugo new site`

Create an empty site to look at.

```bash
hugo new site /tmp/hugo-demo && ls /tmp/hugo-demo
```

Every folder from the H1.4 Look around inside table, all empty. Clean up with `rm -rf /tmp/hugo-demo`.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo new site /tmp/hugo-demo && ls /tmp/hugo-demo
Congratulations! Your new Hugo project was created in /tmp/hugo-demo.

Just a few more steps...

1. Change the current directory to /tmp/hugo-demo.
2. Create or install a theme:
   - Create a new theme with the command "hugo new theme <THEMENAME>"
   - Or, install a theme from https://themes.gohugo.io/
3. Edit hugo.toml, setting the "theme" property to the theme name.
4. Create new content with the command "hugo new content <SECTIONNAME>/<FILENAME>.<FORMAT>".
5. Start the embedded web server with the command "hugo server --buildDrafts".

See documentation at https://gohugo.io/.
archetypes  assets  content  data  hugo.toml  i18n  layouts  static  themes
```

### `commit the archetypes`

Delete the test pages, commit only the archetypes.

```bash
rm -rf content/docs/labs/storage/grow-an-lvm-volume content/docs/tools/rsync /tmp/hugo-demo && git status -sb && git add archetypes && git commit -m "Add lab and default archetypes" && git push
```

`git status -sb` showing only `?? archetypes/` confirms the test pages are gone before committing.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ rm -rf content/docs/labs/storage/grow-an-lvm-volume content/docs/tools/rsync /tmp/hugo-demo && git status -sb && git add archetypes && git commit -m "Add lab and default archetypes" && git push
## main...origin/main
?? archetypes/
[main 90899fe] Add lab and default archetypes
 2 files changed, 86 insertions(+)
 create mode 100644 archetypes/default.md
 create mode 100644 archetypes/lab.md
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 20 threads
Compressing objects: 100% (5/5), done.
Writing objects: 100% (5/5), 1.61 KiB | 1.61 MiB/s, done.
Total 5 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/ThrownWolfCon/thrown-home-labbing.git
   7fa922c..90899fe  main -> main
```

## Next steps

- Next: [episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
