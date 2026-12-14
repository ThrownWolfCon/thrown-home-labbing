---
title: "Windows network troubleshooting, part 4: Is the app answering? curl and packet capture"
linkTitle: "Windows, part 4: Is the app answering? curl and packet capture"
description: "Part 4 hits the application layer with curl.exe and Invoke-WebRequest, breaks a request into DNS, connect, TLS and total time, then tries packet capture with netsh trace and pktmon."
weight: 60
params:
  topic: tutorial
  area: "Networking"
  time: "about 15 minutes"
  difficulty: "Beginner"
tags: ["Networking", "Windows"]
---

{{< lab-meta >}}

Part 4 hits the application layer with curl.exe and Invoke-WebRequest, breaks a request into DNS, connect, TLS and total time, then tries packet capture with netsh trace and pktmon. Learning in public, error 3 and all.

## Watch the video

{{< youtube lsowDFedmOg >}}

[Watch part 4 on YouTube](https://www.youtube.com/watch?v=lsowDFedmOg)

{{< callout type="default" >}}
**Windows network troubleshooting for a Linux guy** is a five-part Thrown Wolf video series. Every command below was run on my own Windows desktop, and the output is what I got.

- [Part 1: Is the link even up?](../windows-part-1-is-the-link-up/)
- [Part 2: Where does it go? Routing and DNS](../windows-part-2-routing-and-dns/)
- [Part 3: Who's talking? Ports and firewall](../windows-part-3-ports-and-firewall/)
- Part 4: Is the app answering? curl and packet capture (this page)
- [Part 5: What happened? Counters, event logs, and the WLAN report](../windows-part-5-counters-logs-wlan-report/)
{{< /callout >}}

## Commands at a glance

Each Windows command, the question it answers, and the Linux command I already knew.

| Windows | Answers | Linux |
| --- | --- | --- |
| `curl.exe -sSvI https://HOST` | headers + TLS details | `curl -sSvI` |
| `curl.exe -w "%{time_total}" -o NUL -s URL` | where the time went | `curl -w ... -o /dev/null` |
| `Invoke-WebRequest URL -Method Head` | PowerShell's curl | `curl -I` |
| `netsh trace start capture=yes tracefile=F` | capture + full report | `tcpdump -w F` |
| `netsh trace stop` | stop, write .etl + .cab | `Ctrl+C` |
| `pktmon filter add -p 443` | only port 443 | `tcpdump port 443` |
| `pktmon start --capture --comp nics` | capture on the NICs | `tcpdump -i any` |
| `pktmon etl2pcap F.etl` | open it in Wireshark | already pcap |

## Video chapters

- **0:00** Application layer: curl.exe + Invoke-WebRequest
- **2:21** Packet capture: netsh trace + pktmon
- **6:56** Cheat sheet

## Application layer

The commands in this step:

```powershell
curl.exe -vI https://thrownwolf.com               # headers, TLS handshake, status
curl.exe -w timing                                # DNS, connect, TLS and total time
Invoke-WebRequest -Method Head                    # PowerShell way; status code and headers
```

### curl.exe -vI <https://thrownwolf.com>

Headers, TLS handshake, status.

`curl.exe -sSvI https://thrownwolf.com`

Use `curl.exe`, not `curl`: in Windows PowerShell 5.1, `curl` is an alias for Invoke-WebRequest. Windows curl uses schannel, so add `--ssl-no-revoke` if a corporate proxy breaks revocation checks.

**My output:**

```text
PS C:\Users\Michael> curl.exe -sSvI https://thrownwolf.com

* Host thrownwolf.com:443 was resolved.
* IPv6: (none)
* IPv4: 132.148.216.58
*   Trying 132.148.216.58:443...
* schannel: disabled automatic use of client certificate
* ALPN: curl offers http/1.1
* ALPN: server accepted http/1.1
* Established connection to thrownwolf.com (132.148.216.58 port 443) from 192.168.1.29 port 53596
* using HTTP/1.x
> HEAD / HTTP/1.1

> Host: thrownwolf.com

> User-Agent: curl/8.19.0

> Accept: */*

>

* Request completely sent off
< HTTP/1.1 200 OK

< Date: Thu, 26 Nov 2026 05:21:05 GMT

< Server: Apache

< X-Powered-By: PHP/8.3.37

< Upgrade: h2,h2c

< Connection: Upgrade

< Content-Type: text/html; charset=UTF-8

<

* Connection #0 to host thrownwolf.com:443 left intact
HTTP/1.1 200 OK
Date: Thu, 26 Nov 2026 05:21:05 GMT
Server: Apache
X-Powered-By: PHP/8.3.37
Upgrade: h2,h2c
Connection: Upgrade
Content-Type: text/html; charset=UTF-8
```

### curl.exe -w timing

DNS, connect, TLS and total time.

```powershell
curl.exe -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} total:%{time_total}`n" -o NUL -s https://thrownwolf.com
```

DNS 5 ms, TCP connect 58 ms, TLS done at 177 ms, total 262 ms. Here most of the time is TLS + server response, not DNS.

**My output:**

```text
PS C:\Users\Michael> curl.exe -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} total:%{time_total}`n" -o NUL -s https://thrownwolf.com

dns:0.005524 connect:0.057906 tls:0.177216 total:0.261915
```

### Invoke-WebRequest -Method Head

PowerShell way; status code and headers.

```powershell
Invoke-WebRequest https://thrownwolf.com -Method Head -UseBasicParsing | Format-List StatusCode,StatusDescription,Headers
```

**My output:**

```text
PS C:\Users\Michael> Invoke-WebRequest https://thrownwolf.com -Method Head -UseBasicParsing | Format-List StatusCode,StatusDescription,Headers

StatusCode        : 200
StatusDescription : OK
Headers           : {[Upgrade, h2,h2c], [Connection, Upgrade, Keep-Alive], [Keep-Alive, timeout=5], [Content-Type, text/html; charset=UTF-8]...}
```

Other views (Win 00. PowerShell output: table, list, grid):

```powershell
Invoke-WebRequest https://thrownwolf.com -Method Head -UseBasicParsing | Format-Table -AutoSize   # across
Invoke-WebRequest https://thrownwolf.com -Method Head -UseBasicParsing | Format-List *            # down, every property
Invoke-WebRequest https://thrownwolf.com -Method Head -UseBasicParsing | Out-GridView             # sortable, filterable window
```

## Packet capture: ground truth

The commands in this step:

```powershell
pktmon start --capture --comp nics -f C:\temp\cap.etl  # built-in packet capture (Windows 10 2004+)
netsh trace start capture=yes tracefile=C:\temp\trace.etl  # older built-in capture, also collects provider logs
winget install WiresharkFoundation.Wireshark      # GUI capture with Npcap
```

**Bad looks like:** SYNs with no SYN-ACK (blocked or dropped), RSTs (rejected or reset), and retransmissions (loss). pktmon and netsh trace are built in and need an elevated prompt; pktmon etl2pcapng turns a capture into something Wireshark opens.

### pktmon

Built-in packet capture (Windows 10 2004+).

```powershell
# elevated PowerShell
pktmon filter add -p 443          # optional: only port 443
pktmon start --capture --comp nics -f C:\temp\cap.etl
# ...reproduce the problem...
pktmon stop
pktmon etl2pcap C:\temp\cap.etl -o C:\temp\cap.pcapng   # open in Wireshark
pktmon filter remove
```

Built in since Windows 10 2004. Closest thing Windows has to tcpdump. `pktmon start --capture -m real-time` prints packets live in the console.

### netsh trace start capture=yes

Older built-in capture, also collects provider logs.

```powershell
# elevated
netsh trace start capture=yes tracefile=C:\temp\trace.etl maxsize=512
# ...reproduce...
netsh trace stop
```

Older built-in capture. Also collects a .cab of network config and logs, which is handy to send to support. Convert the .etl with `pktmon etl2pcap` to open it in Wireshark.

### Wireshark (Windows)

GUI capture with Npcap.

```powershell
winget install WiresharkFoundation.Wireshark   # installs Npcap too
"C:\Program Files\Wireshark\tshark.exe" -D   # list interfaces
"C:\Program Files\Wireshark\tshark.exe" -i Wi-Fi -f "port 443"
```

<https://www.wireshark.org/> . Useful display filters: `tcp.analysis.retransmission`, `tcp.flags.reset==1`, `tcp.flags.syn==1 && tcp.flags.ack==0`, `dns`.

## Next steps

- Keep going with [part 5: What happened? Counters, event logs, and the WLAN report](../windows-part-5-counters-logs-wlan-report/).
- Do the same checks on Linux with [layer-by-layer network troubleshooting](../layered-troubleshooting/).
