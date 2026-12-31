# TryHackMe — Who Turned Out the Lights? (Day 15)

A walkthrough and reference README documenting the **Network Traffic Analysis** room on TryHackMe (`networktrafficanalysis-aoc2026-f9nsphgbrg`), covering Wireshark packet inspection, display filters, following HTTP/TCP streams, identifying attackers' signatures, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Who Turned Out the Lights? |
| **Room URL** | `https://tryhackme.com/room/networktrafficanalysis-aoc2026-f9nsphgbrg` |
| **Topic** | Network Traffic Analysis & Wireshark |
| **Last Captured Progress** | 84% |
| **Source File** | `15th room.docx` |

## Learning Objectives

- Explain what a packet is and what a packet capture actually contains
- Open a capture in Wireshark and read the packet list
- Use a display filter to cut a busy capture down to only the traffic that matters
- Follow a single conversation to read exactly what was sent, including login credentials the moment Wireshark decodes them
- Spot an attacker's signature repeated across many packets

## Wireshark Investigation Notes

- **`training.pcapng`** (filter `http.request`):
  - Decoded HTTP Basic Auth header revealed the accepted credentials: `townhall:gingerbread`
- **`blackout.pcapng`** (`tcp.stream eq 6`):
  - Attacker User-Agent: `GET-Bandits/1.0`
  - Targeted shutdown endpoint: `POST /admin/blackout` (`zone=all&action=shutdown`)
  - Admin credentials used: `gridops:black0ut`
- **`blackout.pcapng`** (`tcp.stream eq 12`):
  - Check-in response (`GET /checkin?id=6`): `{"flag":"THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}","status":"ack"}`

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What do we call a single "envelope" of data sent across a network? | `packet` |
| What piece of information acts like the "from" and "to" address on that envelope? | `IP address` |
| What is the name for a saved recording of network traffic? (Four-letter term) | `PCAP` |
| What credentials does the accepted request use to log in? (`training.pcapng`) | `townhall:gingerbread` |
| What User-Agent is the attacker using on their requests? | `GET-Bandits/1.0` |
| What page did the attacker request to cut the power? | `/admin/blackout` |
| What credentials did the attacker use to log into the Wareville Power Grid admin page? | `gridops:black0ut` |
| Following the streams, what flag did you find? | `THM{gr1d_g03s_d4rk_1n_w4r3v1ll3}` |
