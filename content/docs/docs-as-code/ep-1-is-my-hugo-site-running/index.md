---
title: "Docs-as-code with Hugo, episode 1: Is my Hugo site even running?"
linkTitle: "Is my Hugo site even running?"
description: "Check whether Hugo is installed and running, why localhost gave a 404, find your sites, and look inside one."
weight: 20
params:
  topic: tutorial
tags: ["Docs as code", "Hugo"]
---

I check whether Hugo is installed, whether it's running and where, why localhost gave me a 404, find my sites with a colored find command, and look inside one with `hugo env`, `hugo config`, and a readable `hugo list all`.

## Watch the video

{{< youtube 2BqX6nzwXaQ >}}

[Watch Episode 1 on YouTube](https://www.youtube.com/watch?v=2BqX6nzwXaQ)

{{< callout type="default" >}}
**Docs-as-code with Hugo** is a Thrown Wolf video series. Commands and output on these pages come from my own machine and my Hugo Command Center notes.

- [Primer: Docs as code is simpler than it sounds](../primer/)
- Episode 1: Is my Hugo site even running? (this page)
- [Episode 2: Git said in sync. Here's how to check](../ep-2-git-said-in-sync/)
- [Episode 3: From git push to live site](../ep-3-git-push-to-live-site/)
- [Episode 4: Why isn't my page on the live site?](../ep-4-why-isnt-my-page-live/)
- [Episode 5: Stop starting pages from blank files](../ep-5-stop-starting-from-blank-files/)
- [Episode 6: Branches and pull requests](../ep-6-branches-and-pull-requests/)
{{< /callout >}}

## Video chapters

- [0:00](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=0s) Cold open
- [0:13](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=13s) Intro
- [0:30](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=30s) How Hugo works
- [0:47](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=47s) Is Hugo installed?
- [1:00](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=60s) Is it running? `pgrep` and `ss`
- [1:35](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=95s) curl, the 404, and the right URL
- [2:19](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=139s) Docker, systemd, web servers
- [2:49](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=169s) Find the site
- [3:46](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=226s) Look inside: `ls`, `env`, `config`
- [4:38](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=278s) `hugo list all` as a table
- [4:59](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=299s) git remote
- [5:21](https://www.youtube.com/watch?v=2BqX6nzwXaQ&t=321s) Start it yourself: make serve

## The idea

Getting your bearings: is Hugo installed, is it running, where does the site live, and what's inside it.

Work top to bottom. Each step answers one question.

## Is Hugo installed?

Is the binary there, and which build is it?

| Command | What it tells you |
| --- | --- |
| `which hugo` | Where the binary lives (nothing printed = not installed or not on PATH) |
| `hugo version` | Version and build. Look for **+extended**, which many themes need for Sass/SCSS |

Gotcha: a distro package (apt/dnf) is often old. Snap, the GitHub release .deb/.tar.gz, or Homebrew usually gets you current.

### `which hugo`

Where the `hugo` binary lives.

```bash
which hugo
```

No output and exit code 1 means it's not installed or not on your PATH.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ which hugo
/usr/local/bin/hugo
```

### `hugo version`

Version and build; look for "extended".

```bash
hugo version
```

**+extended** in the string = extended build. If a theme fails with an error about SCSS/`TOCSS`, you need extended.

Mine: **no +extended** in the string, so this is the standard build. Fine until a theme needs SCSS.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo version
hugo v0.170.1-c8b03de9564cf846a3986e879727d638bb96ab33 linux/amd64 BuildDate=2026-11-17T16:38:13Z VendorInfo=gohugoio
```

## Is it running right now?

Is a Hugo dev server live, or is something else serving the built site?

| Command | What it tells you |
| --- | --- |
| `pgrep -a hugo` | Any `hugo` process, with its full command line (shows the flags and often the folder) |
| `ss -tlnp \| grep 1313` | Anything listening on Hugo's default port |
| `curl -sI http://localhost:1313 \| head -1` | Does it actually answer HTTP? |
| `systemctl list-units --all \| grep -i hugo` | Hugo running as a systemd service |
| `docker ps \| grep -i hugo` | Hugo running in a container |
| `systemctl status nginx caddy apache2` | No Hugo process? Then a web server is probably serving `public/` |

All empty? Nothing is serving the site on this box. It's either hosted elsewhere (GitHub Pages, Netlify) or just not running.

### `pgrep -a hugo`

Any `hugo` process, with its full command line.

```bash
pgrep -a hugo
```

No output = no Hugo process. (That's my result: nothing running.) To see which folder it's serving: `ls -l /proc/<PID>/cwd`

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ pgrep -a hugo

```

### `ss -tlnp (port 1313)`

Anything listening on Hugo's default port.

```bash
ss -tlnp | grep 1313
```

`127.0.0.1:1313` = only this machine can reach it. `0.0.0.0:1313` = reachable from the LAN (started with `--bind 0.0.0.0`). Run with `sudo` to see process names owned by other users. See also ss -tulpn.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~$ ss -tlnp | grep 1313
LISTEN 0      4096         0.0.0.0:1313       0.0.0.0:*    users:(("hugo",pid=48213,fd=7))
```

### `curl -sI localhost:1313`

Does it actually answer HTTP?.

```bash
curl -sI http://localhost:1313 | head -1
```

`curl: (7) Failed to connect` = nothing listening. Without `| head -1` you get all the headers.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~$ curl -sI http://localhost:1313 | head -1
HTTP/1.1 200 OK
```

### `systemctl list-units (hugo)`

Hugo set up as a systemd service.

```bash
systemctl list-units --all | grep -i hugo
```

Usually empty. Most people don't run Hugo as a service. If it's there: `systemctl status hugo-site` and `journalctl -u hugo-site -f`.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~$ systemctl list-units --all | grep -i hugo
  hugo-site.service    loaded active running Hugo dev server for mysite
```

### `docker ps (hugo)`

Hugo running in a container.

```bash
docker ps | grep -i hugo
```

Empty = no Hugo container. Logs: `docker logs -f <name>`.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~$ docker ps | grep -i hugo
a1b2c3d4e5f6   hugomods/hugo:exts   "hugo server --bind…"   2 hours ago   Up 2 hours   0.0.0.0:1313->1313/tcp   mysite-hugo
```

### `systemctl status nginx caddy apache2`

Is a web server serving the built public/ files?.

```bash
systemctl status nginx caddy apache2 2>/dev/null | grep -E "●|Active"
```

Found one? Find which folder it serves: nginx `grep -r root /etc/nginx/sites-enabled/`, Caddy `cat /etc/caddy/Caddyfile`. That folder is the built site, and its source is somewhere else.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~$ systemctl status nginx caddy apache2 2>/dev/null | grep -E "●|Active"
● nginx.service - A high performance web server and a reverse proxy server
     Active: active (running) since Sat 2026-11-28 09:12:40 MST; 7h ago
```

## Find the site

A Hugo site is a folder with a config file at its root (`hugo.toml`, `hugo.yaml`, or the older `config.toml`).

| Command | What it tells you |
| --- | --- |
| `find ~ ( -name hugo.toml ... )` | Every Hugo config under your home folder, skipping theme, `node_modules`, Rust (.cargo) and cache copies |

`config.toml` also matches other apps, so check that the folder next to it has `content/` and `themes/` or `layouts/`.

### `find hugo.toml`

Find Hugo site roots under your home folder.

<pre>`find ~ \( -name <span style="color:#ff8c00;font-weight:bold;">hugo.toml</span> -o -name <span style="color:#2ecc71;font-weight:bold;">hugo.yaml</span> -o -name <span style="color:#ff4fd8;font-weight:bold;">config.toml</span> \) -not -path "*/node_modules/*" -not -path "*/themes/*" -not -path "*/.cargo/*" -not -path "*/.cache/*" 2>/dev/null | sed -e 's/hugo\.toml$/\x1b[1;38;5;208m&\x1b[0m/' -e 's/hugo\.yaml$/\x1b[1;32m&\x1b[0m/' -e 's/config\.toml$/\x1b[1;38;5;201m&\x1b[0m/'`</pre>

The three names it looks for: <span style="color:#ff8c00;font-weight:bold;">hugo.toml</span> (current default) · <span style="color:#2ecc71;font-weight:bold;">hugo.yaml</span> (same config, YAML flavor) · <span style="color:#ff4fd8;font-weight:bold;">config.toml</span> (older name, also used by other apps)

The `| sed ...` on the end colors each hit in the terminal: `\x1b[...m` turns a color on, `&` is the matched name, `\x1b[0m` turns it off. Drop everything from `| sed` on for the plain version.

The two `.cargo`/`.cache` excludes are mine: without them this box also lists 9 Rust `config.toml` files and the cached Hextra theme. Four real sites: `thrown-home-labbing` and `Documents/ThrownHomeLabbing-GitHub` (two clones of the same GitHub repo, careful which one you edit), plus `my-docs` and `thrown-docs`. Swap `~` for `/` (with sudo) to search the whole machine, for example `/var/www`, `/srv`.

*Real output, 2026-11-28.*

<pre><code>thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ find ~ \( -name <span style="color:#ff8c00;font-weight:bold;">hugo.toml</span> -o -name <span style="color:#2ecc71;font-weight:bold;">hugo.yaml</span> -o -name <span style="color:#ff4fd8;font-weight:bold;">config.toml</span> \) -not -path "*/node_modules/*" -not -path "*/themes/*" -not -path "*/.cargo/*" -not -path "*/.cache/*" 2>/dev/null | sed -e 's/hugo\.toml$/\x1b[1;38;5;208m&\x1b[0m/' -e 's/hugo\.yaml$/\x1b[1;32m&\x1b[0m/' -e 's/config\.toml$/\x1b[1;38;5;201m&\x1b[0m/'
/home/thrownwolf/my-docs/<span style="color:#2ecc71;font-weight:bold;">hugo.yaml</span>
/home/thrownwolf/Documents/ThrownHomeLabbing-GitHub/<span style="color:#ff8c00;font-weight:bold;">hugo.toml</span>
/home/thrownwolf/thrown-home-labbing/<span style="color:#ff8c00;font-weight:bold;">hugo.toml</span>
/home/thrownwolf/thrown-docs/<span style="color:#2ecc71;font-weight:bold;">hugo.yaml</span>
</code></pre>

## Look around inside

`cd` into the site folder first. Every command here runs from the site root.

| Command | What it tells you |
| --- | --- |
| `ls` | The folder layout (see the table below) |
| `hugo env` | Hugo version, Go version, environment |
| `hugo config \| head -40` | The config Hugo actually ends up using (your file plus defaults) |
| `hugo list all` | Every piece of content: path, title, date, draft status |
| `git remote -v` | Which GitHub repo the site pushes to |

What each folder is for:

| Folder | What it's for |
| --- | --- |
| `content/` | **Your posts and pages (Markdown).** 90% of your time is here |
| `hugo.toml` | Site title, baseURL, theme, menus |
| `themes/` | The theme, usually a git submodule |
| `layouts/` | Your overrides of the theme's templates |
| `static/` | Images and files copied as-is |
| `assets/` | CSS/JS that Hugo processes |
| `archetypes/` | Templates for new posts |
| `data/` | YAML/JSON/TOML data files templates can read |
| `public/` | **Build output.** Never edit it, because it gets overwritten |

### `ls (Hugo site root)`

The site's folder layout.

```bash
ls
```

`resources/` is Hugo's processed-asset cache and is safe to delete. `public/` only exists after a build.

Mine: no `themes/` but `go.mod`/`go.sum` = the theme (Hextra) comes in as a **Hugo module**. No `static/`. A `Makefile` = shortcuts (`cat Makefile` to see them). `ls -a` also shows hidden `.github/` where a pipeline would live.

*Real output, 2026-11-28, from `~/thrown-home-labbing`.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ ls
Makefile  README.md  assets  content  go.mod  go.sum  hugo.toml  layouts  public
```

### `hugo env`

Hugo version, Go version, environment.

```bash
hugo env
```

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/mysite$ hugo env
hugo v0.152.2-6abdacad3f3fe944ea42177844469139e81feda6+extended linux/amd64 BuildDate=2026-10-24T15:31:49Z VendorInfo=gohugoio
GOOS="linux"
GOARCH="amd64"
GOVERSION="go1.25.3"
github.com/sass/libsass="3.6.6"
github.com/webmproject/libwebp="v1.3.2"
```

### `hugo config`

The config Hugo actually ends up using.

```bash
hugo config | head -40
```

Handy: `hugo config | grep -i baseurl`. Mine: **baseurl** `https://thrownwolfcon.github.io/thrown-home-labbing/` = GitHub Pages project site. No `theme =` line, the theme comes from `[module] module.imports`. A wrong **baseURL** is the #1 cause of broken CSS and links after deploying.

*Real output, 2026-11-28, from `~/thrown-home-labbing`.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo config | grep -iE '^(baseurl|title|theme)|module'
baseurl = 'https://thrownwolfcon.github.io/thrown-home-labbing/'
themesdir = 'themes'
title = 'Thrown Home Labbing'
titlecasestyle = 'AP'
  [caches.modulegitinfo]
    dir = ':cacheDir/modules'
  [caches.modulequeries]
    dir = ':cacheDir/modules'
  [caches.modules]
    dir = ':cacheDir/modules'
[module]
  [[module.imports]]
  [[module.mounts]]
  [[module.mounts]]
  [[module.mounts]]
  [[module.mounts]]
  [[module.mounts]]
  [[module.mounts]]
  [[module.mounts]]
```

### `hugo list all`

Every piece of content with date and draft status.

```bash
hugo list all
```

It's CSV. `draft` = true means the page won't show on the live site. Also `hugo list drafts`, `hugo list future`, `hugo list expired`. Mine: ~48 pages, all dated `0001-01-01` = no `date:` in front matter (normal for docs). Titles with a comma or quotes break the column view, a display quirk only. Pretty view: `hugo list all | column -s, -t | less -S`

*Real output, 2026-11-28, from `~/thrown-home-labbing`.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ hugo list all | column -s, -t | cut -c1-150
path                                                           slug  title                                                             date
content/docs/contribute/set-up-ubuntu/index.md                       Set up your computer (Ubuntu)                                     0001-01-01T00:0
content/docs/contribute/make-a-change/index.md                       "Make a change                                                     step by step"
content/docs/contribute/troubleshooting/index.md                     When something goes wrong                                         0001-01-01T00:0
content/docs/labs/observability/alloy-loki/index.md                  Ship journald logs to Loki with Alloy                             0001-01-01T00:0
content/docs/labs/linux/debug-failing-service/index.md               Debug a failing service                                           0001-01-01T00:0
content/docs/labs/storage/disk-full/index.md                         Disk full? Find out why                                           0001-01-01T00:0
content/docs/getting-started/_index.md                               Getting started                                                   0001-01-01T00:0
content/docs/tools/git/index.md                                      Git                                                               0001-01-01T00:0
content/docs/getting-started/how-labs-work/index.md                  How the labs work                                                 0001-01-01T00:0
content/docs/labs/containers/install-docker/index.md                 Install Docker on Ubuntu                                          0001-01-01T00:0
content/docs/contribute/lab-template/index.md                        Lab template                                                      0001-01-01T00:0
content/docs/labs/networking/layered-troubleshooting/index.md        Layer-by-layer network troubleshooting                            0001-01-01T00:0
content/docs/labs/linux/_index.md                                    Linux and systemd                                                 0001-01-01T00:0
content/docs/labs/security/passwordless-ssh/index.md                 Passwordless SSH                                                  0001-01-01T00:0
content/docs/labs/git/reflog-recovery/index.md                       "Recover ""lost"" commits with reflog"                            0001-01-01T00:0
content/docs/career/support-to-staff-writer/index.md                 From support engineer to staff technical writer: a reality check  0001-01-01T00:0
content/docs/labs/containers/compose-app/index.md                    Multi-container app with Compose                                  0001-01-01T00:0
content/docs/labs/storage/deleted-but-open/index.md                  The deleted-but-open file                                         0001-01-01T00:0
content/docs/labs/_index.md                                          Labs                                                              0001-01-01T00:0
content/docs/tools/make/index.md                                     Make                                                              0001-01-01T00:0
content/docs/labs/git/merge-conflict/index.md                        Untangle a merge conflict                                         0001-01-01T00:0
content/docs/labs/networking/_index.md                               Networking                                                        0001-01-01T00:0
content/docs/labs/networking/refused-vs-timeout/index.md             Connection refused vs. timeout                                    0001-01-01T00:0
content/docs/contribute/style-and-linting/index.md                   Style and linting                                                 0001-01-01T00:0
content/docs/getting-started/troubleshooting-method/index.md         Troubleshooting method                                            0001-01-01T00:0
content/docs/labs/linux/write-your-own-unit/index.md                 Write your own unit safely                                        0001-01-01T00:0
content/docs/labs/security/own-ca/index.md                           Your own certificate authority                                    0001-01-01T00:0
content/docs/labs/linux/boot-and-dependencies/index.md               Boot targets and slow startups                                    0001-01-01T00:0
content/docs/labs/containers/cgroups-limits/index.md                 Cap a container with cgroups                                      0001-01-01T00:0
content/docs/tools/go/index.md                                       Go                                                                0001-01-01T00:0
content/docs/skills-map/index.md                                     Skills map                                                        0001-01-01T00:0
content/docs/labs/storage/_index.md                                  Storage                                                           0001-01-01T00:0
content/docs/labs/containers/_index.md                               Containers                                                        0001-01-01T00:0
content/docs/labs/linux/harden-a-service/index.md                    Harden a service                                                  0001-01-01T00:0
content/docs/tools/hugo/index.md                                     Hugo                                                              0001-01-01T00:0
content/docs/labs/git/_index.md                                      Git                                                               0001-01-01T00:0
content/docs/labs/linux/systemd-timer/index.md                       Replace cron with a systemd timer                                 0001-01-01T00:0
content/docs/tools/vale/index.md                                     Vale                                                              0001-01-01T00:0
content/docs/tools/markdownlint/index.md                             markdownlint and Node.js                                          0001-01-01T00:0
content/docs/labs/security/_index.md                                 Security and access                                               0001-01-01T00:0
content/docs/labs/linux/sed-config-edits/index.md                    Edit config files with sed                                        0001-01-01T00:0
content/docs/tools/github-actions/index.md                           GitHub Actions                                                    0001-01-01T00:0
content/docs/labs/observability/_index.md                            Observability                                                     0001-01-01T00:0
content/docs/tools/_index.md                                         Docs-as-code tools                                                0001-01-01T00:0
content/docs/career/_index.md                                        Career paths                                                      0001-01-01T00:0
content/docs/contribute/_index.md                                    Contribute                                                        0001-01-01T00:0
content/docs/_index.md                                               Documentation                                                     0001-01-01T00:0
content/_index.md                                                    Thrown Home Labbing                                               0001-01-01T00:0
```

### `git remote -v`

Which GitHub repo this folder pushes to.

```bash
git remote -v
```

Run from the site root. Check another folder without cd: `git -C ~/path/to/folder remote -v`. Two folders with the same remote = two clones of one repo; compare with `git -C <folder> log -1 --oneline` and `git -C <folder> status -sb` before editing.

*Real output, 2026-11-28.*

**My output:**

```text
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git remote -v
origin  https://github.com/ThrownWolfCon/thrown-home-labbing.git (fetch)
origin  https://github.com/ThrownWolfCon/thrown-home-labbing.git (push)
thrownwolf@thrownwolf-5570:~/thrown-home-labbing$ git -C ~/Documents/ThrownHomeLabbing-GitHub remote -v
origin  https://github.com/ThrownWolfCon/thrown-home-labbing.git (fetch)
origin  https://github.com/ThrownWolfCon/thrown-home-labbing.git (push)
```

## Start it yourself

Run it yourself. Stop any dev server with **Ctrl+C**.

| Command | What it tells you |
| --- | --- |
| `hugo server -D` | Live dev server with drafts at <http://localhost:1313> |
| `hugo server -D --bind 0.0.0.0` | Same, but reachable from other machines on your LAN |
| `hugo` | One-off production build into `public/` (no drafts) |

### `hugo server -D`

Live dev server including drafts.

```bash
hugo server -D
```

`-D` = include drafts. Port taken? Add `-p 1314`. Page looks stale? Add `--disableFastRender`.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/mysite$ hugo server -D
Watching for changes in /home/thrownwolf/mysite/{archetypes,assets,content,data,i18n,layouts,static,themes}
Watching for config changes in /home/thrownwolf/mysite/hugo.toml
Start building sites …
hugo v0.152.2-6abdacad3f3fe944ea42177844469139e81feda6+extended linux/amd64 BuildDate=2026-10-24T15:31:49Z VendorInfo=gohugoio

                   | EN
-------------------+-----
  Pages            | 12
  Paginator pages  |  0
  Non-page files   |  0
  Static files     |  3
  Processed images |  0
  Aliases          |  1
  Cleaned          |  0

Built in 38 ms
Environment: "development"
Serving pages from disk
Running in Fast Render Mode. For full rebuilds on change: hugo server --disableFastRender
Web Server is available at http://localhost:1313/ (bind address 127.0.0.1)
Press Ctrl+C to stop
```

### `hugo server -D --bind 0.0.0.0`

Dev server reachable from your LAN.

```bash
hugo server -D --bind 0.0.0.0
```

Browse from another box at `http://<this-machine-ip>:1313` (see `ip -br addr`). If links point back at localhost, add `--baseURL http://192.168.1.29:1313/`. Firewall may need 1313 open (`sudo ufw status verbose`).

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/mysite$ hugo server -D --bind 0.0.0.0
...
Built in 41 ms
Environment: "development"
Serving pages from disk
Web Server is available at http://localhost:1313/ (bind address 0.0.0.0)
Press Ctrl+C to stop
```

### `hugo (production build)`

One-off production build into public/.

```bash
hugo
```

One fewer page than dev mode, because drafts are excluded. Check the result: `ls public/`. For deploys use `hugo --gc --minify`. This is what the GitHub pipeline will run in Section 3.

**Example output** (not captured from my machine yet):

```text
thrownwolf@thrownwolf-5570:~/mysite$ hugo
Start building sites …
hugo v0.152.2-6abdacad3f3fe944ea42177844469139e81feda6+extended linux/amd64 BuildDate=2026-10-24T15:31:49Z VendorInfo=gohugoio

                   | EN
-------------------+-----
  Pages            | 11
  Paginator pages  |  0
  Non-page files   |  0
  Static files     |  3
  Processed images |  0
  Aliases          |  1
  Cleaned          |  0

Total in 52 ms
```

## Next steps

- Next: [episode 2: Git said "in sync." Here's how to check](../ep-2-git-said-in-sync/)
