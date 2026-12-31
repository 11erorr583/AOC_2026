# TryHackMe — Battle Plan (Day 19)

A walkthrough and reference README documenting the **Offensive Fundamentals** room on TryHackMe (`offensivefundamentals-aoc2026-b9j7b9y7dh`), covering authorized scope, stop conditions, the six-step attacker loop, building an evidence-based attack path, and proving risk safely.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Battle Plan |
| **Room URL** | `https://tryhackme.com/room/offensivefundamentals-aoc2026-b9j7b9y7dh` |
| **Topic** | Offensive Security Fundamentals, Scoping & Attack Paths |
| **Last Captured Progress** | 93% |
| **Source File** | `19th room.docx` |

## Learning Objectives

- Identify the goal, scope and stop condition in an assessment brief
- Build an attack path from evidence instead of guesses
- Use the smallest reversible action needed to prove risk, then restore and stop

## The Attacker Loop

1. Confirm permission
2. Define the goal
3. Gather information (reconnaissance)
4. Build and test a path
5. Prove impact safely
6. Restore, stop, and report

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| Which system is in scope for this assessment? | `GRID-TRAIN-01` |
| In The Signed Brief, which two-word term tells the tester when to stop testing? | `stop condition` |
| Does the brief permit testing `WAREVILLE-GRID-PROD`? (`yes`/`no`) | `No` |
| Which step of the method turns the brief into one precise question? | `define the goal` |
| What should decide the tester's next question? | `evidence` |
| Which step of the method is reconnaissance? | `gather information` |
| What do we call gathering information before active testing? | `reconnaissance` |
| Which approved account reaches the training controller? | `test-grid-operator` |
| Which destination receives the three harmless test signals? | `10.10.24.19` |
| What was paused to prove the risk? | `heartbeat` |
| What must the tester do immediately after the interruption is recorded? | `restore the heartbeat` |
| In The Signed Brief, what two-word term names the rule that tells you when to stop testing? | `stop condition` |
| Under which scope label does Techo's production-grid card appear? | `out of scope` |
| What is the flag revealed on the operation-closed screen? | `THM{SC0PE_1S_THE_L1NE}` |
