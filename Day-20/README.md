# TryHackMe — Chasing the Joint (Day 20)

A walkthrough and reference README documenting the **Nmap & Service Discovery** room on TryHackMe (`nmap-aoc2026-qjd4d569xun`), covering full TCP port scanning, version detection, banner grabbing with `netcat`, UDP scanning, and port knocking.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Chasing the Joint |
| **Room URL** | `https://tryhackme.com/room/nmap-aoc2026-qjd4d569xun` |
| **Topic** | Network Scanning, Nmap, Banner Grabbing & Port Knocking |
| **Last Captured Progress** | 87% |
| **Source File** | `20th room.docx` |

## Learning Objectives

- Run a basic TCP port scan with `nmap` and interpret the results
- Use `-p-` to scan all 65535 TCP ports
- Detect service names and version strings with `-sV`
- Grab a raw service banner using netcat (`nc`)
- Run a UDP scan with `nmap -sU` and understand why it behaves differently
- Perform a port knock sequence to open a gated TCP port

## Key Findings

- Connecting to `10.48.177.111` port `3000` (`Techo-Relay v3.1`) via `nc` leaked the banner flag: `THM{b4nd1t c0mms l3ak3d}`.
- After unlocking the gated TCP port, `nmap` discovered port `1225/tcp` (`slinkysearch`), and connecting via `nc 10.48.177.111 1225` revealed the final flag: `THM{f0und_th3_w4y_1n}`.

## Verified Q&A & Captured Flags

| Question | Answer |
| :--- | :--- |
| What flag does the Techo-relay service on port `3000` reveal in its banner? | `THM{b4nd1t c0mms l3ak3d}` |
| Which gated TCP port opened after the port knock sequence? | `1225` |
| What is the final flag from the uncovered service? | `THM{f0und_th3_w4y_1n}` |

## Recommended Next Room

- *Nmap*
