# TryHackMe — Top of the Stairs (Day 21)

A walkthrough and reference README documenting the **Privilege Escalation** room on TryHackMe (`privilegeescalation-aoc2026-2owxuuuwp1`), covering Linux privilege escalation concepts, SUID permissions, enumerating `sudo --version` (`1.9.15p5`), and exploiting CVE-2025-32463 (`sudo --chroot` / `nsswitch.conf`).

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Top of the Stairs |
| **Room URL** | `https://tryhackme.com/room/privilegeescalation-aoc2026-2owxuuuwp1` |
| **Topic** | Linux Local Privilege Escalation & Sudo Exploitation |
| **Last Captured Progress** | 90% |
| **Source File** | `21st room.docx` |

## Learning Objectives

- What privilege escalation is, and why a low-privilege foothold isn't the same as controlling a machine
- How trusted, privileged Linux components can become the route to root
- How to enumerate a machine to find and confirm a weakness before exploiting it
- How to escalate from an ordinary user to root, verify it, and understand the defense

## Exploitation Summary

1. Logged in as `bandit-hunter` on `techo-relay` and ran `sudo --version` → `Sudo version 1.9.15p5`.
2. Leveraged **CVE-2025-32463** (`--chroot` with a crafted `nsswitch.conf` and shared library `library.c`).
3. Executed `./exploit.sh` to escalate to `uid=0(root)`.
4. Read `/root/flag.txt` → `THM{Priv_escing_to_the_grid}`.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What is the name of the all-powerful Linux account with user ID `0`? | `root` |
| What command did the Baron Samedit flaw abuse? | `sudo` |
| When the SUID bit is set on a program, it runs with the privileges of the file's _____? | `owner` |
| What `sudo` version is installed on Techo's box? | `1.9.15p5` |
| Which `sudo` command-line option does CVE-2025-32463 abuse to escalate to root? | `--chroot` |
| What is the filename of the malicious configuration file placed inside the fake root directory? | `nsswitch.conf` |
| Flag from `/root/flag.txt` | `THM{Priv_escing_to_the_grid}` |

## Recommended Next Rooms

- *Linux Privilege Escalation*
- *Linux Privilege Escalation: Enumeration*
