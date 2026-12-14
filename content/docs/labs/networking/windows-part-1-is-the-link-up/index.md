---
title: "Windows network troubleshooting, part 1: Is the link even up?"
linkTitle: "Windows, part 1: Is the link even up?"
description: "My daughter wanted a Steam game, so the Linux guy booted into Windows."
weight: 30
params:
  topic: tutorial
  area: "Networking"
  time: "about 15 minutes"
  difficulty: "Beginner"
tags: ["Networking", "Windows"]
---

{{< lab-meta >}}

My daughter wanted a Steam game, so the Linux guy booted into Windows. While I was there, I worked through my network troubleshooting notes on the Windows side, starting at the bottom: is the link up, what's my IP, and who's next door?

## Watch the video

{{< youtube qjst8df7U6M >}}

[Watch part 1 on YouTube](https://www.youtube.com/watch?v=qjst8df7U6M)

{{< callout type="default" >}}
**Windows network troubleshooting for a Linux guy** is a five-part Thrown Wolf video series. Every command below was run on my own Windows desktop, and the output is what I got.

- Part 1: Is the link even up? (this page)
- [Part 2: Where does it go? Routing and DNS](../windows-part-2-routing-and-dns/)
- [Part 3: Who's talking? Ports and firewall](../windows-part-3-ports-and-firewall/)
- [Part 4: Is the app answering? curl and packet capture](../windows-part-4-curl-and-packet-capture/)
- [Part 5: What happened? Counters, event logs, and the WLAN report](../windows-part-5-counters-logs-wlan-report/)
{{< /callout >}}

## Commands at a glance

Each Windows command, the question it answers, and the Linux command I already knew.

| Windows | Answers | Linux |
| --- | --- | --- |
| `Get-NetAdapter` | link up? speed? MAC? | `ip link` |
| `Get-NetAdapterAdvancedProperty` | driver settings | `ethtool -k` |
| `Get-NetAdapterStatistics` | bytes, errors, discards | `ip -s link` |
| `netsh wlan show interfaces` | Wi-Fi signal, radio | `iw dev wlan0 link` |
| `Get-NetIPConfiguration` | IP, gateway, DNS per NIC | `ip addr` |
| `Get-DnsClientServerAddress` | which DNS servers | `resolvectl status` |
| `Get-NetNeighbor  /  arp -a` | who's on my LAN | `ip neigh` |
| `ipconfig /all` | the classic, still works | `ip a` |

## Video chapters

- **0:00** A Linux guy boots into Windows
- **1:17** Link layer: is the interface up?
- **3:59** IP config, DNS servers + neighbors
- **6:00** Cheat sheet

## PowerShell output: table, list, grid

PowerShell cmdlets return **objects**, not text. How they show up depends on the formatter at the end of the pipeline. Leave it off and PowerShell guesses:

- **4 or fewer properties** → table (across)
- **5 or more properties** → list (down the side)
- Some cmdlets (Get-NetAdapter, Get-Process…) have a built-in default view that wins over both rules.

That's why `Get-NetTCPConnection ... | Select-Object` with 5 columns suddenly prints down the side. Add a formatter to pick the view yourself.

```powershell
... | Format-Table -AutoSize            # across; -AutoSize fits columns to the data
... | Format-Table -AutoSize -Wrap      # across, long values wrap instead of "..."
... | Format-Table Name,Status          # across, only these columns
... | Format-List *                     # down, EVERY property (great for finding property names)
... | Format-List Name,Status           # down, only these
... | Out-GridView                      # pop-up window: sort, filter, select
... | Out-GridView -PassThru            # pick rows in the window, they go back down the pipeline
... | Export-Csv C:\temp\out.csv -NoTypeInformation   # open in Excel
... | Out-String -Width 300             # stop wide tables getting cut off at the console width
```

Rules of thumb:

- **Format-* goes last.** It turns objects into display text, so nothing after it (Where-Object, Sort-Object, Export-Csv) works properly. Filter and sort first, format last.
- Short aliases: `ft` = Format-Table, `fl` = Format-List, `ogv` = Out-GridView. Fine at the prompt; write them out in notes and scripts.
- Table columns cut off with `...`? Add `-AutoSize`, `-Wrap`, or fewer columns, or switch to `Format-List`.
- Don't know what properties exist? `... | Get-Member -MemberType Property` or `... | Select-Object -First 1 | Format-List *`.

Every Windows-side command tiddler that returns objects has an *Other views* block with the table, list and grid versions.

## Link Layer: is the interface up?

The commands in this step:

```powershell
Get-NetAdapter                                    # adapters, status, link speed, MAC
Get-NetAdapterStatistics                          # bytes, unicast and errors per adapter
Get-NetAdapterAdvancedProperty                    # driver settings: speed/duplex, offloads, power saving
netsh wlan show interfaces                        # Wi-Fi signal, radio type, rx/tx rate
```

**Bad looks like:** status Disconnected or Disabled, an unexpectedly low LinkSpeed (100 Mbps on a gigabit port), rising receive/send errors or discards, and weak Wi-Fi signal (under ~60%).

### Get-NetAdapter

Adapters, status, link speed, MAC.

```powershell
Get-NetAdapter | Format-Table Name,InterfaceDescription,Status,LinkSpeed,MacAddress -AutoSize
```

On this desktop the Wi-Fi card is bridged into a Hyper-V external switch, so the real IP lives on **vEthernet (outside)** and **Network Bridge**, not on **Wi-Fi**. Same MAC on all three is the giveaway.

**My output:**

```text
PS C:\Users\Michael> Get-NetAdapter | Format-Table Name,InterfaceDescription,Status,LinkSpeed,MacAddress -AutoSize

Name                               InterfaceDescription                         Status       LinkSpeed MacAddress
----                               --------------------                         ------       --------- ----------
vEthernet (WSL (Hyper-V firewall)) Hyper-V Virtual Ethernet Adapter #3          Up           10 Gbps   00-15-5D-F6-29-1E
Network Bridge                     Microsoft Network Adapter Multiplexor Driver Up           204 Mbps  38-7A-0E-DC-5E-15
vEthernet (outside)                Hyper-V Virtual Ethernet Adapter #2          Up           204 Mbps  38-7A-0E-DC-5E-15
vEthernet (Default Switch)         Hyper-V Virtual Ethernet Adapter             Up           10 Gbps   00-15-5D-46-CB-BD
Tailscale                          Tailscale Tunnel                             Up           100 Gbps
Wi-Fi                              Intel(R) Wi-Fi 6E AX211 160MHz               Up           204 Mbps  38-7A-0E-DC-5E-15
Bluetooth Network Connection       Bluetooth Device (Personal Area Network)     Disconnected 3 Mbps    38-7A-0E-DC-5E-19
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetAdapter | Format-Table -AutoSize   # across
Get-NetAdapter | Format-List *            # down, every property
Get-NetAdapter | Out-GridView             # sortable, filterable window
```

### Get-NetAdapterStatistics

Bytes, unicast and errors per adapter.

```powershell
Get-NetAdapter | Where-Object Status -eq Up | Get-NetAdapterStatistics | Format-List Name,ReceivedBytes,SentBytes,ReceivedDiscardedPackets,ReceivedPacketErrors,OutboundDiscardedPackets,OutboundPacketErrors
```

**My output:**

```text
PS C:\Users\Michael> Get-NetAdapter | Where-Object Status -eq Up | Get-NetAdapterStatistics | Format-List Name,ReceivedBytes,SentBytes,ReceivedDiscardedPackets,ReceivedPacketErrors,OutboundDiscardedPackets,OutboundPacketErrors

Name                     : Wi-Fi
ReceivedBytes            : 3765610434
SentBytes                : 79024969
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
OutboundDiscardedPackets : 0
OutboundPacketErrors     : 0

Name                     : vEthernet (WSL (Hyper-V firewall))
ReceivedBytes            : 12128
SentBytes                : 88076
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
OutboundDiscardedPackets : 0
OutboundPacketErrors     : 0

Name                     : Tailscale
ReceivedBytes            : 26148430
SentBytes                : 3123637
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
OutboundDiscardedPackets : 0
OutboundPacketErrors     : 0

Name                     : Network Bridge
ReceivedBytes            : 5292081115
SentBytes                : 156559199
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
OutboundDiscardedPackets : 106
OutboundPacketErrors     : 0

Name                     : vEthernet (outside)
ReceivedBytes            : 5276808663
SentBytes                : 163269474
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
OutboundDiscardedPackets : 0
OutboundPacketErrors     : 0

Name                     : vEthernet (Default Switch)
ReceivedBytes            : 151518
SentBytes                : 2888095
ReceivedDiscardedPackets : 0
ReceivedPacketErrors     : 0
... (2 more lines)
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetAdapter | Where-Object Status -eq Up | Get-NetAdapterStatistics | Format-Table -AutoSize   # across
Get-NetAdapter | Where-Object Status -eq Up | Get-NetAdapterStatistics | Format-List *            # down, every property
Get-NetAdapter | Where-Object Status -eq Up | Get-NetAdapterStatistics | Out-GridView             # sortable, filterable window
```

### Get-NetAdapterAdvancedProperty

Driver settings: speed/duplex, offloads, power saving.

```powershell
Get-NetAdapterAdvancedProperty -Name 'Wi-Fi' | Format-Table DisplayName,DisplayValue -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-NetAdapterAdvancedProperty -Name 'Wi-Fi' | Format-Table DisplayName,DisplayValue -AutoSize

DisplayName                         DisplayValue
-----------                         ------------
Sleep on WoWLAN Disconnect          Disabled
Packet Coalescing                   Enabled
ARP offload for WoWLAN              Enabled
NS offload for WoWLAN               Enabled
GTK rekeying for WoWLAN             Enabled
Wake on Magic Packet                Enabled
Wake on Pattern Match               Enabled
Channel Width for 2.4GHz            Auto
Channel Width for 5GHz              Auto
Channel Width for 6GHz              Auto
Mixed Mode Protection               RTS/CTS Enabled
Channel-Load usage for AP Selection Enabled
Fat Channel Intolerant              Disabled
Human Presence Detection            Auto
Transmit Power                      5. Highest
802.11n/ac/ax Wireless Mode         4. 802.11ax
Ultra High Band (6GHz)              Enabled
MIMO Power Save Mode                Auto SMPS
Roaming Aggressiveness              3. Medium
Preferred Band                      1. No Preference
Throughput Booster                  Disabled
U-APSD support                      Disabled
802.11a/b/g Wireless Mode           6. Dual Band 802.11a/b/g
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetAdapterAdvancedProperty -Name 'Wi-Fi' | Format-Table -AutoSize   # across
Get-NetAdapterAdvancedProperty -Name 'Wi-Fi' | Format-List *            # down, every property
Get-NetAdapterAdvancedProperty -Name 'Wi-Fi' | Out-GridView             # sortable, filterable window
```

### netsh wlan show interfaces

Wi-Fi signal, radio type, rx/tx rate.

`netsh wlan show interfaces`

Signal % and Rssi are the Windows version of `iw ... link`. Under ~60% / weaker than -70 dBm starts to hurt. Receive/Transmit rate is the negotiated PHY rate, not real throughput.

**My output:**

```text
PS C:\Users\Michael> netsh wlan show interfaces

There is 1 interface on the system:

    Name                   : Wi-Fi
    Description            : Intel(R) Wi-Fi 6E AX211 160MHz
    GUID                   : 2d2a20b5-9e17-44e1-93a8-be210b28d0b3
    Physical address       : 38:7a:0e:dc:5e:15
    Interface type         : Primary
    State                  : connected
    SSID                   : home-wifi-5G
    AP BSSID               : 94:18:65:xx:xx:xx
    Band                   : 5 GHz
    Channel                : 44
    Connected Akm-cipher   : [ akm = 00-0f-ac:02, cipher =  00-0f-ac:04 ]
    Network type           : Infrastructure
    Radio type             : 802.11ax
    Authentication         : WPA2-Personal
    Cipher                 : CCMP
    Connection mode        : Auto Connect
    Receive rate (Mbps)    : 649
    Transmit rate (Mbps)   : 272
    Signal                 : 72%
    Rssi                   : -68
    Profile                : home-wifi-5G
    QoS MSCS Configured         : 0
    QoS Map Configured          : 0
    QoS Map Allowed by Policy   : 0
```

## IP Configuration and Neighbors

The commands in this step:

```powershell
ipconfig /all                                     # everything: IP, gateway, DNS, DHCP lease, MAC
Get-NetIPConfiguration                            # PowerShell summary per interface
Get-NetNeighbor                                   # ARP/NDP table (Unreachable/Stale entries are clues)
arp -a                                            # classic ARP table
Get-DnsClientServerAddress -AddressFamily IPv4    # DNS servers per interface
```

**Bad looks like:** a missing IP, a 169.254.x.x APIPA address (DHCP failed), no default gateway, a DHCP lease that already expired, or duplicate IPs.

### ipconfig /all

Everything: IP, gateway, DNS, DHCP lease, MAC.

`ipconfig /all`

Windows' kitchen-sink view. Check: IPv4 Address (169.254.x.x = DHCP failed), Default Gateway, DNS Servers, and Lease Obtained/Expires.

**My output:**

```text
PS C:\Users\Michael> ipconfig /all

Windows IP Configuration

   Host Name . . . . . . . . . . . . : DESKTOP-J7AHM1I
   Primary Dns Suffix  . . . . . . . :
   Node Type . . . . . . . . . . . . : Hybrid
   IP Routing Enabled. . . . . . . . : No
   WINS Proxy Enabled. . . . . . . . : No

Unknown adapter Tailscale:

   Connection-specific DNS Suffix  . : taila82c2.ts.net
   Description . . . . . . . . . . . : Tailscale Tunnel
   Physical Address. . . . . . . . . :
   DHCP Enabled. . . . . . . . . . . : No
   Autoconfiguration Enabled . . . . : Yes
   IPv6 Address. . . . . . . . . . . : fd7a:115c:a1e0::a038:f0e(Preferred)
   Link-local IPv6 Address . . . . . : fe80::35f7:c216:45e5:9b84%31(Preferred)
   IPv4 Address. . . . . . . . . . . : 100.72.15.14(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.255
   Default Gateway . . . . . . . . . :
   NetBIOS over Tcpip. . . . . . . . : Enabled
   Connection-specific DNS Suffix Search List :
                                       taila82c2.ts.net

Ethernet adapter vEthernet (outside):

   Connection-specific DNS Suffix  . :
   Description . . . . . . . . . . . : Hyper-V Virtual Ethernet Adapter #2
   Physical Address. . . . . . . . . : 38-7A-0E-DC-5E-15
   DHCP Enabled. . . . . . . . . . . : Yes
   Autoconfiguration Enabled . . . . : Yes
   Link-local IPv6 Address . . . . . : fe80::8b4c:fd82:2778:f47e%9(Preferred)
   IPv4 Address. . . . . . . . . . . : 192.168.1.29(Preferred)
   Subnet Mask . . . . . . . . . . . : 255.255.255.0
   Lease Obtained. . . . . . . . . . : Wednesday, November 25, 2026 5:21:16 PM
   Lease Expires . . . . . . . . . . : Thursday, November 26, 2026 9:56:02 PM
   Default Gateway . . . . . . . . . : 192.168.1.1
   DHCP Server . . . . . . . . . . . : 192.168.1.1
   DHCPv6 IAID . . . . . . . . . . . : 842562062
   DHCPv6 Client DUID. . . . . . . . : 00-01-01-00-32-11-01-8B-38-7A-0E-DC-5E-15
   DNS Servers . . . . . . . . . . . : 192.168.1.1
   NetBIOS over Tcpip. . . . . . . . : Enabled

Wireless LAN adapter Local Area Connection* 9:

... (54 more lines)
```

### Get-NetIPConfiguration

PowerShell summary per interface.

```powershell
Get-NetIPConfiguration
```

**My output:**

```text
PS C:\Users\Michael> Get-NetIPConfiguration

InterfaceAlias       : vEthernet (Default Switch)
InterfaceIndex       : 38
InterfaceDescription : Hyper-V Virtual Ethernet Adapter
IPv4Address          : 172.28.224.1
IPv6DefaultGateway   :
IPv4DefaultGateway   :
DNSServer            : fec0:0:0:ffff::1
                       fec0:0:0:ffff::2
                       fec0:0:0:ffff::3

InterfaceAlias       : vEthernet (WSL (Hyper-V firewall))
InterfaceIndex       : 55
InterfaceDescription : Hyper-V Virtual Ethernet Adapter #3
IPv4Address          : 172.21.16.1
IPv6DefaultGateway   :
IPv4DefaultGateway   :
DNSServer            : fec0:0:0:ffff::1
                       fec0:0:0:ffff::2
                       fec0:0:0:ffff::3

InterfaceAlias       : vEthernet (outside)
InterfaceIndex       : 9
InterfaceDescription : Hyper-V Virtual Ethernet Adapter #2
NetProfile.Name      : Unidentified network
IPv4Address          : 192.168.1.29
IPv6DefaultGateway   :
IPv4DefaultGateway   : 192.168.1.1
DNSServer            : 192.168.1.1

InterfaceAlias       : Tailscale
InterfaceIndex       : 31
InterfaceDescription : Tailscale Tunnel
NetProfile.Name      : Tailscale
IPv6Address          : fd7a:115c:a1e0::a038:f0e
IPv4Address          : 100.72.15.14
IPv6DefaultGateway   :
IPv4DefaultGateway   :
DNSServer            : fec0:0:0:ffff::1
                       fec0:0:0:ffff::2
                       fec0:0:0:ffff::3

InterfaceAlias       : Bluetooth Network Connection
InterfaceIndex       : 2
InterfaceDescription : Bluetooth Device (Personal Area Network)
NetAdapter.Status    : Disconnected
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetIPConfiguration | Format-Table -AutoSize   # across
Get-NetIPConfiguration | Format-List *            # down, every property
Get-NetIPConfiguration | Out-GridView             # sortable, filterable window
```

### Get-NetNeighbor

ARP/NDP table (Unreachable/Stale entries are clues).

```powershell
Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Format-Table ifIndex,IPAddress,LinkLayerAddress,State -AutoSize
```

Unreachable with 00-00-00-00-00-00 = we ARPed and nobody answered. Stale is normal (just not used recently).

**My output:**

```text
PS C:\Users\Michael> Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Format-Table ifIndex,IPAddress,LinkLayerAddress,State -AutoSize

ifIndex IPAddress       LinkLayerAddress        State
------- ---------       ----------------        -----
      9 192.168.1.59    08-6D-41-E8-E1-8A       Stale
      9 192.168.1.32    00-00-00-00-00-00 Unreachable
      9 192.168.1.30    00-00-00-00-00-00 Unreachable
      9 192.168.1.28    00-00-00-00-00-00 Unreachable
      9 192.168.1.23    8E-4C-21-6C-B3-29       Stale
      9 192.168.1.21    00-00-00-00-00-00 Unreachable
      9 192.168.1.17    00-00-00-00-00-00 Unreachable
      9 192.168.1.16    7C-D9-5C-5F-2A-12   Reachable
      9 192.168.1.14    EE-16-EF-45-76-BD       Stale
      9 192.168.1.2     B4-E2-5B-C1-10-F1       Stale
      9 192.168.1.1     94-18-65-xx-xx-xx   Reachable
     55 172.21.27.101   00-15-5D-25-2D-68       Stale
     38 172.25.23.162   00-15-5D-95-CD-01       Stale
     31 100.102.51.94                           Stale
     31 100.100.100.100                   Unreachable
     31 100.97.3.70                       Unreachable
     31 100.92.41.1                       Unreachable
     31 100.74.155.96                     Unreachable
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Format-Table -AutoSize   # across
Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Format-List *            # down, every property
Get-NetNeighbor -AddressFamily IPv4 | Where-Object State -ne Permanent | Out-GridView             # sortable, filterable window
```

### arp -a

Classic ARP table.

`arp -a`

**My output:**

```text
PS C:\Users\Michael> arp -a

Interface: 192.168.1.29 --- 0x9
  Internet Address      Physical Address      Type
  192.168.1.1           94-18-65-xx-xx-xx     dynamic
  192.168.1.2           b4-e2-5b-c1-10-f1     dynamic
  192.168.1.14          ee-16-ef-45-76-bd     dynamic
  192.168.1.16          7c-d9-5c-5f-2a-12     dynamic
  192.168.1.23          8e-4c-21-6c-b3-29     dynamic
  192.168.1.59          08-6d-41-e8-e1-8a     dynamic
  192.168.1.255         ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.250           01-00-5e-00-00-fa     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.252           01-00-5e-00-00-fc     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

Interface: 100.72.15.14 --- 0x1f
  Internet Address      Physical Address      Type
  100.102.51.94                               dynamic
  224.0.0.22                                  static
  224.0.0.251                                 static
  239.255.255.250                             static

Interface: 172.28.224.1 --- 0x26
  Internet Address      Physical Address      Type
  172.25.23.162         00-15-5d-95-cd-01     dynamic
  172.28.224.70         00-15-5d-95-cd-01     static
  172.28.239.255        ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.250           01-00-5e-00-00-fa     static
  224.0.0.251           01-00-5e-00-00-fb     static
  224.0.0.253           01-00-5e-00-00-fd     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
  255.255.255.255       ff-ff-ff-ff-ff-ff     static

Interface: 172.21.16.1 --- 0x37
  Internet Address      Physical Address      Type
  172.21.27.101         00-15-5d-25-2d-68     dynamic
  172.21.31.255         ff-ff-ff-ff-ff-ff     static
  224.0.0.22            01-00-5e-00-00-16     static
  224.0.0.250           01-00-5e-00-00-fa     static
  224.0.0.251           01-00-5e-00-00-fb     static
  239.255.255.250       01-00-5e-7f-ff-fa     static
```

### Get-DnsClientServerAddress

DNS servers per interface.

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Format-Table InterfaceAlias,InterfaceIndex,ServerAddresses -AutoSize
```

**My output:**

```text
PS C:\Users\Michael> Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Format-Table InterfaceAlias,InterfaceIndex,ServerAddresses -AutoSize

InterfaceAlias      InterfaceIndex ServerAddresses
--------------      -------------- ---------------
vEthernet (outside)              9 {192.168.1.1}
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Format-Table -AutoSize   # across
Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Format-List *            # down, every property
Get-DnsClientServerAddress -AddressFamily IPv4 | Where-Object ServerAddresses | Out-GridView             # sortable, filterable window
```

## Next steps

- Keep going with [part 2: Where does it go? Routing and DNS](../windows-part-2-routing-and-dns/).
- Do the same checks on Linux with [layer-by-layer network troubleshooting](../layered-troubleshooting/).
