---
title: "Windows network troubleshooting, part 3: Who's talking? Ports and firewall"
linkTitle: "Windows, part 3: Who's talking? Ports and firewall"
description: "Part 3 is ports and the firewall: every live connection with the process behind it, what's listening, old-school netstat, Test-NetConnection, then the three firewall profiles and what's allowed in."
weight: 50
params:
  topic: tutorial
  area: "Networking"
  time: "about 15 minutes"
  difficulty: "Beginner"
tags: ["Networking", "Windows"]
---

{{< lab-meta >}}

Part 3 is ports and the firewall: every live connection with the process behind it, what's listening, old-school netstat, Test-NetConnection, then the three firewall profiles and what's allowed in.

## Watch the video

{{< youtube g4tLhX8RTGQ >}}

[Watch part 3 on YouTube](https://www.youtube.com/watch?v=g4tLhX8RTGQ)

{{< callout type="default" >}}
**Windows network troubleshooting for a Linux guy** is a five-part Thrown Wolf video series. Every command below was run on my own Windows desktop, and the output is what I got.

- [Part 1: Is the link even up?](../windows-part-1-is-the-link-up/)
- [Part 2: Where does it go? Routing and DNS](../windows-part-2-routing-and-dns/)
- Part 3: Who's talking? Ports and firewall (this page)
- [Part 4: Is the app answering? curl and packet capture](../windows-part-4-curl-and-packet-capture/)
- [Part 5: What happened? Counters, event logs, and the WLAN report](../windows-part-5-counters-logs-wlan-report/)
{{< /callout >}}

## Commands at a glance

Each Windows command, the question it answers, and the Linux command I already knew.

| Windows | Answers | Linux |
| --- | --- | --- |
| `Get-NetTCPConnection -State Established` | live connections + process | `ss -tnp` |
| `Get-NetTCPConnection -State Listen` | open ports | `ss -tlnp` |
| `Get-NetUDPEndpoint` | UDP sockets | `ss -ulnp` |
| `netstat -ano  /  netstat -s -p tcp` | old school, still works | `netstat -tulpn` |
| `Test-NetConnection HOST -Port 443` | can I reach that port? | `nc -zv HOST 443` |
| `Get-NetConnectionProfile` | Public / Private / Domain | `nmcli / firewalld zone` |
| `Get-NetFirewallProfile` | is the firewall on? | `ufw status` |
| `Get-NetFirewallRule -Direction Inbound` | what's allowed in | `ufw status numbered` |

## Video chapters

- **0:00** Ports + connections: who's talking?
- **3:55** Firewall: profiles + inbound rules
- **6:18** Cheat sheet

## Transport layer: ports and connections

The commands in this step:

```powershell
Test-NetConnection thrownwolf.com -Port 443       # is a TCP port reachable? (Windows nc -zv)
Get-NetTCPConnection -State Listen                # listening TCP ports and owning processes
Get-NetTCPConnection -State Established           # established connections
Get-NetUDPEndpoint                                # listening UDP ports and owning processes
netstat -ano                                      # classic: all sockets with PID
netstat -s -p tcp                                 # protocol counters, including TCP retransmits and resets
```

### Test-NetConnection thrownwolf.com -Port 443

Is a TCP port reachable? (Windows nc -zv).

```powershell
Test-NetConnection thrownwolf.com -Port 443
```

Short alias: `tnc thrownwolf.com -p 443`. Add `-InformationLevel Detailed` for the route and source details, or `-TraceRoute` for a tracert.

**My output:**

```text
PS C:\Users\Michael> Test-NetConnection thrownwolf.com -Port 443

ComputerName     : thrownwolf.com
RemoteAddress    : 132.148.216.58
RemotePort       : 443
InterfaceAlias   : vEthernet (outside)
SourceAddress    : 192.168.1.29
TcpTestSucceeded : True
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Test-NetConnection thrownwolf.com -Port 443 | Format-Table -AutoSize   # across
Test-NetConnection thrownwolf.com -Port 443 | Format-List *            # down, every property
Test-NetConnection thrownwolf.com -Port 443 | Out-GridView             # sortable, filterable window
```

### Get-NetTCPConnection -State Listen

Listening TCP ports and owning processes.

```powershell
Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize
```

Windows' `ss -tlpn`. 0.0.0.0 / :: = listening on every interface; 127.0.0.1 / ::1 = local only.

**My output:**

```text
PS C:\Users\Michael> Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize

LocalAddress             LocalPort OwningProcess Process
------------             --------- ------------- -------
::                             135          4316 svchost
0.0.0.0                        135          4316 svchost
100.72.15.14                   139             4 System
172.28.224.1                   139             4 System
192.168.1.29                   139             4 System
172.21.16.1                    139             4 System
::                             445             4 System
::                            1984         32480 com.docker.backend
::1                           1984           580 wslrelay
0.0.0.0                       2179          6168 vmms
::                            2179          6168 vmms
0.0.0.0                       2968         23872 EEventManager
0.0.0.0                       5040         15444 svchost
::                            5357             4 System
127.0.0.1                     6463         23280 Discord
0.0.0.0                      27036          9900 steam
100.72.15.14                 46242          2964 tailscaled
0.0.0.0                      49664          4032 lsass
::                           49664          4032 lsass
0.0.0.0                      49665          3864 wininit
::                           49665          3864 wininit
0.0.0.0                      49666          6056 svchost
::                           49666          6056 svchost
::                           49667          6416 svchost
0.0.0.0                      49667          6416 svchost
0.0.0.0                      49668          7412 spoolsv
::                           49668          7412 spoolsv
::1                          49669          8236 jhi_service
::                           49672          3980 services
0.0.0.0                      49672          3980 services
127.0.0.1                    53707         28780 GitHubDesktop
fd7a:115c:a1e0::a038:f0e     56562          2964 tailscaled
127.0.0.1                    64478          9900 steam
127.0.0.1                    64480          9900 steam
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize   # across
Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-List *            # down, every property
Get-NetTCPConnection -State Listen | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,OwningProcess,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Out-GridView             # sortable, filterable window
```

### Get-NetTCPConnection -State Established

Established connections.

```powershell
Get-NetTCPConnection -State Established | Sort-Object RemotePort | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-NetTCPConnection -State Established | Sort-Object RemotePort | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize

LocalAddress LocalPort RemoteAddress   RemotePort Process
------------ --------- -------------   ---------- -------
192.168.1.29     54473 199.165.136.100        443 tailscaled
192.168.1.29     49424 20.59.87.225           443 svchost
192.168.1.29     56164 34.149.66.165          443 claude
192.168.1.29     50432 160.79.104.10          443 claude
192.168.1.29     51466 74.151.238.97          443 OneDrive
192.168.1.29     54447 192.200.0.103          443 tailscaled
192.168.1.29     54448 192.73.242.204         443 tailscaled
192.168.1.29     59524 18.97.36.49            443 claude
192.168.1.29     49421 20.59.87.226           443 svchost
192.168.1.29     49277 140.82.113.25          443 GitHubDesktop
192.168.1.29     56166 160.79.104.10          443 claude
192.168.1.29     56165 160.79.104.10          443 claude
192.168.1.29     58711 160.79.104.10          443 claude
192.168.1.29     64200 192.168.1.16          8008 steamwebhelper
192.168.1.29     54468 192.168.1.16          8009 steamwebhelper
192.168.1.29     53896 192.168.1.16          8009 vivaldi
192.168.1.29     55749 162.254.195.75       27018 steam
127.0.0.1        64480 127.0.0.1            50709 steam
127.0.0.1        64478 127.0.0.1            50710 steam
127.0.0.1        50710 127.0.0.1            64478 steamwebhelper
127.0.0.1        50709 127.0.0.1            64480 steamwebhelper
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetTCPConnection -State Established | Sort-Object RemotePort | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize   # across
Get-NetTCPConnection -State Established | Sort-Object RemotePort | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-List *            # down, every property
Get-NetTCPConnection -State Established | Sort-Object RemotePort | Select-Object LocalAddress,LocalPort,RemoteAddress,RemotePort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Out-GridView             # sortable, filterable window
```

### Get-NetUDPEndpoint

Listening UDP ports and owning processes.

```powershell
Get-NetUDPEndpoint | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-NetUDPEndpoint | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize

LocalAddress                 LocalPort Process
------------                 --------- -------
0.0.0.0                             53 svchost
172.28.224.1                        67 svchost
172.28.224.1                        68 svchost
::                                 123 svchost
0.0.0.0                            123 svchost
192.168.1.29                       137 System
100.72.15.14                       137 System
172.21.16.1                        137 System
172.28.224.1                       137 System
192.168.1.29                       138 System
172.28.224.1                       138 System
172.21.16.1                        138 System
100.72.15.14                       138 System
::                                 500 svchost
0.0.0.0                            500 svchost
fe80::3f1a:f4eb:8abe:974e%55      1900 svchost
fe80::35f7:c216:45e5:9b84%31      1900 svchost
::1                               1900 svchost
127.0.0.1                         1900 svchost
100.72.15.14                      1900 svchost
fe80::8b4c:fd82:2778:f47e%9       1900 svchost
172.28.224.1                      1900 svchost
192.168.1.29                      1900 svchost
172.21.16.1                       1900 svchost
fe80::ce81:79de:7121:8350%38      1900 svchost
192.168.1.29                      2968 EEventManager
172.28.224.1                      2968 EEventManager
172.21.16.1                       2968 EEventManager
100.72.15.14                      2968 EEventManager
::                                3702 svchost
0.0.0.0                           3702 svchost
0.0.0.0                           4500 svchost
::                                4500 svchost
0.0.0.0                           5050 svchost
::                                5353 steamwebhelper
0.0.0.0                           5353 vivaldi
::                                5355 svchost
0.0.0.0                           5355 svchost
100.72.15.14                     27036 steam
172.21.16.1                      27036 steam
172.28.224.1                     27036 steam
192.168.1.29                     27036 steam
::                               27036 steam
... (27 more lines)
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetUDPEndpoint | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-Table -AutoSize   # across
Get-NetUDPEndpoint | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Format-List *            # down, every property
Get-NetUDPEndpoint | Sort-Object LocalPort | Select-Object LocalAddress,LocalPort,@{n='Process';e={(Get-Process -Id $_.OwningProcess).ProcessName}} | Out-GridView             # sortable, filterable window
```

### netstat -ano

Classic: all sockets with PID.

`netstat -ano`

`-b` adds the process name but needs an elevated prompt. Match the PID with `Get-Process -Id <PID>` or Task Manager → Details.

**My output:**

```text
PS C:\Users\Michael> netstat -ano

Active Connections

  Proto  Local Address          Foreign Address        State           PID
  TCP    0.0.0.0:135            0.0.0.0:0              LISTENING       4316
  TCP    0.0.0.0:445            0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:1984           0.0.0.0:0              LISTENING       32480
  TCP    0.0.0.0:2179           0.0.0.0:0              LISTENING       6168
  TCP    0.0.0.0:2968           0.0.0.0:0              LISTENING       23872
  TCP    0.0.0.0:5040           0.0.0.0:0              LISTENING       15444
  TCP    0.0.0.0:5357           0.0.0.0:0              LISTENING       4
  TCP    0.0.0.0:7680           0.0.0.0:0              LISTENING       22316
  TCP    0.0.0.0:27036          0.0.0.0:0              LISTENING       9900
  TCP    0.0.0.0:49664          0.0.0.0:0              LISTENING       4032
  TCP    0.0.0.0:49665          0.0.0.0:0              LISTENING       3864
  TCP    0.0.0.0:49666          0.0.0.0:0              LISTENING       6056
  TCP    0.0.0.0:49667          0.0.0.0:0              LISTENING       6416
  TCP    0.0.0.0:49668          0.0.0.0:0              LISTENING       7412
  TCP    0.0.0.0:49672          0.0.0.0:0              LISTENING       3980
  TCP    100.72.15.14:139       0.0.0.0:0              LISTENING       4
  TCP    100.72.15.14:46242     0.0.0.0:0              LISTENING       2964
  TCP    127.0.0.1:6463         0.0.0.0:0              LISTENING       23280
  TCP    127.0.0.1:50709        127.0.0.1:64480        ESTABLISHED     15440
  TCP    127.0.0.1:50710        127.0.0.1:64478        ESTABLISHED     15440
  TCP    127.0.0.1:53707        0.0.0.0:0              LISTENING       28780
  TCP    127.0.0.1:64478        0.0.0.0:0              LISTENING       9900
  TCP    127.0.0.1:64478        127.0.0.1:50710        ESTABLISHED     9900
  TCP    127.0.0.1:64480        0.0.0.0:0              LISTENING       9900
  TCP    127.0.0.1:64480        127.0.0.1:50709        ESTABLISHED     9900
  TCP    172.21.16.1:139        0.0.0.0:0              LISTENING       4
```

### netstat -s

Protocol counters, including TCP retransmits and resets.

`netstat -s -p tcp`

Windows' `nstat`. Compare Segments Retransmitted to Segments Sent: here 10,392 / 1,802,943 ≈ 0.6%, which is fine. Several % means loss.

**My output:**

```text
PS C:\Users\Michael> netstat -s -p tcp

TCP Statistics for IPv4

  Active Opens                        = 4836
  Passive Opens                       = 38
  Failed Connection Attempts          = 284
  Reset Connections                   = 399
  Current Connections                 = 23
  Segments Received                   = 3567189
  Segments Sent                       = 1802943
  Segments Retransmitted              = 10392

Active Connections

  Proto  Local Address          Foreign Address        State
  TCP    127.0.0.1:50709        recovery:64480         ESTABLISHED
  TCP    127.0.0.1:50710        recovery:64478         ESTABLISHED
  TCP    127.0.0.1:64478        recovery:50710         ESTABLISHED
  TCP    127.0.0.1:64480        recovery:50709         ESTABLISHED
  TCP    192.168.1.29:49421     20.59.87.226:https     ESTABLISHED
  TCP    192.168.1.29:49424     20.59.87.225:https     ESTABLISHED
  TCP    192.168.1.29:53896     192.168.1.16:8009      ESTABLISHED
  TCP    192.168.1.29:54447     lb:https               ESTABLISHED
  TCP    192.168.1.29:54448     derp13d:https          ESTABLISHED
  TCP    192.168.1.29:54468     192.168.1.16:8009      ESTABLISHED
  TCP    192.168.1.29:54473     199.165.136.100:https  ESTABLISHED
  TCP    192.168.1.29:54478     a23-11-32-159:http     CLOSE_WAIT
  TCP    192.168.1.29:54875     160.79.104.10:https    ESTABLISHED
  TCP    192.168.1.29:55749     162-254-195-75:27018   ESTABLISHED
  TCP    192.168.1.29:56438     160.79.104.10:https    ESTABLISHED
  TCP    192.168.1.29:58398     74.151.238.101:https   TIME_WAIT
  TCP    192.168.1.29:58564     lb-140-82-112-25-iad:https  ESTABLISHED
  TCP    192.168.1.29:58711     160.79.104.10:https    ESTABLISHED
  TCP    192.168.1.29:59340     48.211.73.55:https     ESTABLISHED
  TCP    192.168.1.29:59341     48.211.73.55:https     ESTABLISHED
  TCP    192.168.1.29:60889     160.79.104.10:https    ESTABLISHED
  TCP    192.168.1.29:61766     7:https                ESTABLISHED
  TCP    192.168.1.29:62488     104.18.43.187:https    TIME_WAIT
  TCP    192.168.1.29:64027     58:https               TIME_WAIT
  TCP    192.168.1.29:64200     192.168.1.16:8008      ESTABLISHED
  TCP    192.168.1.29:64984     ec2-18-97-36-59:https  ESTABLISHED
```

## Firewall

The commands in this step:

```powershell
Get-NetConnectionProfile                          # which profile each network is on
Get-NetFirewallProfile                            # on/off, default actions and logging per profile
netsh advfirewall show allprofiles                # classic view of all profiles
Get-NetFirewallRule (enabled inbound allow)       # what's allowed in
Get-NetFirewallPortFilter for a port              # which rule opens port 3389?
```

### Get-NetConnectionProfile

Which profile each network is on.

```powershell
Get-NetConnectionProfile | Format-List Name,InterfaceAlias,NetworkCategory,IPv4Connectivity
```

Real find on this desktop: the bridged Wi-Fi shows up as **Unidentified network** on the **Public** profile, so Private-only rules (file sharing, network discovery) don't apply. Fix: `Set-NetConnectionProfile -InterfaceAlias "vEthernet (outside)" -NetworkCategory Private` (elevated).

**My output:**

```text
PS C:\Users\Michael> Get-NetConnectionProfile | Format-List Name,InterfaceAlias,NetworkCategory,IPv4Connectivity

Name             : Unidentified network
InterfaceAlias   : vEthernet (outside)
NetworkCategory  : Public
IPv4Connectivity : Internet

Name             : Tailscale
InterfaceAlias   : Tailscale
NetworkCategory  : Private
IPv4Connectivity : LocalNetwork
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetConnectionProfile | Format-Table -AutoSize   # across
Get-NetConnectionProfile | Format-List *            # down, every property
Get-NetConnectionProfile | Out-GridView             # sortable, filterable window
```

### Get-NetFirewallProfile

On/off, default actions and logging per profile.

```powershell
Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,LogBlocked,LogFileName -AutoSize
```

Turn on logging of drops (elevated): `Set-NetFirewallProfile -Profile Public,Private -LogBlocked True`, then read `C:\Windows\System32\LogFiles\Firewall\pfirewall.log`.

**My output:**

```text
PS C:\Users\Michael> Get-NetFirewallProfile | Format-Table Name,Enabled,DefaultInboundAction,DefaultOutboundAction,LogBlocked,LogFileName -AutoSize

Name    Enabled DefaultInboundAction DefaultOutboundAction LogBlocked LogFileName
----    ------- -------------------- --------------------- ---------- -----------
Domain    False        NotConfigured         NotConfigured      False %systemroot%\system32\LogFiles\Firewall\pfirewall.log
Private    True        NotConfigured         NotConfigured      False %systemroot%\system32\LogFiles\Firewall\pfirewall.log
Public     True        NotConfigured         NotConfigured      False %systemroot%\system32\LogFiles\Firewall\pfirewall.log
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetFirewallProfile | Format-Table -AutoSize   # across
Get-NetFirewallProfile | Format-List *            # down, every property
Get-NetFirewallProfile | Out-GridView             # sortable, filterable window
```

### netsh advfirewall show allprofiles

Classic view of all profiles.

`netsh advfirewall show allprofiles`

**My output:**

```text
PS C:\Users\Michael> netsh advfirewall show allprofiles

Domain Profile Settings:
----------------------------------------------------------------------
State                                 OFF
Firewall Policy                       BlockInbound,AllowOutbound
LocalFirewallRules                    N/A (GPO-store only)
LocalConSecRules                      N/A (GPO-store only)
InboundUserNotification               Enable
RemoteManagement                      Disable
UnicastResponseToMulticast            Enable

Logging:
LogAllowedConnections                 Disable
LogDroppedConnections                 Disable
FileName                              %systemroot%\system32\LogFiles\Firewall\pfirewall.log
MaxFileSize                           4096

Private Profile Settings:
----------------------------------------------------------------------
State                                 ON
Firewall Policy                       BlockInbound,AllowOutbound
LocalFirewallRules                    N/A (GPO-store only)
LocalConSecRules                      N/A (GPO-store only)
InboundUserNotification               Enable
RemoteManagement                      Disable
UnicastResponseToMulticast            Enable

Logging:
LogAllowedConnections                 Disable
LogDroppedConnections                 Disable
FileName                              %systemroot%\system32\LogFiles\Firewall\pfirewall.log
MaxFileSize                           4096

Public Profile Settings:
----------------------------------------------------------------------
State                                 ON
Firewall Policy                       BlockInbound,AllowOutbound
LocalFirewallRules                    N/A (GPO-store only)
LocalConSecRules                      N/A (GPO-store only)
InboundUserNotification               Enable
RemoteManagement                      Disable
UnicastResponseToMulticast            Enable

Logging:
LogAllowedConnections                 Disable
LogDroppedConnections                 Disable
... (4 more lines)
```

### Get-NetFirewallRule (enabled inbound allow)

What's allowed in.

```powershell
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Format-Table DisplayName,Profile -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Format-Table DisplayName,Profile -AutoSize

DisplayName                                                                                                                                              Profile
-----------                                                                                                                                              -------
Wi-Fi Direct Spooler Use (In)                                                                                                                             Public
Core Networking - IPv6 (IPv6-In)                                                                                                                             Any
Delivery Optimization (UDP-In)                                                                                                                               Any
Core Networking - Router Advertisement (ICMPv6-In)                                                                                                           Any
Core Networking - Destination Unreachable Fragmentation Needed (ICMPv4-In)                                                                                   Any
Core Networking - Dynamic Host Configuration Protocol (DHCP-In)                                                                                              Any
Network Discovery (WSD-In)                                                                                                                               Private
Core Networking - Dynamic Host Configuration Protocol for IPv6(DHCPV6-In)                                                                                    Any
Network Discovery for Teredo (SSDP-In)                                                                                                                    Public
Wi-Fi Direct Scan Service Use (In)                                                                                                                        Public
Network Discovery (WSD-In)                                                                                                                               Private
Network Discovery (WSD Events-In)                                                                                                                        Private
Core Networking - Neighbor Discovery Solicitation (ICMPv6-In)                                                                                                Any
Remote Assistance (DCOM-In)                                                                                                                               Domain
Network Discovery (WSD EventsSecure-In)                                                                                                                  Private
Remote Assistance (RA Server TCP-In)                                                                                                                      Domain
Network Discovery (UPnP-In)                                                                                                                              Private
Microsoft Media Foundation Network Source IN [UDP 5004-5009]                                                                                                 Any
Delivery Optimization (TCP-In)                                                                                                                               Any
Core Networking - Router Solicitation (ICMPv6-In)                                                                                                            Any
Wireless Display Infrastructure Back Channel (TCP-In)                                                                                                        Any
Network Discovery (Pub-WSD-In)                                                                                                                           Private
Remote Assistance (PNRP-In)                                                                                                                      Domain, Private
DIAL protocol server (HTTP-In)                                                                                                                            Domain
Core Networking - Neighbor Discovery Advertisement (ICMPv6-In)                                                                                               Any
Microsoft Media Foundation Network Source IN [TCP 554]                                                                                                       Any
Network Discovery (NB-Name-In)                                                                                                                           Private
Core Networking - Parameter Problem (ICMPv6-In)                                                                                                              Any
Core Networking - Teredo (UDP-In)                                                                                                                            Any
Remote Assistance (SSDP UDP-In)                                                                                                                  Domain, Private
Network Discovery for Teredo (UPnP-In)                                                                                                                    Public
Network Discovery (SSDP-In)                                                                                                                              Private
Connected Devices Platform (UDP-In)                                                                                                              Domain, Private
Connected Devices Platform (TCP-In)                                                                                                              Domain, Private
mDNS (UDP-In)                                                                                                                                            Private
Network Discovery (LLMNR-UDP-In)                                                                                                                         Private
Core Networking - Packet Too Big (ICMPv6-In)                                                                                                                 Any
Core Networking - IPHTTPS (TCP-In)                                                                                                                           Any
AllJoyn Router (TCP-In)                                                                                                                          Domain, Private
AllJoyn Router (UDP-In)                                                                                                                          Domain, Private
Core Networking - Multicast Listener Done (ICMPv6-In)                                                                                                        Any
Core Networking - Destination Unreachable (ICMPv6-In)                                                                                                        Any
Network Discovery (NB-Datagram-In)                                                                                                                       Private
... (148 more lines)
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Format-Table -AutoSize   # across
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Format-List *            # down, every property
Get-NetFirewallRule -Enabled True -Direction Inbound -Action Allow | Out-GridView             # sortable, filterable window
```

### Get-NetFirewallPortFilter for a port

Which rule opens port 3389?.

```powershell
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule | Format-Table DisplayName,Enabled,Profile,Action -AutoSize
```

*Needs an elevated (Run as administrator) PowerShell. Paste output here.*

Non-elevated it still listed the rules but finished with *Access is denied*:

**My output:**

```text
PS C:\Users\Michael> Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule | Format-Table DisplayName,Enabled,Profile,Action -AutoSize

DisplayName                         Enabled Profile Action
-----------                         ------- ------- ------
Remote Desktop - User Mode (UDP-In)   False     Any  Allow
Remote Desktop - User Mode (TCP-In)   False     Any  Allow
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule | Format-Table -AutoSize   # across
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule | Format-List *            # down, every property
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule | Out-GridView             # sortable, filterable window
```

## Next steps

- Keep going with [part 4: Is the app answering? curl and packet capture](../windows-part-4-curl-and-packet-capture/).
- Do the same checks on Linux with [layer-by-layer network troubleshooting](../layered-troubleshooting/).
