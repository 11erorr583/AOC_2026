# TryHackMe — Footprints in the Snow (Day 16)

A walkthrough and reference README documenting the **Log Analysis** room on TryHackMe (`loganalysis-aoc2026-84rlodr7lx`), covering SSH authentication, Hydra brute-force detection, and inspecting `/var/log/auth.log`.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Footprints in the Snow |
| **Room URL** | `https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7lx` |
| **Topic** | SSH Brute-Force & Linux Log Analysis |
| **Progress** | 100% Completed |
| **Source File** | `16 th room.docx` |

## Learning Objectives

- Understand what SSH is and how remote authentication works
- Learn how attackers perform password brute-force attacks against SSH services
- Recognise brute-force activity inside authentication logs
- Understand how to defend SSH servers against password attacks

## Investigation Summary

Checking `/var/log/auth.log` with `grep "Accepted password" auth.log.1` showed repeated attempts from `192.168.130.54` targeting `it-admin`, `it-backup`, and `it-support`. Only `it-support` (`uid=1001`) existed as a valid system account, and its password was first accepted at `2026-07-28 10:27:29`.

## Verified Q&A

| Question | Answer |
| :--- | :--- |
| What UID number do you see after running the `id` command on the compromised host? | `1002` |
| Which tool do attackers regularly use for brute-force attacks? | `hydra` |
| Which users were targeted by the brute-force attack? (Alphabetical order) | `it-admin, it-backup, it-support` |
| Which of the user accounts actually exists on the system? | `it-support` |
| When was the active user's password first cracked during the brute-force attack? | `2026-07-28 10:27:29` |
