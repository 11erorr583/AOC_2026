# TryHackMe — Behind Every Door (Day 8)

A walkthrough and reference README documenting the **Directory Brute-Forcing** room on TryHackMe (`directorybruteforcing-aoc2026-x8fj2k4rqp`), covering hidden web pages, extension-based enumeration with Gobuster, leaked `.env` configuration exposure, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Behind Every Door |
| **Room URL** | `https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp` |
| **Topic** | Directory Brute-Forcing & Exposed Configuration Files |
| **Last Captured Progress** | 83% |
| **Source File** | `8th room.docx` |

## Learning Objectives

- Explain what a "hidden" web page or folder actually is
- Understand what directory brute-forcing means
- Use a real brute-forcing tool to discover hidden pages on a website
- Find an exposed configuration file and use it to log into an admin panel

## Key Takeaway & Attack Flow

Real-world tools such as **Gobuster** default to the dictionary approach because it is faster and usually sufficient. Pure brute-force is reserved for when a dictionary attack comes up empty.

Extension-based enumeration surfaced `/config.env`, and the credentials taken from it authenticated successfully to the admin panel (`The Wareville Gazette` CMS at `/admin/`). Finding and abusing a leaked configuration file is a common path to account takeover in real web assessments.

```text
Gobuster with -x env found /config.env
  -> Config file read and credentials extracted
  -> Login to /admin/ returned 200
```

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly? | `directory brute-forcing` |
| What is the admin password disclosed in the `config.env` file? | `Gazette2026!` |
| What is the flag value after logging in to the admin panel's dashboard? | `THM{WEBSITE_HACKED001}` |

## Recommended Next Room

- *Enumeration & Brute Force*
