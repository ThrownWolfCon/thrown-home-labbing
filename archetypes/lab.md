---
{{- /*
  Lab archetype. Use with:
    hugo new content --kind lab docs/labs/<area>/<lab-name>/index.md
  <area> is one of: linux networking storage containers git security observability
  Fills in title, area, tags and the next weight from the folder you create it in.
*/}}
{{- $areas := dict
    "linux"         (slice "Linux & systemd" "Linux")
    "networking"    (slice "Networking" "Networking")
    "storage"       (slice "Storage" "Storage")
    "containers"    (slice "Containers" "Containers")
    "git"           (slice "Git" "Git")
    "security"      (slice "Security & access" "Security")
    "observability" (slice "Observability" "Observability") }}
{{- $parts := split (strings.TrimSuffix "/" .File.Dir) "/" }}
{{- $key := "" }}
{{- if ge (len $parts) 3 }}{{ $key = index $parts 2 }}{{ end }}
{{- $info := index $areas $key | default (slice "TODO: area" "TODO") }}
{{- $weight := 10 }}
{{- with site.GetPage (printf "/docs/labs/%s" $key) }}
  {{- range .Pages }}{{ if ge .Weight $weight }}{{ $weight = add .Weight 10 }}{{ end }}{{ end }}
{{- end }}
title: "{{ replace .File.ContentBaseName "-" " " | humanize }}"
# linkTitle: "Short sidebar title"
description: "TODO: one sentence, the skill this keeps sharp."
weight: {{ $weight }}
draft: true  # delete this line when the lab is ready to publish
params:
  topic: tutorial
  area: "{{ index $info 0 }}"
  time: "about 20 minutes"
  difficulty: "Beginner"
tags: ["{{ index $info 1 }}"]
---

{{ "{{< lab-meta >}}" }}

## Goal

TODO: one or two sentences, the skill this keeps sharp.

## You'll need

- TODO: packages, sudo, earlier labs

## Setup

```bash
# TODO: commands that build the scenario. Never edit existing system config.
```

## Do it

TODO: the exercise. Prefer "break it, then investigate." Number the steps. Ask the reader to predict before revealing.

1. TODO

## What you should see

```text
TODO: sample output, sanitized (you@homelab, example.com, 192.0.2.x)
```

TODO: how to read it, what each important line means.

## Cleanup

```bash
# TODO: commands that undo everything in Setup and Do it
```

## Next steps

- TODO: a harder variation
- TODO: a related tool or concept
