---
title: "Windows network troubleshooting, part 5: What happened? Counters, event logs, and the WLAN report"
linkTitle: "Windows, part 5: What happened? Counters, event logs, and the WLAN report"
description: "Part 5 wraps the series: live counters, Resource Monitor, the event logs I used to live in, and netsh wlan show wlanreport, a Wi-Fi report built right into Windows that I had no idea existed."
weight: 70
params:
  topic: tutorial
  area: "Networking"
  time: "about 15 minutes"
  difficulty: "Beginner"
tags: ["Networking", "Windows"]
---

{{< lab-meta >}}

Part 5 wraps the series: live counters, Resource Monitor, the event logs I used to live in, and netsh wlan show wlanreport, a Wi-Fi report built right into Windows that I had no idea existed.

## Watch the video

{{< youtube w_i-8bGpQh0 >}}

[Watch part 5 on YouTube](https://www.youtube.com/watch?v=w_i-8bGpQh0)

{{< callout type="default" >}}
**Windows network troubleshooting for a Linux guy** is a five-part Thrown Wolf video series. Every command below was run on my own Windows desktop, and the output is what I got.

- [Part 1: Is the link even up?](../windows-part-1-is-the-link-up/)
- [Part 2: Where does it go? Routing and DNS](../windows-part-2-routing-and-dns/)
- [Part 3: Who's talking? Ports and firewall](../windows-part-3-ports-and-firewall/)
- [Part 4: Is the app answering? curl and packet capture](../windows-part-4-curl-and-packet-capture/)
- Part 5: What happened? Counters, event logs, and the WLAN report (this page)
{{< /callout >}}

## Commands at a glance

Each Windows command, the question it answers, and the Linux command I already knew.

| Windows | Answers | Linux |
| --- | --- | --- |
| `Get-Counter '\Network Interface(*)\Bytes Total/sec'` | live throughput | `sar -n DEV 1` |
| `Get-Counter '\TCPv4\Segments Retransmitted/sec'` | retransmits = trouble | `nstat` |
| `iperf3 -c SERVER` | real bandwidth test | `iperf3 -c SERVER` |
| `resmon` | network use per process | `nethogs` |
| `Get-WinEvent -LogName '...Dhcp-Client/Admin'` | DHCP history | `journalctl -u NetworkManager` |
| `Get-WinEvent -FilterHashtable @{LogName='System'}` | NIC driver events | `journalctl -k` |
| `netsh wlan show wlanreport` | 3 days of Wi-Fi, as HTML | `journalctl + iw` |

## Video chapters

- **0:00** Counters, iperf3 + resmon
- **1:42** Event logs with Get-WinEvent
- **3:01** The WLAN report
- **3:46** Wrap
- **4:04** Cheat sheet

## Performance and bandwidth

The commands in this step:

```powershell
Get-Counter Network Interface                     # live bytes/sec per adapter
Get-Counter TCP retransmits                       # TCP segments retransmitted vs sent
resmon                                            # Resource Monitor → Network tab: bandwidth per process
iperf3 -c <server>                                # throughput between two hosts
```

### Get-Counter Network Interface

Live bytes/sec per adapter.

```powershell
(Get-Counter '\Network Interface(*)\Bytes Total/sec','\Network Interface(*)\Current Bandwidth').CounterSamples | Format-Table Path,CookedValue -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> (Get-Counter '\Network Interface(*)\Bytes Total/sec','\Network Interface(*)\Current Bandwidth').CounterSamples | Format-Table Path,CookedValue -AutoSize

Path                                                                                       CookedValue
----                                                                                       -----------
\\desktop-j7ahm1i\network interface(intel[r] wi-fi 6e ax211 160mhz)\bytes total/sec   606.783742274253
\\desktop-j7ahm1i\network interface(intel[r] wi-fi 6e ax211 160mhz)\current bandwidth        374000000
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
(Get-Counter '\Network Interface(*)\Bytes Total/sec','\Network Interface(*)\Current Bandwidth').CounterSamples | Format-Table -AutoSize   # across
(Get-Counter '\Network Interface(*)\Bytes Total/sec','\Network Interface(*)\Current Bandwidth').CounterSamples | Format-List *            # down, every property
(Get-Counter '\Network Interface(*)\Bytes Total/sec','\Network Interface(*)\Current Bandwidth').CounterSamples | Out-GridView             # sortable, filterable window
```

### Get-Counter TCP retransmits

TCP segments retransmitted vs sent.

```powershell
(Get-Counter '\TCPv4\Segments Retransmitted/sec','\TCPv4\Segments Sent/sec','\TCPv4\Connection Failures').CounterSamples | Format-Table Path,CookedValue -AutoSize
```

Run with `-Continuous` (Ctrl-C to stop) to watch it live while reproducing a problem.

**My output:**

```text
PS C:\Users\Michael> (Get-Counter '\TCPv4\Segments Retransmitted/sec','\TCPv4\Segments Sent/sec','\TCPv4\Connection Failures').CounterSamples | Format-Table Path,CookedValue -AutoSize

Path                                                    CookedValue
----                                                    -----------
\\desktop-j7ahm1i\tcpv4\segments retransmitted/sec                0
\\desktop-j7ahm1i\tcpv4\segments sent/sec          1.98790261861442
\\desktop-j7ahm1i\tcpv4\connection failures                     285
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
(Get-Counter '\TCPv4\Segments Retransmitted/sec','\TCPv4\Segments Sent/sec','\TCPv4\Connection Failures').CounterSamples | Format-Table -AutoSize   # across
(Get-Counter '\TCPv4\Segments Retransmitted/sec','\TCPv4\Segments Sent/sec','\TCPv4\Connection Failures').CounterSamples | Format-List *            # down, every property
(Get-Counter '\TCPv4\Segments Retransmitted/sec','\TCPv4\Segments Sent/sec','\TCPv4\Connection Failures').CounterSamples | Out-GridView             # sortable, filterable window
```

### resmon

Resource Monitor → Network tab: bandwidth per process.

```powershell
resmon
```

Resource Monitor → Network tab: per-process send/receive, TCP connections with latency and packet loss, and listening ports with firewall status. Quickest way to answer "what is eating my bandwidth?" (Windows' nethogs/iftop).

### iperf3 on Windows

Throughput between two hosts.

```powershell
iperf3 -s                 # on one end
iperf3 -c <server>        # on the other; measures throughput
iperf3 -c <server> -R     # reverse: server sends to you
```

Not built in: grab the Windows build from <https://iperf.fr/> or run it in WSL. Allow TCP 5201 inbound in the firewall on the server side.

## Event logs

The commands in this step:

```powershell
Get-WinEvent NetworkProfile                       # network connected/disconnected and profile changes
Get-WinEvent DHCP client                          # DHCP lease and address problems
Get-WinEvent WLAN-AutoConfig                      # Wi-Fi connects, disconnects and reason codes
Get-WinEvent System NIC driver                    # link up/down and driver errors from the System log
netsh wlan show wlanreport                        # HTML Wi-Fi history report (elevated)
```

### Get-WinEvent NetworkProfile

Network connected/disconnected and profile changes.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-NetworkProfile/Operational' -MaxEvents 4 | Format-List TimeCreated,Id,Message
```

**My output:**

```text
PS C:\Users\Michael> Get-WinEvent -LogName 'Microsoft-Windows-NetworkProfile/Operational' -MaxEvents 4 | Format-List TimeCreated,Id,Message

TimeCreated : 11/25/2026 10:09:03 PM
Id          : 4004
Message     : Network State Change Fired
                  New Internet Connection Profile: false
                  Connection Cost Changed: false
                  Domain Connectivity Level Changed: false
                  Network Connectivity Level Changed: true
                  Host Name Changed: false
                  Wwan Registration State Changed: false
                  Tethering Operational State Changed: false
                  Tethering Client Count Changed: false

TimeCreated : 11/25/2026 10:08:54 PM
Id          : 4004
Message     : Network State Change Fired
                  New Internet Connection Profile: false
                  Connection Cost Changed: false
                  Domain Connectivity Level Changed: false
                  Network Connectivity Level Changed: false
                  Host Name Changed: true
                  Wwan Registration State Changed: false
                  Tethering Operational State Changed: false
                  Tethering Client Count Changed: false

TimeCreated : 11/25/2026 10:08:54 PM
Id          : 20002
Message     : NSI Set Category Result
                  Profile GUID: {ffffffff-ffff-ffff-ffff-ffffffffffff}
                  Interface GUID: {d6c04faf-c971-4a45-b997-86955313652d}
                  Network Category: Public
                  IPv4 Error Code: 0
                  IPv6 Error Code: 0
                  Context: 3302


TimeCreated : 11/25/2026 10:08:54 PM
Id          : 4001
Message     : Entered State: Identifying Network Interface Guid: {d6c04faf-c971-4a45-b997-86955313652d}
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-NetworkProfile/Operational' -MaxEvents 4 | Format-Table -AutoSize   # across
Get-WinEvent -LogName 'Microsoft-Windows-NetworkProfile/Operational' -MaxEvents 4 | Format-List *            # down, every property
Get-WinEvent -LogName 'Microsoft-Windows-NetworkProfile/Operational' -MaxEvents 4 | Out-GridView             # sortable, filterable window
```

### Get-WinEvent DHCP client

DHCP lease and address problems.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Dhcp-Client/Admin' -MaxEvents 5 | Format-List TimeCreated,Id,LevelDisplayName,Message
```

Real find: DHCPNACK errors = the router refused the address this PC asked to renew (it handed that IP out elsewhere or its pool changed). Event 1002.

**My output:**

```text
PS C:\Users\Michael> Get-WinEvent -LogName 'Microsoft-Windows-Dhcp-Client/Admin' -MaxEvents 5 | Format-List TimeCreated,Id,LevelDisplayName,Message

TimeCreated      : 8/12/2026 1:34:04 PM
Id               : 1002
LevelDisplayName : Error
Message          : The IP address lease 192.168.1.27 for the Network Card with network address 0x387A0EDC5E15 has been denied by the DHCP server 192.168.1.1
                   (The DHCP Server sent a DHCPNACK message).

TimeCreated      : 7/11/2026 11:13:37 AM
Id               : 1002
LevelDisplayName : Error
Message          : The IP address lease 192.168.1.26 for the Network Card with network address 0x387A0EDC5E15 has been denied by the DHCP server 192.168.1.1
                   (The DHCP Server sent a DHCPNACK message).

TimeCreated      : 7/10/2026 10:48:08 AM
Id               : 1002
LevelDisplayName : Error
Message          : The IP address lease 192.168.1.22 for the Network Card with network address 0x387A0EDC5E15 has been denied by the DHCP server 192.168.1.1
                   (The DHCP Server sent a DHCPNACK message).

TimeCreated      : 7/9/2026 6:47:43 AM
Id               : 1002
LevelDisplayName : Error
Message          : The IP address lease 192.168.1.25 for the Network Card with network address 0x387A0EDC5E15 has been denied by the DHCP server 192.168.1.1
                   (The DHCP Server sent a DHCPNACK message).

TimeCreated      : 7/8/2026 9:27:24 AM
Id               : 1002
LevelDisplayName : Error
Message          : The IP address lease 192.168.1.41 for the Network Card with network address 0x387A0EDC5E15 has been denied by the DHCP server 192.168.1.1
                   (The DHCP Server sent a DHCPNACK message).
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-Dhcp-Client/Admin' -MaxEvents 5 | Format-Table -AutoSize   # across
Get-WinEvent -LogName 'Microsoft-Windows-Dhcp-Client/Admin' -MaxEvents 5 | Format-List *            # down, every property
Get-WinEvent -LogName 'Microsoft-Windows-Dhcp-Client/Admin' -MaxEvents 5 | Out-GridView             # sortable, filterable window
```

### Get-WinEvent WLAN-AutoConfig

Wi-Fi connects, disconnects and reason codes.

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' -MaxEvents 4 | Format-List TimeCreated,Id,Message
```

**My output:**

```text
PS C:\Users\Michael> Get-WinEvent -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' -MaxEvents 4 | Format-List TimeCreated,Id,Message

TimeCreated : 11/25/2026 9:56:02 PM
Id          : 8001
Message     : WLAN AutoConfig service has successfully connected to a wireless network.

              Network Adapter: Intel(R) Wi-Fi 6E AX211 160MHz
              Interface GUID: {2d2a20b5-9e17-44e1-93a8-be210b28d0b3}
              Connection Mode: Automatic connection with a profile
              Profile Name: home-wifi-5G
              SSID: home-wifi-5G
              BSS Type: Infrastructure
              PHY Type: 802.11ax
              Authentication: WPA2-Personal
              Encryption: AES-CCMP
              802.1x Enabled: No
              Hidden: false


TimeCreated : 11/25/2026 9:56:02 PM
Id          : 11005
Message     : Wireless security succeeded.

              Network Adapter: Intel(R) Wi-Fi 6E AX211 160MHz
              Interface GUID: {2d2a20b5-9e17-44e1-93a8-be210b28d0b3}
              Local MAC Address: 38:7A:0E:DC:5E:15
              Network SSID: home-wifi-5G
              BSS Type: Infrastructure


TimeCreated : 11/25/2026 9:56:02 PM
Id          : 11010
Message     : Wireless security started.

              Network Adapter: Intel(R) Wi-Fi 6E AX211 160MHz
              Interface GUID: {2d2a20b5-9e17-44e1-93a8-be210b28d0b3}
              Local MAC Address: 38:7A:0E:DC:5E:15
              Network SSID: home-wifi-5G
              BSS Type: Infrastructure
              Authentication: WPA2-Personal
              Encryption: AES-GCMP-128
              FIPS Mode: Disabled
              802.1x Enabled: No


TimeCreated : 11/25/2026 9:56:02 PM
Id          : 11001
... (8 more lines)
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-WinEvent -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' -MaxEvents 4 | Format-Table -AutoSize   # across
Get-WinEvent -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' -MaxEvents 4 | Format-List *            # down, every property
Get-WinEvent -LogName 'Microsoft-Windows-WLAN-AutoConfig/Operational' -MaxEvents 4 | Out-GridView             # sortable, filterable window
```

### Get-WinEvent System NIC driver

Link up/down and driver errors from the System log.

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Netwtw14','Microsoft-Windows-NDIS'} -MaxEvents 10 | Format-Table TimeCreated,ProviderName,Id,Message -AutoSize
```

Swap the provider for your NIC driver: Intel Wi-Fi = Netwtw10/Netwtw14, Intel wired = e1dexpress/e2fexpress, Realtek = rt640x64. Event Viewer → System, filter by Source, to find it.

**My output:**

```text
PS C:\Users\Michael> Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Netwtw14','Microsoft-Windows-NDIS'} -MaxEvents 10 | Format-Table TimeCreated,ProviderName,Id,Message -AutoSize

TimeCreated            ProviderName   Id Message
-----------            ------------   -- -------
11/25/2026 10:11:34 PM Netwtw14     6062 6062 - Wi-Fi Driver Info
11/25/2026 9:56:02 PM  Netwtw14     7021 7021 - Wi-Fi Driver Info
11/25/2026 8:34:57 PM  Netwtw14     6062 6062 - Wi-Fi Driver Info
11/25/2026 5:21:16 PM  Netwtw14     7021 7021 - Wi-Fi Driver Info
11/25/2026 5:20:58 PM  Netwtw14     7018 7018 - secure boot (SB4) configuration
11/25/2026 5:20:58 PM  Netwtw14     7017 7017 - Wi-Fi Driver Info
11/25/2026 5:20:58 PM  Netwtw14     7010 7010 - Wi-Fi Driver Enabled
11/25/2026 5:20:58 PM  Netwtw14     7002 7002 - Wi-Fi Driver Info
11/25/2026 5:20:58 PM  Netwtw14     7005 7005 - Wi-Fi Driver Info
11/25/2026 5:20:58 PM  Netwtw14     7006 7006 - Wi-Fi Driver Info
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Netwtw14','Microsoft-Windows-NDIS'} -MaxEvents 10 | Format-Table -AutoSize   # across
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Netwtw14','Microsoft-Windows-NDIS'} -MaxEvents 10 | Format-List *            # down, every property
Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Netwtw14','Microsoft-Windows-NDIS'} -MaxEvents 10 | Out-GridView             # sortable, filterable window
```

### netsh wlan show wlanreport

HTML Wi-Fi history report (elevated).

```powershell
# elevated
netsh wlan show wlanreport
# open C:\ProgramData\Microsoft\Windows\WlanReport\wlan-report-latest.html
```

HTML report of the last 3 days of Wi-Fi sessions: every connect, disconnect and the reason code, plus signal quality. Best single tool for "my Wi-Fi keeps dropping".

## Next steps

- Start the series over at [part 1](../windows-part-1-is-the-link-up/) on a different network, and compare.
- Do the same checks on Linux with [layer-by-layer network troubleshooting](../layered-troubleshooting/).
