---
title: "I built the proof: a job posting, answered with homelab demos"
linkTitle: "Built the proof"
description: "Instead of claiming the skills on a job posting, record a demo of each one. The tools, commands, and scorecard from the Thrown Wolf Built the Proof video."
weight: 20
params:
  topic: concept
tags: ["Career", "Linux", "Security", "Networking"]
---

A resume says you can do something. A demo shows it. I found a Principal Linux Systems Administrator posting, went through every requirement, and recorded a demo from my homelab for each one I could prove.

This page collects what the video shows: which requirement each demo answers, the tool, the commands, and how to try it yourself.

## Watch the video

{{< youtube dOcOxGs-LSA >}}

[Watch Thrown Wolf Built the Proof on YouTube](https://www.youtube.com/watch?v=dOcOxGs-LSA)

| Chapter | Requirement | Tool |
| --- | --- | --- |
| [0:00](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=0s) | The job posting | |
| [0:46](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=46s) | 24x7x365 monitoring | Uptime Kuma |
| [1:56](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=116s) | Systems administration | Webmin |
| [3:11](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=191s) | Fault and vulnerability analysis | OpenVAS / Greenbone |
| [4:08](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=248s) | Security and compliance | OpenSCAP |
| [6:48](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=408s) | Network troubleshooting | hping3 and tcpdump |
| [8:26](https://www.youtube.com/watch?v=dOcOxGs-LSA&t=506s) | Wrap-up and scorecard | |

## The method

1. Pick a real job posting you want, or one a level above you.
1. Copy every requirement into a list. Don't skip the ones you're weak on.
1. For each requirement, pick a tool you can run at home that proves it.
1. Record yourself using it. Unedited and a little messy is fine; real is the point.
1. Cut one short video: show the requirement, then the demo, then the next requirement.
1. End with an honest scorecard, including what you haven't done yet.

{{< callout type="info" >}}
**Why it works**

Interviewers hear "I'm familiar with" all day. A link to a video of you running the scan, reading the results, and explaining what you'd fix answers the question before they ask it.
{{< /callout >}}

## Requirement 1: 24x7x365 monitoring with Uptime Kuma

> Proactively monitor and maintain services to ensure 24x7x365 availability.

[Uptime Kuma](https://github.com/louislam/uptime-kuma) is a self-hosted status dashboard: it checks your sites, ports, and containers and shows what's up and what's down. In the video I tear the container down and bring it back with its data on a named Docker volume.

Commands from the video:

```bash
docker rm -fv uptime-kuma                 # remove the container (-f force, -v its anonymous volumes)
docker volume create uptime-kuma          # a named volume for the data
sudo ls /var/lib/docker/volumes           # where Docker keeps named volumes
docker pull louislam/uptime-kuma:1        # the image (I already had it)
```

To run it yourself, start the container on that volume and open `http://<server>:3001`:

```bash
docker run -d --restart=always -p 3001:3001 \
  -v uptime-kuma:/app/data --name uptime-kuma louislam/uptime-kuma:1
```

**What it proves:** you can deploy a monitoring service, keep its data separate from the container, and recover it.

## Requirement 2: systems administration with Webmin

> Design and implement systems administration solutions; maintain best practices across all environments.

[Webmin](https://webmin.com/) is a web console for managing a Linux machine. I run it on Parrot and Kali VMs and on my main homelab server.

- Open `https://<server>:10000`. It's HTTPS on port 10000, and the browser warns about the self-signed certificate (a fix for another day).
- The **Dashboard** shows the hostname, kernel, CPU, memory, disks, and network interfaces. On my main server it shows almost 30 TB of storage.
- **System statistics history** graphs CPU, real and virtual memory, processes, and disk I/O, so for one machine you don't need to stand up Prometheus and Grafana.
- **System → Running Processes** gives you `ps aux` and `htop` in a browser: sort by user, memory, or CPU, search, trace a process, or send it a signal (HUP, TERM, KILL).

**What it proves:** you can manage a whole machine, from logins to processes, from one console.

## Requirement 3: fault and vulnerability analysis with OpenVAS / Greenbone

> Identify and analyze faults, log relevant information, and report failures.

[Greenbone Community Edition](https://greenbone.github.io/docs/latest/) (OpenVAS) is a network vulnerability scanner. I run it with Docker Compose on my homelab server.

Commands from the video:

```bash
docker compose pull          # update all the Greenbone containers (about 20 GB the first time)
df -h                        # check you have room before you pull
watch -n 2 df -h             # watch the disk fill while it downloads
```

Then in the web UI, go to **Scans → Results**. My scan of the homelab server found 966 results. Each one tells you the affected software and OS, the impact, the fix, and the CVE. One example: a VLC media player denial-of-service.

**What it proves:** you can run a scanner, read the findings, and turn them into a fix list.

## Requirement 4: security and compliance with OpenSCAP

> Regularly provide input on ways to improve the stability, security, efficiency, and scalability of the environment.

[OpenSCAP](https://www.open-scap.org/) checks a machine against a security baseline such as PCI-DSS or NIST, then tells you how to fix what failed. A local scan is much faster than scanning over the network.

To try it on Ubuntu 24.04, these are the commands from my [OpenSCAP series](https://www.youtube.com/@thrown_wolf). The content file comes from the SCAP Security Guide release zip on GitHub (ComplianceAsCode):

```bash
sudo apt install -y openscap-scanner unzip curl          # oscap and the tools to fetch content
unzip -q scap-security-guide-*.zip                       # the downloaded SCAP Security Guide release
oscap info ssg-ubuntu2404-ds.xml                         # list the profiles in the content
sudo oscap xccdf eval \
  --profile xccdf_org.ssgproject.content_profile_cis_level1_server \
  --results ~/scan-results.xml --report ~/scan-report.html \
  ssg-ubuntu2404-ds.xml                                  # scan, write results and an HTML report
oscap xccdf generate fix --fix-type ansible \
  --profile xccdf_org.ssgproject.content_profile_cis_level1_server \
  ssg-ubuntu2404-ds.xml > fix.yml                        # remediation as an Ansible playbook
```

In my scan, the machine **did not satisfy 142 rules**. The report is one big HTML file per machine. You can filter it to one standard (I picked NIST) and to failures only. Every rule explains why it matters and how to fix it, with remediation in Bash or Ansible. Two that came up: *install AIDE* (file integrity checking) and *no empty passwords*.

**What it proves:** you can measure a system against a standard and produce a remediation plan, not just a list of problems.

{{< callout type="warning" >}}
Don't apply every remediation at once. Some rules change kernel or authentication settings, and fixing one can break something else. Test on a VM first.
{{< /callout >}}

## Requirement 5: network troubleshooting with hping3 and tcpdump

> Identify and analyze faults... on the network, too.

From Kali Linux on a Surface Pro, I sent crafted TCP packets at my router with `hping3` and watched them with `tcpdump`:

```bash
sudo hping3 -S -p 80 192.168.1.1     # TCP SYNs to the gateway, port 80
sudo tcpdump -n host 192.168.1.1     # watch the packets in another terminal
watch ifconfig                       # watch the RX/TX counters climb
```

The capture also showed a neighbor on `192.168.1.51` sending lots of UDP, and an *unreachable* reply for port 80, both worth chasing.

**What it proves:** you can generate traffic on purpose and read the packets, which is how you settle "is it the network?"

## The scorecard

The video ends with an honest score against the posting:

| Requirement | Proof | Status |
| --- | --- | --- |
| 24x7x365 monitoring | Uptime Kuma | Done |
| Systems administration | Webmin | Done |
| Fault and vulnerability analysis | OpenVAS / Greenbone | Done |
| Security and compliance | OpenSCAP (PCI-DSS, NIST) | Done |
| Network troubleshooting | hping3 and tcpdump | Done |
| Shell scripting, Git, Ubuntu | Every video on the channel | Done |
| AWS, Terraform, Ansible | | Next |

## Next steps

- Go deeper on OpenSCAP: install it, run your first scan, and read the report.
- Do the network checks step by step in [layer-by-layer network troubleshooting](../../labs/networking/layered-troubleshooting/).
- See the Windows side in [Windows network troubleshooting, part 1](../../labs/networking/windows-part-1-is-the-link-up/).
