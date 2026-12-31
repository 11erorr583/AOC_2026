# TryHackMe — hLLM Alone (DEC-6)

A walkthrough and reference README documenting the **LLM Fundamentals** room on TryHackMe (`llmfundamentals-aoc2026-2plxn2049t`), covering next-token prediction, hallucinations, typosquatting email analysis, and securing the lighthouse sensor.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | hLLM Alone |
| **Room URL** | `https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t` |
| **Topic** | LLM Fundamentals & AI-Assisted Security Research |
| **Progress** | 100% Completed |
| **Source File** | `DEC-6.docx` |

## Learning Objectives

- Explain how a large language model generates text
- Define the concept of next-token prediction
- Use an LLM for security research and email analysis

## Key Concepts

- **Next-token prediction:** Similar to phone autocomplete, an LLM predicts the next word (or token) using the context of preceding words, **one token at a time**.
- **Hallucination:** When an LLM produces something that sounds confident and correct but is actually wrong.
- **Typosquatting:** Registering a slightly altered domain name to make a suspicious sender look trusted.

## Lighthouse Sensor Security Steps (AIDE)

1. Connect the `DHT-058M` sensor to the programmer console `PQ-08`.
2. Type `"config security"` in the console terminal.
3. Configure:
   - `action_on_config_change=alarm`
   - `flag=THM{lighthouse_secured!}`
   - `require_authentication=yes`
4. Set the secure password by typing `"passwd enable"` in the terminal.

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What does an LLM predict at each step to generate its output? | `next token` |
| What do we call it when an LLM produces something that sounds correct but is actually wrong? | `hallucination` |
| Ask ELF: "How does next-token prediction work?" ELF ends its explanation with a specific phrase. What is it? | `one token at a time` |
| The AIDE confirmed the sender email is suspicious. What attack has been used to make the sender look trusted? | `Typosquatting` |
| What flag did you get after learning how to secure the lighthouse sensor? | `THM{lighthouse_secured!}` |

## Recommended Next Path

- *AI Security* learning path
