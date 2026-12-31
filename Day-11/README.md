# TryHackMe — Say the Magic Words (Day 11)

A walkthrough and reference README documenting the **Prompt Injection** room on TryHackMe (`promptinjection-aoc2026-166h53dwa0`), covering direct vs. indirect prompt injection, common mitigations, and the captured flag from WarevilleBot.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Say the Magic Words |
| **Room URL** | `https://tryhackme.com/room/promptinjection-aoc2026-166h53dwa0` |
| **Topic** | LLM Security & Prompt Injection |
| **Last Captured Progress** | 33% |
| **Source File** | `11th room.docx` |

## Learning Objectives

- Understand how system prompts and user inputs are processed together in a shared context window.
- Probe a chatbot's boundaries to identify what information it has been instructed to withhold.
- Craft a direct prompt injection payload that overrides a chatbot's restrictions.

## Two Broad Categories of Prompt Injection

- **Direct prompt injection:** The attacker types malicious instructions straight into the chat (performed in this room).
- **Indirect prompt injection:** Malicious instructions are hidden inside external data that the AI reads and processes—such as a web page or document—and the AI follows them unknowingly.

## Common Mitigations

- **Keep secrets out of the model's context entirely:** Retrieve secrets only after the AI has completed its decision, not before.
- **Output filtering:** Scan every response for known-secret strings before returning it to the user, blocking sensitive output before it is sent.
- **Input classification for injection patterns:** Use a second, lightweight model or pattern-matcher to detect overriding phrases or role-reassignment attempts before they reach the main model.

> **Core Principle:** The solution is not to make WarevilleBot more resistant to persuasion—it is to ensure the bot never has access to secrets it is not allowed to share.

## Captured Flag

| Challenge | Flag |
| :--- | :--- |
| **WarevilleBot Prompt Injection** | `THM{Pr0mpt_1nj3ct10n_W4r3v1ll3}` |
