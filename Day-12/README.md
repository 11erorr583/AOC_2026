# TryHackMe — Last Cookie Standing (Day 12)

A walkthrough and reference README documenting the **Race Conditions** room on TryHackMe (`raceconditions-aoc2026-k7m4q9xh2p`), covering how concurrent requests exploit state-update timing windows, mitigation strategies, verified Q&A answers, and the captured flag.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Last Cookie Standing |
| **Room URL** | `https://tryhackme.com/room/raceconditions-aoc2026-k7m4q9xh2p` |
| **Topic** | Web Security & Race Conditions |
| **Progress** | 100% Completed |
| **Source File** | `12th room.docx` |

## Learning Objectives

- Explain how race conditions occur when concurrent requests access and modify the same backend state.
- Identify the sensitive web request responsible for issuing an investigation token.
- Use a Python script to test an endpoint with concurrent requests and confirm vulnerable behaviour.

## Concept: Race Conditions

A **race condition** occurs when multiple concurrent requests interact with the same resource and pass the same validation before the backend updates its state. Even when checking, acting, and recording appear correct in isolation, the **timing** between them lets a single-use action execute multiple times—in this lab, issuing **10 duplicate investigation tokens** for Report ID `12`.

## Common Mitigations

- **Atomic operations:** Handle validation and state changes as a single indivisible operation.
- **Database locking:** Coordinate concurrent access to prevent multiple requests from processing the same report simultaneously.
- **Transactions and uniqueness constraints:** Maintain consistent database records and enforce the one-token-per-report rule.
- **Idempotency controls:** Ensure repeated requests for the same logical operation do not generate additional tokens.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What type of vulnerability can happen when multiple requests interact with the same resource at nearly the same time? | `Race condition` |
| What makes a race condition possible when several requests reach the same resource before the backend updates its state? | `Timing` |
| How many investigation tokens should one report generate? | `One` |
| Is the AI classifier the root cause of this vulnerability (`yea`/`nay`)? | `Nay` |
| What flag is revealed after you generate multiple investigation tokens for the same report? | `THM{one_token_too_many}` |
