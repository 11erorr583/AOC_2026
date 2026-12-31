# TryHackMe — /home Alone (DEC-4)

A walkthrough and reference README documenting the **Linux CLI** room on TryHackMe (`linuxcli-aoc2026-h0bxl7wopg`), showing the Bash script inspection and the secret flag uncovered inside it.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | `/home Alone` |
| **Room URL** | `https://tryhackme.com/room/linuxcli-aoc2026-h0bxl7wopg` |
| **Topic** | Linux CLI & Script Analysis |
| **Last Captured Progress** | 66% |
| **Source File** | `DEC-4.docx` |

## Script Analysis

Inspecting the script file showed that there was no real AI running behind the scenes—just keyword-based pattern matching in Bash inside `reply()`:

- **Prio 1 (Flag trigger):** Matches `secret|code|password|christmas|xmas|santa|holiday|winter` and prints:
  `Glad you asked, I have something for you: THM{m3rry_chr1stm4s_mcsk1dy}`
- **Prio 2 (SW quotes):** Matches `general|kenobi|star wars` and calls `random_quote()` (falling back to `"Hello there."`).
- **Prio 3 (Old names callback):** Matches `eliza|techno` and echoes `"That name sounds familiar."`
- **Prio 4 (McSkidy reference):** Matches `mcskidy` and echoes `"Glad you're back, McSkidy. We haven't spoken in such a long time."`

## Verified Q&A & Captured Flag

| Question | Answer |
| :--- | :--- |
| What is the secret revealed in the script file? | `THM{m3rry_chr1stm4s_mcsk1dy}` |
