---
title: "Docs as code is simpler than it sounds: a Hugo and Hextra primer"
linkTitle: "Docs as code is simpler than it sounds"
description: "Write your documentation with the same tools you write code with. From years of TiddlyWiki notes to a live Hugo docs site with the Hextra theme."
weight: 10
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

Job postings keep asking about docs as code, and digging into it felt overwhelming until it clicked: write your documentation with the same tools you write code with. In this primer I go from 10 years of TiddlyWiki notes to a live Hugo docs site with the Hextra theme, starting from an empty terminal.

## Watch the video

{{< youtube yKqRD3iNDS0 >}}

[Watch Primer on YouTube](https://www.youtube.com/watch?v=yKqRD3iNDS0)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- Primer: Docs as code is simpler than it sounds (this page)
- [Episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=0s) Intro
- [0:21](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=21s) What is docs as code?
- [1:53](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=113s) From a TiddlyWiki to a docs site
- [3:30](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=210s) The toolchain: Git, Go, Hugo
- [4:24](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=264s) New site, add the Hextra theme
- [6:18](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=378s) Add content, start the server
- [7:12](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=432s) Your folders are your site
- [7:37](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=457s) Edit, save, it rebuilds itself
- [8:44](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=524s) Don't be scared of docs as code
- [9:24](https://www.youtube.com/watch?v=yKqRD3iNDS0&t=564s) Cheat sheet

## The commands

Everything the primer runs, in order:

```bash
sudo apt install git golang-go                 # Git for version control, Go for Hugo modules
sudo snap install hugo                         # the site generator
hugo version && go version && git --version    # check all three are installed
hugo new site thrown-docs --format yaml        # a new site with a YAML config
cd thrown-docs
unzip ~/Downloads/hextra-main.zip -d themes/   # the Hextra theme, downloaded as a zip
mv themes/hextra-main themes/hextra            # the folder name has to match the theme name
echo 'theme: hextra' >> hugo.yaml              # tell Hugo to use the theme
hugo new content/_index.md                     # the home page
hugo new content/docs/_index.md                # a docs section: folders become sections
hugo server                                    # live local site that rebuilds every time you save
```

## Your folders are your site

Every folder under `content/` becomes a section, and every Markdown file becomes a page. `content/docs/_index.md` is the landing page for `/docs/`. Save a file while `hugo server` is running and the browser updates by itself.

## Links

- [Write the Docs: Docs as Code](https://www.writethedocs.org/guide/docs-as-code/)
- [Hextra theme](https://github.com/imfing/hextra)
- [Hugo documentation](https://gohugo.io/documentation/)

## Next steps

- Start the hands-on series with [episode 1: Is my Hugo site even running?](../ep-1-is-my-hugo-site-running/)
- See how this site's own tools fit together in [Docs-as-code tools](../../tools/).
