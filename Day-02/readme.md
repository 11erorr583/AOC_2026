# TryHackMe — Key Under the Mat (DEC-2)

A walkthrough and reference README documenting the **Password Security** room on TryHackMe (`passwordsecurity-aoc2026-vo0oxhha12`), covering common password-hacking techniques, strong password practices, password managers, Multi-Factor Authentication (MFA), and the verified challenge flags.

## Room Overview

| Field | Details |
| :--- | :--- |
| **Platform** | TryHackMe |
| **Room Title** | Key Under the Mat |
| **Room URL** | `https://tryhackme.com/room/passwordsecurity-aoc2026-vo0oxhha12` |
| **Topic** | Password Hacking, Password Security & Protection |
| **Progress** | 100% Completed |
| **Source File** | `DEC-2.docx` |

---

## Password Hacking

### Common Attack Techniques

| Attack Type | How It Works | What Makes Passwords Vulnerable |
| :--- | :--- | :--- |
| **Brute Force** | Tries every possible character combination systematically | Short passwords with limited character variety |
| **Dictionary Attack** | Tests a pre-built list of common words, phrases, and leaked passwords | Dictionary words, common substitutions, predictable patterns |
| **Credential Stuffing** | Reuses stolen username/password pairs across multiple services | Password reuse across accounts |

**Examples from the room:**
- `123456` falls to a brute-force attack in under a second.
- `password` is one of the first entries in any dictionary attack list.
- Reusing a password like `snowfl3ake123` on both **SleighTrack** and a personal email means a single breach compromises both accounts through credential stuffing.

### Task 2 — Q&A

- **Which attacker technique reuses the same leaked password across multiple services?**  
  `Credential Stuffing`
- **What is the name of the error users make when they create passwords such as `qwerty` and `tyuiop`?**  
  `Keyboard walk pattern`

---

## Task 3 — A Password Nobody Can Guess

Predictable character substitutions—such as turning `password` into `P@ssw0rd!`—do not fool modern cracking tools, which test those swaps automatically. Complexity is only the finishing touch; **length and randomness** do the heavy lifting.

- **Example strong passphrase:** `m4rbl3-Trump3t-c4ctu5-r4i1W4y@#!`
- **What is the most important best practice you should use in a password?**  
  `Length`

---

## Task 4 — Managing and Protecting Passwords

Combining something you know with an extra verification step forms the core defense model:

> **Password + Verification = Access**

Using a **password manager** helps avoid password reuse by storing unique passwords for every account behind a single memorable master password.

- **What is the name of the password you can't forget when you are using a password manager?**  
  `master password`

---

## Task 5 — Save Wareville Passwords (PASSSEC Arcade)

The interactive **PASSSEC** Password Security lab walks through three scenarios:

1. **The Break-In** — Demonstrating how weak or predictable password practices allow attackers in.
2. **The Stalker's Notebook** — Highlighting how public posts and personal clues can be gathered to build targeted profiles and guesses.
3. **The Spare Key** — Demonstrating **Multi-Factor Authentication (MFA)** (also called **2-step verification**). Even with Elf Sam's exact stolen password, the attacker is blocked because the CloudDrive verification code (`482913`) is sent exclusively to Elf Sam's phone. Locking the account down with a password manager completes the defense.

> **Blue Team Tip:** The room also points to *Phishing Analysis Fundamentals* to learn how to analyze phishing emails and spot attempts to steal user credentials.

### Captured Flags

| Challenge | Flag |
| :--- | :--- |
| **The Break-In** | `THM{Ch3ckl1st_B34ts_H4ck3rs}` |
| **The Stalker's Notebook** | `THM{Y0ur_P0st5_4r3_Clu35}` |
| **The Spare Key** | `THM{MFA_St0ps_Br34ch3s}` |

---

## Key Takeaways

- Never reuse passwords across accounts to prevent **credential stuffing**.
- Avoid dictionary words, predictable substitutions (`P@ssw0rd!`), and **keyboard walk patterns** (`qwerty`, `tyuiop`).
- Prioritize **length and randomness** when creating passwords or passphrases.
- Store unique credentials in a **password manager** secured by a strong **master password**.
- Enable **Multi-Factor Authentication (MFA)** so a stolen password alone cannot grant account access.
