# TryHackMe — Neighbourhood Watch (Day 13)

A walkthrough and reference README documenting the **SOC Fundamentals** room on TryHackMe (`socfundamentals-aoc2026-ta70kvk9k1`), covering SOC/SIEM concepts, log vs. event vs. alert vs. incident, triaging Wareville Watch alerts, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Neighbourhood Watch |
| **Room URL** | `https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1` |
| **Topic** | Blue Team Foundations, SOC & SIEM |
| **Progress** | 100% Completed |
| **Source File** | `13th room.docx` |

## Learning Objectives

- Explain what a Security Operations Centre (SOC) does
- Describe how a Security Information and Event Management (SIEM) system collects logs from across a network and turns them into alerts
- Recognise host and network log sources
- Describe the difference between an event, a log, an alert and an incident
- Identify the source and destination in a simple network record
- Weigh an alert against its supporting context
- Decide when suspicious activity should be escalated, and write a clear hand-off

## Wareville Watch Investigation Summary

- **SIEM records collected:** `2,481`
- **Events on controller timeline:** `4`
- **Key pinned evidence (`2` entries):**
  - `08:13` — `GRID-TRAIN-01` to `10.10.24.19` (`Allowed, repeated three times` — unapproved destination)
  - `08:14` — `GRID-TRAIN-01` to `soc.wareville.local` (`Heartbeat stopped` — controller stopped reporting)
- **Escalation decision:** `Escalate for investigation` (more investigation needed; cause not yet confirmed)

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| Which device started the normal connection? | `SCHOOL-LAPTOP-03` |
| Where was the connection going? | `school.wareville.local` |
| What is the platform that collects logs from across the network and applies detection rules to them? | `SIEM` |
| Logs that come from a device itself, such as a laptop or server, are which kind of log source? | `host` |
| What does a SIEM apply to the collected logs to decide what needs a person's attention? | `detection rules` |
| What do we call a stored record of one or more events? | `log` |
| Before any detection rule matches it, what do we call the single generator controller access at `08:05`? | `event` |
| Which document does McSkidy check to see whether the access was planned? | `maintenance schedule` |
| Does an alert alone confirm that an incident has happened? (`yes`/`no`) | `No` |
| Which destination was not approved for `GRID-TRAIN-01`? | `10.10.24.19` |
| In the `08:14` grid-controller row, enter the two words shown in its Result cell, in lowercase. | `The controller heartbeat stopped` |
| Which action should McSkidy choose after pinning the two timeline entries? | `Escalate for investigation` |
| In the paragraph beginning "That gap is the difference.", what word comes immediately after "strong"? | `lead` |
| Does the evidence support naming who caused the grid activity? (`yes`/`no`) | `No` |
| Complete the patrol in Wareville Watch. What is the flag revealed on the case-closed screen? | `THM{EV1DENCE_B4_CL41MS}` |
