---
title: "Windows network troubleshooting, part 2: Where does it go? Routing and DNS"
linkTitle: "Windows, part 2: Where does it go? Routing and DNS"
description: "Part 2 climbs to routing and DNS: which route wins, pathping (Windows' answer to mtr), tracert, and how Windows decides who answers a name."
weight: 40
params:
  topic: tutorial
  area: "Networking"
  time: "about 15 minutes"
  difficulty: "Beginner"
tags: ["Networking", "Windows"]
---

{{< lab-meta >}}

Part 2 climbs to routing and DNS: which route wins, pathping (Windows' answer to mtr), tracert, and how Windows decides who answers a name. Hosts file, cache, then the DNS server.

## Watch the video

{{< youtube x1ZprsfoTd0 >}}

[Watch part 2 on YouTube](https://www.youtube.com/watch?v=x1ZprsfoTd0)

{{< callout type="default" >}}
**Windows network troubleshooting for a Linux guy** is a five-part Thrown Wolf video series. Every command below was run on my own Windows desktop, and the output is what I got.

- [Part 1: Is the link even up?](../windows-part-1-is-the-link-up/)
- Part 2: Where does it go? Routing and DNS (this page)
- [Part 3: Who's talking? Ports and firewall](../windows-part-3-ports-and-firewall/)
- [Part 4: Is the app answering? curl and packet capture](../windows-part-4-curl-and-packet-capture/)
- [Part 5: What happened? Counters, event logs, and the WLAN report](../windows-part-5-counters-logs-wlan-report/)
{{< /callout >}}

## Commands at a glance

Each Windows command, the question it answers, and the Linux command I already knew.

| Windows | Answers | Linux |
| --- | --- | --- |
| `Find-NetRoute -RemoteIPAddress IP` | which route + NIC wins | `ip route get IP` |
| `Get-NetRoute  /  route print -4` | the routing table | `ip route` |
| `ping -n 4 GATEWAY` | is the gateway there? | `ping -c 4` |
| `pathping -n -q 20 HOST` | loss per hop | `mtr -n` |
| `tracert -d HOST` | the path, no DNS lookups | `traceroute -n` |
| `Get-Content ...\drivers\etc\hosts` | the hosts file | `cat /etc/hosts` |
| `Resolve-DnsName HOST` | full DNS answer, TTLs | `dig HOST` |
| `... -NoHostsFile -DnsOnly` | ask the DNS server only | `dig @SERVER` |

## Video chapters

- **0:00** Routing + reachability: pathping, ping, tracert
- **3:13** DNS: hosts file, cache, Resolve-DnsName
- **5:33** Cheat sheet

## Routing and Reachability

The commands in this step:

```powershell
route print -4                                    # routing table; check the 0.0.0.0 default route and metrics
Get-NetRoute                                      # PowerShell routing table
Find-NetRoute -RemoteIPAddress 8.8.8.8            # which route/interface/source IP would be used
ping -n 4 192.168.1.1                             # can you reach the gateway?
ping -n 4 1.1.1.1                                 # can you reach the internet by IP?
tracert -d thrownwolf.com                         # per-hop path (-d skips reverse DNS, much faster)
pathping -n -q 20 thrownwolf.com                  # traceroute + ping combined, loss per hop (Windows mtr)
```

### route print -4

Routing table; check the 0.0.0.0 default route and metrics.

`route print -4`

Lowest total metric wins when there are two default routes (same idea as `metric 100` vs `metric 600` on Linux). Note the Tailscale /32 routes and the 10.42.0.0/24 routes via .21 and .23 (k3s/Flannel pods).

**My output:**

```text
PS C:\Users\Michael> route print -4

===========================================================================
Interface List
 31...........................Tailscale Tunnel
  9...38 7a 0e dc 5e 15 ......Hyper-V Virtual Ethernet Adapter #2
  8...38 7a 0e dc 5e 16 ......Microsoft Wi-Fi Direct Virtual Adapter
  4...3a 7a 0e dc 5e 15 ......Microsoft Wi-Fi Direct Virtual Adapter #2
  2...38 7a 0e dc 5e 19 ......Bluetooth Device (Personal Area Network)
  1...........................Software Loopback Interface 1
 38...00 15 5d 46 cb bd ......Hyper-V Virtual Ethernet Adapter
 55...00 15 5d f6 29 1e ......Hyper-V Virtual Ethernet Adapter #3
===========================================================================

IPv4 Route Table
===========================================================================
Active Routes:
Network Destination        Netmask          Gateway       Interface  Metric
          0.0.0.0          0.0.0.0      192.168.1.1     192.168.1.29     25
        10.42.0.0    255.255.255.0     192.168.1.23     192.168.1.29     26
        10.42.0.0    255.255.255.0     192.168.1.21     192.168.1.29     26
     100.64.78.29  255.255.255.255         On-link      100.72.15.14      5
     100.72.15.14  255.255.255.255         On-link      100.72.15.14    261
    100.74.155.96  255.255.255.255         On-link      100.72.15.14      5
   100.74.223.128  255.255.255.255         On-link      100.72.15.14      5
     100.88.78.56  255.255.255.255         On-link      100.72.15.14      5
    100.90.186.24  255.255.255.255         On-link      100.72.15.14      5
      100.92.41.1  255.255.255.255         On-link      100.72.15.14      5
      100.97.3.70  255.255.255.255         On-link      100.72.15.14      5
  100.100.100.100  255.255.255.255         On-link      100.72.15.14      5
    100.102.51.94  255.255.255.255         On-link      100.72.15.14      5
   100.109.145.45  255.255.255.255         On-link      100.72.15.14      5
   100.111.116.52  255.255.255.255         On-link      100.72.15.14      5
  100.112.162.127  255.255.255.255         On-link      100.72.15.14      5
    100.121.36.20  255.255.255.255         On-link      100.72.15.14      5
        127.0.0.0        255.0.0.0         On-link         127.0.0.1    331
        127.0.0.1  255.255.255.255         On-link         127.0.0.1    331
  127.255.255.255  255.255.255.255         On-link         127.0.0.1    331
      172.21.16.0    255.255.240.0         On-link       172.21.16.1   5256
      172.21.16.1  255.255.255.255         On-link       172.21.16.1   5256
    172.21.31.255  255.255.255.255         On-link       172.21.16.1   5256
     172.28.224.0    255.255.240.0         On-link      172.28.224.1   5256
     172.28.224.1  255.255.255.255         On-link      172.28.224.1   5256
   172.28.239.255  255.255.255.255         On-link      172.28.224.1   5256
      192.168.1.0    255.255.255.0         On-link      192.168.1.29    281
     192.168.1.29  255.255.255.255         On-link      192.168.1.29    281
    192.168.1.255  255.255.255.255         On-link      192.168.1.29    281
... (14 more lines)
```

### Get-NetRoute

PowerShell routing table.

```powershell
Get-NetRoute -AddressFamily IPv4 | Where-Object NextHop -ne '0.0.0.0' | Format-Table ifIndex,InterfaceAlias,DestinationPrefix,NextHop,RouteMetric,InterfaceMetric -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-NetRoute -AddressFamily IPv4 | Where-Object NextHop -ne '0.0.0.0' | Format-Table ifIndex,InterfaceAlias,DestinationPrefix,NextHop,RouteMetric,InterfaceMetric -AutoSize

ifIndex InterfaceAlias      DestinationPrefix NextHop      RouteMetric InterfaceMetric
------- --------------      ----------------- -------      ----------- ---------------
      9 vEthernet (outside) 10.42.0.0/24      192.168.1.21           1              25
      9 vEthernet (outside) 10.42.0.0/24      192.168.1.23           1              25
      9 vEthernet (outside) 0.0.0.0/0         192.168.1.1            0              25
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetRoute -AddressFamily IPv4 | Where-Object NextHop -ne '0.0.0.0' | Format-Table -AutoSize   # across
Get-NetRoute -AddressFamily IPv4 | Where-Object NextHop -ne '0.0.0.0' | Format-List *            # down, every property
Get-NetRoute -AddressFamily IPv4 | Where-Object NextHop -ne '0.0.0.0' | Out-GridView             # sortable, filterable window
```

### Find-NetRoute -RemoteIPAddress 8.8.8.8

Which route/interface/source IP would be used.

```powershell
Find-NetRoute -RemoteIPAddress 8.8.8.8 | Format-List InterfaceAlias,IPAddress,DestinationPrefix,NextHop,RouteMetric
```

Windows' `ip route get`: tells you the interface and the source IP a packet would leave with.

**My output:**

```text
PS C:\Users\Michael> Find-NetRoute -RemoteIPAddress 8.8.8.8 | Format-List InterfaceAlias,IPAddress,DestinationPrefix,NextHop,RouteMetric

InterfaceAlias : vEthernet (outside)
IPAddress      : 192.168.1.29

InterfaceAlias    : vEthernet (outside)
DestinationPrefix : 0.0.0.0/0
NextHop           : 192.168.1.1
RouteMetric       : 0
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Find-NetRoute -RemoteIPAddress 8.8.8.8 | Format-Table -AutoSize   # across
Find-NetRoute -RemoteIPAddress 8.8.8.8 | Format-List *            # down, every property
Find-NetRoute -RemoteIPAddress 8.8.8.8 | Out-GridView             # sortable, filterable window
```

### ping -n 4 <gateway>

Can you reach the gateway?.

`ping -n 4 192.168.1.1`

**My output:**

```text
PS C:\Users\Michael> ping -n 4 192.168.1.1

Pinging 192.168.1.1 with 32 bytes of data:
Reply from 192.168.1.1: bytes=32 time=12ms TTL=64
Reply from 192.168.1.1: bytes=32 time=9ms TTL=64
Reply from 192.168.1.1: bytes=32 time=9ms TTL=64
Reply from 192.168.1.1: bytes=32 time=6ms TTL=64

Ping statistics for 192.168.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 6ms, Maximum = 12ms, Average = 9ms
```

### ping -n 4 1.1.1.1

Can you reach the internet by IP?.

`ping -n 4 1.1.1.1`

**My output:**

```text
PS C:\Users\Michael> ping -n 4 1.1.1.1

Pinging 1.1.1.1 with 32 bytes of data:
Reply from 1.1.1.1: bytes=32 time=19ms TTL=54
Reply from 1.1.1.1: bytes=32 time=55ms TTL=54
Reply from 1.1.1.1: bytes=32 time=20ms TTL=54
Reply from 1.1.1.1: bytes=32 time=19ms TTL=54

Ping statistics for 1.1.1.1:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 19ms, Maximum = 55ms, Average = 28ms
```

### tracert -d <host>

Per-hop path (-d skips reverse DNS, much faster).

`tracert -d thrownwolf.com`

Hops that show `*` but later hops answer are just routers that don't reply to ICMP; not a problem by themselves.

**My output:**

```text
PS C:\Users\Michael> tracert -d thrownwolf.com

Tracing route to thrownwolf.com [132.148.216.58]
over a maximum of 30 hops:

  1     4 ms     3 ms     2 ms  192.168.1.1
  2     5 ms     4 ms     4 ms  160.223.184.1
  3     *        *        *     Request timed out.
  4    24 ms    16 ms    16 ms  64.125.18.2
  5    19 ms    16 ms    15 ms  64.125.19.230
  6     *        *        *     Request timed out.
  7    17 ms    15 ms    15 ms  62.115.169.68
  8    19 ms    17 ms    25 ms  62.115.137.152
  9    26 ms    25 ms    24 ms  62.115.137.115
 10    38 ms    36 ms    36 ms  62.115.139.189
 11    55 ms    51 ms    51 ms  62.115.125.55
 12    49 ms    49 ms    50 ms  62.115.139.231
 13    63 ms    98 ms    61 ms  62.115.61.41
 14    54 ms    49 ms    50 ms  148.72.32.67
 15     *        *        *     Request timed out.
 16     *        *        *     Request timed out.
 17     *        *        *     Request timed out.
 18     *        *        *     Request timed out.
 19     *        *        *     Request timed out.
 20     *        *        *     Request timed out.
 21     *        *        *     Request timed out.
 22    51 ms    50 ms    51 ms  132.148.216.58

Trace complete.
```

### pathping -n -q 20 <host>

Traceroute + ping combined, loss per hop (Windows mtr).

`pathping -n -q 20 thrownwolf.com`

Gotcha caught here: pathping **stops discovering hops at the first router that doesn't answer** (hop 3), so it only computed stats for hops 0-2. When that happens, use `tracert -d` for the path, or install WinMTR / `mtr` in WSL.

**My output:**

```text
PS C:\Users\Michael> pathping -n -q 20 thrownwolf.com

Tracing route to thrownwolf.com [132.148.216.58]
over a maximum of 30 hops:
  0  192.168.1.29
  1  192.168.1.1
  2  160.223.184.1
  3     *        *        *
Computing statistics for 10 seconds...
            Source to Here   This Node/Link
Hop  RTT    Lost/Sent = Pct  Lost/Sent = Pct  Address
  0                                           192.168.1.29
                                0/  20 =  0%   |
  1    7ms     0/  20 =  0%     0/  20 =  0%  192.168.1.1
                                0/  20 =  0%   |
  2    6ms     0/  20 =  0%     0/  20 =  0%  160.223.184.1

Trace complete.
```

## DNS

The commands in this step:

```powershell
Resolve-DnsName thrownwolf.com                    # full answer via the configured resolver
Resolve-DnsName thrownwolf.com -Server 1.1.1.1    # bypass the local resolver
Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly  # skip hosts file, LLMNR and NetBIOS
nslookup thrownwolf.com                           # classic tool; shows which server answered
ipconfig /displaydns                              # what's in the DNS client cache
ipconfig /flushdns                                # clear the DNS cache (Clear-DnsClientCache does the same)
Get-Content C:\Windows\System32\drivers\etc\hosts  # Windows' /etc/hosts
```

### Resolve-DnsName thrownwolf.com

Full answer via the configured resolver.

```powershell
Resolve-DnsName thrownwolf.com
```

Windows' `dig`. Add `-Type MX`, `-Type TXT`, `-Type AAAA` etc. for other records.

**My output:**

```text
PS C:\Users\Michael> Resolve-DnsName thrownwolf.com

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
thrownwolf.com                                 A      10800 Answer     132.148.216.58
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Resolve-DnsName thrownwolf.com | Format-Table -AutoSize   # across
Resolve-DnsName thrownwolf.com | Format-List *            # down, every property
Resolve-DnsName thrownwolf.com | Out-GridView             # sortable, filterable window
```

### Resolve-DnsName thrownwolf.com -Server 1.1.1.1

Bypass the local resolver.

```powershell
Resolve-DnsName thrownwolf.com -Server 1.1.1.1
```

**My output:**

```text
PS C:\Users\Michael> Resolve-DnsName thrownwolf.com -Server 1.1.1.1

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
thrownwolf.com                                 A      10800 Answer     132.148.216.58
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Resolve-DnsName thrownwolf.com -Server 1.1.1.1 | Format-Table -AutoSize   # across
Resolve-DnsName thrownwolf.com -Server 1.1.1.1 | Format-List *            # down, every property
Resolve-DnsName thrownwolf.com -Server 1.1.1.1 | Out-GridView             # sortable, filterable window
```

### Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly

Skip hosts file, LLMNR and NetBIOS.

```powershell
Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly
```

**My output:**

```text
PS C:\Users\Michael> Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly

Name                                           Type   TTL   Section    IPAddress
----                                           ----   ---   -------    ---------
thrownwolf.com                                 A      9734  Answer     132.148.216.58
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly | Format-Table -AutoSize   # across
Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly | Format-List *            # down, every property
Resolve-DnsName thrownwolf.com -NoHostsFile -DnsOnly | Out-GridView             # sortable, filterable window
```

### nslookup thrownwolf.com

Classic tool; shows which server answered.

`nslookup thrownwolf.com`

`Server: UnKnown` just means the DNS server (the router) has no PTR record for itself. Harmless.

**My output:**

```text
PS C:\Users\Michael> nslookup thrownwolf.com

Server:  UnKnown
Address:  192.168.1.1

Name:    thrownwolf.com
Address:  132.148.216.58

Non-authoritative answer:
```

### ipconfig /displaydns

What's in the DNS client cache.

`ipconfig /displaydns`

*Needs an elevated (Run as administrator) PowerShell. Paste output here.*

**My output:**

```text
PS C:\WINDOWS\system32> ipconfig /displaydns

```

### ipconfig /flushdns

Clear the DNS cache (Clear-DnsClientCache does the same).

```powershell
Clear-DnsClientCache    # PowerShell equivalent
ipconfig /registerdns   # re-register this host in DNS (domain networks)
```

No output worth keeping: it prints `Successfully flushed the DNS Resolver Cache.` Do this after fixing a DNS record or hosts file so the old answer isn't served from cache.

### Get-Content C:\Windows\System32\drivers\etc\hosts

Windows' /etc/hosts.

```powershell
Get-Content C:\Windows\System32\drivers\etc\hosts
```

Entries here win over DNS for Resolve-DnsName, ping, browsers, etc. (but not nslookup). Tailscale MagicDNS writes its own section here.

**My output:**

```text
PS C:\Users\Michael> Get-Content C:\Windows\System32\drivers\etc\hosts

# Copyright (c) 1993-2009 Microsoft Corp.
#
# This is a sample HOSTS file used by Microsoft TCP/IP for Windows.
#
# This file contains the mappings of IP addresses to host names. Each
# entry should be kept on an individual line. The IP address should
# be placed in the first column followed by the corresponding host name.
# The IP address and the host name should be separated by at least one
# space.
#
# Additionally, comments (such as these) may be inserted on individual
# lines or following the machine name denoted by a '#' symbol.
#
# For example:
#
#      102.54.94.97     rhino.acme.com          # source server
#       38.25.63.10     x.acme.com              # x client host

# localhost name resolution is handled within DNS itself.
#    127.0.0.1       localhost
#    ::1             localhost

127.0.0.1    recovery.sys.oxide.test
# TailscaleHostsSectionStart
# This section contains MagicDNS entries for Tailscale.
# Do not edit this section manually.
# ... (36 Tailscale MagicDNS entries trimmed)
# TailscaleHostsSectionEnd
# Added by Docker Desktop
192.168.1.29 host.docker.internal
192.168.1.29 gateway.docker.internal
# To allow the same kube context to work on the host and the container:
127.0.0.1 kubernetes.docker.internal
# End of section
```

## Next steps

- Keep going with [part 3: Who's talking? Ports and firewall](../windows-part-3-ports-and-firewall/).
- Do the same checks on Linux with [layer-by-layer network troubleshooting](../layered-troubleshooting/).
